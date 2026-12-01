# 리눅스 커널 디버깅을 위한 gdb 사용법

gdb로 커널을 디버깅한다는 것은, `호스트`의 gdb가 QEMU에 내장된 gdbstub에 원격으로 접속해, GDB 원격 시리얼 프로토콜(RSP)로 `vmlinux`의 심볼을 써서 VM으로 띄운 커널의 메모리와 실행을 들여다보고 제어하는 것이다.

이 글의 모든 명령 출력은 v6.18.58 커널을 x86_64, arm64, riscv64 세 아키텍처로 빌드해 QEMU에 올린 환경에서 실제로 실행한 결과이다. 각 커널은 defconfig에 `CONFIG_DEBUG_INFO_DWARF5`, `CONFIG_GDB_SCRIPTS`, `CONFIG_KALLSYMS_ALL`을 더해 빌드했다. 디버깅에 쓰는 호스트는 7.2.11 커널의 Arch Linux이고, 디버거는 gdb 18.1에 pwndbg 2026.09.15를 얹은 것이다. QEMU는 기본적으로 CPU를 정지(`-S`)시킨 채 gdb 접속을 기다리게 띄운다.

```bash
# 게스트: QEMU를 -S로 정지시킨 채 gdbstub에서 gdb 접속을 기다린다 (포트는 예시로 1234)
qemu-system-aarch64 -M virt -cpu cortex-a72 -accel tcg,thread=multi -m 2G -smp 1 \
  -kernel arch/arm64/boot/Image \
  -drive file=rootfs.ext4,format=raw,if=virtio -snapshot \
  -append "root=/dev/vda rw console=ttyAMA0 nokaslr" \
  -nographic -gdb tcp::포트번호 -S

# 호스트: vmlinux 심볼을 들고 gdbstub에 접속한다
gdb ./vmlinux -ex 'target remote :포트번호'
```

`-S`로 정지된 CPU는 호스트 gdb에서 `continue` 명령을 보내야 비로소 실행된다. 그리고 gdb가 접속을 끊으면(`detach`) QEMU는 실행을 재개한다.

## 배포판별 gdb 설치와 크로스 디버깅 환경

커널 디버깅은 호스트의 gdb 하나로 시작한다. 그런데 디버깅 대상이 호스트와 다른 아키텍처(arm64, riscv64)일 수 있으므로, 현재 gdb가 타 아키텍처 바이너리를 대상으로 디버깅을 할 수 있어야 한다.

배포판별 설치는 다음과 같다.

```bash
# Arch Linux
sudo pacman -S gdb                                          # 멀티 아키텍처 (x86_64, arm64, riscv64 모두 이해)
sudo pacman -S aarch64-linux-gnu-gdb riscv64-linux-gnu-gdb  # 전용 크로스 gdb (선택)

# Debian / Ubuntu
sudo apt install gdb              # 호스트 아키텍처 전용
sudo apt install gdb-multiarch    # 여러 아키텍처를 한 gdb로

# Fedora / RHEL
sudo dnf install gdb
```

여기서 배포판마다 갈리는 핵심이 하나 있다. **Arch의 gdb 패키지는 이미 멀티 아키텍처로 빌드되어 있어서 별도의 `gdb-multiarch`가 존재하지 않는다.** 확인은 인자 없이 `set architecture`를 실행해 gdb가 이해하는 아키텍처 목록을 보면 된다.

```bash
gdb -nx -batch -ex 'set architecture'
```

```text
Requires an argument. Valid arguments are ARC600, ..., i386, i386:x86-64, # [!hl]
..., aarch64, aarch64:llp64, ..., riscv, riscv:rv64, riscv:rv32, ..., auto.
```

`i386:x86-64`, `aarch64`, `riscv:rv64`가 한 gdb 안에 모두 들어 있다. 그래서 Arch에서는 `gdb-multiarch`를 찾을 필요가 없다(애초에 pacman 저장소에 패키지가 없다). 반면 Debian/Ubuntu의 기본 `gdb`는 호스트 아키텍처 하나만 대상으로 빌드되므로, 다른 아키텍처 커널을 열려면 `gdb-multiarch`를 따로 설치하거나 아키텍처별 크로스 gdb를 쓴다.

크로스 gdb는 대상 아키텍처 이름이 접두사로 붙은 별도 바이너리다.

```bash
command -v gdb gdb-multiarch aarch64-linux-gnu-gdb riscv64-linux-gnu-gdb
```

```text
/usr/bin/gdb
                          # gdb-multiarch: 없음 (Arch에는 패키지 자체가 없다)
/usr/bin/aarch64-linux-gnu-gdb
/usr/bin/riscv64-linux-gnu-gdb
```

### 컴파일러, 툴체인 버전 호환성

디버깅 대상인 `vmlinux`는 빌드 산출물이다. gdb가 심볼과 소스 라인, 구조체 레이아웃을 알려면 커널이 디버그 정보를 담아 빌드되어 있어야 한다. 적어도 다음 커널 configuration이 켜져 있어야 한다.

- `CONFIG_DEBUG_INFO_DWARF5=y` (또는 DWARF4): 타입, 지역변수, 소스 라인 정보. `CONFIG_DEBUG_INFO_REDUCED`가 켜져 있으면 구조체 멤버 정보가 깎여 `ptype`이 부실해진다.
- `CONFIG_GDB_SCRIPTS=y`: 커널 제공 `lx-*` 헬퍼를 쓰기 위한 옵션.
- `CONFIG_KALLSYMS_ALL=y`: 더 많은 심볼을 커널 이미지에 포함.

크로스 컴파일이라면 커널 빌드용 툴체인(`aarch64-linux-gnu-gcc` 등)과 gdb의 대상 아키텍처가 일치해야 한다. 자주 겪는 혼동 한 가지는, 게스트에 올리는 부팅 이미지(`arch/*/boot/bzImage`, `Image`)와 gdb에 지정하는 심볼 파일(`vmlinux`)이 서로 다른 파일이라는 것이다. QEMU에는 부팅 이미지를, gdb에는 **같은 빌드의** `vmlinux`를 지정해야 심볼이 들어맞는다.

부팅 이미지는 `vmlinux`를 `objcopy`로 가공해 아키텍처별 부트 헤더를 붙인 `Image`(arm64, riscv64)나 `bzImage`(x86)다. `vmlinux` 자체를 부팅 이미지로 쓰는 일은 거의 없지만, `CONFIG_PVH` 같은 별도 옵션이 갖춰지면 `-kernel`에 직접 줘서 부팅하는 것도 가능은 하다.

```bash
# 게스트(QEMU)에는 부팅 이미지를, 호스트(gdb)에는 같은 빌드의 vmlinux를 준다
qemu-system-aarch64 ... -kernel arch/arm64/boot/Image ...   # 부팅 이미지(심볼 없음)
gdb ./vmlinux                                                # 심볼, 타입, 소스 라인이 든 파일
```

### pwndbg 설치와 등록, lx-* 로드

pwndbg와 커널의 `lx-*` 스크립트는 둘 다 **호스트**에서 동작한다. 게스트(QEMU 안의 커널)는 gdbstub만 열어 둘 뿐이고, 게스트 안에 gdb를 설치할 일은 없다. 디버깅하는 gdb는 전부 호스트 쪽이다.

**pwndbg**는 gdb에 source로 등록하는 파이썬 확장이다. 클론한 뒤 실행하는 `setup.sh`가 전용 venv를 만들고 `~/.gdbinit`에 로드 라인을 추가한다.

```bash
git clone https://github.com/pwndbg/pwndbg
cd pwndbg && ./setup.sh        # .venv 생성 + ~/.gdbinit에 source 라인 추가
```

등록하려면 `~/.gdbinit`에 한 줄을 추가하면 된다(전역 적용).

```text
# ~/.gdbinit
source ~/pwndbg/gdbinit.py
```

**lx-\*는** 따로 설치할 게 없다. `CONFIG_GDB_SCRIPTS=y`로 빌드하면 커널 빌드 디렉토리에 `vmlinux-gdb.py` 심볼릭 링크가 생기고, **호스트 gdb가 그 `vmlinux`를 로드할 때** 자동으로 딸려 온다. 단 빌드 디렉토리가 gdb의 auto-load 안전 경로 안에 있어야 한다. pwndbg를 로드하면 pwndbg가 `set auto-load safe-path /`로 이 제한을 풀어 줘서 `gdb vmlinux`만으로 lx-*가 딸려 오고, 안전 경로를 건드리지 않은 순정 gdb에서는, 안전 경로를 직접 허용하거나(방법 1) 그냥 연 뒤 gdb 콘솔에서 `vmlinux-gdb.py`를 직접 `source`하면 된다(방법 2).

```bash
# 방법 1: 안전 경로를 미리 허용하면 vmlinux 로드 시 lx-*가 자동으로 딸려 온다 (pwndbg면 불필요)
gdb -iex 'add-auto-load-safe-path /path/to/linux/kernel' ./vmlinux

# 방법 2: 안전 경로와 무관하게, 연 다음 gdb 콘솔에서 직접 읽는다
gdb ./vmlinux
```

```text
(gdb) source /path/to/linux/kernel/vmlinux-gdb.py
```

요컨대 gdb, pwndbg, lx-*는 모두 호스트에서 로드되고, 게스트 VM에는 아무것도 설치하지 않는다. 게스트가 관여하는 경우는 중단점을 건 뒤 게스트에서 직접 명령을 실행해 커널 경로를 트리거할 때뿐이다.

## gdb 핵심 사용법

이 장은 **gdb 빌트인** 기능을 중심으로 다룬다.
### 게스트 VM 커널에 remote로 연결하는 법

가장 기본이 되는 흐름은 "gdbstub에 붙어서, 원하는 지점에 멈추고, 그 순간의 커널 상태를 읽는 것"이다. 커널 부팅의 진입점인 `start_kernel`에 멈춰 보자.

```text
(gdb) target remote :포트번호
(gdb) hbreak start_kernel
Hardware assisted breakpoint 1 at 0xffff800082300990: file init/main.c, line 871.
(gdb) continue
Continuing.

Breakpoint 1, start_kernel () at init/main.c:871 # [!hl]
871	{
(gdb) bt
#0  start_kernel () at init/main.c:871
#1  0xffff800082309f88 in __primary_switched () at arch/arm64/kernel/head.S:246
Backtrace stopped: previous frame identical to this frame (corrupt stack?)
```

여기서 `target remote`로 gdbstub에 접속하고, `hbreak`로 하드웨어 중단점을 건 뒤, `continue`(`c`)로 실행을 재개해 `backtrace`(`bt`)로 콜 스택을 본다.

멈춘 그 순간의 커널 상태를 곧바로 읽을 수 있다.

```text
(gdb) lx-version
Linux version 6.18.58 (root@build) (aarch64-linux-gnu-gcc (GCC) 16.2.0, GNU ld (GNU Binutils) 2.47) #2 SMP PREEMPT Wed Oct 21 23:16:54 KST 2026
(gdb) p init_task.comm
$1 = "swapper\000\000\000\000\000\000\000\000"
```

`p init_task.comm`이 부팅 0번 태스크 `swapper`의 이름을 그대로 돌려준다. gdb가 `vmlinux`의 심볼(`init_task`)과 타입(`struct task_struct`)을 알고 있으므로, 살아 있는 커널 메모리를 C 표현식으로 읽는 것이다.

### 부팅이 끝난 커널에 붙기

앞은 `-S`로 부팅 직전에 멈춰 둔 경우였다. 이미 부팅이 끝나 셸까지 올라온 커널에 붙으려면, QEMU를 `-S` 없이 띄워(앞 qemu 명령에서 `-S`를 빼면 된다) 정상 부팅시킨 뒤 gdb로 접속한다. gdbstub에 접속하는 순간 실행 중이던 vCPU가 그 자리에서 멈추는데, 시스템이 한가하면 그 자리는 거의 항상 idle 루프(`swapper`)다.

그래서 부팅 후 커널에서 "실제로 일어나는 일"을 잡으려면, idle에 멈춘 상태에서 원하는 함수에 중단점을 걸고 `continue`(`c`)한 뒤 게스트에서 그 경로를 실제로 트리거해야 한다. 부팅 후 디버깅에서 마주치는 이슈는 다음과 같다.

- **초기에는 idle 상태에 디버거가 멈춤**: 초기에 디버거가 멈추면 보통 `current`가 `swapper`이다. 따라서, 유의미한 지점에 중단점과 게스트 트리거를 설정해야 정보를 얻을 수 있다.
- **`continue` 중에는 콘솔이 멈춤**: 디버깅 대상이 실행 중이면 gdb는 다음 정지(중단점, 워치포인트 적중)까지 입력을 받지 않는다. 중단점이 안 잡히는데 다시 명령을 내려야 하면 `Ctrl-C`로 실행 중인 커널을 인터럽트한다. 그러면 처음 붙을 때처럼 그 순간의 위치(보통 idle)에서 멈추고 프롬프트가 돌아온다. gdb를 스크립트나 백그라운드로 돌려 그 콘솔에 직접 `Ctrl-C`를 칠 수 없는 경우에는, 다른 터미널에서 `kill -INT <gdb의 PID>`(gdb가 하나뿐이면 `pkill -INT -x gdb`)로 그 gdb 프로세스에 `SIGINT`를 보내면 된다.
- **자주 사용되는 함수에 중단점을 걸면 폭주**: `__schedule`처럼 자주 불리는 함수에 중단점을 걸면 끊임없이 적중한다. 조건부 중단점(`if`)이나 멈추지 않는 디버깅 방식(파이썬 `stop()`)을 활용해야 한다.
- **detach하면 즉시 재개**: gdb를 `detach`로 끊으면 커널은 멈췄던 자리에서 곧바로 다시 실행된다. 반면 gdb가 `detach` 없이 죽거나 연결만 끊기면, 이 글의 QEMU 11.1은 VM을 멈춘 채로 둔다.
- **단일 스텝 중 인터럽트 유입**: 한 줄씩 밟는 동안 타이머 같은 인터럽트가 끼어들면 스텝이 인터럽트 핸들러로 빨려 들어갈 수 있다. 한편 KVM에서 오래 멈췄다 재개하면 멈춘 시간만큼 앞서 나간 TSC를 커널이 알아채 clocksource 경고를 낸다.
- **멀티코어 디버깅**: 코어가 여럿이면 `current`와 per-cpu 상태가 선택한 코어마다 다르고, 코어들이 병렬로 도는 동안 실행 흐름이 매 실행 달라진다(arm64 TCG의 MTTCG에서도 마찬가지다). 같은 흐름을 반복 재현하려면 `-smp 1`로 코어 간 비결정성을 줄이고, 더 엄격하게는 `-icount`까지 쓴다.
- **모듈 심볼 Lazy 로딩**: `lx-symbols`를 한 번 실행해 두면 `do_init_module`에 내부 중단점을 심어 두므로, 이후 `insmod`되는 모듈의 심볼은 자동으로 로드된다.

`Ctrl-C` 정지는 attach와 똑같은 비파괴적 정지다. gdbstub은 가상 머신을 멈춰 레지스터, 메모리 같은 상태를 들여다보고 다시 시작하는 것이라, 멈췄던 상태가 그대로 보존된 채 `continue`하면 실행 흐름이 정확히 이어진다.

조심할 것은 멈춤 자체가 아니라 재개다. KVM이면 게스트 시계(`kvm-clock`)는 함께 멈추지만, TSC는 멈춘 만큼 앞서 있어 clocksource 경고가 뜬다. TCG에서는 TSC까지 함께 멈춰 이마저 없다. 그리고 VM 밖의 실시간 상대(원격 소켓 피어 등)는 멈출 수 없어, 오래 붙잡고 있으면 그 지점에서 타임아웃 이슈가 생길 수 있다.

### break, b, tbreak, hbreak, bp의 차이

중단점을 거는 명령은 여러 개이고, 비슷해 보여도 메커니즘이 다르다. `help`로 정체를 정확히 확인하면 다음과 같다.

```text
(gdb) help b
break, brea, bre, br, b # [!hl]
Set breakpoint at specified location.
```

`b`는 그냥 `break`의 별칭이다(`br`, `bre`, `brea`도 마찬가지). 즉 `b`와 `break`는 완전히 같은 명령이며, **소프트웨어 중단점**을 건다. 위치를 생략하고 `b`만 치면 지금 선택된 스택 프레임의 현재 실행 지점에 중단점이 걸린다. 위치는 함수 이름 말고도 여러 형태로 줄 수 있다. 파일과 줄(`b kernel/sched/core.c:4160`), 그리고 주소 앞에 `*`를 붙인 정확한 주소(`break *0xffff80008012fb68`, `b *try_to_wake_up+8`, `b *$pc`)도 받는다. **참고로 pwndbg의 `bp`는 `*` 없이 주소를 받는다(`bp <주소>`)**.

gdb는 `Note: breakpoint N also set at pc ...`로 같은 자리에 이미 중단점이 있음을 알려 준다. gdb는 한 주소에 중단점 여러 개를 허용하므로(조건을 달리해 여럿 거는 것이 정당한 쓰임이다) 에러는 아니지만, 무심코 생긴 중복이라면 정리하면 된다.

```text
pwndbg> b
Note: breakpoint 1 also set at pc 0xffff800082300990.
Breakpoint 2 at 0xffff800082300990: file init/main.c, line 871.
pwndbg> info b
Num     Type           Disp Enb Address            What
1       breakpoint     keep y   0xffff800082300990 in start_kernel
                                                   at init/main.c:871
	breakpoint already hit 1 time
2       breakpoint     keep y   0xffff800082300990 init/main.c:871
pwndbg> d 2            # 중복된 2번만 지우고
pwndbg> c              # 이어서 진행
Continuing.
```

`info b`로 같은 `Address`에 둘이 걸린 것을 확인하고, 군더더기 번호를 `delete`로 지운 뒤 이어 가면 된다.

```text
(gdb) help tbreak
Set a temporary breakpoint.
Like "break" except the breakpoint is only temporary,
so it will be deleted when hit.  Equivalent to "break" followed
by using "enable delete" on the breakpoint number.

(gdb) help hbreak
Set a hardware assisted breakpoint.
Like "break" except the breakpoint requires hardware support, # [!hl]
some target hardware may not have this support.
```

- `tbreak`: 한 번 걸리면 이후에 자동으로 사라지는 일회용 소프트웨어 중단점.
- `hbreak`: **하드웨어 중단점**. 메모리를 덮어쓰지 않는다. KVM에서는 CPU의 디버그 레지스터로 멈추고, TCG에서는 QEMU가 PC 비교로 구현해 멈춘다.

그렇다면 `bp`는 무엇인가? 순정 gdb에는 그런 명령이 없다.

```text
(gdb) help bp
❌️ Undefined command: "bp".  Try "help". # [!hl]
```

`bp`는 **pwndbg가 추가하는 명령**이다. pwndbg를 로드한 gdb에서는 다음과 같이 나온다.

```text
pwndbg> help bp
Set a breakpoint at the specified address.

usage: bp [-h] where
```

즉 `bp`가 "달라 보였던" 이유는 그것이 gdb 명령이 아니라 pwndbg가 얹은 명령이기 때문이다. 정리하면, `b`(=`break`)와 `tbreak`는 소프트웨어 중단점, `hbreak`는 하드웨어 중단점, `bp`는 pwndbg 전용이다.

### 초기 부팅에 hbreak를 권장하는 이유

이 글의 환경에서는 아키텍처마다 커널 부팅 극초기에 서로 다른 현상을 보인다.

x86_64에서는 QEMU가 `-S`로 vCPU를 레거시 리셋 벡터(real mode)에 세워 둔 채 멈춘다. 이 글의 x86_64 세션은 KVM 가속(`-enable-kvm`)인데, KVM에서 소프트웨어 중단점은 게스트 메모리에 `int3`를 써넣는 것이다. 이 시점에는 커널의 상위 가상 주소가 전혀 매핑되어 있지 않아 그 주소에 쓸 수 없으므로, `start_kernel`에 소프트웨어 중단점(`break`)을 걸고 `continue`하면 gdb가 그 주소에 브레이크를 거는 데 실패한다.

```text
# x86_64 (KVM): 리셋 벡터(real mode), 소프트웨어 중단점 삽입 실패
(gdb) break start_kernel
Breakpoint 1 at 0xffffffff835b28f0: file init/main.c, line 871.
(gdb) continue
Continuing.
❌️ Warning:
Cannot insert breakpoint 1.
Cannot access memory at address 0xffffffff835b28f0 # [!hl]

❌️ Command aborted.
```

소프트웨어 중단점은 메모리를 써야 하는데 그 주소를 쓸 수 없으니 삽입에 실패하고 `continue`까지 중단된다. 그런데 똑같은 `break start_kernel`을 TCG로 띄운 arm64나 riscv64에서 하면 결과가 다르다. 소프트웨어 중단점이 그대로 삽입되고 `start_kernel`에 곧바로 멈춘다.

```text
# arm64 (TCG): 커널 엔트리에서 시작, 소프트웨어 중단점이 그대로 들어가고 정지
(gdb) break start_kernel
Breakpoint 1 at 0xffff800082300990: file init/main.c, line 871.
(gdb) continue
Continuing.

Breakpoint 1, start_kernel () at init/main.c:871 # [!hl]
871	{

# riscv64 (TCG): 동일하게 start_kernel에 정지
(gdb) break start_kernel
Breakpoint 1 at 0xffffffff80e008f0 (2 locations)
(gdb) continue
Continuing.

Breakpoint 1.1, 0xffffffff80e008f0 in start_kernel () # [!hl]
```

정리하면, 리셋 직후 소프트웨어 중단점이 실패하는 것은 아키텍처가 아니라 가속기 차이 때문이다. KVM에서 `break`는 게스트 메모리에 `int3`를 써넣어야 하므로 페이지 테이블이 서기 전에는 실패한다. 반면 TCG에서는 QEMU가 소프트웨어 중단점(`Z0`)과 하드웨어 중단점(`Z1`)을 모두 내부의 PC 비교 중단점으로 구현해 메모리를 쓰지 않으므로, x86_64도 TCG로 띄우면 `break start_kernel`이 그대로 걸린다.

하드웨어 중단점(`hbreak`)은 메모리를 건드리지 않으므로 가속기와 아키텍처를 가리지 않고 이 시점에 안전하게 동작한다. 앞서 보인 표준 세션이 `hbreak`를 쓴 이유다. 부팅 극초기를 확실히 잡으려면 `hbreak`가 무난하고, 페이징이 선 뒤의 일반 함수에는 소프트웨어 `break`(`b`)가 잘 듣는다.

### watch는 왜 하드웨어 백업이 필요한가

특정 변수가 *바뀌는* 순간을 잡는 것이 watchpoint다. 커널 전역 변수 `jiffies_64`(타이머 틱마다 증가)를 지켜보자.

```text
(gdb) watch jiffies_64
Hardware watchpoint 1: jiffies_64 # [!hl]
(gdb) continue
Continuing.

Hardware watchpoint 1: jiffies_64

Old value = 4294892296
New value = 4294892297
do_timer (ticks=ticks@entry=1) at kernel/time/timekeeping.c:2552
2552		calc_global_load();
```

`Hardware watchpoint`라는 표기가 핵심이다. gdb가 아니라 대상 쪽(KVM이면 CPU의 디버그 레지스터, TCG면 QEMU 내부)이 변경을 감시하므로 거의 공짜다. 만약 **소프트웨어** watchpoint(`Watchpoint`로 표기)라면 gdb는 매 명령마다 멈춰 값을 비교한다. 유저 프로그램이라면 느릴 뿐이지만, 커널 전체를 매 명령마다 멈춰 가며 돌리면 진행이 사실상 기어갈 정도로 느려진다. 그래서 커널에서 watch를 실용적으로 쓰려면 하드웨어 백업이 거의 필수다.

참고로 KVM에서는 x86의 하드웨어 디버그 레지스터가 4개(DR0–DR3)뿐이라 `hbreak`와 watchpoint류가 이 4개를 나눠 쓰고, 넘치면 재개할 때 `Could not insert hardware watchpoint` 오류가 난다. TCG에서는 QEMU가 소프트웨어로 구현하므로 이런 개수 제한이 없다.

watchpoint는 한 종류가 아니라 *무엇을 잡을 것인가*에 따라 세 가지 종류가 존재한다. 쓰기(값이 바뀔 때)만 잡으려면 `watch`, 읽기만 잡으려면 `rwatch`, 읽기와 쓰기 모두 잡으려면 `awatch`다. 셋 다 하드웨어로 백업되고, `info watchpoints`가 종류를 구분해 보여 준다.

```text
(gdb) watch jiffies_64
Hardware watchpoint 2: jiffies_64
(gdb) rwatch jiffies_64
Hardware read watchpoint 3: jiffies_64
(gdb) awatch jiffies_64
Hardware access (read/write) watchpoint 4: jiffies_64
(gdb) info watchpoints
Num     Type            Disp Enb Address            What
2       hw watchpoint   keep y                      jiffies_64
3       read watchpoint keep y                      jiffies_64
4       acc watchpoint  keep y                      jiffies_64
```

KVM에서는 셋 다 디버그 레지스터(x86은 4개)를 나눠 쓰므로 남발하면 디버그 활용에 필요한 여분의 레지스터가 부족해진다.

### 조건부 중단점

매번 멈추지 않고 특정 조건에서만 멈추려면 `if`를 붙인다. 태스크를 깨우는 `try_to_wake_up`에서, 깨우는 대상의 `pid`가 2(`kthreadd`)인 경우에만 멈추도록 해 보자.

```text
(gdb) break try_to_wake_up if p->pid == 2
Breakpoint 2 at 0xffff80008012fb68: file kernel/sched/core.c, line 4160.
(gdb) info breakpoints
Num     Type           Disp Enb Address            What
2       breakpoint     keep y   0xffff80008012fb68 in try_to_wake_up at kernel/sched/core.c:4160
	stop only if p->pid == 2 # [!hl]
(gdb) continue
Continuing.

Breakpoint 2, try_to_wake_up (p=0xffff000003679200, state=state@entry=3, wake_flags=wake_flags@entry=0) at kernel/sched/core.c:4160
4160	{
```

조건식은 그 자리에서 유효한 C-like 표현식이면 된다. 다만 문자열 비교는 주의해야 한다. `p->comm == "kthreadd"`처럼 `==`로는 문자열 내용을 비교할 수 없으므로, 문자열은 gdb 편의 함수 `$_streq`로 비교하거나, 더 강력하게는 파이썬 API로 처리한다.

### 중단점, 워치포인트 관리: 목록, 비활성화, 해제

건 중단점과 워치포인트는 번호로 관리한다. `info breakpoints`(`i b`)로 한 번에 보고, 번호로 끄거나(`disable`) 다시 켜거나(`enable`) 지운다(`delete`). 먼저 중단점 둘과 워치포인트 하나를 걸어 보자.

```text
(gdb) break try_to_wake_up
Breakpoint 1 at 0xffff80008012fb68: file kernel/sched/core.c, line 4160.
(gdb) break do_unlinkat
Breakpoint 2 at 0xffff800080475018: file fs/namei.c, line 4735.
(gdb) watch jiffies_64
Hardware watchpoint 3: jiffies_64
(gdb) info breakpoints
Num     Type           Disp Enb Address            What
1       breakpoint     keep y   0xffff80008012fb68 in try_to_wake_up at kernel/sched/core.c:4160
2       breakpoint     keep y   0xffff800080475018 in do_unlinkat at fs/namei.c:4735
3       hw watchpoint  keep y                      jiffies_64
```

`Enb` 칸이 활성 여부다. `disable 2`로 2번을 잠시 끄면 `Enb`가 `n`으로 바뀌고, `enable 2`로 되살린다. 정의는 남긴 채 잠깐 무력화할 뿐이다.

```text
(gdb) disable 2
(gdb) info breakpoints
Num     Type           Disp Enb Address            What
1       breakpoint     keep y   0xffff80008012fb68 in try_to_wake_up at kernel/sched/core.c:4160
2       breakpoint     keep n   0xffff800080475018 in do_unlinkat at fs/namei.c:4735
3       hw watchpoint  keep y                      jiffies_64
```

아예 지우는 것은 `delete`(`d`)다. 번호 하나면 그것만, `delete 2 3 4`처럼 여러 번호나 `delete 2-5` 같은 범위를 한 번에 줄 수도 있고, 인자 없이 `delete`만 주면 전부 지운다. 위치로 지우는 `clear`도 있어, 함수 이름이나 줄을 주면 그 자리에 걸린 중단점을 찾아 없앤다. 워치포인트도 같은 번호 체계라 `delete 3`으로 지운다.

```text
(gdb) delete 3              # 3번(워치포인트) 제거
(gdb) clear do_unlinkat     # do_unlinkat에 걸린 2번을 위치로 제거
Deleted breakpoint 2
(gdb) info breakpoints
Num     Type           Disp Enb Address            What
1       breakpoint     keep y   0xffff80008012fb68 in try_to_wake_up at kernel/sched/core.c:4160
```

남은 1번에 조건을 나중에 붙이거나 떼는 것도 번호로 한다. `condition <번호> <식>`은 조건을 (재)지정하고, 식 없이 `condition <번호>`만 주면 조건을 없앤다. `ignore <번호> <횟수>`는 그 횟수만큼 적중을 무시한다.

```text
(gdb) condition 1 p->pid == 2
(gdb) ignore 1 0
Will stop next time breakpoint 1 is reached.
(gdb) info breakpoints
Num     Type           Disp Enb Address            What
1       breakpoint     keep y   0xffff80008012fb68 in try_to_wake_up at kernel/sched/core.c:4160
	stop only if p->pid == 2
```

정리하면 등록은 `break`, `watch`, 조회는 `info breakpoints`, 임시 무력화는 `disable`/`enable`, 영구 삭제는 `delete`(번호), `clear`(위치)다. 한 번만 멈추고 자동으로 사라지게 하려면 앞의 `tbreak`를 쓴다.

### 멈춘 지점의 상태 읽기

멈춘 지점에서 쓰는 기본 도구들을 `try_to_wake_up`에 멈춘 상태로 묶어 보면 다음과 같다.

```text
(gdb) bt
#0  try_to_wake_up (p=0xffff000003679200, state=state@entry=3, wake_flags=wake_flags@entry=0) at kernel/sched/core.c:4160
#1  0xffff800080130208 in wake_up_process (p=<optimized out>) at kernel/sched/core.c:4440 # [!hl]
#2  0xffff800080113494 in __kthread_create_on_node (threadfn=threadfn@entry=0xffff800080114548 <kthread_worker_fn>, data=data@entry=0xffff000003482980, node=node@entry=-1, namefmt=namefmt@entry=0xffff80008200d130 "pool_workqueue_release", args=<error reading variable: Cannot access memory at address 0x0>) at kernel/kthread.c:498
...
#6  workqueue_init () at kernel/workqueue.c:8018

(gdb) info registers pc sp x0 x1
pc             0xffff80008012fb68  0xffff80008012fb68 <try_to_wake_up>
sp             0xffff800082e9bc70  0xffff800082e9bc70
x0             0xffff000003679200  -281474919591424
x1             0x3                 3

(gdb) p/x $TTBR1_EL1
$2 = 0x424f5000

(gdb) ptype struct task_struct
type = struct task_struct {
    struct thread_info thread_info;
    unsigned int __state;
    unsigned int saved_state;
    void *stack;
    ...
}
```

- `backtrace`(`bt`)는 콜 스택을 보여 준다. 상위 프레임의 인자 다수가 `<optimized out>`인데, 이는 커널이 최적화를 켜고(기본 `-O2`, `CONFIG_CC_OPTIMIZE_FOR_SIZE`면 `-Os`) 컴파일되어 해당 인자가 레지스터에 살아남지 않았다는 뜻이다.
- `info registers`(`i r`)로 일부 레지스터만 골라 본다. `$TTBR1_EL1`(커널 페이지 테이블 베이스) 같은 시스템 레지스터도 순정 gdb에서 읽힌다. QEMU gdbstub이 시스템 레지스터를 노출하기 때문이다.
- `ptype`은 `vmlinux`의 DWARF 정보로 구조체 레이아웃을 그대로 보여 준다.

명령어/소스 라인 단위 진행과 함수 탈출은 `stepi`(`si`), `next`(`n`), `step`(`s`), `finish`다. 특히 `finish`는 현재 함수가 반환할 때까지 실행하고 **반환값**을 보여 준다.

```text
(gdb) finish
Run till exit from #0  try_to_wake_up (p=0xffff000003679200, state=state@entry=3, wake_flags=wake_flags@entry=0) at kernel/sched/core.c:4160
0xffff800080130208 in wake_up_process (p=<optimized out>) at kernel/sched/core.c:4441
4441	}
Value returned is $1 = 0 # [!hl]
```

반환값 `0`은 대상 태스크가 이미 깨어 있어 깨우지 않았다는 뜻이다(`try_to_wake_up`은 실제로 깨웠으면 1을 돌려준다).

멈춘 지점의 C 소스 자체는 `list`(`l`)로 본다. 인자 없이 부르면 직전 출력에 이어 열 줄을, `list .`은 현재 실행 지점 주변을, `list 함수`나 `list 파일:줄`은 지정한 위치 주변을 보여 준다. pwndbg의 `context`가 `SOURCE` 패널로 자동으로 띄우는 것과 같은 정보를, 순정 gdb에서 얻는 방법이다. 예컨대 `start_kernel` 부근에서 부르면 다음과 같다.

```text
(gdb) list
866	#endif
867	}
868
869	asmlinkage __visible __init __no_sanitize_address __noreturn __no_stack_protector
870	void start_kernel(void)
871	{
872		char *command_line;
873		char *after_dashes;
874
875		set_task_stack_end_magic(&init_task);
```

### print로 값 출력하기

커널 메모리를 C 표현식으로 읽는 핵심 명령이 `print`(`p`)다. 포맷 글자 하나로 같은 값을 다른 진법, 형태로 보거나, 표현식, 캐스트, 특수 함수를 섞어 쓴다. `p/<글자> 식` 형태로 출력 형식을 지정한다.

```text
(gdb) p init_task.comm
$3 = "swapper/0\000\000\000\000\000\000"
(gdb) p/x init_task.flags        # /x: 16진수
$4 = 0x4200000
(gdb) p/d $x0                    # /d: 부호 있는 10진수
$5 = -281474919591424
(gdb) p/t (unsigned char) 0xb4   # /t: 2진수
$6 = 10110100
(gdb) p/c 65                     # /c: 문자
$7 = 65 'A'
(gdb) p/a $pc                    # /a: 주소를 심볼로
$8 = 0xffff80008012fb68 <try_to_wake_up>
```

자주 쓰는 포맷 글자는 `/x`(16진), `/d`(10진), `/u`(부호 없는 10진), `/o`(8진), `/t`(2진), `/c`(문자), `/a`(주소+심볼), `/f`(실수), `/s`(문자열)다.

표현식은 구조체 멤버 접근(`.`/`->`), 주소(`&`), 역참조(`*`), 캐스트(`(타입)식`), `sizeof`, 그리고 gdb의 특수 함수, 변수를 모두 C처럼 쓸 수 있다.

```text
(gdb) p sizeof(struct task_struct)        # 타입 크기
$9 = 4608
(gdb) p &init_task                        # 주소 (타입까지)
$10 = (struct task_struct *) 0xffff8000827160c0 <init_task>
(gdb) p $lx_current()->comm               # 특수 함수 + 멤버 접근
$11 = "swapper/0\000\000\000\000\000\000"
(gdb) p *(unsigned long *)&init_task @ 4  # 인공 배열: 식@개수
$12 = {16, 4294967298, 0, 0}
(gdb) p $pc                               # 레지스터 특수 변수
$13 = (void (*)()) 0xffff80008012fb68 <try_to_wake_up>
```

`식@개수`는 gdb 고유의 "인공 배열" 표기로, 왼쪽 식이 놓인 주소부터 원하는 개수만큼을 배열처럼 펼쳐 본다. 포인터 `p`를 그대로 쓰면 `p`가 저장된 자리가 펼쳐지므로 `*p@4`처럼 역참조해야 한다. `$pc`, `$x0` 같은 레지스터와 `$lx_current()` 같은 커널 헬퍼도 표현식 안에서 그대로 평가된다.

`whatis`는 한 단계만 풀어 타입 이름을 돌려주고, `ptype`은 구조체를 끝까지 펼친다. 특히 `ptype /o`는 각 멤버의 **오프셋과 크기**까지 찍어 줘서, 구조체 레이아웃을 따질 때 요긴하다.

```text
(gdb) whatis init_task.files
type = struct files_struct *
(gdb) ptype /o struct list_head
/* offset      |    size */  type = struct list_head {
/*      0      |       8 */    struct list_head *next;
/*      8      |       8 */    struct list_head *prev;

                               /* total size (bytes):   16 */
                             }
```

### disassemble로 어셈블리 번역

함수의 기계어를 보려면 `disassemble`(축약 `disas`)이다. 인자 없으면 현재 함수를, 이름이나 주소를 주면 그 함수를, `시작,끝`이나 `시작,+길이`로 구간을 덤프한다.

```text
(gdb) disassemble try_to_wake_up
Dump of assembler code for function try_to_wake_up:
=> 0xffff80008012fb68 <+0>:	mov	x9, x30
   0xffff80008012fb6c <+4>:	nop
   0xffff80008012fb70 <+8>:	paciasp
   0xffff80008012fb74 <+12>:	sub	sp, sp, #0x80
...
```

pwndbg는 같은 일을 `nearpc`(별칭 `u`, `pdisass`)로도 할 수 있다. 현재 명령에 `►`가 붙고, 분기와 메모리 접근에는 에뮬레이션 주석이 달린다.

```text
pwndbg> nearpc 5      # u 5, pdisass 5도 같은 출력
b► 0xffff80008012fb68 <try_to_wake_up>       mov    x9, x30                   X9 => 0xffff800080130208 (wake_up_process+32) ◂— ldp x29, x30, [sp], #0x10
   0xffff80008012fb6c <try_to_wake_up+4>     nop
   0xffff80008012fb70 <try_to_wake_up+8>     paciasp
...
```

### x로 메모리 검사하기

메모리를 직접 들여다보는 것은 `x`이다. 이름은 "examine memory"의 머리글자에서 왔지만, gdb에 `examine`이라고 풀어 입력하면 `Undefined command`로 거부된다. 즉 입력할 수 있는 명령 이름은 `x` 하나뿐이고, `examine`은 그 원뜻을 가리키는 이름일 뿐 둘은 축약(별칭) 관계가 아니다(`ex`나 `e`도 `examine`의 약자가 아니라 다른 명령들과 겹쳐 모호하다고 거부된다).

`x/<개수><포맷><크기> 주소` 형태로 같은 메모리를 명령어, 바이트, 워드 등 원하는 모양으로 본다. 포맷 글자는 `print`의 것에 `i`(명령어)가 더해지고(`x` 16진, `d` 10진, `c` 문자, `s` 문자열), 크기는 `b`(1), `h`(2), `w`(4), `g`(8)다.

```text
(gdb) x/5i $pc            # i: 명령어 5개
=> 0xffff80008012fb68 <try_to_wake_up>:	mov	x9, x30
   ...
(gdb) x/8xb &init_task    # x 16진, b 바이트
0xffff8000827160c0 <init_task>:	0x10	0x00	0x00	0x00	0x00	0x00	0x00	0x00
(gdb) x/4xg $sp           # x 16진, g 8바이트
0xffff800082e9bc70:	0xffff800082e9bcd0	0xffff800080113494
0xffff800082e9bc80:	0xffff800082e9bdf0	0xffff800082e9bdf0
```

`x`는 주소에서 메모리를 읽어 보여 준다는 점에서 C의 역참조 연산자 `*`와 가장 닮았다. 실제로 `x/1xg &jiffies_64`는 `*(unsigned long *)&jiffies_64`와 같은 8바이트를 읽는다. 다만 둘이 100% 같지는 않다. `*`는 포인터의 타입(`T *`)에 따라 `T` 값을 *만들어 내는* 연산자라 다른 식에 끼워 쓸 수 있는 반면, `x`는 식의 타입을 무시하고 `<크기><포맷>`을 직접 받아 그 바이트를 *표시만* 하는 명령이다. 같은 주소라도 `x/xg`(8바이트), `x/xw`(4바이트), `x/xb`(1바이트)로 읽는 폭이 달라지고 값을 돌려주지도 않는다. 그래서 `x`와 완벽히 동일한 C 연산자는 없고, 의미가 가장 가까운 것은 `*`이다.

명령어 포맷 `i`로 디스어셈블할 때는 시작 주소 정렬에 주의해야 한다. AArch64처럼 명령어 폭이 4바이트로 고정된 ISA에서 정렬이 어긋난 주소를 주면 gdb가 4바이트 경계로 잘못 끊어 `.inst ... ; undefined`를 낸다. 예를 들어 `start_kernel` 첫 명령보다 10바이트 앞에서 시작하는 `x/20i ($pc - 10)`이 그렇다.

```text
(gdb) x/20i ($pc - 10)
   0xffff800082300986:	.inst	0x201fd503 ; undefined
   0xffff80008230098a:	.inst	0x201fd503 ; undefined
   0xffff80008230098e:	.inst	0x201fd503 ; undefined
   0xffff800082300992 <start_kernel+2>:	.inst	0x201fd503 ; undefined
   ...
```

같은 구간을 4바이트에 맞춰 `x/10i $pc`로 부르면 `nop`, `paciasp`, `adrp` …로 제대로 풀린다.

### step, next, finish로 흐름 제어하기

실행을 잘게 끊어 진행하는 명령은 네 개이고, 실행 단위가 무엇인지(소스 한 줄마다 vs 기계어 한 명령마다)와 함수 호출을 만나면 함수 내부로 진입하는지(vs 실행 후 다음 명령어로 점프하는지)의 두 가지로 구분된다.

| 명령 | 실행 단위 | 함수 호출을 만나면 | IDE 용어 |
|---|---|---|---|
| `step` (`s`) | C 코드 한 줄 | 함수 내부로 진입 | step into |
| `next` (`n`) | C 코드 한 줄 | 끝까지 실행하고 다음 명령어로 점프 | step over |
| `stepi` (`si`) | 기계어 한 명령 | 함수 내부로 진입 | step into (명령 단위) |
| `nexti` (`ni`) | 기계어 한 명령 | 끝까지 실행하고 다음 명령어로 점프 | step over (명령 단위) |

현재 함수를 빠져나올 때까지 실행하는 `finish`(IDE의 step out)도 있다. `finish`는 함수가 반환할 때까지 실행한 뒤 반환값을 보여 준다.

`next`는 호출이 있든 없든 같은 함수 안에서 다음 줄로만 간다. `try_to_wake_up`에서 `scoped_guard (raw_spinlock_irqsave, &p->pi_lock)` 줄에 `next`를 치면, 그 락 획득 호출을 끝까지 실행하되 그 안으로 들어가지는 않고 다음 줄로 넘어간다(step over).

```text
0xffff80008012fbb8 in try_to_wake_up (p=0xffff000003679200, state=state@entry=3, wake_flags=8, wake_flags@entry=0) at kernel/sched/core.c:4197
4197		scoped_guard (raw_spinlock_irqsave, &p->pi_lock) {
(gdb) next        # 락을 잡는 호출은 끝까지 실행만 하고 넘어간다(over)
4198			smp_mb__after_spinlock();
(gdb) next
4199			if (!ttwu_state_match(p, state, &success))
```

반대로 `step`은 호출 줄에서 그 함수 안으로 내려간다. 같은 함수의 `if (!ttwu_state_match(p, state, &success))` 줄에서 `step`을 치면 `ttwu_state_match`로 진입한다(step into).

```text
4199			if (!ttwu_state_match(p, state, &success))
(gdb) step        # 호출 안으로 진입(into)
ttwu_state_match (p=0xffff000003679200, state=3, success=<synthetic pointer>) at kernel/sched/core.c:4017
4017		*success = !!(match = __task_state_match(p, state));
```

`stepi`와 `nexti`도 유사하게 작동한다. `bl`(arm64)이나 `call`(x86) 명령에서 `stepi`는 그 함수의 첫 명령으로 진입하고, `nexti`는 호출을 끝까지 실행한 뒤 다음 명령으로 넘어간다.

```text
(gdb) x/i $pc
=> 0xffff80008012fbc8 <try_to_wake_up+96>:	bl	0xffff8000814a2408 <_raw_spin_lock_irqsave>
(gdb) stepi       # bl 안으로 진입
_raw_spin_lock_irqsave (lock=lock@entry=0xffff0000036799dc) at kernel/locking/spinlock.c:161
161	{
(gdb) x/i $pc
=> 0xffff8000814a2408 <_raw_spin_lock_irqsave>:	mov	x9, x30
```

### set var로 값 강제 변경

디버깅 중에 변수 값을 강제로 바꿀 수도 있다. `set var <식> = <값>`(또는 `p <식> = <값>`)이다. 일상적으로 권장되는 동작은 아니지만, 에러 경로를 강제로 타게 하거나 특정 조건을 흉내 내어 테스트할 때 쓴다. `try_to_wake_up`의 인자 `state`(`int try_to_wake_up(struct task_struct *p, unsigned int state, int wake_flags)`의 두 번째 인자)를 바꿔 보면 다음과 같다.

```text
(gdb) p state
$2 = 3                   # TASK_NORMAL
(gdb) set var state = 1
(gdb) p state
$3 = 1                   # TASK_INTERRUPTIBLE로 바뀜
```

커널 메모리에 그대로 써지므로, 이대로 `continue`하면 커널이 바뀐 값으로 진행한다. 그만큼 위험하니 무엇을 바꾸는지 알고 써야 한다.

커널 패닉을 유발할 수도 있다. gdb는 변수든 레지스터든 커널 메모리를 그대로 쓸 수 있어서, 중요한 값 하나만 쓰레기값으로 바꿔도 패닉이 난다. 아래는 arm64 v6.18 커널을 로그인 프롬프트까지 부팅한 뒤 gdb로 붙어 실제 패닉을 유발한 것이다. 부팅을 먼저 끝내는 데는 이유가 있다. 콘솔 드라이버가 등록되기 전에 패닉이 나면 메시지가 로그 버퍼에만 남고 콘솔에는 찍히지 않는다.

먼저 `set var`로 커널의 `panic_on_oops`를 1로 켜 oops가 곧 패닉이 되게 하고, `try_to_wake_up` 진입점에서 깨우려는 태스크 포인터 `p`(`x0`)를 NULL로 강제한다. 마지막 `continue` 전에는 `delete`로 중단점을 지운다. 그대로 두면 Oops 메시지가 다 찍히기 전에 다른 `try_to_wake_up` 호출에서 다시 멈춘다.

```text
(gdb) set var panic_on_oops = 1      # oops를 즉시 패닉으로 승격
(gdb) hbreak try_to_wake_up
Hardware assisted breakpoint 1 at 0xffff80008012fb68: file kernel/sched/core.c, line 4160.
(gdb) continue
Continuing.

Breakpoint 1, try_to_wake_up (p=0xffff0000045a1200, state=state@entry=3, wake_flags=wake_flags@entry=0) at kernel/sched/core.c:4160
4160	{
(gdb) set $x0 = 0                    # 깨우려는 태스크 포인터 p를 NULL로 강제
(gdb) delete                         # 다음 호출에서 다시 멈추지 않게 중단점을 지운다
(gdb) continue
Continuing.
```

재개하는 순간 `try_to_wake_up`은 `p->pi_lock`을 잠그려 하는데, `p`가 0이라 주소 `0x7dc`(= `p`가 0일 때 `pi_lock`의 오프셋)를 역참조해 NULL 포인터 역참조 Oops가 난다. 이번에 멈춘 호출은 타이머 softirq가 `process_timeout()`에서 부른 것이라, Oops도 인터럽트 문맥에서 났다. arm64의 `die()`는 인터럽트 문맥의 Oops를 `panic_on_oops`보다 먼저 패닉으로 넘기므로(`Fatal exception in interrupt`), 여기서는 켜 두지 않았어도 패닉했을 것이다. 게스트 콘솔에 찍힌 실제 출력이다.

```text
[    8.404602] Unable to handle kernel NULL pointer dereference at virtual address 00000000000007dc
[    8.405706] Internal error: Oops: 0000000096000004 [#1]  SMP
[    8.407340] CPU: 0 UID: 0 PID: 0 Comm: swapper/0 Not tainted 6.18.58 #2 PREEMPT
[    8.407784] pc : _raw_spin_lock_irqsave+0x48/0x90
[    8.408228] lr : try_to_wake_up+0x64/0x680
...
[    8.409312] Call trace:
[    8.409494]  _raw_spin_lock_irqsave+0x48/0x90 (P)
[    8.409654]  wake_up_process+0x20/0x40
[    8.409728]  process_timeout+0x1c/0x30
...
[    8.411507] Kernel panic - not syncing: Oops: Fatal exception in interrupt
[    8.412282] ---[ end Kernel panic - not syncing: Oops: Fatal exception in interrupt ]---
```

`pc`가 `_raw_spin_lock_irqsave`이고 `lr`이 `try_to_wake_up+0x64`인 것이 핵심이다. `p`를 NULL로 만든 탓에 `try_to_wake_up`이 `p->pi_lock`을 잠그려다 폴트가 났다는 뜻이다. `-snapshot`으로 띄웠으므로 디스크 이미지나 VM 설정에는 아무 변화가 없고, 패닉은 이 일회용 게스트 런타임에서만 일어난다. QEMU를 다시 띄우면 멀쩡하다.

이 명령들(`disassemble`, `nearpc`, `x`, `step`/`next`, `set var`)은 gdb/pwndbg의 기본 기능이라 아키텍처에 중립적이다. x86_64, arm64, riscv64에서도 그대로 동작하며, 디스어셈블 출력만 아키텍처별로 달라진다(x86은 `mov`/`push`/`call`, arm64는 `mov`/`paciasp`/`bl` 등 ...).

### info 명령어로 심볼, 함수, 변수 조회하기

방대한 커널에서 어떤 함수나 변수에 중단점, 워치포인트를 걸기 전에, 그것이 심볼로 잡히는지와 어디에 있는지를 먼저 조회할 수 있다. 핵심은 `info`(축약 `i`) 계열 명령어이다.

```text
(gdb) info line try_to_wake_up
Line 4160 of "kernel/sched/core.c" starts at address 0xffff80008012fb68 <try_to_wake_up> and ends at 0xffff80008012fba0 <try_to_wake_up+56>.
(gdb) info address try_to_wake_up
Symbol "try_to_wake_up" is a function at address 0xffff80008012fb68.
(gdb) info address init_task
Symbol "init_task" is static storage at address 0xffff8000827160c0.
(gdb) info symbol $pc
try_to_wake_up in section .text
(gdb) whatis init_task
type = struct task_struct
(gdb) info args
p = 0xffff000003679200
state = 3
wake_flags = 0
```

`info address`는 그 심볼이 함수인지 전역/static 변수인지 알려 준다.

- `info functions <정규식>` / `info variables <정규식>`: 전역, static 함수와 변수를 정규식으로 조회.
- `info scope <위치>`: 그 위치의 스코프에 있는 (지역)변수와 저장 위치.
- `info args` / `info locals`: 현재 프레임의 인자와 지역변수.
- `info line` / `info address` / `info symbol`: 각각 위치가 대응하는 소스 줄과 주소, 심볼이 함수인지 변수인지와 그 주소, 그리고 주소가 어느 심볼에 속하는지를 알려 준다.
- `whatis` / `ptype`: 타입과 존재 여부.

커널은 매크로 디버그 정보(`-g3`) 없이 빌드될 수 있어, `info macro`로 정의를 찾지 못할 수 있다.

```text
(gdb) info macro __GFP_ZERO
The symbol `__GFP_ZERO' has no definition as a C/C++ preprocessor macro
at <user-defined>:-1
```

커널은 워낙 방대해서 이름이 부분적으로 겹치는 심볼이 수없이 많다. 셸에서 `ls -al | grep vmlinux`로 이름을 찾는 방법처럼 gdb에서도 할 수 있다. 하나는 `info ... <정규식>`이고, 다른 하나는 gdb의 `pipe`(`|`) 명령으로 출력을 셸 명령에 그대로 파이프하는 것이다.

```text
(gdb) info variables jiffies          # 이름에 jiffies가 든 것 전부 (수십 개)
...
(gdb) pipe info variables jiffies | grep jiffies_64   # 셸로 파이프 (ls | grep처럼)
60:	u64 jiffies_64;
0xffff800082273814  __ksymtab_jiffies_64
...
(gdb) info address jiffies_64          # 정확한 주소 찾기
Symbol "jiffies_64" is static storage at address 0xffff8000827089c0.
```

이렇게 `jiffies_64`가 실재하는 전역 변수임을 확인하고 나면, 안심하고 `watch jiffies_64`를 걸 수 있다.

### apropos로 명령 찾기

심볼이 아니라 명령 자체를 잊었을 때는 `apropos`로 키워드에 맞는 gdb/pwndbg 명령을 찾는다. 명령과 한 줄 설명이 함께 나온다.

```text
pwndbg> apropos breakpoint
bc -- Clear the breakpoint with the specified index.
bd -- Disable the breakpoint with the specified index.
be -- Enable the breakpoint with the specified index.
bl -- List breakpoints.
bp -- Set a breakpoint at the specified address.
break, brea, bre, br, b -- Set breakpoint at specified location.
break-range -- Set a breakpoint for an address range.
...
```

### 커널 디버깅의 주의점

커널은 유저 프로그램과 다른 점이 여럿 있다. 실제로 마주치는 증상 위주로 정리한다.

- **detach가 곧 실행 재개**: `-S`로 정지시킨 커널에 한 번 붙었다가 끊으면, 다음에 붙을 때는 이미 부팅이 끝나 있다. `start_kernel` 같은 일회성 지점은 매번 새로 부팅해서 잡아야 한다.
- **심볼/버전 불일치**: 구조체 레이아웃마저 커널 버전 사이에서 바뀐다. 예컨대 런큐 `struct rq`의 첫 멤버는 v6.18에서 `raw_spinlock_t __lock`이지만, 7.3 mainline에서는 `unsigned int nr_running`이다. 실행 중인 커널과 다른 빌드의 `vmlinux`로 붙으면 gdb는 엉뚱한 오프셋에서 값을 읽는다.

### gdb가 멈춘 시간을 게스트 VM 타이머에서 제외하기

부팅이 끝난 커널은 쉴 새 없이 스케줄링하고 타이머 틱을 센다. 그런데 중단점에 멈춰 gdb로 디버깅하는 동안 흘러간 "그 시간"을 게스트가 어떻게 처리하는지는 QEMU 가속 방식에 따라 갈린다.

**KVM 가속**(`-enable-kvm`)에서도 게스트 시계인 `kvm-clock`은 gdb가 VM을 멈춘 동안 함께 멈춘다. 그래서 `jiffies`나 로그 타임스탬프에는 멈춰 있던 시간이 들어가지 않는다. 다만 TSC는 CPU의 카운터라 호스트 실시간대로 계속 흐른다. 실제로 KVM 게스트를 45초 멈췄다 재개하면 콘솔에 다음이 찍힌다.

```text
clocksource: Long readout interval, skipping watchdog check: cs_nsec: 45531619916 wd_nsec: 504049081
```

clocksource 워치독이 감시하는 TSC(`cs_nsec`)는 45.53초가 흘렀는데, 기준으로 삼는 `kvm-clock`(`wd_nsec`)은 0.5초만 흘렀다. 측정 구간이 너무 길어 워치독이 이번 검사를 건너뛰었다는 경고이며, TSC가 불안정(unstable)으로 표시되지는 않는다. 게스트 시계도 도약하지 않았으므로 RCU stall이나 soft lockup으로 번지지 않는다.

TSC까지 포함해 이 시간을 게스트 계산에서 완전히 제외하는 길은 두 가지다.

첫째, **KVM 대신 TCG(전체 에뮬레이션)로 구동한다.** TCG에서는 QEMU의 가상 클럭(`QEMU_CLOCK_VIRTUAL`)이 vCPU가 멈추면 같이 멈춘다. gdb로 붙잡고 있는 동안 게스트 시간도 정지하므로 재개해도 시간 도약이 없다. x86 호스트 머신에서 arm64 아키텍처 기반의 v6.18 커널을 QEMU에서 가상화할 때에는 TCG가 기본값이다.

둘째, **`-icount`로 게스트 시간을 실행한 명령 수에 묶어 더 엄격하게 만든다.** 평범한 TCG의 가상 클럭이 실행 중에 호스트 속도를 느슨하게 계산하고 에뮬레이션이 밀리면 시간을 건너뛰어 따라잡는 데 비해(게스트 VM에서 top 명령어를 보면 uptime 시간이 초당 2초씩 증가하는 현상도 관측된다), `-icount shift=N`은 게스트 시간을 실행한 명령(retired instruction) 수에 못 박는다. 그래서 실행 중에도 호스트 부하와 무관하게 시간이 흐른다.

실행을 매번 똑같이 재현하려면 고정 `shift=N`에 `sleep=off`를 함께 준다(`shift=auto`와는 함께 쓸 수 없다). 단 `-icount`는 TCG 전용이라 KVM과 함께 쓸 수 없고, 단일 스레드라 느리다.

```bash
# KVM 가속(x86): 빠르지만 정지 동안 TSC는 계속 흐른다 (-cpu host는 KVM 전용)
qemu-system-x86_64  -enable-kvm -cpu host             ...  -gdb tcp::포트번호 -S

# TCG 전체 에뮬레이션: -enable-kvm을 빼고 -accel tcg (가상 클럭이 vCPU와 함께 멈춘다)
qemu-system-x86_64  -accel tcg -cpu max               ...  -gdb tcp::포트번호 -S

# TCG + icount: 게스트 시간을 실행 명령 수에 묶어 디버거 정지를 완전히 배제
qemu-system-aarch64 -accel tcg -icount shift=auto -cpu cortex-a72  ...  -gdb tcp::포트번호 -S
```

`-icount`는 단일 스레드 TCG를 전제하므로 `-accel tcg`의 `thread=multi`(MTTCG)와 함께 쓰지 못한다. `shift=auto`는 호스트 속도에 맞춰 자동 보정한다.

실제로 `-accel tcg -icount shift=auto -smp 2`로 띄워 `try_to_wake_up`에 멈춘 뒤 콘솔에서 45초를 붙잡고 있다가 재개해 보면 두 가지가 드러난다. 먼저, 중단점은 `CPU#0`에서 걸렸지만 멈춘 순간 두 vCPU가 모두 정지해 있다.

```text
(gdb) info threads
  Id   Target Id                    Frame
* 1    Thread 1.1 (CPU#0 [running]) try_to_wake_up (p=0xffff000003724800, state=state@entry=3, wake_flags=wake_flags@entry=0) at kernel/sched/core.c:4160
  2    Thread 1.2 (CPU#1 [halted ]) cpu_do_idle () at arch/arm64/kernel/idle.c:32
```

중단점이 걸린 `CPU#0`만이 아니라 다른 코어 `CPU#1`까지 그 순간 함께 멈췄다(all-stop). 그리고 45초를 붙잡고 있어도 게스트의 `jiffies_64`는 그만큼 늘지 않는다. HZ=250에서 45초는 11250틱이지만, 재개 후 다음 적중까지 늘어난 것은 8틱이다.

```text
(gdb) p jiffies_64        # 멈춘 직후
$1 = 4294895616
   ── 디버거 콘솔에서 45초 경과 ──
(gdb) p jiffies_64        # 재개해 다음 wakeup에서 다시 멈춘 뒤
$2 = 4294895624           # 8틱(HZ=250에서 32ms)만 늘었다
```

KVM이었어도 `kvm-clock`이 함께 멈추므로 `jiffies_64`는 도약하지 않는다. TCG가 다른 점은 TSC까지 함께 멈춘다는 것이다. 즉 `continue` 이후 다음 적중 전까지는 vCPU들이 (icount에서는 직렬로) 진행하고, 적중하는 순간 전부 멈추며, 그 멈춰 있던 시간만 게스트 시계에서 빠진다.

여기서 멈출 수 있는 것은 VM "안"의 시간뿐이다. TCG(필요하면 `-icount`까지)는 게스트의 클럭소스, 타이머 틱, hrtimer, 스케줄러 deadline, RCU, 워치독, 그리고 게스트 시계를 기준으로 재는 소켓 재전송, 블록 I/O 타임아웃까지 함께 정지시킨다. 그래서 이들 *내부* 타임아웃은 디버거 정지로 터지지 않는다. 이는 평범한 TCG면 이미 성립하므로 RCU, 스케줄링 stall을 막는 데 `-icount`가 따로 필요하지는 않다.

그러나 VM "밖"은 어떤 옵션으로도 멈추지 못한다. 상대방 TCP 클라이언트, 서버, 실시간 하드웨어는 벽시계대로 계속 돌아가므로, gdb로 오래 붙잡고 있으면 그쪽에서 연결을 끊거나 타임아웃을 낸다. 따라서 디버깅 중에는 살아 있는 네트워크 피어 같은 외부 실시간 의존을 피하고, 게스트 로컬 I/O, 루프백, 스냅샷으로 재현하는 편이 안전하다.

성능 비용은 분명하다. TCG는 소프트웨어 에뮬레이션이라 KVM보다 보통 한 자릿수에서 수십 배 느리다. `-icount`는 거기에 단일 스레드 실행까지 강제하므로, `-smp`로 vCPU를 여럿 줘도 진짜 병렬이 아니라 한 스트림 위에서 번갈아 돈다.

### KASLR로 심볼이 어긋날 때

커널 주소 공간 배치 무작위화(KASLR)가 켜진 채 부팅하면, 커널은 링크 시점 주소에서 임의의 양만큼 *밀려서(slide)* 올라간다. 그러면 `vmlinux`의 정적 심볼 주소와 실제 런타임 주소가 어긋나, 백트레이스에 `?? ()`가 뜬다. 이 예는 x86_64 기준이다.

```text
(gdb) bt 1
#0  0xffffffffa01f1f6f in ?? () # [!hl]
(More stack frames follow...)
(gdb) p/x &_text
$1 = 0xffffffff81000000        # vmlinux 링크 시점 베이스
```

런타임 베이스는 pwndbg의 `kbase`로 찾는다. 그 차이가 곧 슬라이드 값이다.

```text
pwndbg> kbase -v
Found virtual text base address: 0xffffffff9ee00000 # [!hl]
corresponding physical address: 0x56000000

slide = 0xffffffff9ee00000 - 0xffffffff81000000 = 0x1de00000
```

베이스를 찾으면 `kbase -r`로 코드 심볼의 어긋남을 바로잡는다. 내부적으로는 방금 찾은 런타임 베이스로 `add-symbol-file vmlinux <런타임 베이스>`를 실행해, `vmlinux`의 심볼 파일을 슬라이드된 주소에 다시 로드한다. KASLR로 부팅한 x86_64 게스트에서 실제로 해 보면 다음과 같다.

```text
pwndbg> kbase -r
Found virtual text base address: 0xffffffff9ee00000
pwndbg> bt 1
#0  0xffffffffa01f1f6f in pv_native_safe_halt ()
    at arch/x86/kernel/paravirt.c:82
(More stack frames follow...)
```

멈춘 주소가 함수 이름으로 풀려 `?? ()`가 사라지고 백트레이스가 제대로 나온다. 다만 `p jiffies_64` 같은 변수 접근은 여전히 링크 시점 주소를 읽으므로, 심볼을 그대로 쓰려면 `nokaslr`가 확실하다. 아니면 애초에 부팅 커맨드라인에 `nokaslr`를 줘서 슬라이드를 0으로 만들어도 된다. 기본적으로 `nokaslr`로 부팅하므로 정적 심볼이 그대로 들어맞고, 위 결과는 일부러 `nokaslr`를 빼고 부팅해 슬라이드를 만든 경우다.

## pwndbg로 더 편리하게

지금까지는 빌트인 gdb 명령어만 사용하였다. pwndbg는 gdb에 얹는 플러그인으로, 설치하면 순정 gdb에는 없는 더 편리한 기능을 쓸 수 있다.

pwndbg는 본래 유저스페이스 익스플로잇용 도구이지만, 주소와 메모리만 다루는 기능 상당수는 커널을 디버깅할 때도 그대로 동작한다. 아래에서 다루는 `context`, `telescope`, `vmmap`, `hexdump`가 그런 공통 기능이다. `bp`도 주소만 받는 명령(`bp <주소>`)이라 마찬가지다. 반대로 힙 분석(`bins`, `tcache` 같은 ptmalloc2 명령)은 유저스페이스 `malloc`을 전제하므로 커널 디버깅에는 못 쓴다. 이 명령들은 모두 pwndbg가 얹는 것이라 플러그인 없는 순정 gdb에서는 거부된다.

```text
(gdb) context
❌️ Undefined command: "context".  Try "help".
(gdb) telescope $sp
❌️ Undefined command: "telescope".  Try "help".
```

### context로 멈춘 지점을 한 화면에 보기

pwndbg를 로드하면 멈출 때마다 레지스터, 디스어셈블, 소스, 스택, 콜 스택을 한 화면에 자동으로 그려 준다. 멈춤 직후 자동으로 뜨는 이 화면이 디버깅에 유용하다. arm64 v6.18 커널에서 `try_to_wake_up`에 멈췄을 때의 실제 모습은 다음과 같다.

<pre class="dbg-context">
LEGEND: <span class="ansi-yellow">STACK</span> | <span class="ansi-blue">HEAP</span> | <span class="ansi-red">CODE</span> | <span class="ansi-magenta">DATA</span> | <span class="ansi-u ansi-red">WX</span> | RODATA
<span class="ansi-blue">─────────────[ REGISTERS / show-flags off / show-compact-regs off ]─────────────</span>
<span class="ansi-red">*</span><span class="ansi-b ansi-red">X0  </span> <span class="ansi-blue">0xffff000003679200</span> ◂— 0x10
<span class="ansi-red">*</span><span class="ansi-b ansi-red">X1  </span> 3
<span class="ansi-red">*</span><span class="ansi-b ansi-red">X9  </span> <span class="ansi-red">0xffff800080113494 (__kthread_create_on_node+228)</span> ◂— <span class="ansi-c-green">add</span> <span class="ansi-c-cyan">x0</span>, <span class="ansi-c-cyan">sp</span>, <span class="ansi-c-purple">#0x28</span>
<span class="ansi-red">*</span><span class="ansi-b ansi-red">X19 </span> <span class="ansi-blue">0xffff000003482a40</span> —▸ <span class="ansi-blue">0xffff00000340b4e0</span> ◂— &#x27;pool_workqueue_release&#x27;
 <span class="ansi-gray">...</span>
<span class="ansi-red">*</span><span class="ansi-b ansi-red">X29 </span> <span class="ansi-yellow">0xffff800082e9bc70</span> —▸ <span class="ansi-yellow">0xffff800082e9bcd0</span> —▸ <span class="ansi-yellow">0xffff800082e9bd80</span> —▸ <span class="ansi-yellow">0xffff800082e9bdf0</span> —▸ <span class="ansi-yellow">0xffff800082e9be40</span> —▸ ...
<span class="ansi-red">*</span><span class="ansi-b ansi-red">SP  </span> <span class="ansi-yellow">0xffff800082e9bc70</span> —▸ <span class="ansi-yellow">0xffff800082e9bcd0</span> —▸ <span class="ansi-yellow">0xffff800082e9bd80</span> —▸ <span class="ansi-yellow">0xffff800082e9bdf0</span> —▸ <span class="ansi-yellow">0xffff800082e9be40</span> —▸ ...
 <span class="ansi-b">LR  </span> <span class="ansi-red">0xffff800080130208 (wake_up_process+32)</span> ◂— <span class="ansi-c-green">ldp</span> <span class="ansi-c-cyan">x29</span>, <span class="ansi-c-cyan">x30</span>, [<span class="ansi-c-cyan">sp</span>], <span class="ansi-c-purple">#0x10</span>
<span class="ansi-red">*</span><span class="ansi-b ansi-red">PC  </span> <span class="ansi-red">0xffff80008012fb68 (try_to_wake_up)</span> ◂— <span class="ansi-c-green">mov</span> <span class="ansi-c-cyan">x9</span>, <span class="ansi-c-cyan">x30</span>
<span class="ansi-blue">─────────────────────[ DISASM / aarch64 / set emulate on ]──────────────────────</span>
<span class="ansi-red">b►</span> <span class="ansi-b ansi-green">0xffff80008012fb68</span> <span class="ansi-b ansi-green">&lt;try_to_wake_up&gt;    </span>   <span class="ansi-b ansi-c-green">mov</span>    <span class="ansi-b ansi-c-cyan">x9</span><span class="ansi-b">,</span> <span class="ansi-b ansi-c-cyan">x30</span>                   <span class="ansi-b ansi-red">X9</span> =&gt; <span class="ansi-red">0xffff800080130208 (wake_up_process+32)</span> ◂— <span class="ansi-c-green">ldp</span> <span class="ansi-c-cyan">x29</span>, <span class="ansi-c-cyan">x30</span>, [<span class="ansi-c-cyan">sp</span>], <span class="ansi-c-purple">#0x10</span>
   0xffff80008012fb6c &lt;try_to_wake_up+4&gt;     <span class="ansi-c-green">nop</span>
   0xffff80008012fb70 &lt;try_to_wake_up+8&gt;     <span class="ansi-c-green">paciasp</span>
   0xffff80008012fb74 &lt;try_to_wake_up+12&gt;    <span class="ansi-c-green">sub</span>    <span class="ansi-c-cyan">sp</span>, <span class="ansi-c-cyan">sp</span>, <span class="ansi-c-purple">#0x80</span>             <span class="ansi-b ansi-red">SP</span> =&gt; <span class="ansi-yellow">0xffff800082e9bbf0</span> (0xffff800082e9bc70 - 0x80)
 <span class="ansi-gray">...</span>
<span class="ansi-blue">───────────────────────────────[ SOURCE (CODE) ]────────────────────────────────</span>
   4159 <span class="ansi-c-cyan">int</span> try_to_wake_up(<span class="ansi-c-cyan">struct</span> <span class="ansi-c-green">task_struct</span> *p, <span class="ansi-c-cyan">unsigned</span> <span class="ansi-c-cyan">int</span> state, <span class="ansi-c-cyan">int</span> wake_flags)
<span class="ansi-b ansi-green"> ► 4160 </span><span class="ansi-b">{</span>
   4161         guard(preempt)();
 <span class="ansi-gray">...</span>
<span class="ansi-blue">───────────────────────────────────[ STACK ]────────────────────────────────────</span>
00:0000│ <span class="ansi-b">x29 sp</span> <span class="ansi-yellow">0xffff800082e9bc70</span> —▸ <span class="ansi-yellow">0xffff800082e9bcd0</span> —▸ <span class="ansi-yellow">0xffff800082e9bd80</span> —▸ <span class="ansi-yellow">0xffff800082e9bdf0</span> —▸ <span class="ansi-yellow">0xffff800082e9be40</span> —▸ ...
01:0008│+008    <span class="ansi-yellow">0xffff800082e9bc78</span> —▸ <span class="ansi-red">0xffff800080113494 (__kthread_create_on_node+228)</span> ◂— <span class="ansi-c-green">add</span> <span class="ansi-c-cyan">x0</span>, <span class="ansi-c-cyan">sp</span>, <span class="ansi-c-purple">#0x28</span>
 <span class="ansi-gray">...</span>
<span class="ansi-blue">─────────────────────────────────[ BACKTRACE ]──────────────────────────────────</span>
 ► 0 0xffff80008012fb68 try_to_wake_up
   1 0xffff800080130208 wake_up_process+32
   2 0xffff800080113494 __kthread_create_on_node+228
   3 0xffff8000801138f8 kthread_create_worker_on_node+224
 <span class="ansi-gray">...</span>
<span class="ansi-blue">────────────────────────────────────────────────────────────────────────────────</span>
</pre>

한 번 멈추면 레지스터(`REGISTERS`), 현재 위치의 디스어셈블(`DISASM`), C 소스(`SOURCE`), 스택(`STACK`), 콜 스택(`BACKTRACE`)이 한 화면에 자동 정렬되어 뜬다. 각 레지스터는 가리키는 대상까지 따라가 `X19 —▸ … ◂— 'pool_workqueue_release'`처럼 참조 관계를 해석해 주고, `BACKTRACE`는 `try_to_wake_up`에서 `wake_up_process`, `__kthread_create_on_node`, `kthread_create_worker_on_node`로 이어지는 kthread 생성 경로를 그대로 보여 준다. 플러그인이 없는 순수한 gdb라면 `info registers`, `x/i $pc`, `list`, `backtrace`를 일일이 실행해야 모을 수 있는 정보들을 한 번에 볼 수 있다.

이 화면을 읽는 데 필요한 기호는 몇 개뿐이다.

- `—▸`(오른쪽 화살표)는 "가리킨다", 즉 포인터를 따라간다. `A —▸ B`는 `A` 주소에서 8바이트만큼 차지하는 값의 실제 내용이 `B`라는 뜻으로, C로 비유하자면 `*(void **)A == B`다. pwndbg는 이렇게 나온 주소를 다시 역참조하며 재귀적으로 따라간다(telescope).
- `◂—`(왼쪽 화살표)는 "여기 든 값 그 자체"다. 더 따라갈 주소가 아닌 최종 값(리터럴, 문자열, 또는 그 자리가 코드면 그 명령어)에서 체인이 끝난다. `—▸ ...`는 사슬이 더 이어지지만 표시 깊이 한계에서 잘렸다는 표시다.
- `=>`와 `<=`는 역참조가 아니라 *에뮬레이션 예측*(`set emulate on`)이다. 현재 명령이 실행되면 레지스터가 받을 값은 `X9 => 0x...`처럼 `=>`로, 메모리에 써질 값은 `[주소] <= 0x...`처럼 `<=`로 미리 보여 준다(아직 실행 전이다).
- 레지스터 앞의 `*`는 직전 정지 이후 값이 바뀐 레지스터, `DISASM`의 `►`는 지금 실행할 명령(PC), `b►`는 거기에 중단점도 걸려 있다는 표시다.

앞 화면의 세 줄을 기호 단위로 분해하면 다음과 같다.

**1. 레지스터 체인**

```text
*X29  0xffff800082e9bc70 —▸ 0xffff800082e9bcd0 —▸ 0xffff800082e9bd80 —▸ 0xffff800082e9bdf0 —▸ 0xffff800082e9be40 —▸ ...
```

`X29`는 프레임 포인터(FP)다. 담긴 주소를 따라가면 스택 프레임을 한 칸씩 거슬러 올라가는 연결 리스트가 되고, 각 노드는 이전 프레임에 저장된 프레임 포인터다.

| 토큰 | 의미 |
|---|---|
| `*X29` | 직전 정지 이후 값이 바뀐 레지스터(`*`). `X29`는 프레임 포인터 |
| `0xffff800082e9bc70` | `X29`가 담은 주소. 사슬의 시작 |
| `—▸ 0xffff800082e9bcd0` | `*(void **)0xffff800082e9bc70`. 한 번 역참조한 값 |
| `—▸ 0xffff800082e9bd80` | `*(void **)0xffff800082e9bcd0`. 다시 역참조한 값 |
| `—▸ 0xffff800082e9bdf0 —▸ 0xffff800082e9be40` | 같은 식으로 두 번 더 역참조한 값 |
| `—▸ ...` | 사슬이 더 이어지지만 표시 깊이에서 잘림 |

```canvas
{
  "id": "frame-chain",
  "label": "스택 컬럼: 저장된 프레임 포인터 연결 리스트가 스택을 거슬러 오른다",
  "items": [
    {"column": "stack", "x": 300, "y": 0, "w": 230, "cells": [
      {"h": 56, "label": ["0xffff800082e9bdf0", "(caller's caller)"], "id": "outer", "fill": "area"},
      {"h": 40, "label": "...", "fill": "gap"},
      {"h": 56, "label": ["0xffff800082e9bd80", "(caller frame)"], "id": "caller", "fill": "area"},
      {"h": 40, "label": "...", "fill": "gap"},
      {"h": 56, "label": ["0xffff800082e9bcd0", "(current frame)"], "id": "current", "fill": "area"}
    ]},
    {"text": "0xffff800082e9bd80", "x": 272, "y": 56, "anchor": "end", "role": "note"},
    {"line": [[280, 56], "stack|1.left"]},
    {"text": "0xffff800082e9bcd0", "x": 272, "y": 152, "anchor": "end", "role": "note"},
    {"line": [[280, 152], "stack|3.left"]},
    {"text": ["x29 = sp", "0xffff800082e9bc70"], "x": 266, "y": 248, "anchor": "end", "tone": "red", "id": "fp"},
    {"arrow": ["fp.right", "stack|5.left"], "tone": "red"},
    {"arrow": ["current.right", [562, 220], [562, 152], "stack|3.right"]},
    {"arrow": ["caller.right", [562, 124], [562, 56], "stack|1.right"]}
  ]
}
```

**2. 디스어셈블**

```text
b► 0xffff80008012fb68 <try_to_wake_up>  mov  x9, x30  X9 => 0xffff800080130208 (wake_up_process+32) ◂— ldp x29, x30, [sp], #0x10
```

| 토큰 | 의미 |
|---|---|
| `b►` | 지금 실행할 명령(PC)이자 같은 자리에 중단점이 걸려 있음 |
| `0xffff80008012fb68 <try_to_wake_up>` | 그 명령의 주소와 심볼(`try_to_wake_up`의 첫 명령) |
| `mov x9, x30` | 실제로 실행할 명령 |
| `X9 => 0xffff800080130208 (wake_up_process+32)` | 이 명령을 실행하면 `x9`가 받을 값(에뮬레이션 예측). `x30`은 LR로 복귀 주소를 담는다 |
| `◂— ldp x29, x30, [sp], #0x10` | 그 값이 가리키는 코드 주소에 있는 명령 |

`=>`는 메모리를 따라가는 `—▸`가 아니라, 명령 실행 후 레지스터가 받을 값을 미리 보여 주는 예측이다(아직 실행 전이다).

**3. 스택**

```text
01:0008│+008  0xffff800082e9bc78 —▸ 0xffff800080113494 (__kthread_create_on_node+228) ◂— add x0, sp, #0x28
```

| 토큰 | 의미 |
|---|---|
| `01` | telescope 행 번호 |
| `0008` | 사슬 시작에서의 바이트 오프셋 |
| `+008` | 프레임 포인터(`x29`)로부터의 오프셋. 여기서는 프롤로그 전이라 `x29 == sp`다 |
| `0xffff800082e9bc78` | 이 슬롯의 주소 |
| `—▸ 0xffff800080113494` | `*(void **)0xffff800082e9bc78`. 슬롯에 담긴 값(복귀 주소) |
| `(__kthread_create_on_node+228)` | 그 값이 가리키는 코드 주소의 심볼 |
| `◂— add x0, sp, #0x28` | 그 코드 주소에 박힌 4바이트 명령(디스어셈블) |

마지막 `add x0, sp, #0x28`은 스택에 든 값이 아니다. 슬롯에 담긴 값은 복귀 주소 `0xffff800080113494`이고, 그 주소가 실행 가능한 코드 영역이라 pwndbg가 그 자리의 4바이트 기계어 워드(AArch64 명령어는 고정 4바이트다)를 숫자 대신 디스어셈블해 보여 준 것이다. 즉 명령은 `.text`에 있지 스택에 있지 않다. `x/i 0xffff800080113494`로 같은 디스어셈블을, `x/4xb 0xffff800080113494`로 그 원시 바이트를 직접 확인할 수 있다.

```canvas
{
  "id": "return-address",
  "label": "커널 가상 주소 공간 컬럼: 스택 슬롯의 복귀 주소를 역참조하면 .text 영역의 명령에 닿는다",
  "items": [
    {"column": "va", "x": 300, "y": 0, "w": 230, "cells": [
      {"h": 56, "label": ["0xffff800080113494", "(kernel stack)"], "id": "slot", "fill": "area"},
      {"h": 48, "label": "...", "fill": "gap"},
      {"h": 56, "label": ["add  x0, sp, #0x28", "(.text)"], "id": "code", "fill": "area"}
    ]},
    {"text": "0xffff800082e9bc78", "x": 272, "y": 56, "anchor": "end", "role": "note"},
    {"line": [[280, 56], "va|1.left"]},
    {"text": "0xffff800080113494", "x": 272, "y": 160, "anchor": "end", "role": "note"},
    {"line": [[280, 160], "va|3.left"]},
    {"arrow": ["slot.right", [562, 28], [562, 160], "va|3.right"]}
  ]
}
```

이 화면은 멈출 때마다 자동으로 뜨지만, `context`를 직접 입력하면 언제든 다시 그릴 수 있다. pwndbg는 이를 `ctx`로 줄여 받는다. 다른 명령을 여러 번 실행해 화면이 위로 밀렸을 때 `ctx` 한 줄로 현재 문맥을 되살린다. 같은 화면을 부팅 첫 명령에서 직접 부른 예가 아래다. arm64 v6.18 커널을 `start_kernel`에 멈춘 직후다.

<pre class="dbg-context">
LEGEND: <span class="ansi-yellow">STACK</span> | <span class="ansi-blue">HEAP</span> | <span class="ansi-red">CODE</span> | <span class="ansi-magenta">DATA</span> | <span class="ansi-u ansi-red">WX</span> | RODATA
<span class="ansi-blue">─────────────[ REGISTERS / show-flags off / show-compact-regs off ]─────────────</span>
<span class="ansi-red">*</span><span class="ansi-b ansi-red">X1  </span> <span class="ansi-yellow">0xffff80008271a708 (__boot_cpu_mode)</span> ◂— 0xe1100000e11
<span class="ansi-red">*</span><span class="ansi-b ansi-red">X5  </span> <span class="ansi-magenta">0xffff80008223d000 (kimage_voffset)</span> ◂— 0xffff80003fe00000
<span class="ansi-red">*</span><span class="ansi-b ansi-red">X8  </span> <span class="ansi-red">0xffff800080011000 (vectors)</span> ◂— <span class="ansi-c-green">sub</span> <span class="ansi-c-cyan">sp</span>, <span class="ansi-c-cyan">sp</span>, <span class="ansi-c-purple">#0x140</span>
 <span class="ansi-gray">...</span>
<span class="ansi-red">*</span><span class="ansi-b ansi-red">X29 </span> <span class="ansi-yellow">0xffff800082703fe8 (init_thread_union+16360)</span> ◂— 0
<span class="ansi-red">*</span><span class="ansi-b ansi-red">SP  </span> <span class="ansi-yellow">0xffff800082703ec0 (init_thread_union+16064)</span> ◂— 0
 <span class="ansi-b">LR  </span> <span class="ansi-red">0xffff800082309f88 (__primary_switched+136)</span> ◂— <span class="ansi-c-green">brk</span> <span class="ansi-c-purple">#0x800</span>
<span class="ansi-red">*</span><span class="ansi-b ansi-red">PC  </span> <span class="ansi-red">0xffff800082300990 (start_kernel)</span> ◂— <span class="ansi-c-green">nop</span>
<span class="ansi-blue">─────────────────────[ DISASM / aarch64 / set emulate on ]──────────────────────</span>
<span class="ansi-red">b►</span> <span class="ansi-b ansi-green">0xffff800082300990</span> <span class="ansi-b ansi-green">&lt;start_kernel&gt;    </span>   <span class="ansi-b ansi-c-green">nop</span>
   0xffff800082300994 &lt;start_kernel+4&gt;     <span class="ansi-c-green">nop</span>
   0xffff800082300998 &lt;start_kernel+8&gt;     <span class="ansi-c-green">paciasp</span>
   0xffff80008230099c &lt;start_kernel+12&gt;    <span class="ansi-c-green">adrp</span>   <span class="ansi-c-cyan">x0</span>, <span class="ansi-c-purple">0xffff800082716000</span>      <span class="ansi-b ansi-red">X0</span> =&gt; <span class="ansi-yellow">0xffff800082716000 (root_mountflags)</span> ◂— 0x8001
   0xffff8000823009a0 &lt;start_kernel+16&gt;    <span class="ansi-c-green">stp</span>    <span class="ansi-c-cyan">x29</span>, <span class="ansi-c-cyan">x30</span>, [<span class="ansi-c-cyan">sp</span>, <span class="ansi-c-purple">#-0x70</span>]!
   0xffff8000823009a4 &lt;start_kernel+20&gt;    <span class="ansi-c-green">add</span>    <span class="ansi-c-cyan">x0</span>, <span class="ansi-c-cyan">x0</span>, <span class="ansi-c-purple">#0xc0</span>               <span class="ansi-b ansi-red">X0</span> =&gt; <span class="ansi-yellow">0xffff8000827160c0 (init_task)</span> (0xffff800082716000 + 0xc0)
   0xffff8000823009a8 &lt;start_kernel+24&gt;    <span class="ansi-c-green">mov</span>    <span class="ansi-c-cyan">x29</span>, <span class="ansi-c-cyan">sp</span>                     <span class="ansi-b ansi-red">X29</span> =&gt; <span class="ansi-yellow">0xffff800082703e50 (init_thread_union+15952)</span> —▸ <span class="ansi-yellow">0xffff800082703fe8 (init_thread_union+16360)</span> ◂— 0
 <span class="ansi-gray">...</span>
<span class="ansi-blue">───────────────────────────────[ SOURCE (CODE) ]────────────────────────────────</span>
   869 asmlinkage __visible __init __no_sanitize_address __noreturn __no_stack_protector
   870 <span class="ansi-c-cyan">void</span> start_kernel(<span class="ansi-c-cyan">void</span>)
<span class="ansi-b ansi-green"> ► 871 </span><span class="ansi-b">{</span>
   872         <span class="ansi-c-cyan">char</span> *command_line;
   873         <span class="ansi-c-cyan">char</span> *after_dashes;
   874
   875         set_task_stack_end_magic(&amp;init_task);
   876         smp_setup_processor_id();
 <span class="ansi-gray">...</span>
<span class="ansi-blue">───────────────────────────────────[ STACK ]────────────────────────────────────</span>
00:0000│ <span class="ansi-b"> sp</span> <span class="ansi-yellow">0xffff800082703ec0 (init_thread_union+16064)</span> ◂— 0
... ↓       7 skipped
<span class="ansi-blue">─────────────────────────────────[ BACKTRACE ]──────────────────────────────────</span>
 ► 0 0xffff800082300990 start_kernel
   1 0xffff800082309f88 __primary_switched+136
<span class="ansi-blue">─────────────────────────────[ THREADS (4 TOTAL) ]──────────────────────────────</span>
  ► 1   "" <span class="ansi-yellow">stopped</span>: <span class="ansi-red">0xffff800082300990</span> &lt;<span class="ansi-b ansi-green">start_kernel</span>&gt;
    4   "" <span class="ansi-yellow">stopped</span>: 0
    3   "" <span class="ansi-yellow">stopped</span>: 0
    2   "" <span class="ansi-yellow">stopped</span>: 0
<span class="ansi-blue">────────────────────────────────────────────────────────────────────────────────</span>
</pre>

`DISASM`을 보면 `adrp x0, ...`와 `add x0, x0, #0xc0`이 짝을 이뤄 `init_task`의 주소를 만든다. `adrp`는 4KB 페이지 베이스만 싣기 때문에 단독으로는 무관한 심볼(`root_mountflags`)을 가리키고, 뒤이은 `add #0xc0`이 정확히 `init_task`에 닿는다. 이는 `SOURCE`의 첫 문장 `set_task_stack_end_magic(&init_task)`와 그대로 연결된다.

부팅 진입점이라 상태가 단출하다. `X29`와 `SP`는 `init_thread_union`, 곧 부팅 CPU의 초기 커널 스택을 가리키고, `STACK`은 갓 잡힌 스택이라 거의 0이다. `BACKTRACE`도 `start_kernel`과 이를 호출한 어셈블리 진입점 `__primary_switched` 두 칸뿐이다. `SOURCE`의 `__noreturn`이 말해 주듯 `start_kernel`은 반환하지 않으며, `LR`이 가리키는 `__primary_switched+136`이 `brk` 명령인 것도 이 때문이다.

`THREADS (4 TOTAL)`은 vCPU가 넷임을 보여 주는데, 1번만 `start_kernel`에 있고 2·3·4번은 `0`이다. 보조 CPU가 아직 올라오지 않은 SMP 부팅 이전 상태다.

### telescope로 포인터 참조관계 확인하기

`telescope`는 한 포인터를 따라가며 가리키는 대상을 재귀적으로 풀어 준다. 앞서 `try_to_wake_up`에 멈췄을 때의 `STACK` 패널이 바로 이 telescope 출력이다.

```text
pwndbg> telescope $sp 6
00:0000│ x29 sp 0xffff800082e9bc70 —▸ 0xffff800082e9bcd0 —▸ 0xffff800082e9bd80 —▸ 0xffff800082e9bdf0 —▸ 0xffff800082e9be40 —▸ ...
01:0008│+008    0xffff800082e9bc78 —▸ 0xffff800080113494 (__kthread_create_on_node+228) ◂— add x0, sp, #0x28
02:0010│+010    0xffff800082e9bc80 —▸ 0xffff800082e9bdf0 —▸ 0xffff800082e9be40 —▸ 0xffff800082e9bea0 —▸ 0xffff800082e9bfe8 —▸ ...
...
05:0028│+028    0xffff800082e9bc98 ◂— 0xffffffd8
```

`telescope $sp 6`은 `sp`에서 8바이트씩 여섯 슬롯을 찍되, 각 슬롯의 값을 다시 역참조해 사슬로 풀어 준다. C로 보면 각 행은 `*(void **)(sp + 오프셋)`을 구하고, 그 결과가 또 주소이면 거기에 `*`를 거듭 적용해 더는 주소가 아닌 값에 닿을 때까지 따라가는 것이다. 그래서 화살표가 여러 개인 한 행은 시작 주소에 역참조를 그 개수만큼 거듭한 것과 같다. `A —▸ B —▸ C —▸ D —▸ ...`에서 `B == *(void **)A`, `C == *(void **)B`, `D == *(void **)C`이므로 `D`는 `A`를 세 번 역참조한 값, 즉 개념적으로 `***A`다(엄밀히는 매 단계에서 읽은 8바이트를 다시 포인터로 해석하므로 `*(void **)`를 세 번 포갠 꼴이다).

한 행은 이 다중 역참조의 최종 값만이 아니라 중간 단계(`*A`, `**A`, ...)까지 함께 찍어 준다. 끝이 `◂— 값`이면 거기서 한 번 더 따라간 값이 포인터가 아니라서 사슬이 멈춘 것이고, `—▸ ...`이면 표시 깊이에 걸려 잘린 것이다.

### vmmap으로 메모리 맵 분석하기

`vmmap`은 커널 이미지의 영역 배치를 권한과 함께 보여 준다.

```text
pwndbg> vmmap
             Start                End Perm     Size  Offset File (set vmmap-prefer-relpaths on)
0xffff000000000000 0xffff000080000000 rw-p 80000000       0 physmap
0xffff800080000000 0xffff800080010000 rw-p    10000       0 vmalloc
0xffff800080010000 0xffff8000814c0000 r-xp  14b0000       0 kernel [.text]
0xffff8000814c0000 0xffff800082300000 rw-p   e40000 14b0000 kernel [.bss]
0xffff800082300000 0xffff800082420000 r-xp   120000 22f0000 kernel [.text]
...
```

`.text`는 `r-xp`(실행), `.bss`/`.data`는 `rw-p`로 갈려, 어떤 주소가 코드인지 데이터인지와 권한(W+X 위반 여부)을 한눈에 본다. 첫 `kernel [.text]` 행의 시작 주소 `0xffff800080010000`이 곧 `kbase`다. 그 위의 `physmap`, `vmalloc` 행은 물리 메모리 선형 매핑과 vmalloc 영역이다.

### hexdump로 메모리 덤프하기

`hexdump <주소> [바이트 수]`는 주어진 주소부터 지정한 바이트 수만큼 메모리를 16진과 ASCII로 나란히 펼친다. 바이트 수를 생략하면 기본 64바이트다. 읽는 법을 보기 좋은 예로 커널 버전 문자열 `linux_banner`를 `0x60`(96)바이트만큼 덤프한다. 아래는 arm64 v6.18에서 직접 돌린 결과다.

```text
pwndbg> p linux_banner
$1 = "Linux version 6.18.58 (root@build) (aarch64-linux-gnu-gcc (GCC) 16.2.0, GNU ld (GNU Binutils) 2.47) #2 SMP PREEMPT Wed Oct 21 23:16:54 KST 2026\n"
pwndbg> hexdump linux_banner 0x60
+0000 0xffff800081b96718  4c 69 6e 75 78 20 76 65  72 73 69 6f 6e 20 36 2e  │Linux.ve│rsion.6.│
+0010 0xffff800081b96728  31 38 2e 35 38 20 28 72  6f 6f 74 40 62 75 69 6c  │18.58.(r│oot@buil│
+0020 0xffff800081b96738  64 29 20 28 61 61 72 63  68 36 34 2d 6c 69 6e 75  │d).(aarc│h64-linu│
+0030 0xffff800081b96748  78 2d 67 6e 75 2d 67 63  63 20 28 47 43 43 29 20  │x-gnu-gc│c.(GCC).│
+0040 0xffff800081b96758  31 36 2e 32 2e 30 2c 20  47 4e 55 20 6c 64 20 28  │16.2.0,.│GNU.ld.(│
+0050 0xffff800081b96768  47 4e 55 20 42 69 6e 75  74 69 6c 73 29 20 32 2e  │GNU.Binu│tils).2.│
```

한 행은 16바이트씩이고, 열은 다음과 같이 읽는다.

| 열 | 의미 |
|---|---|
| `+0000`, `+0010` | 덤프 시작 주소로부터의 상대 오프셋(16진). 행마다 `0x10`씩 증가한다 |
| `0xffff800081b96718` | 그 행의 절대 주소 |
| 가운데 `4c 69 6e ...` | 그 16바이트의 값(16진). 8바이트씩 두 묶음으로 끊어 보여 준다 |
| `│Linux.ve│rsion.6.│` | 같은 16바이트의 ASCII 표현. 출력 가능한 문자는 그대로, 그 외(제어문자나 공백)는 `.`으로 찍는다 |

가운데 16진과 오른쪽 ASCII는 같은 바이트의 두 표현이다. 첫 행의 `4c 69 6e 75 78`은 ASCII로 `Linux`라서 오른쪽 칸에 `Linux`가 그대로 보인다. 이처럼 문자열을 덤프하면 ASCII 칸이 사람이 읽을 수 있는 형태가 되어, 메모리에 어떤 텍스트가 박혀 있는지 바로 확인할 수 있다.

반대로 수치 데이터를 덤프하면 ASCII 칸은 거의 의미가 없다. `jiffies_64`(부팅 후 누적 타이머 틱)를 보자.

```text
pwndbg> hexdump &jiffies_64 0x10
+0000 0xffff8000827089c0  0f db fe ff 00 00 00 00  00 00 00 00 00 00 00 00  │........│........│
```

ASCII 칸이 전부 `.`인 것은 바이트 값이 출력 가능한 문자 범위를 벗어났기 때문이다. 값을 읽을 때는 엔디언에 주의한다. arm64는 리틀엔디언이라 낮은 주소의 바이트가 하위 바이트다. 따라서 `0f db fe ff 00 00 00 00`은 64비트 정수로 모으면 `0x00000000fffedb0f`이고 `0f`가 최하위 바이트다. 같은 8바이트를 `x/1xg &jiffies_64`로 읽으면 이 값을 한 덩어리로 보여 준다. 바이트 배치를 그대로 보고 싶을 때는 `hexdump`, 정수 값으로 보고 싶을 때는 `x`가 편하다.

인자를 모두 생략하고 `hexdump`만 입력하면 기본값이 적용된다. `help hexdump`가 알려 주듯 주소는 `$sp`, 바이트 수는 64다. 즉 정지한 지점의 스택 최상단 64바이트(4행)를 덤프한다.

```text
pwndbg> p $sp
$2 = (void *) 0xffff800082e9bc70
pwndbg> hexdump
+0000 0xffff800082e9bc70  d0 bc e9 82 00 80 ff ff  94 34 11 80 00 80 ff ff  │........│.4......│
+0010 0xffff800082e9bc80  f0 bd e9 82 00 80 ff ff  f0 bd e9 82 00 80 ff ff  │........│........│
+0020 0xffff800082e9bc90  c0 bd e9 82 00 80 ff ff  d8 ff ff ff 00 00 00 00  │........│........│
+0030 0xffff800082e9bca0  40 2a 48 03 00 00 ff ff  00 00 00 00 00 00 00 00  │@*H.....│........│
```

맨 앞 8바이트 `d0 bc e9 82 00 80 ff ff`를 리틀엔디언으로 모으면 `0xffff800082e9bcd0`이고, 이는 앞서 `telescope $sp`가 첫 칸에서 보여 준 값(`0xffff800082e9bc70 —▸ 0xffff800082e9bcd0`)과 같다. 둘 다 같은 `$sp`를 가리키니 당연한 일치다. 인자 없이 다시 `hexdump`를 불러도 기준이 `$sp`라 같은 구간이 나오고, 자동으로 다음 구간으로 넘어가지는 않는다.

### 리눅스 커널 전용 pwndbg 기능

pwndbg에는 리눅스 커널을, 그것도 QEMU gdbstub으로 디버깅할 때만 켜지는 명령군이 있다. 지원 아키텍처는 명령마다 다르다. QEMU 게스트 커널이 아닌 곳에서 부르면 다음처럼 거부된다.

```text
(gdb) slab list
slab: This command may only be run when debugging the Linux kernel in QEMU. # [!hl]
(gdb) kbase
kbase: This command may only be run when debugging the Linux kernel in QEMU.
```

QEMU 게스트 커널에 제대로 붙어 있으면, 순정 gdb로는 손이 많이 가는 커널 내부를 명령 한 줄로 들여다본다. SLUB 슬랩 캐시를 보자.

```text
pwndbg> slab list
Name                   # Objects    Size    Obj Size    # inuse    order
-------------------  -----------  ------  ----------  ---------  -------
taskstats                     14     560         560          0        1
mem_cgroup_per_node            9     448         448          1        0
mem_cgroup                    19    1664        1608          1        3
...

pwndbg> slab info kmalloc-64
 Slab Cache @ 0xffff000003401700
     Name: kmalloc-64
     Flags: SLAB_RECLAIM_ACCOUNT
     ...
     kmem_cache_cpu @ 0xffff00007fbe3af0 [CPU 0]:
         Freelist: 0xffff000003482a80
```

페이지 테이블을 직접 걸어 가상→물리 변환도 보여 준다. `init_task`의 주소를 4단계로 걸어 보면 다음과 같다.

```text
pwndbg> pagewalk &init_task
L0 @ 0xffff0000024f5000[256] —▸ L0e: 0x100000004305c003 [ UNX pnx ap:00 ]
L1 @ 0xffff00000305c000[002] —▸ L1e: 0x100000004305d003 [ UNX pnx ap:00 ]
L2 @ 0xffff00000305d000[019] —▸ L2e: 0x1000000043062003 [ UNX pnx ap:00 ]
L3 @ 0xffff000003062000[278] —▸ L3e: 0xf8000042916703 [ UNX PNX ap:00 ]
pagewalk result: 0xffff0000029160c0 [phys: 0x429160c0]
```

커널 전용 명령은 그 밖에도 여러 가지가 있다. 다음은 arm64 v6.18 QEMU에서 직접 돌린 결과다. `kbase`는 커널 텍스트 베이스(KASLR 슬라이드 탐지의 기준)를, `ktask`/`kcurrent`는 태스크 목록과 현재 태스크를, `kmod`는 적재된 모듈을, `kdmesg`는 printk 링 버퍼를 보여 준다.

```text
pwndbg> kbase
Found virtual text base address: 0xffff800080010000
pwndbg> ktask
   [pid 0]     [cpu: -] task @ 0xffff8000827160c0: swapper/0        [uid: 0]    [gid: 0]
 ► [pid 1]     [cpu: 0] task @ 0xffff000003678000: swapper/0        [uid: 0]    [gid: 0]
   [pid 2]     [cpu: -] task @ 0xffff000003679200: swapper/0        [uid: 0]    [gid: 0]
pwndbg> kmod
Kernel modules address found at 0xffff8000827b7b40.

Address    Name    Size    Used by
---------  ------  ------  ---------
```

모듈 표가 비어 있는 것은 이 부팅에 적재된 모듈이 없어서다. `msr`(x86 MSR)은 x86 전용이라 arm64에서는 막힌다. 위 커널 명령들은 pwndbg가 자체 페이지테이블 워커와 kallsyms 파서로 구현한 것이라, 커널의 `scripts/gdb`에 의존하지 않는다(그래서 커널 버전이 바뀌면 깨지기 쉽다).

**.config가 박혀 있어야 동작하는 명령**

QEMU 게스트 커널이라고 모든 명령이 다 되는 것은 아니다. `kconfig`, `kchecksec`은 커널 이미지에 박힌 `.config`를 읽는데, 이 블롭은 커널을 `CONFIG_IKCONFIG=y`로 빌드해야 들어간다. 즉 pwndbg가 아니라 커널 빌드 옵션에 달린 전제다. `IKCONFIG`가 꺼진 커널에서는 이 두 명령이 **에러를 내는 대신 조용히 틀린 답을 준다.**

```text
# x86_64 (IKCONFIG 없음): 실제로 켜진 옵션도 "not set"으로 나온다
pwndbg> kchecksec
CONFIG_STACKPROTECTOR = y
...
CONFIG_RANDOMIZE_BASE not set   # 실제로는 y인데 not set으로 보고됨 # [!hl]
CONFIG_KALLSYMS not set         # 역시 틀림
```

같은 명령을 `IKCONFIG=y`로 빌드된 arm64 커널에서 돌리면 제대로 나온다.

```text
# arm64 (IKCONFIG=y): 올바른 값
pwndbg> kconfig RANDOMIZE_BASE
CONFIG_RANDOMIZE_BASE = y # [!hl]
pwndbg> kchecksec
CONFIG_STACKPROTECTOR = y
CONFIG_STACKPROTECTOR_STRONG = y
CONFIG_STRICT_KERNEL_RWX = y
CONFIG_RANDOMIZE_BASE = y
CONFIG_KALLSYMS = y
...
```

에러가 아니라 그럴듯한 오답이 나오는 쪽이 더 위험하다. 명령의 결과를 믿기 전에 그 명령이 무엇을 데이터 소스로 삼는지 알아야 한다.

**아키텍처마다 갈리는 명령**

페이지테이블, 슬랩처럼 구조를 아키텍처별 코드로 걸어가는 명령은 pwndbg가 x86_64, arm64용으로만 구현했고 riscv64용은 없다. 그래서 같은 명령도 아키텍처에 따라 갈린다.

riscv64에서 이런 명령을 부르면 그대로 드러난다.

```text
# riscv64
pwndbg> kbase
Exception occurred: kbase:  (<class 'NotImplementedError'>) # [!hl]
pwndbg> buddydump
WARNING: Symbol 'node_data' not found
```

x86 전용 명령은 다른 아키텍처에서 등록은 되지만 호출하면 막힌다. `msr`은 MSR 개념이 없는 곳에서 `KeyError`를 낸다(arm64는 `'aarch64'`, riscv64는 `'rv64'`).

```text
# arm64
pwndbg> msr -l
Exception occurred: msr: 'aarch64' (<class 'KeyError'>) # [!hl]
```

반면 `.config` 블롭만 읽는 `kconfig`, `kchecksec`은 이런 아키텍처별 구현이 필요 없어 riscv64에서도 동작한다(이 커널은 `IKCONFIG=y`).

```text
# riscv64: 심볼, 블롭 기반 명령은 동작
pwndbg> kconfig IKCONFIG
CONFIG_IKCONFIG = y # [!hl]
```

## 커널이 직접 배포하는 lx-* 스크립트

네 번째 출처는 pwndbg가 아니라 **커널 소스 자체**다. `scripts/gdb` 폴더 아래에 커널 메인테이너들이 관리하는 파이썬 헬퍼가 있고, `CONFIG_GDB_SCRIPTS=y`로 빌드하면 `vmlinux-gdb.py` 심볼릭 링크를 통해 gdb 로드 시 자동으로 딸려 온다. 명령은 `lx-` 접두사를 쓴다.

```text
(gdb) apropos ^lx       # 이 커널에서 명령 34개, 함수 17개
(gdb) lx-ps
      TASK          PID    COMM
0xffff8000827160c0   0   swapper/0
0xffff000003678000   1   swapper/0
0xffff000003679200   2   kthreadd
...
(gdb) p $lx_current()->comm
$2 = "swapper/0\000\000\000\000\000\000"
```

`lx-ps`, `lx-dmesg`, `lx-lsmod`, `lx-version` 같은 명령어들과 `$lx_current()`, `$lx_per_cpu()` 같은 함수들이 있다.

`$lx_current()`, `$lx_per_cpu()` 같은 함수들은 독립된 명령어가 아니라, gdb 표현식에서 사용하는 함수다. `$lx_current()`는 현재 CPU의 실행 태스크(`task_struct`)를 돌려주고, `$lx_per_cpu(<per-cpu 변수>, <cpu>)`는 그 per-cpu 변수의 지정한 CPU 인스턴스를 돌려준다(cpu를 생략하면 현재 CPU). 그래서 `p`나 `bt` 같은 표현식 자리에 그대로 인자로 붙여서 쓴다.

```text
(gdb) p $lx_current()->pid
$1 = 1
(gdb) p $lx_current()->comm
$2 = "swapper/0\000\000\000\000\000\000"
```

`$lx_per_cpu(runqueues, 0)`처럼 per-cpu 변수와 CPU 번호를 주면 그 CPU의 인스턴스를 읽는다.

주의할 점은, 이 함수들이 인식되지 않는 경우다. 많은 경우 커널의 `scripts/gdb` 스크립트가 auto-load되지 않은 것이다. `$lx_*`와 `lx-*`는 `vmlinux-gdb.py`가 로드될 때 비로소 등록되는데, 그 경로가 auto-load 안전 경로에 없으면 gdb가 `auto-loading has been declined ...` 경고와 함께 로딩을 거부한다. `apropos lx`에 아무것도 안 뜨면 스크립트가 안 올라온 것이니, `vmlinux`를 로드하기 전에 `add-auto-load-safe-path <커널 빌드 디렉토리>`로 경로를 등록하거나, 로드 후 `source <커널>/vmlinux-gdb.py`로 직접 읽으면 된다.

```text
# riscv64: 디바이스 트리를 lx-fdtdump로 추출 (pwndbg의 아키텍처별 커널 명령은 riscv 미지원)
(gdb) lx-fdtdump
fdt_magic:         0xD00DFEED # [!hl]
fdt_totalsize:     0x2484
...
Dumped fdt blob to fdtdump.dtb
```

## gdb 파이썬 API로 자동화

커널 디버깅 자동화에는 gdb에 내장된 파이썬 API를 쓴다. `gdb.parse_and_eval`로 표현식을 평가하고, `gdb.Value`로 구조체를 따라가며, `gdb.Breakpoint`로 멈춤을 제어한다.

파이썬 스크립트를 로드/실행하는 방법은 다양하다. 한 줄짜리는 `python <코드>`(별칭 `py`)로, 여러 줄은 `python ... end` 블록으로, 파일은 `source 파일.py`로 불러온다. 명령행에서는 `gdb -x 스크립트.py` 또는 `-ex 'py ...'`로 넘기고, `<바이너리>-gdb.py` 이름의 스크립트는 그 바이너리를 로드할 때 자동으로 읽힌다. 커널의 `lx-*`가 바로 이 자동 로드(`vmlinux-gdb.py`) 방식이다.

```text
# 1) pi: 한 줄 (python-interactive)
(gdb) pi import sys; print('embedded Python', sys.version.split()[0])
embedded Python 3.14.8

# 2) python ... end: 여러 줄 블록
(gdb) python
>import gdb
>print('sizeof(struct task_struct) =', int(gdb.parse_and_eval('sizeof(struct task_struct)')))
>end
sizeof(struct task_struct) = 4608

# 3) source FILE.py: 파일에서 불러오기
(gdb) source demo.py
[demo.py] hello-kernel 명령 등록됨
(gdb) hello-kernel
hello-kernel: sizeof(struct task_struct) = 4608
```

gdb 18.1은 Python 3.14.8을 내장하므로 표준 파이썬 문법과 라이브러리를 그대로 쓸 수 있다.

`Breakpoint`를 상속해 `stop()`을 재정의할 수 있다. `stop()`이 `False`를 반환하면 멈추지 않고 지나가므로, ftrace나 eBPF처럼 "멈추지 않는 추적기"를 만들 수 있다.

```python
class WakeTracer(gdb.Breakpoint):
    def __init__(self, maxn):
        super().__init__('try_to_wake_up')
        self.n = 0
        self.maxn = maxn

    def stop(self):
        comm = gdb.parse_and_eval('p->comm').string()
        print('[wake #%d] %s' % (self.n, comm))
        self.n += 1
        return self.n >= self.maxn   # True를 반환할 때만 실제로 멈춘다
```

이 클래스를 gdb 콘솔에 정의하고 attach해 걸면, 커널이 부팅 중 깨우는 태스크들이 그대로 잡힌다. 아래는 arm64 v6.18에서 직접 돌린 콘솔 입출력이다.

```text
(gdb) target remote :1234            # 게스트 gdbstub에 attach
(gdb) source wake_tracer.py          # 위 WakeTracer 정의
(gdb) python WakeTracer(8)           # 여덟 번째 wakeup까지 추적
Breakpoint 1 at 0xffff80008012fb68: file kernel/sched/core.c, line 4160.
(gdb) continue
Continuing.
[wake #0] kthreadd
[wake #1] pool_workqueue_
[wake #2] kthreadd
[wake #3] kworker/R-rcu_g
[wake #4] kthreadd
[wake #5] kworker/R-sync_
[wake #6] kthreadd
[wake #7] kworker/R-kvfre

Breakpoint 1, try_to_wake_up (p=0xffff00000367da00, state=state@entry=3, wake_flags=wake_flags@entry=0) at kernel/sched/core.c:4160
4160	{
```

재사용할 명령은 `gdb.Command`로, 구조체 탐색은 `gdb.Value`로 묶는다.

```python
class KCur(gdb.Command):
    "현재 태스크의 pid/comm 출력"
    def __init__(self):
        super().__init__('kcur', gdb.COMMAND_USER)

    def invoke(self, arg, from_tty):
        cur = gdb.parse_and_eval('$lx_current()')
        print('pid=%d comm=%s' % (int(cur['pid']), cur['comm'].string()))
```

```text
(gdb) kcur
pid=1 comm=swapper/0
```

여기서 `kcur`는 직접 정의한 사용자 명령이며, pwndbg의 `kcurrent`와는 이름만 비슷할 뿐 무관하다.

`finish`(반환값을 보여 주는 함수 탈출)도 파이썬에서는 `gdb.FinishBreakpoint`로 프로그래밍할 수 있어, 진입 인자와 반환값을 짝지어 로깅하는 식의 자동화가 가능하다.

## 명령어 레퍼런스

본문에 등장한 모든 명령을 출처별로 모아, 각각 무엇을 하고 어떻게 쓰는지를 한곳에 정리한다.

**gdb 빌트인**

| 명령 (축약) | 하는 일 | 예시 |
|---|---|---|
| `file` | 심볼, 타입, 소스 정보가 든 파일을 적재 | `file ./vmlinux` |
| `target remote` | 원격 gdbstub(QEMU)에 접속 | `target remote :1234` |
| `break` (`b`) | 소프트웨어 중단점을 건다 | `b try_to_wake_up` |
| `tbreak` | 한 번 멈추면 사라지는 일회용 중단점 | `tbreak start_kernel` |
| `hbreak` | 하드웨어 중단점(메모리를 안 건드림) | `hbreak start_kernel` |
| `watch` | 값이 바뀔 때 멈춤 | `watch jiffies_64` |
| `rwatch` / `awatch` | 값이 읽힐 때 / 읽기, 쓰기 모두에 멈춤 | `rwatch jiffies_64` |
| `info breakpoints` (`i b`) | 건 중단점, 워치포인트 목록 | `info breakpoints` |
| `disable` / `enable` | 중단점을 임시로 끄기 / 켜기 | `disable 2` |
| `delete` (`d`) | 번호로 제거(인자 없으면 전부) | `delete 3` |
| `clear` | 위치(함수, 줄)로 중단점 제거 | `clear do_unlinkat` |
| `condition` | 중단점에 조건을 (재)지정, 삭제 | `condition 1 p->pid == 2` |
| `ignore` | 다음 N번 적중을 무시 | `ignore 1 5` |
| `continue` (`c`) | 실행 재개 | `continue` |
| `step` (`s`) / `next` (`n`) | 소스 한 줄 진행(안으로 / 건너뛰며) | `next` |
| `stepi` (`si`) / `nexti` (`ni`) | 기계어 한 명령 진행(안으로 / 건너뛰며) | `stepi` |
| `finish` | 현재 함수 반환까지 실행하고 반환값 표시 | `finish` |
| `backtrace` (`bt`) | 콜 스택 출력 | `bt` |
| `info registers` (`i r`) | 레지스터 값(이름을 주면 일부만) | `info registers pc sp` |
| `info args` / `info locals` | 현재 프레임의 인자 / 지역변수 | `info args` |
| `info threads` | vCPU(스레드) 목록과 상태 | `info threads` |
| `print` (`p`) | 표현식을 C처럼 평가해 출력 | `p init_task.comm` |
| `p/포맷` | 진법, 형태 지정(`x` 16진 `d` 10진 `t` 2진 `c` 문자 `a` 주소) | `p/x init_task.flags` |
| `x` (examine) | 메모리를 직접 검사 | `x/8xb &init_task` |
| `disassemble` (`disas`) | 함수, 구간 기계어 덤프 | `disassemble try_to_wake_up` |
| `list` (`l`) | 현재, 지정 위치의 C 소스 줄 표시 | `list .` |
| `set var` | 변수 값 강제 수정 | `set var state = 1` |
| `ptype` (`/o`) | 타입을 끝까지 펼침(`/o`는 오프셋, 크기까지) | `ptype /o struct file` |
| `whatis` | 타입 이름만 한 단계 | `whatis init_task.files` |
| `info functions` / `info variables` | 정규식으로 함수 / 변수 조회 | `info functions ^do_sys_openat` |
| `info line` / `info address` / `info symbol` | 위치 / 종류, 주소 / 주소→심볼 | `info address jiffies_64` |
| `info scope` | 그 위치의 지역변수와 저장 위치 | `info scope try_to_wake_up` |
| `info macro` | 매크로 정의(매크로 디버그 정보 빌드 필요) | `info macro __GFP_ZERO` |
| `pipe` (`\|`) | gdb 출력을 셸 명령으로 파이프 | `pipe info variables x \| grep y` |
| `python` (`py`) / `python-interactive` (`pi`) / `source` | 파이썬 한 줄 / 대화형 평가 / 파일 실행 | `py print(1)`, `pi 1+1`, `source x.py` |
| `apropos` | 명령 이름, 설명 검색 | `apropos ^lx` |
| `help` | 명령 도움말 | `help break` |

**pwndbg 공통 기능 (리눅스 커널에서도 동작)**

| 명령 | 하는 일 | 예시 |
|---|---|---|
| `context` (`ctx`) | 멈출 때마다 레지스터, 디스어셈블, 소스, 스택, 콜스택을 한 화면에. 직접 입력해 다시 그림 | `ctx` |
| `telescope` | 포인터를 따라가며 가리키는 대상을 재귀적으로 풀기 | `telescope $sp 6` |
| `nearpc` (`u` / `pdisass`) | PC 근처 디스어셈블(에뮬레이션 주석) | `nearpc 5` |
| `vmmap` | 메모리 매핑 표 | `vmmap` |
| `hexdump` | 메모리 16진 덤프 | `hexdump &init_task` |
| `regs` | 레지스터를 한눈에 | `regs` |
| `bp` | 주소에 중단점 | `bp 0xffff80008012fb68` |

**pwndbg 커널 전용 기능 (QEMU 커널 디버깅 중에만)**

| 명령 | 하는 일 | 지원 아키텍처 |
|---|---|---|
| `kbase` | 커널 텍스트 베이스(KASLR 슬라이드) 탐지 | x86_64, arm64 |
| `slab` | SLUB 슬랩 캐시 조회 (`slab list` / `slab info`) | x86_64, arm64 |
| `buddydump` | 버디 할당자 freelist 덤프 | x86_64, arm64 |
| `pagewalk` | 가상→물리 페이지 테이블 워크 | x86_64, arm64 |
| `kcurrent` | 현재 실행 중 태스크 | x86_64, arm64 |
| `kmod` | 적재된 커널 모듈 | x86_64, arm64 |
| `msr` | x86 MSR | x86_64 전용 |
| `ksyscalls` | syscall 테이블 | x86_64, arm64, riscv64 |
| `ktask` | 전체 태스크 목록 | x86_64, arm64 |
| `kdmesg` | 커널 로그 링 버퍼 | x86_64, arm64, riscv64 |
| `kconfig` / `kchecksec` | `.config` 블롭 조회(`CONFIG_IKCONFIG=y` 필요) | x86_64, arm64, riscv64 |
| `kversion` / `kcmdline` | 커널 버전 / 부팅 커맨드라인 | x86_64, arm64, riscv64 |

**커널 `lx-*` (커널 `scripts/gdb`)**

| 명령 | 하는 일 | 예시 |
|---|---|---|
| `lx-ps` | 태스크 목록 | `lx-ps` |
| `lx-dmesg` | 커널 로그 | `lx-dmesg` |
| `lx-lsmod` | 적재된 모듈 | `lx-lsmod` |
| `lx-version` | 커널 버전 문자열 | `lx-version` |
| `lx-fdtdump` | 디바이스 트리(FDT) 덤프 | `lx-fdtdump` |
| `lx-symbols` | 모듈 심볼 (재)로드 | `lx-symbols` |
| `$lx_current()` / `$lx_per_cpu()` | 현재 태스크 / per-cpu 변수(표현식에서 호출) | `p $lx_current()->comm` |

