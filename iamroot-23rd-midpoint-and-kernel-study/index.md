# iamroot 23rd 중간점검, 그리고 커널 공부 방법

2026년에 [iamroot](https://www.iamroot.org/xe/) 23기 스터디에 참여했다[^1]. 스터디에서는 리눅스 커널을 중심으로 리눅스 시스템 소프트웨어 전반을 공부한다. 이번 중간점검에서는 커널 코드를 읽는 방식과 해설 자료를 찾으면서 겪은 어려움을 돌아본다. 스터디에서 잘못 설명한 내용을 다시 확인하고 바로잡은 사례를 통해, 익숙하지 않은 개념을 하나씩 익히는 과정도 기록한다.

## 스터디 진행 상황과 커널 버전

스터디는 지금까지 순조롭게 진행 중이다. 리눅스 v6 이상을 다룬 해설 자료가 드물어, 이전 버전을 다룬 책을 참고하고 AI를 분석 보조 도구로 쓰면서 v4.6.7의 arm64 코드를 읽고 있다. 개인적으로는 스터디에서 읽은 코드를 v6.18 LTS와 메인라인 v7.4 계열에서도 찾아 구현이 어떻게 달라졌는지 비교한다. 2026년 12월 15일 기준 최신 메인라인 태그는 v7.4-rc7이었다[^2].

스터디에서는 `arch/arm64/kernel/head.S`에서 `start_kernel()`에 이르는 부팅 흐름을 따라갔다. 부팅 초기에 쓰이는 `memblock`, `fixmap`, `vmemmap`을 살펴봤고, 지금은 버디 할당자를 공부하고 있다.

## A부터 Z까지 온전한 커널 소스 해설을 찾기 어려운 점

한국어와 영어로 된 글, 동영상, 논문을 찾아봤다. 최신 기술 동향과 주요 개념, API 사용법을 다룬 자료는 여럿 있었다. 최신 리눅스 커널의 전체 구조를 설명하면서 핵심 코드를 한 줄씩 따라가는 자료는 두 언어 모두에서 찾기 어려웠다. LTS 버전인 v6.18로 범위를 좁혀도 마땅한 해설을 찾지 못했다. 내가 찾아본 자료에는 다음과 같은 한계가 있었다.

- 독자가 해설에 필요한 배경지식을 이미 안다고 전제하는 글이 많다.
- 함수, 매크로, 구조체의 역할을 소개하는 글은 있어도 구체적인 동작 원리까지 설명하는 경우는 드물다.
- 함수가 호출되는 순서나 조건에 따라 어느 분기가 실행되는지 등 코드의 실행 흐름을 설명하는 글은 드물다.
- 커널을 빌드하고 바이너리의 구조를 이해하는 데 필요한 Kbuild, Makefile, 링커 스크립트 해설은 부족하다.
- 디버깅으로 런타임에서 결과를 확인하거나 GNU/LLVM toolchain으로 정적분석을 하는 과정을 보여 주는 글도 드물다.
- 설명한 개념을 직접 검증해 볼 수 있는 커널 모듈이나 드라이버 예제 코드는 찾기 어렵다.
- 실무 경험을 바탕으로 쓴 글은 대체로 한 주제를 깊이 다루거나 특정 도구의 사용법에 집중한다.
- 각 주제를 다룬 자료가 여러 곳에 흩어져 있어 함께 읽기 어렵다.

자료에서 빠진 부분은 코드를 직접 읽고 다른 자료와 교차 검증하며 메워야 한다. 익숙한 개발자라면 바로 파악할 수 있는 내용도 초심자에게 설명하려면 시간이 든다. 메인라인과 LTS 커널을 유지보수하는 개발자에게 이런 해설까지 쓰는 일은 부담이 크다. `drivers/`를 빼도 소스가 방대해 개인이 전체 코드를 한 줄씩 분석해 기록하기는 어렵다.

이런 빈틈을 메우려고 리눅스 커널의 전체 구조와 주요 코드의 동작을 설명하는 글을 쓰고 있다. 직접 실행해 볼 예제 코드도 만들고 있다(<https://github.com/yugeun-song/linux-kernel-samples>). 다루려는 범위가 처음 생각보다 넓고 복잡해 혼자 어디까지 정리할 수 있을지 종종 고민한다.

## 반드시 복기하여 틀린 부분을 정정하기

나는 스터디에서 자료를 적극적으로 공유하고 기술적인 논의에도 자주 참여한다. 참가자마다 리눅스에서 익숙한 분야와 이해하는 깊이가 달라, 자신 있게 한 설명에 오류가 있어도 설명한 사람과 듣는 사람 모두 그 자리에서 알아채지 못할 수도 있다. 스터디 구성원인 ChaeHoon Leem 님이 매주 모임을 녹화하고 편집해 YouTube에 올려 주신 덕분에 당시 설명을 다시 확인할 수 있었다[^3].

v4.6.7의 arm64 코드를 읽다가 `PageAnon()`이 나왔고, 스터디에서 익명 페이지가 무엇인지 이야기했다. 나는 익명 페이지를 `mmap()`의 `MAP_ANONYMOUS` 플래그와 연결해 설명하려 했다. 사용자 공간에서 간단히 보여 줄 수 있을 것 같아 `fork()`만 호출하는 예제를 급히 작성했다([녹화 영상 1:28:48](https://www.youtube.com/watch?v=4DQcdEAZ8v8&t=5328s))[^4].

리눅스 v4.6.7의 `PageAnon()`은 `struct page`의 `mapping`에서 `PAGE_MAPPING_ANON` 비트를 확인한다. 복합 페이지라면 헤드 페이지를 기준으로 판단한다([`include/linux/page-flags.h:374`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/page-flags.h?id=096998b11906dd79df5af4d688c9974342dd09f2#n374))[^5].

<!-- source-ref id="PageAnon" -->
```c
static __always_inline int PageAnon(struct page *page)
{
	page = compound_head(page);
	return ((unsigned long)page->mapping & PAGE_MAPPING_ANON) != 0;
}
```

당시 화면에 나온 `fork()` 예제는 다음과 같다.

<!-- source-ref path="what.c" start="1" -->
```c
#include <unistd.h>

int main(void)
{
    fork(); /* [!hl] */
}
```

아래 출력은 x86-64 환경에서 얻었다. `gcc -o what what.c`로 빌드한 뒤 `./what`을 실행하고 `strace ./what`으로 추적했다.

```text
execve("./what", ["./what"], 0x7ffc0c0cc450 /* 98 vars */) = 0
newfstatat(AT_FDCWD, "/etc/ld.so.cache", {st_mode=S_IFREG|0644, st_size=272567, ...}, 0) = 0
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
fstat(3, {st_mode=S_IFREG|0644, st_size=272567, ...}) = 0
mmap(NULL, 272567, PROT_READ, MAP_PRIVATE, 3, 0) = 0x7f45b8c9f000
close(3)                                = 0
brk(NULL)                               = 0x55daa361a000
mmap(NULL, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7f45b8c9d000
access("/etc/ld.so.preload", R_OK)      = -1 ENOENT (No such file or directory)
newfstatat(AT_FDCWD, "/etc/ld.so.cache", {st_mode=S_IFREG|0644, st_size=272567, ...}, 0) = 0
openat(AT_FDCWD, "/usr/lib/libc.so.6", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\3\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0\300y\2\0\0\0\0\0"..., 1024) = 1024
fstat(3, {st_mode=S_IFREG|0755, st_size=2215072, ...}) = 0
mmap(NULL, 2239312, PROT_READ, MAP_PRIVATE|MAP_DENYWRITE, 3, 0) = 0x7f45b8a00000
mmap(0x7f45b8a24000, 1552384, PROT_READ|PROT_EXEC, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x24000) = 0x7f45b8a24000
mmap(0x7f45b8b9f000, 483328, PROT_READ, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x19f000) = 0x7f45b8b9f000
mmap(0x7f45b8c15000, 24576, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x214000) = 0x7f45b8c15000
mmap(0x7f45b8c1b000, 31568, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_ANONYMOUS, -1, 0) = 0x7f45b8c1b000 # [!hl]
close(3)                                = 0
mmap(NULL, 12288, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7f45b8c9a000 # [!hl]
arch_prctl(ARCH_SET_FS, 0x7f45b8c9a740) = 0
set_tid_address(0x7f45b8c9ad68)         = 50356
set_robust_list(0x7f45b8c9aa20, 24)     = 0
rseq({cpu_id_start=0, cpu_id=RSEQ_CPU_ID_UNINITIALIZED, rseq_cs=NULL, flags=0, node_id=0, mm_cid=0, slice_ctrl={request=0, granted=0, __reserved=0}, __reserved=0}, 33, 0, 0x53053053) = 0
getrandom("\x7b\xa9\x3a\xf4\x7d\x62\x11\xdf\x64\x8f\x8c\x45\x59\xf0\xed\x45", 16, GRND_NONBLOCK) = 16
mprotect(0x7f45b8c15000, 16384, PROT_READ) = 0
mprotect(0x55da79745000, 4096, PROT_READ) = 0
mprotect(0x7f45b8d27000, 8192, PROT_READ) = 0
prlimit64(0, RLIMIT_STACK, NULL, {rlim_cur=8192*1024, rlim_max=RLIM64_INFINITY}) = 0
getrandom("\x99\x05\xe3\xca\xf1\x33\x3c\x4e", 8, GRND_NONBLOCK) = 8
rt_sigprocmask(SIG_BLOCK, ~[], [], 8)   = 0
clone(child_stack=NULL, flags=CLONE_CHILD_CLEARTID|CLONE_CHILD_SETTID|SIGCHLD, child_tidptr=0x7f45b8c9aa10) = 50357
rt_sigprocmask(SIG_SETMASK, [], NULL, 8) = 0
exit_group(0)                           = ?
+++ exited with 0 +++
```

`MAP_ANONYMOUS`는 파일을 기반으로 하지 않는 매핑을 요청하는 `mmap()` 플래그다[^6].

`strace` 출력 결과를 glibc 소스와 대조하면, 형광 표지가 있는 첫 번째 `mmap()`은 동적 로더가 `libc.so.6`의 BSS에 필요한 추가 페이지를 확보하는 호출에 해당한다([`elf/dl-map-segments.h:191`](https://sourceware.org/git/?p=glibc.git;a=blob;f=elf/dl-map-segments.h;hb=fb7db2037eaa94dca387afc38781f5782e86a78e#l191))[^7]. 두 번째 형광 표지는 초기 스레드의 TLS를 준비하는 `mmap()` 호출을 가리킨다. 바로 다음 `arch_prctl(ARCH_SET_FS, …)` 호출은 그 영역 안의 주소를 `FS` 베이스로 설정했다([`elf/rtld.c:785`](https://sourceware.org/git/?p=glibc.git;a=blob;f=elf/rtld.c;hb=fb7db2037eaa94dca387afc38781f5782e86a78e#l785))[^7].

두 호출 모두 이 실행에서 `fork()`에 해당하는 `clone()`보다 먼저 나왔다. 당시에는 이 두 줄을 보고 `fork()`가 자식 프로세스에 필요한 메모리를 확보하는 과정이라고 잘못 설명했다([1:30:10](https://www.youtube.com/watch?v=4DQcdEAZ8v8&t=5410s))[^4].

당시 보여 주고 싶었던 것은 사용자 공간 프로그램에서 익명 매핑이 생기는 과정이었다. 할당과 해제 시점을 구분할 수 있도록 `malloc()`으로 1 GiB를 요청하고 `free()`로 해제하는 예제를 작성했다.

```c
#include <stdio.h>
#include <stdlib.h>

#define ALLOC_SIZE_1GIB 1073741824UL

int main(void)
{
    void *ptr = malloc(ALLOC_SIZE_1GIB); /* [!hl] */

    if (ptr == NULL) {
        perror("malloc");
        return EXIT_FAILURE;
    }

    free(ptr);
    ptr = NULL;
    return 0;
}
```

`gcc -std=c11 -O0 -o test test.c`로 예제를 빌드한 뒤 `strace ./test`로 추적할 수 있다. `malloc()`에 요청한 크기는 1073741824바이트(1 GiB)다. `strace` 출력 결과에서 형광 표지가 있는 `mmap()`의 매핑 길이는 1073745920바이트로, 요청 크기보다 4 KiB 크다. 바로 다음 `munmap()`은 시작 주소 `0x7f35d03ff000`에서 1073745920바이트를 해제했다.

```text
execve("./test", ["./test"], 0x7ffc522c8f60 /* 98 vars */) = 0
newfstatat(AT_FDCWD, "/etc/ld.so.cache", {st_mode=S_IFREG|0644, st_size=272427, ...}, 0) = 0
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
fstat(3, {st_mode=S_IFREG|0644, st_size=272427, ...}) = 0
mmap(NULL, 272427, PROT_READ, MAP_PRIVATE, 3, 0) = 0x7f361079f000
close(3)                                = 0
brk(NULL)                               = 0x5589ce149000
mmap(NULL, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7f361079d000
access("/etc/ld.so.preload", R_OK)      = -1 ENOENT (No such file or directory)
newfstatat(AT_FDCWD, "/etc/ld.so.cache", {st_mode=S_IFREG|0644, st_size=272427, ...}, 0) = 0
openat(AT_FDCWD, "/usr/lib/libc.so.6", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\3\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0\300y\2\0\0\0\0\0"..., 1024) = 1024
fstat(3, {st_mode=S_IFREG|0755, st_size=2215072, ...}) = 0
mmap(NULL, 2239312, PROT_READ, MAP_PRIVATE|MAP_DENYWRITE, 3, 0) = 0x7f3610400000
mmap(0x7f3610424000, 1552384, PROT_READ|PROT_EXEC, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x24000) = 0x7f3610424000
mmap(0x7f361059f000, 483328, PROT_READ, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x19f000) = 0x7f361059f000
mmap(0x7f3610615000, 24576, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x214000) = 0x7f3610615000
mmap(0x7f361061b000, 31568, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_ANONYMOUS, -1, 0) = 0x7f361061b000
close(3)                                = 0
mmap(NULL, 12288, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7f361079a000
arch_prctl(ARCH_SET_FS, 0x7f361079a740) = 0
set_tid_address(0x7f361079ad68)         = 105881
set_robust_list(0x7f361079aa20, 24)     = 0
rseq({cpu_id_start=0, cpu_id=RSEQ_CPU_ID_UNINITIALIZED, rseq_cs=NULL, flags=0, node_id=0, mm_cid=0, slice_ctrl={request=0, granted=0, __reserved=0}, __reserved=0}, 33, 0, 0x53053053) = 0
getrandom("\xd8\xd3\x84\x77\x7e\xac\x4d\x22\x80\xe5\x23\xea\xc5\xf5\x31\x86", 16, GRND_NONBLOCK) = 16
mprotect(0x7f3610615000, 16384, PROT_READ) = 0
mprotect(0x5589ab9cc000, 4096, PROT_READ) = 0
mprotect(0x7f3610827000, 8192, PROT_READ) = 0
prlimit64(0, RLIMIT_STACK, NULL, {rlim_cur=8192*1024, rlim_max=RLIM64_INFINITY}) = 0
getrandom("\x2a\x26\x2d\x96\x7f\x9a\x81\x3c", 8, GRND_NONBLOCK) = 8
mmap(NULL, 1073745920, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7f35d03ff000 # [!hl]
munmap(0x7f35d03ff000, 1073745920)      = 0 # [!hl]
exit_group(0)                           = ?
+++ exited with 0 +++
```

이번 실행에서는 glibc의 `malloc()`이 익명 매핑을 만들고 `free()`가 같은 영역을 해제했다. glibc가 `mmap()`을 쓰는지는 할당 크기와 할당자 설정에 따라 달라진다[^8]. 이 출력에서 확인한 것은 프로세스의 가상 주소 범위가 매핑되고 해제됐다는 점이다. `PageAnon()`의 판정까지 확인하려면 커널에서 해당 페이지의 상태를 따로 관찰해야 한다.

예제 코드를 만들어 설명할 때는 세부적인 동작을 잘못 짚거나 본론에서 벗어날 때가 있다. 설명하기 전에 기술적 근거를 확인하고, 뒤늦게 발견한 오류는 가능한 한 빨리 바로잡으려 한다.

스터디에서는 코드를 한 줄씩 읽고 동작을 직접 이해하는 데 집중한다. AI는 내가 이해한 내용을 확인하거나 더 살펴볼 개념과 참고 자료를 찾을 때 쓴다. 주로 다음과 같은 경우에 도움을 받는다.

1. 겉보기에 비효율적인 구현을 선택한 이유가 궁금할 때, `git diff`와 `git blame`으로 변경 이력을 살피고 관련 논의를 찾는다.
2. v4.6.7과 최신 커널을 비교할 때, 유지된 인터페이스와 달라진 내부 구현이나 동작을 구분한다.
3. **매크로와 빌드 설정에 따라 같은 심볼의 정의가 달라져 ctags, cscope, clangd로 실제 정의를 찾기 어려울 때, 현재 커널 설정에서 어느 정의를 쓰는지 확인한다.**
4. 현재 커널 설정에서 함수에 전달될 수 있는 인자를 살피고, QEMU와 GDB로 각 경우에 어떤 분기가 실행되는지 확인한다.

### 공부한 내용을 블로그에 기록

리눅스 커널 자료를 찾으면서 막혔던 부분과 코드를 읽어 확인한 내용을 블로그에 정리하고 있다. 동작을 충분히 이해하고 설명의 정확성을 확인한 뒤 글을 공개하다 보니 아직 초고로 남은 글이 수십 편이다. 공개한 글도 여러 차례 고치고, 인용한 소스의 버전이나 커밋 해시를 갱신한다. 실행해 확인할 수 있는 부분은 브레이크포인트를 설정해 상태를 살피거나 트레이싱 도구로 값을 측정한다. 독자가 설명을 따라가며 직접 확인하고 활용할 수 있도록 관찰 결과도 함께 기록하는 것이 목표다.

커널처럼 살펴볼 코드와 배경지식이 많은 주제에서는 글에 넣을 관찰 결과를 얻을 때도 AI가 도움이 된다. QEMU에서 리눅스 커널을 실행하고 GDB를 연결해, 지정한 조건에서 커널이 어떻게 동작하는지 AI 에이전트에게 가능한 모든 케이스를 검사하게 한다. 에이전트가 분석한 내용은 직접 실행해 확인한다.

글의 구성은 여전히 직접 정한다. 적어도 2026년 12월 15일 기준 최신 모델을 웹 챗봇과 에이전트로 써 본 경험으로는, 배경지식이 부족한 독자가 따라갈 순서와 설명의 깊이까지 온전히 맡기기는 어렵다. 개념을 어떤 순서로 소개할지, 어디를 자세히 설명할지, 처음 읽는 사람이 어디서 의문을 품을지를 고민하는 과정에서 나도 많이 배운다. 이런 과정마저 자동화하고 싶지는 않다.

하네스와 루프, 멀티 에이전트 등을 쓰면 결과의 편차를 줄이면서 더 많은 작업을 자동화할 수 있겠지만, 개인 블로그를 쓰는 목적과 토큰 비용을 고려해 필요한 부분에만 활용한다. LaTeX 수식이나 Mermaid 다이어그램의 문법을 맞추는 데는 AI의 도움을 받는다. 적어도 2026년 기준으로는 LaTeX나 Mermaid, CSS 등의 문법을 손으로 하나씩 맞추면서 배우는 점은 거의 없다고 생각한다. 다만 코드를 이해하고 독자가 따라올 수 있게 설명을 짜는 일은 가능한 한 직접 하고, AI 사용은 의도적으로 줄인다.

## References

[^1]: iamroot, “[iamroot.org - IT 스터디](https://www.iamroot.org/xe/).”
[^2]: Linux Kernel Organization, “[The Linux Kernel Archives](https://www.kernel.org/),” 2026년 12월 15일 열람.
[^3]: ChaeHoon Leem, “[IAMROOT23](https://www.youtube.com/playlist?list=PLJIRcwrg8YmA),” YouTube 재생목록.
[^4]: ChaeHoon Leem, “[IAMROOT 23 261212-1 \_\_free\_pages 분석](https://www.youtube.com/watch?v=4DQcdEAZ8v8),” YouTube, 2026.
[^5]: Linux kernel, [v4.6.7 commit `096998b11906dd79df5af4d688c9974342dd09f2`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/?id=096998b11906dd79df5af4d688c9974342dd09f2), 2016.
[^6]: Linux man-pages project, “[mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html).”
[^7]: GNU C Library, [glibc `master` (2.44.9000) commit `fb7db2037eaa94dca387afc38781f5782e86a78e`](https://sourceware.org/git/?p=glibc.git;a=tree;hb=fb7db2037eaa94dca387afc38781f5782e86a78e), 2026.
[^8]: GNU C Library project, “[Malloc Tunable Parameters](https://sourceware.org/glibc/manual/latest/html_node/Malloc-Tunable-Parameters.html),” *The GNU C Library Reference Manual*.
