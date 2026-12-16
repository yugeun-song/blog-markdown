# valkey에 인생 첫 오픈소스 컨트리뷰션을 하다

이전부터 C/C++나 Rust로 작성된 대형 오픈소스에 실질적인 기여를 하고 싶었다. 가장 먼저 생각한 것은 리눅스 커널의 net이나 dma 같은 메인 서브시스템이었는데, 어쩌다 보니 Redis에서 fork된 인메모리 데이터베이스인 valkey의 소스 코드를 수정해 첫 기여를 했다.

Redis는 이전부터 알고 있었다. Nginx나 Redis의 코드를 한 줄씩 분석해 보고 싶다는 생각도 있었지만 매번 중도에 포기했다. 주변 분들의 말씀을 들어 보면 2026년 12월 기준으로 아직은 Redis의 점유율이 확실히 높은 것 같다. 그럼에도 valkey를 고른 이유는 몇 가지가 있다.

1. C 기반 리눅스 시스템 프로그래밍에 관심이 많다.
2. 멀티스레드 기반 네트워크와 I/O 이벤트 처리 기법에 관심이 있다.
3. 그동안 공부한 것을 유의미한 결과물로 만들어 보고 싶었다.
4. Redis에 오픈소스 라이선스와 관련된 이슈가 있었다.

C 코드를 수정하는 데서 그치지 않고 Git과 GitHub에서 PR이 처리되는 과정을 알 수 있어서 재미있었다. 리뷰와 머지를 맡은 메인테이너분들과 시차가 꽤 있어서 반강제로 아침형 인간이 된 것도 재미있는 경험이었다.

## 기여 내역

기여한 PR은 [valkey-io/valkey#5740, “Fix TLS build with OpenSSL 4.0 and 4.1 deprecations”](https://github.com/valkey-io/valkey/pull/5740)이다[^1]. valkey의 TLS 코드에서 인증서를 처리하는 부분을 최신 OpenSSL의 API에 맞춰 수정했다.

OpenSSL 4.0과 4.1부터는 각 버전에서 권장하는 대체 함수를 호출하고, 메모리 해제와 길이 처리도 새 함수에 맞췄다. 그보다 낮은 버전에서는 기존 함수를 그대로 쓴다. 따라서 나중에 OpenSSL이 두 기존 함수를 제거하더라도 이 코드는 그대로 빌드할 수 있다. 기존 함수가 deprecated되면서 발생하던 TLS 빌드 실패도 이 수정으로 함께 해결됐다.

UTC 기준으로 정확히 2026년 12월 3일 16시 00분 52초에 PR을 열었고, 12월 7일 21시 01분 41초에 승인을 받아 12월 11일 22시 48분 46초에 머지됐다.

![PR #5740이 unstable 브랜치에 머지된 화면](./pr-merged.png)

변경 내용은 커밋 [`aee49d498e9d3048c79cb708db00f364ce27b89e`](https://github.com/valkey-io/valkey/commit/aee49d498e9d3048c79cb708db00f364ce27b89e)로 `unstable` 브랜치에 들어갔다[^2]. `src/tls.c` 파일 하나에 31줄을 추가하고 6줄을 삭제한 작은 수정이다. 전체 커밋 중에 내 커밋이 가장 상단에 있다는 게 인상적이었다.

![unstable 브랜치의 커밋 목록 맨 위에 올라온 커밋](./commit-list.png)

## 빌드가 깨진 이유

2026년 12월 기준으로 OpenSSL의 최신 LTS는 3.5이다([OpenSSL Release Strategy](https://openssl-library.org/policies/releasestrat/index.html))[^3]. 나는 Arch Linux에 Hyprland 환경을 구축해 쓰고 있어서, 데비안이나 우분투 계열 배포판을 쓰는 일반적인 리눅스 데스크톱 사용자와는 패키지 버전과 옵션이 꽤 다르다. 현재 시점 기준으로 Arch Linux의 OpenSSL은 LTS가 아닌 4.1.1이다.

그래서 이 버그는 운 좋게 걸린 것에 가깝다. valkey를 공부하려고 CLI 스크립트의 옵션을 살펴보고 빌드도 해 보았는데 빌드가 깨졌다. 원인은 최신 OpenSSL과 `-Werror=deprecated-declarations` 플래그의 조합이었다.

OpenSSL은 deprecated된 함수의 선언에 컴파일러의 `deprecated` 속성을 붙이고([`include/openssl/macros.h:59`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/include/openssl/macros.h#L59), `OSSL_DEPRECATED_FOR`)[^4], valkey의 Makefile은 이 속성 때문에 나오는 경고를 오류로 바꾼다([`src/Makefile:50`](https://github.com/valkey-io/valkey/blob/aee49d498e9d3048c79cb708db00f364ce27b89e/src/Makefile#L50), `WARN`)[^2]. 함수가 제거된 것은 아니므로 이 플래그가 없으면 경고만 나오고 빌드는 된다.

글을 쓰면서 같은 문제를 다시 재현했다. 평소에 쓰는 호스트의 Arch Linux와 새로 만든 Arch Linux 컨테이너에서 각각 아래 명령어로 테스트했다. 두 환경 모두 2026년 12월 17일 기준으로 OpenSSL 4.1.1과 Clang 23.1.7을 썼다.

Arch Linux는 롤링 릴리스 배포판이라 OpenSSL과 컴파일러의 버전이 계속 바뀐다. 따라서 시간이 많이 지나면 OpenSSL과 컴파일러를 모두 당시의 구버전으로 맞추지 않는 한 똑같이 재현할 수 없을 것이다.

호스트에서는 valkey 저장소를 `/tmp/valkey-build-test`에 복사한 다음, 내 커밋이 적용되기 직전으로 되돌렸다. 그리고 이전 빌드의 결과물을 지우고 Clang으로 빌드했다.

```bash
cp -r ~/workspace/valkey /tmp/valkey-build-test
cd /tmp/valkey-build-test
git checkout 8e0a08f74f2e40126df999502824b6254f7037cd
git clean -fdxq
make BUILD_TLS=yes CC=clang
```

컨테이너에서 재현하려면 Arch Linux 이미지로 컨테이너를 열고 빌드 도구를 설치한 뒤 같은 커밋을 빌드하면 된다. 여기서는 Podman을 썼으며, Docker를 쓴다면 첫 줄의 `podman`을 `docker`로 바꾸면 된다.

```bash
podman run --rm -it docker.io/library/archlinux:latest bash
pacman -Syu --noconfirm git base-devel clang python
git clone https://github.com/valkey-io/valkey.git
cd valkey
git checkout 8e0a08f74f2e40126df999502824b6254f7037cd
make BUILD_TLS=yes CC=clang
```

호스트와 컨테이너 모두 `tls.c`에서 같은 오류 3개를 내고 빌드가 멈춘다. 다음은 호스트의 출력이며, 오류가 나기 전의 부분은 `(...)`로 생략했다.

```text
(...)
    CC threads_mngr.o
    CC timeout.o
    CC tls.o
tls.c:590:35: error: 'X509_STORE_get0_objects' is deprecated: Since OpenSSL 4.0; use X509_STORE_get1_objects() [-Werror,-Wdeprecated-declarations]
  590 |     STACK_OF(X509_OBJECT) *objs = X509_STORE_get0_objects(store);
      |                                   ^
/usr/include/openssl/x509_vfy.h:680:1: note: 'X509_STORE_get0_objects' has been explicitly marked deprecated here
  680 | OSSL_DEPRECATEDIN_4_0_FOR("use X509_STORE_get1_objects()")
      | ^
/usr/include/openssl/macros.h:208:40: note: expanded from macro 'OSSL_DEPRECATEDIN_4_0_FOR'
  208 | #define OSSL_DEPRECATEDIN_4_0_FOR(msg) OSSL_DEPRECATED_FOR(4.0, msg)
      |                                        ^
/usr/include/openssl/macros.h:59:20: note: expanded from macro 'OSSL_DEPRECATED_FOR'
   59 |     __attribute__((deprecated("Since OpenSSL " #since "; " message)))
      |                    ^
tls.c:1516:19: error: 'ASN1_STRING_length' is deprecated: Since OpenSSL 4.1; use ASN1_STRING_get_length() [-Werror,-Wdeprecated-declarations]
 1516 |     int str_len = ASN1_STRING_length(data);
      |                   ^
/usr/include/openssl/asn1.h:793:1: note: 'ASN1_STRING_length' has been explicitly marked deprecated here
  793 | OSSL_DEPRECATEDIN_4_1_FOR("use ASN1_STRING_get_length()")
      | ^
/usr/include/openssl/macros.h:197:40: note: expanded from macro 'OSSL_DEPRECATEDIN_4_1_FOR'
  197 | #define OSSL_DEPRECATEDIN_4_1_FOR(msg) OSSL_DEPRECATED_FOR(4.1, msg)
      |                                        ^
/usr/include/openssl/macros.h:59:20: note: expanded from macro 'OSSL_DEPRECATED_FOR'
   59 |     __attribute__((deprecated("Since OpenSSL " #since "; " message)))
      |                    ^
tls.c:1540:27: error: 'ASN1_STRING_length' is deprecated: Since OpenSSL 4.1; use ASN1_STRING_get_length() [-Werror,-Wdeprecated-declarations]
 1540 |             int uri_len = ASN1_STRING_length(uri_asn1);
      |                           ^
/usr/include/openssl/asn1.h:793:1: note: 'ASN1_STRING_length' has been explicitly marked deprecated here
  793 | OSSL_DEPRECATEDIN_4_1_FOR("use ASN1_STRING_get_length()")
      | ^
/usr/include/openssl/macros.h:197:40: note: expanded from macro 'OSSL_DEPRECATEDIN_4_1_FOR'
  197 | #define OSSL_DEPRECATEDIN_4_1_FOR(msg) OSSL_DEPRECATED_FOR(4.1, msg)
      |                                        ^
/usr/include/openssl/macros.h:59:20: note: expanded from macro 'OSSL_DEPRECATED_FOR'
   59 |     __attribute__((deprecated("Since OpenSSL " #since "; " message)))
      |                    ^
3 errors generated.
make[1]: *** [Makefile:834: tls.o] Error 1
make[1]: Leaving directory '/tmp/valkey-build-test/src'
make: *** [Makefile:6: all] Error 2
```

OpenSSL 4.1.1에서 GCC 16.2.1과 Clang 23.1.7로 빌드한 결과는 다음과 같다.

| valkey | GCC | Clang |
|---|---|---|
| 9.2.2 릴리스 | 실패(오류 2개) | 실패(오류 2개) |
| 수정 직전 커밋 | 실패(오류 2개) | 실패(오류 3개) |
| 수정 커밋 `aee49d498e9d3048c79cb708db00f364ce27b89e` | 성공 | 성공 |

수정 직전 커밋의 `tls.c`에는 deprecated된 함수를 호출하는 곳이 세 군데 있다. `X509_STORE_get0_objects()`를 한 번, `ASN1_STRING_length()`를 두 번 호출한다. Clang은 세 호출을 모두 deprecated 오류로 출력하지만, GCC는 `ASN1_STRING_length()` 호출 두 개만 오류로 출력하고 `X509_STORE_get0_objects()` 호출에는 아무 메시지도 내지 않는다.

GCC가 출력하지 않은 호출은 수정 직전 커밋의 [`src/tls.c:590`](https://github.com/valkey-io/valkey/blob/8e0a08f74f2e40126df999502824b6254f7037cd/src/tls.c#L590)에 있다.

<!-- source-ref repo="https://github.com/valkey-io/valkey" path="src/tls.c" commit="8e0a08f74f2e40126df999502824b6254f7037cd" start="590" -->
```c
    STACK_OF(X509_OBJECT) *objs = X509_STORE_get0_objects(store);
```

이 줄은 인증서 저장소 `store`에 들어 있는 객체의 목록을 얻어 포인터 변수 `objs`에 저장한다. 맨 앞의 `STACK_OF(X509_OBJECT)`는 함수 호출이 아니라 변수의 타입이다. `STACK_OF`는 OpenSSL 헤더에 정의된 매크로이며, 컴파일할 때 `struct stack_st_X509_OBJECT`라는 구조체 이름으로 바뀐다. 즉 이 줄의 앞부분은 OpenSSL 헤더의 매크로에서 나온 코드이고, deprecated된 함수를 호출하는 부분은 등호 뒤에 있다.

두 컴파일러는 이 줄에서 경고의 위치를 다르게 잡는다. Clang은 등호 뒤의 함수 호출을 경고의 위치로 잡으므로 오류를 출력한다. 반면 GCC는 줄 맨 앞의 `STACK_OF`를 경고의 위치로 잡는다. GCC는 `/usr/include` 같은 시스템 헤더의 매크로에서 나온 코드에는 기본적으로 경고를 내지 않으므로, valkey가 직접 호출한 함수의 경고까지 함께 숨겨진다. 시스템 헤더의 경고도 출력하는 `-Wsystem-headers` 옵션을 주거나, OpenSSL 헤더를 다른 디렉터리에 복사하고 `-I`로 지정하면 GCC도 이 호출을 deprecated로 출력한다.

즉 이 결과에는 툴체인의 문제도 섞여 있다. 빌드가 실패한 근본 원인은 valkey가 deprecated된 함수를 호출한 것이지만, 그 호출을 빠짐없이 찾아내는지는 컴파일러에 따라 다르다. GCC로만 빌드했다면 `X509_STORE_get0_objects()` 호출은 놓쳤을 것이다.

9.2.2 릴리스에서 두 컴파일러의 오류가 모두 2개인 것은 이 버전에 `X509_STORE_get0_objects()`를 호출하는 코드가 아예 없기 때문이다. 이 함수는 TLS 설정을 읽을 때 만료된 CA 인증서가 하나라도 있으면 설정을 거부하는 기능([#2999](https://github.com/valkey-io/valkey/pull/2999))에서 호출한다. 이 기능은 9.2.0에 포함됐지만, 만료된 인증서가 섞여 있어도 잘 시작되던 서버가 시작되지 않는 문제가 생겨 9.2.1에서 [제거됐다](https://github.com/valkey-io/valkey/pull/5550)[^5].

다음 메이저 버전인 10.0에 넣을 예정이라 이 기능은 `unstable` 브랜치에 그대로 남아 있었고, 내 PR은 여기에 남은 호출을 수정했다. 즉 9.2.1에서 제거된 이유는 OpenSSL의 deprecated와 관련이 없다.

## 배포판별 현황과 대응

2026년 12월 17일에 x86-64 패키지를 기준으로 조사한 현황은 다음과 같다. OpenSSL과 valkey 열의 버전은 각 배포판의 패키지 정보로, TLS 열의 `BUILD_TLS` 값은 빌드 스크립트로 연결된다. 마지막 열은 배포판이 valkey를 빌드할 때 `-Werror=deprecated-declarations` 플래그를 그대로 두는지를 나타낸다.

| 배포판 | OpenSSL | valkey | TLS | 플래그 |
|---|---|---|---|---|
| Arch Linux | [4.1.1](https://archlinux.org/packages/core/x86_64/openssl/) | [9.2.2](https://archlinux.org/packages/extra/x86_64/valkey/) | [`yes`](https://gitlab.archlinux.org/archlinux/packaging/packages/valkey/-/blob/fbe9bf6ca5215a27ca76ea63acc03d03bed26f45/PKGBUILD#L79) | [제거](https://gitlab.archlinux.org/archlinux/packaging/packages/valkey/-/blob/fbe9bf6ca5215a27ca76ea63acc03d03bed26f45/PKGBUILD#L72) |
| Homebrew | [4.1.1](https://formulae.brew.sh/formula/openssl@4) | [9.2.2](https://formulae.brew.sh/formula/valkey) | [`yes`](https://github.com/Homebrew/homebrew-core/blob/343e8e224cc5a5d46bcea47ab0f5fb21d3db66d7/Formula/v/valkey.rb#L32) | [제거](https://github.com/Homebrew/brew/blob/893c4f5394e7b09e074132cfc639bcab40ef9402/Library/Homebrew/shims/super/cc#L244) |
| Fedora Rawhide | [4.0.4](https://bodhi.fedoraproject.org/updates/FEDORA-2026-bab3a6a147) | [9.2.2](https://bodhi.fedoraproject.org/updates/FEDORA-2026-9742f1eb75) | [`yes`](https://src.fedoraproject.org/rpms/valkey/blob/b29f661ea470e9deb4a1ffc5a13d30112ce49f29/f/valkey.spec#_242) | [유지](https://kojipkgs.fedoraproject.org/packages/valkey/9.2.2/1.fc46/data/logs/x86_64/build.log) |
| Fedora 45 | [4.0.4](https://bodhi.fedoraproject.org/updates/FEDORA-2026-61d65ce769) | [9.1.4](https://bodhi.fedoraproject.org/updates/FEDORA-2026-c313fda799) | [`yes`](https://src.fedoraproject.org/rpms/valkey/blob/44b863bbe7e16ae9ed00bbdf3fe61bc4ea893aa7/f/valkey.spec#_232) | [유지](https://kojipkgs.fedoraproject.org/packages/valkey/9.1.4/1.fc45/data/logs/x86_64/build.log) |
| Ubuntu 26.10 | [4.0.3](https://launchpad.net/ubuntu/stonking/+source/openssl) | [9.1.2](https://launchpad.net/ubuntu/stonking/+source/valkey) | `yes` | [유지](https://launchpad.net/ubuntu/+source/valkey/9.1.2-0ubuntu1/+build/33564290) |
| Ubuntu 26.04 LTS | [3.5.5](https://launchpad.net/ubuntu/resolute/+source/openssl) | [9.0.6](https://launchpad.net/ubuntu/resolute/+source/valkey) | `yes` | [유지](https://launchpad.net/ubuntu/+source/valkey/9.0.6-0ubuntu0.1/+build/33918838) |
| Debian unstable | [3.6.5](https://packages.debian.org/sid/openssl) | [9.2.2](https://packages.debian.org/sid/valkey-server) | [`yes`](https://sources.debian.org/src/valkey/9.2.2-1/debian/rules/#L6) | [유지](https://buildd.debian.org/status/fetch.php?pkg=valkey&arch=amd64&ver=9.2.2-1&stamp=1796833468&raw=0) |
| Debian 13 | [3.5.10](https://packages.debian.org/trixie/openssl) | [8.1.1](https://packages.debian.org/trixie/valkey-server) | [`yes`](https://sources.debian.org/src/valkey/8.1.1%2Bdfsg1-3%2Bdeb13u3/debian/rules/#L6) | 유지 |
| Alpine 3.24 | [3.5.10](https://pkgs.alpinelinux.org/package/v3.24/main/x86_64/openssl) | [9.0.8](https://pkgs.alpinelinux.org/package/v3.24/main/x86_64/valkey) | [`module`](https://gitlab.alpinelinux.org/alpine/aports/-/blob/b3cc0517b0ac0720095ebbb2231f1317d853ddba/main/valkey/APKBUILD#L94) | [유지](https://build.alpinelinux.org/buildlogs/build-3-24-x86_64/main/valkey/valkey-9.0.8-r0.log) |
| NixOS 26.11 | [3.5.9](https://github.com/NixOS/nixpkgs/blob/58ac2f0e900fb9d4929b18f4e4c5864aeabeb978/pkgs/development/libraries/openssl/default.nix#L417) | [9.2.0](https://github.com/NixOS/nixpkgs/blob/58ac2f0e900fb9d4929b18f4e4c5864aeabeb978/pkgs/by-name/va/valkey/package.nix#L27) | [`yes`](https://github.com/NixOS/nixpkgs/blob/58ac2f0e900fb9d4929b18f4e4c5864aeabeb978/pkgs/by-name/va/valkey/package.nix#L60) | [유지](https://cache.nixos.org/log/nb555nkqsp7f3z8b5n3r0djd92jvpgan-valkey-9.2.0.drv) |

Ubuntu의 `BUILD_TLS` 값과 플래그는 연결된 페이지의 빌드 로그에서 확인했다. Debian 13은 해당 버전의 공개 빌드 로그를 찾지 못해, 공식 소스 패키지를 Debian 13 컨테이너에서 직접 빌드해 확인했다.

배포판이 배포하는 패키지와 별개로, 수정 직전 커밋과 수정 커밋이 각 환경에서 빌드되는지도 직접 확인했다. 2026년 12월 17일에 Docker Hub의 이미지로 컨테이너를 만들고, 각 환경의 패키지 관리자로 OpenSSL과 컴파일러를 설치했다.

컨테이너는 호스트의 커널을 함께 쓰므로 각 배포판을 실제로 설치한 환경과 완전히 같지는 않다. 다만 이 오류는 컴파일할 때 OpenSSL 헤더와 컴파일러에 따라 결정되고, Arch Linux에서는 호스트와 컨테이너의 결과가 같았다. 따라서 패키지 버전이 같으면 결과도 같을 것으로 가정하고 컨테이너에서 테스트를 진행하겠다.

빌드는 커밋마다 GCC와 Clang으로 다음과 같이 했다.

```bash
git checkout -q 8e0a08f74f2e40126df999502824b6254f7037cd
git clean -fdxq
make -j8 BUILD_TLS=yes CC=gcc
git clean -fdxq
make -j8 BUILD_TLS=yes CC=clang
```

Homebrew에서는 OpenSSL이 시스템 경로에 설치되지 않으므로 `make`에 `OPENSSL_PREFIX`로 설치 위치를 함께 지정했다.

빌드 결과는 다음과 같다.

| 배포판 | OpenSSL | 수정 직전, GCC | 수정 직전, Clang | 수정 커밋, GCC | 수정 커밋, Clang |
|---|---|---|---|---|---|
| Arch Linux | **4.1.1** | 실패(오류 2개) | 실패(오류 3개) | 성공 | 성공 |
| Homebrew | **4.1.1** | 실패(오류 3개) | 실패(오류 3개) | 성공 | 성공 |
| Fedora Rawhide | **4.0.4** | 성공 | 실패(오류 1개) | 성공 | 성공 |
| Fedora 45 | **4.0.4** | 성공 | 실패(오류 1개) | 성공 | 성공 |
| Ubuntu 26.10 | **4.0.3** | 성공 | 실패(오류 1개) | 성공 | 성공 |
| Ubuntu 26.04 LTS | 3.5.5 | 성공 | 성공 | 성공 | 성공 |
| Debian unstable | 3.6.5 | 성공 | 성공 | 성공 | 성공 |
| Debian 13 | 3.5.10 | 성공 | 성공 | 성공 | 성공 |
| Alpine 3.24 | 3.5.10 | 성공 | 성공 | 성공 | 성공 |
| openSUSE Tumbleweed | 3.5.3 | 성공 | 성공 | 성공 | 성공 |
| nixpkgs(`openssl_3_5`) | 3.5.9 | 성공 | 성공 | 성공 | 성공 |
| nixpkgs(`openssl_4_1`) | **4.1.1** | 실패(오류 2개) | 실패(오류 3개) | 성공 | 성공 |

두 함수 중 OpenSSL 4.0에서 deprecated된 것은 `X509_STORE_get0_objects()`뿐이므로 4.0에서는 Clang만 오류를 1개 내고, 4.1에서는 GCC와 Clang이 모두 실패한다. Homebrew에서 GCC의 오류가 3개인 것은 OpenSSL 헤더의 위치를 `-I`로 지정했기 때문이다. OpenSSL 3.x에서는 수정 전에도 빌드된다. 수정 커밋은 확인한 모든 환경에서 빌드에 성공했다.

빌드에 쓴 OpenSSL과 컴파일러의 패키지 버전은 다음과 같다. Homebrew 행의 GCC는 이미지에 들어 있는 Ubuntu 22.04의 패키지이다.

| 배포판 | 배포판 버전 | OpenSSL | GCC | Clang |
|---|---|---|---|---|
| Arch Linux | 20261213.0.638843 | 4.1.1-1 | 16.2.1+r23+gd564253eb6c8-1 | 23.1.7-1 |
| Homebrew | 7.0.21 | 4.1.1 | 11.4.0-1ubuntu1~22.04.2 | 23.1.7_1 |
| Fedora Rawhide | 46 | 4.0.4-1.fc46 | 16.2.1-5.fc46 | 23.1.7-1.fc46 |
| Fedora 45 | 45 | 4.0.4-1.fc45 | 16.2.1-3.fc45 | 23.1.6-1.fc45 |
| Ubuntu 26.10 | 26.10 | 4.0.3-1ubuntu1 | 15.3.0-4ubuntu1 | 22.1.8-1ubuntu1 |
| Ubuntu 26.04 LTS | 26.04.1 | 3.5.5-1ubuntu3.8 | 15.2.0-16ubuntu1 | 21.1.8-6ubuntu1 |
| Debian unstable | forky/sid | 3.6.5-2 | 16.2.0-9 | 23.1.7-1+b1 |
| Debian 13 | 13.8 | 3.5.10-1~deb13u1 | 14.2.0-19 | 19.1.7-3+b1 |
| Alpine 3.24 | 3.24.4 | 3.5.10-r0 | 15.2.0-r5 | 22.1.3-r2 |
| openSUSE Tumbleweed | 20261215 | 3.5.3-11.2 | 16.2.1+git9901-1.2 | 23.1.7-1.1 |
| nixpkgs(`openssl_3_5`) | 26.11pre | 3.5.9 | 16.2.0 | 21.1.8 |
| nixpkgs(`openssl_4_1`) | 26.11pre | 4.1.1 | 16.2.0 | 21.1.8 |

조사한 배포판 중 OpenSSL 4.1을 쓰는 곳은 모두 플래그를 제거해 문제를 피한다. Arch Linux는 빌드하기 전에 `sed`로 valkey의 Makefile에서 이 플래그를 지운다([`PKGBUILD:72`](https://gitlab.archlinux.org/archlinux/packaging/packages/valkey/-/blob/fbe9bf6ca5215a27ca76ea63acc03d03bed26f45/PKGBUILD#L72))[^6]. Homebrew는 valkey에만 따로 조치하지 않는다. 패키지를 빌드할 때 기본으로 쓰는 컴파일러 래퍼가 `-W`로 시작하는 옵션을 대부분 걸러 내면서 이 플래그도 함께 사라진다([`Library/Homebrew/shims/super/cc:244`](https://github.com/Homebrew/brew/blob/893c4f5394e7b09e074132cfc639bcab40ef9402/Library/Homebrew/shims/super/cc#L244))[^7].

OpenSSL 4.0을 쓰는 Fedora와 Ubuntu 26.10은 플래그를 유지하고도 빌드에 성공했다. 두 배포판의 valkey 버전에서 오류를 내는 함수는 `ASN1_STRING_length()`뿐인데, 이 함수는 4.1에서야 deprecated됐기 때문이다. Fedora는 한동안 OpenSSL 4용 패치를 따로 적용하다가, 같은 내용이 valkey에 반영되자 [패치를 제거했다](https://src.fedoraproject.org/rpms/valkey/c/8087d28f4f43f58f5d5299d547cc20cb97584dc2)[^8]. 이때 반영된 [#4016](https://github.com/valkey-io/valkey/pull/4016)은 OpenSSL 4.0에서 deprecated된 다른 함수를 먼저 정리한 PR이다[^9].

나머지 배포판은 아직 OpenSSL 3.x를 쓰므로 이 문제가 생기지 않는다. 다만 nixpkgs에서는 OpenSSL을 3.5에서 4.1로 올리는 [PR](https://github.com/NixOS/nixpkgs/pull/600497)이 진행 중이다[^10]. 공교롭게도 이 PR에서 내 PR이 인용됐다. 한 컨트리뷰터가 valkey의 빌드 실패를 알리면서 해결 방법 중 하나로 내 PR을 [언급했고](https://github.com/NixOS/nixpkgs/pull/600497#issuecomment-7621078225), 이후 내 커밋을 패치로 가져와 적용하는 [커밋](https://github.com/NixOS/nixpkgs/commit/6d8ea32a41fb7d0888b44145ada8121a22f7e086)도 이 PR에 추가됐다[^10].

![nixpkgs의 OpenSSL 4.1 전환 PR에서 PR #5740을 언급한 기록](./nixpkgs-mention.png)

패치 커밋의 변경 내용에서도 `fetchpatch`가 내려받는 주소에 내 커밋의 해시가 들어 있다.

![nixpkgs의 valkey 패키지에 내 커밋을 패치로 추가한 변경 내용](./nixpkgs-patch.png)

첫 기여가 다른 프로젝트에서 바로 참고 자료로 쓰이는 것을 보니 신기하고 재미있었다.

## 소스 코드 수정

수정의 핵심은 OpenSSL 버전에 따라 호출할 함수를 컴파일할 때 고르는 것이다. 두 함수가 deprecated된 버전과 대체 함수가 추가된 버전은 다음과 같다.

| 기존 함수 | deprecated된 버전 | 대체 함수 | 추가된 버전 |
|---|---|---|---|
| `X509_STORE_get0_objects()` | 4.0.0(2026-04-14) | `X509_STORE_get1_objects()` | 3.3.0(2024-04-09) |
| `ASN1_STRING_length()` | 4.1.0(2026-10-23) | `ASN1_STRING_get_length()` | 4.1.0(2026-10-23) |

분기 조건에는 `OPENSSL_VERSION_NUMBER`를 쓴다. 이 매크로는 `4.1.0` 같은 버전을 정수 하나로 나타낸 값이다. OpenSSL 헤더는 이 매크로를 다음과 같이 정의한다([`include/openssl/opensslv.h.in:114`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/include/openssl/opensslv.h.in#L114))[^4].

<!-- source-ref project="OpenSSL" repo="https://github.com/openssl/openssl" path="include/openssl/opensslv.h.in" version="4.1.1" commit="e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39" start="113" -->
```c
/* Synthesize OPENSSL_VERSION_NUMBER with the layout 0xMNN00PP0L */
# define OPENSSL_VERSION_NUMBER          \
    ( (OPENSSL_VERSION_MAJOR<<28)        \
      |(OPENSSL_VERSION_MINOR<<20)       \
      |(OPENSSL_VERSION_PATCH<<4)        \
      |0x0L )
```

주석의 `0xMNN00PP0L`은 이 값을 16진수로 쓴 형식이다. 공식 매뉴얼의 설명에 따르면 `M`은 major, `NN`은 minor, `PP`는 patch 버전이다([`doc/man3/OpenSSL_version.pod:82`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/doc/man3/OpenSSL_version.pod?plain=1#L82))[^4]. 나머지 자리는 0이고, 끝의 `L`은 값의 일부가 아니라 `long` 타입의 상수라는 표시이다.

정의를 보면 세 버전 번호를 정해진 자리로 왼쪽 시프트(`<<`)한 다음 OR 연산(`|`)으로 합친다. 16진수 한 자리는 4비트이므로, 28비트를 시프트하면 일곱 자리, 20비트는 다섯 자리, 4비트는 한 자리만큼 왼쪽으로 옮겨진다. 버전별로 계산하면 다음과 같다.

| 버전 | `major << 28` | `minor << 20` | `patch << 4` | 합친 값 |
|---|---|---|---|---|
| 4.0.0 | `0x40000000` | `0x00000000` | `0x00000000` | `0x40000000L` |
| 4.0.4 | `0x40000000` | `0x00000000` | `0x00000040` | `0x40000040L` |
| 4.1.0 | `0x40000000` | `0x00100000` | `0x00000000` | `0x40100000L` |
| 4.1.1 | `0x40000000` | `0x00100000` | `0x00000010` | `0x40100010L` |

major가 가장 높은 자리에 있고 그 아래로 minor와 patch가 놓이므로, 정수의 크기를 비교하면 버전의 순서를 비교한 것과 같다. 예를 들어 4.0.4의 값 `0x40000040L`은 `0x40000000L`보다 크고 `0x40100000L`보다 작다. 그래서 `OPENSSL_VERSION_NUMBER >= 0x40000000L`은 4.0.0 이상에서, `OPENSSL_VERSION_NUMBER >= 0x40100000L`은 4.1.0 이상에서 참이 된다. 이 조건은 전처리기가 계산하므로 선택되지 않은 쪽의 코드는 아예 컴파일되지 않는다.

두 함수가 deprecated된 버전이 다르므로 분기의 경계도 다르다. 다이어그램 1과 같이 4.0.x에서는 인증서 목록을 얻는 함수만 바뀌고, 4.1부터는 두 함수가 모두 바뀐다.

```canvas
{
  "id": "openssl-version-branches",
  "label": "OpenSSL 버전에 따라 컴파일되는 함수. areAllCaCertsValid()는 4.0 미만에서 X509_STORE_get0_objects()를, 4.0 이상에서 X509_STORE_get1_objects()를 호출한다. asn1StringLength()는 4.1 미만에서 ASN1_STRING_length()를, 4.1 이상에서 ASN1_STRING_get_length()를 호출한다",
  "items": [
    {"text": "4.0 미만", "x": 115, "y": 0, "anchor": "middle"},
    {"text": "4.0.x", "x": 345, "y": 0, "anchor": "middle"},
    {"text": "4.1 이상", "x": 575, "y": 0, "anchor": "middle"},
    {"text": "0x40000000L", "x": 230, "y": 42, "anchor": "middle", "role": "note"},
    {"text": "0x40100000L", "x": 460, "y": 42, "anchor": "middle", "role": "note"},
    {"line": [[230, 60], "ca|1.top"], "dash": true},
    {"line": [[460, 60], [460, 126]], "dash": true},
    {"text": "areAllCaCertsValid()", "x": 0, "y": 98, "role": "note"},
    {"row": "ca", "x": 0, "y": 126, "h": 72, "cells": [
      {"w": 230, "label": ["X509_STORE_", "get0_objects()"]},
      {"w": 460, "label": "X509_STORE_get1_objects()", "fill": "blue"}
    ]},
    {"line": [[230, 198], [230, 284]], "dash": true},
    {"line": [[460, 198], "len|1.top"], "dash": true},
    {"text": "asn1StringLength()", "x": 0, "y": 256, "role": "note"},
    {"row": "len", "x": 0, "y": 284, "h": 72, "cells": [
      {"w": 460, "label": "ASN1_STRING_length()"},
      {"w": 230, "label": ["ASN1_STRING_", "get_length()"], "fill": "blue"}
    ]}
  ]
}
```

### X509_STORE_get0_objects()

`X509_STORE_get0_objects()`는 인증서 저장소인 `X509_STORE`에 들어 있는 인증서와 CRL(Certificate Revocation List)을 `X509_OBJECT`의 목록으로 반환하는 함수이며, OpenSSL 4.0.0에서 deprecated됐다([`include/openssl/x509_vfy.h.in:429`](https://github.com/openssl/openssl/blob/11b7b6ea3b65a584e1d31408ed1bdb139465cffd/include/openssl/x509_vfy.h.in#L429))[^11]. CRL은 개인 키 유출 같은 이유로 유효 기간이 끝나기 전에 폐기된 인증서의 일련번호를 모은 목록이다. 인증 기관(CA)이나 CRL 발급자가 서명해 주기적으로 발급하며, 인증서를 검증하는 쪽은 이 목록을 보고 폐기된 인증서를 걸러 낸다([RFC 5280 3.3절](https://www.rfc-editor.org/rfc/rfc5280.html#section-3.3))[^12].

`X509_STORE_get0_objects()`는 저장소가 내부에서 쓰는 `X509_OBJECT` 목록의 포인터를 그대로 반환한다. 그래서 여러 스레드가 저장소를 공유하면 호출하기 전에 `X509_STORE_lock()`으로 잠가야 한다([`doc/man3/X509_STORE_get0_param.pod:32`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/doc/man3/X509_STORE_get0_param.pod?plain=1#L32))[^4].

대체 함수 `X509_STORE_get1_objects()`는 이 문제를 피하려고 3.3.0에 추가됐다([`CHANGES.md:4158`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/CHANGES.md?plain=1#L4158))[^4]. 새 함수는 `X509_OBJECT` 목록의 스냅샷, 즉 호출한 시점에 저장소에 들어 있던 인증서와 CRL을 담은 목록을 새로 만들어 반환하고, 호출한 쪽이 새로 만든 목록을 해제해야 한다([`doc/man3/X509_STORE_get0_param.pod:27`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/doc/man3/X509_STORE_get0_param.pod?plain=1#L27))[^4].

valkey에서는 CA 인증서가 모두 유효한지 검사하는 `areAllCaCertsValid()`가 이 함수를 호출한다. 다음은 내 커밋에서 이 함수를 수정한 부분이다. `-`로 시작하는 줄은 삭제한 코드이고, `+`로 시작하는 줄은 추가한 코드이다.

<!-- source-ref repo="https://github.com/valkey-io/valkey" path="src/tls.c" commit="aee49d498e9d3048c79cb708db00f364ce27b89e" lang="c" -->
```diff
@@ -587,17 +587,27 @@ static bool loadCaCertDir(SSL_CTX *ctx, const char *ca_cert_dir) {
 static bool areAllCaCertsValid(SSL_CTX *ctx) {
     X509_STORE *store = SSL_CTX_get_cert_store(ctx);
     if (!store) return false;
+#if OPENSSL_VERSION_NUMBER >= 0x40000000L
+    /* X509_STORE_get0_objects() is deprecated in OpenSSL 4.0. */
+    STACK_OF(X509_OBJECT) *objs = X509_STORE_get1_objects(store);
+#else
     STACK_OF(X509_OBJECT) *objs = X509_STORE_get0_objects(store);
+#endif
     if (!objs) return false;
+    bool valid = true;
     for (int i = 0; i < sk_X509_OBJECT_num(objs); i++) {
         X509_OBJECT *obj = sk_X509_OBJECT_value(objs, i);
         int type = X509_OBJECT_get_type(obj);
         if (type == X509_LU_X509) {
             X509 *ca_cert = X509_OBJECT_get0_X509(obj);
             if (ca_cert && !isCertValid(ca_cert)) {
-                return false;
+                valid = false;
+                break;
             }
         }
     }
-    return true;
+#if OPENSSL_VERSION_NUMBER >= 0x40000000L
+    sk_X509_OBJECT_pop_free(objs, X509_OBJECT_free);
+#endif
+    return valid;
 }
```

함수 이름만 바꾸면 메모리가 누수된다. 기존 코드는 유효하지 않은 인증서를 찾으면 반복문 안에서 바로 `false`를 반환했다. 새 함수를 쓸 때는 반환하기 전에 목록을 해제해야 하므로, 결과를 `valid`에 저장하고 `break`로 빠져나와 한곳에서 해제하도록 바꿨다. 대체 함수는 3.3.0부터 쓸 수 있지만, 4.0 미만에서는 기존 동작이 달라지지 않도록 원래 함수를 그대로 호출한다.

다이어그램 2는 두 함수가 반환한 포인터를 `objs`에 저장했을 때의 메모리이다. 화살표는 참조 관계를 나타내며, 화살표가 시작하는 쪽이 끝나는 쪽을 참조한다.

```canvas
{
  "id": "x509-store-objects-ownership",
  "label": "두 함수가 반환한 목록의 메모리. X509_STORE_get0_objects()가 반환한 objs는 X509_STORE가 소유한 목록을 참조한다. 목록에는 data[0]부터 data[num - 1]까지의 포인터 배열이 있고, 각 원소는 X509_OBJECT를, X509_OBJECT는 X509 인증서를 참조한다. X509_STORE_get1_objects()는 배열과 X509_OBJECT를 새로 할당하며, 새 X509_OBJECT도 같은 X509 인증서를 참조한다. 새로 할당한 배열과 X509_OBJECT는 호출한 쪽이 sk_X509_OBJECT_pop_free()로 해제한다",
  "items": [
    {"text": "objs = X509_STORE_get0_objects(store)", "x": 0, "y": 0},
    {"text": "X509_STORE가 해제", "x": 693, "y": 0, "anchor": "end", "role": "note"},
    {"box": "p0", "x": 0, "y": 26, "w": 116, "h": 40, "label": "objs"},
    {"row": "own", "x": 190, "y": 26, "h": 40, "cells": [{"w": 135, "label": "data[0]", "id": "own0"}, {"w": 135, "label": "data[1]", "id": "own1"}, {"w": 75, "label": "...", "id": "own2"}, {"w": 158, "label": "data[num - 1]", "id": "own3"}]},
    {"box": "oa0", "x": 194.5, "y": 106, "w": 126, "h": 44, "label": "X509_OBJECT"},
    {"box": "oa1", "x": 329.5, "y": 106, "w": 126, "h": 44, "label": "X509_OBJECT"},
    {"box": "oa3", "x": 551.0, "y": 106, "w": 126, "h": 44, "label": "X509_OBJECT"},
    {"text": "인증서", "x": 0, "y": 202},
    {"text": "두 목록이 공유", "x": 0, "y": 228, "role": "note"},
    {"box": "ca0", "x": 207.5, "y": 190, "w": 100, "h": 44, "label": "X509"},
    {"box": "ca1", "x": 342.5, "y": 190, "w": 100, "h": 44, "label": "X509"},
    {"box": "ca3", "x": 564.0, "y": 190, "w": 100, "h": 44, "label": "X509"},
    {"box": "ob0", "x": 194.5, "y": 274, "w": 126, "h": 44, "label": "X509_OBJECT", "fill": "blue"},
    {"box": "ob1", "x": 329.5, "y": 274, "w": 126, "h": 44, "label": "X509_OBJECT", "fill": "blue"},
    {"box": "ob3", "x": 551.0, "y": 274, "w": 126, "h": 44, "label": "X509_OBJECT", "fill": "blue"},
    {"text": "...", "x": 497.5, "y": 128, "anchor": "middle"},
    {"text": "...", "x": 497.5, "y": 212, "anchor": "middle"},
    {"text": "...", "x": 497.5, "y": 296, "anchor": "middle"},
    {"row": "snap", "x": 190, "y": 358, "h": 40, "cells": [{"w": 135, "label": "data[0]", "id": "snap0", "fill": "blue"}, {"w": 135, "label": "data[1]", "id": "snap1", "fill": "blue"}, {"w": 75, "label": "...", "id": "snap2", "fill": "blue"}, {"w": 158, "label": "data[num - 1]", "id": "snap3", "fill": "blue"}]},
    {"box": "p1", "x": 0, "y": 358, "w": 116, "h": 40, "label": "objs"},
    {"text": "objs = X509_STORE_get1_objects(store)", "x": 0, "y": 424},
    {"text": "호출한 쪽이 해제", "x": 693, "y": 424, "anchor": "end", "role": "note"},
    {"arrow": ["p0.right", "own.left"]},
    {"arrow": ["p1.right", "snap.left"], "tone": "blue"},
    {"arrow": ["own0.bottom", "oa0.top"]},
    {"arrow": ["oa0.bottom", "ca0.top"]},
    {"arrow": ["snap0.top", "ob0.bottom"], "tone": "blue"},
    {"arrow": ["ob0.top", "ca0.bottom"], "tone": "blue"},
    {"arrow": ["own1.bottom", "oa1.top"]},
    {"arrow": ["oa1.bottom", "ca1.top"]},
    {"arrow": ["snap1.top", "ob1.bottom"], "tone": "blue"},
    {"arrow": ["ob1.top", "ca1.bottom"], "tone": "blue"},
    {"arrow": ["own3.bottom", "oa3.top"]},
    {"arrow": ["oa3.bottom", "ca3.top"]},
    {"arrow": ["snap3.top", "ob3.bottom"], "tone": "blue"},
    {"arrow": ["ob3.top", "ca3.bottom"], "tone": "blue"}
  ]
}
```

`objs`가 참조하는 목록에는 `X509_OBJECT`를 가리키는 포인터의 배열 `data`와 원소의 개수 `num`이 들어 있다([`crypto/stack/stack.c:28`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/crypto/stack/stack.c#L28), `struct stack_st`)[^4]. 그래서 `sk_X509_OBJECT_value(objs, i)`로 `data[0]`부터 `data[num - 1]`까지 하나씩 꺼낼 수 있다.

`X509_OBJECT`는 저장소에 들어 있는 항목 하나를 나타내는 구조체이다. 항목이 인증서이면 `X509_OBJECT`에는 인증서를 가리키는 포인터가 들어 있다([`include/crypto/x509.h:308`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/include/crypto/x509.h#L308), `struct x509_object_st`)[^4]. 그 포인터가 가리키는 `X509`는 인증서 하나의 내용을 담은 구조체이다. 전역 객체가 아니라 인증서마다 따로 할당되는 객체이며, 자신을 쓰는 곳의 수를 참조 횟수로 센다.

새 함수를 쓸 때 해제할 범위는 다이어그램 2의 파란색 부분이다. `X509_STORE_get1_objects()`는 목록을 새로 만들고, 그 안에 넣을 `X509_OBJECT`를 다음 함수로 하나씩 복제한다([`crypto/x509/x509_lu.c:732`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/crypto/x509/x509_lu.c#L732), `x509_object_dup()`)[^4].

<!-- source-ref project="OpenSSL" repo="https://github.com/openssl/openssl" path="crypto/x509/x509_lu.c" version="4.1.1" commit="e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39" start="732" -->
```c
static X509_OBJECT *x509_object_dup(const X509_OBJECT *obj)
{
    X509_OBJECT *ret = X509_OBJECT_new();
    if (ret == NULL)
        return NULL;

    ret->type = obj->type;
    ret->data = obj->data;

    if (!X509_OBJECT_up_ref_count(ret)) {
        OPENSSL_free(ret);
        return NULL;
    }

    return ret;
}
```

`X509_OBJECT_new()`로 새 `X509_OBJECT`를 할당하지만, `ret->data = obj->data`에서 복사하는 것은 인증서의 내용이 아니라 인증서를 가리키는 포인터이다. 그래서 새 `X509_OBJECT`도 원래와 같은 `X509`를 가리킨다. 그다음 `X509_OBJECT_up_ref_count()`가 `X509_up_ref()`를 호출해 이 `X509`의 참조 횟수를 1 늘린다([`crypto/x509/x509_lu.c:605`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/crypto/x509/x509_lu.c#L605))[^4].

해제할 때는 반대 순서로 진행된다. `sk_X509_OBJECT_pop_free()`는 목록에 든 `X509_OBJECT`마다 `X509_OBJECT_free()`를 호출하고, 마지막에 목록 자체를 해제한다([`crypto/stack/stack.c:479`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/crypto/stack/stack.c#L479), `OPENSSL_sk_pop_free()`)[^4]. `X509_OBJECT_free()`는 다음 함수를 호출한 뒤 `X509_OBJECT`의 메모리를 해제한다([`crypto/x509/x509_lu.c:679`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/crypto/x509/x509_lu.c#L679))[^4].

<!-- source-ref project="OpenSSL" repo="https://github.com/openssl/openssl" path="crypto/x509/x509_lu.c" version="4.1.1" commit="e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39" start="641" -->
```c
static void x509_object_free_internal(X509_OBJECT *a)
{
    if (a == NULL)
        return;
    switch (a->type) {
    case X509_LU_NONE:
        break;
    case X509_LU_X509:
        X509_free(a->data.x509);
        break;
    case X509_LU_CRL:
        X509_CRL_free(a->data.crl);
        break;
    }
}
```

여기서 호출하는 `X509_free()`는 참조 횟수를 1 줄이고, 0이 됐을 때만 `X509`를 실제로 해제한다. `X509_STORE`의 목록이 같은 인증서를 계속 참조하고 있으므로 참조 횟수는 0이 되지 않는다. 따라서 새로 할당한 목록을 해제해도 `X509_STORE`가 쓰는 인증서는 그대로 남는다.

### ASN1_STRING_length()

`ASN1_STRING_length()`는 ASN.1 문자열의 길이를 반환하는 함수이며, OpenSSL 4.1.0에서 deprecated됐다([`include/openssl/asn1.h.in:546`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/include/openssl/asn1.h.in#L546))[^4]. 대체 함수 `ASN1_STRING_get_length()`도 같은 4.1.0에 추가됐다([`CHANGES.md:618`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/CHANGES.md?plain=1#L618))[^4]. 반환형이 `int`에서 `size_t`로 바뀌었고, 길이가 음수처럼 `size_t`로 나타낼 수 없는 값이면 0을 반환한다([`doc/man3/ASN1_STRING_length.pod:65`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/doc/man3/ASN1_STRING_length.pod?plain=1#L65))[^4].

valkey에서는 인증서의 subject 필드를 읽는 `getCertSubjectFieldByName()`과 SAN URI로 사용자를 찾는 `getValidUserFromCertSanUri()`가 이 함수를 호출했다. 두 곳에 같은 분기를 넣는 대신 `asn1StringLength()`라는 작은 함수를 만들어 함께 쓰게 했다.

<!-- source-ref repo="https://github.com/valkey-io/valkey" path="src/tls.c" commit="aee49d498e9d3048c79cb708db00f364ce27b89e" lang="c" -->
```diff
@@ -1475,6 +1485,21 @@ static void updateSSLState(connection *conn_) {
     updatePendingData(conn);
 }
 
+/* Return the length in bytes of the content of s, or 0 if it has none.
+ *
+ * ASN1_STRING_length() is deprecated in OpenSSL 4.1 in favor of
+ * ASN1_STRING_get_length(), which returns a size_t and reports a length
+ * that does not fit (a negative one) as 0. Older versions only have the
+ * int variant, so a negative length is mapped to 0 the same way. */
+static size_t asn1StringLength(const ASN1_STRING *s) {
+#if OPENSSL_VERSION_NUMBER >= 0x40100000L
+    return ASN1_STRING_get_length(s);
+#else
+    int len = ASN1_STRING_length(s);
+    return len > 0 ? (size_t)len : 0;
+#endif
+}
+
 /* Return the named field of cert's subject, or NULL if it is absent or empty.
  * Caller frees.
  *
@@ -1513,8 +1538,8 @@ static sds getCertSubjectFieldByName(X509 *cert, const char *field) {
     if (!data) return NULL;
 
     const unsigned char *str = ASN1_STRING_get0_data(data);
-    int str_len = ASN1_STRING_length(data);
-    if (!str || str_len <= 0) return NULL;
+    size_t str_len = asn1StringLength(data);
+    if (!str || str_len == 0) return NULL;
 
     return sdsnewlen(str, str_len);
 }
@@ -1537,9 +1562,9 @@ static user *getValidUserFromCertSanUri(X509 *cert, sds *cert_username) {
         if (name->type == GEN_URI) {
             ASN1_STRING *uri_asn1 = name->d.uniformResourceIdentifier;
             const unsigned char *uri_data = ASN1_STRING_get0_data(uri_asn1);
-            int uri_len = ASN1_STRING_length(uri_asn1);
+            size_t uri_len = asn1StringLength(uri_asn1);
 
-            if (!uri_data || uri_len <= 0 || memchr(uri_data, '\0', uri_len)) {
+            if (!uri_data || uri_len == 0 || memchr(uri_data, '\0', uri_len)) {
                 serverLog(LL_DEBUG, "TLS: Invalid or malformed SAN URI in certificate");
                 continue;
             }
```

#### int에서 size_t로의 변환

이 수정에서는 길이의 타입이 부호 있는 `int`에서 부호 없는 `size_t`로 바뀌므로, 부호와 변환을 주의해서 다뤄야 한다. x86-64와 arm64 리눅스는 `int`가 32비트이고 `long`과 포인터가 64비트인 LP64 데이터 모델을 쓴다. 이 환경에서 `size_t`는 `unsigned long`이므로 64비트이다. C 표준은 정수 타입 사이의 변환을 다음과 같이 정한다([C11 6.3.1.3절](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf#page=69))[^13].

> When a value with integer type is converted to another integer type other than _Bool, if the value can be represented by the new type, it is unchanged.
>
> Otherwise, if the new type is unsigned, the value is converted by repeatedly adding or subtracting one more than the maximum value that can be represented in the new type until the value is in the range of the new type.

새 타입으로 나타낼 수 있는 값은 그대로 유지한다. 나타낼 수 없는 값을 부호 없는 타입으로 변환하면, 그 타입의 최댓값에 1을 더한 수를 반복해서 더하거나 빼서 범위 안의 값으로 만든다. 따라서 음수를 `size_t`로 변환하는 것은 오버플로나 정의되지 않은 동작이 아니라 결과가 정해진 변환이다. LP64에서 `int` 값을 검사 없이 `size_t`로 변환하면 어떻게 되는지 다음 코드로 확인했다.

```c
#include <stddef.h>
#include <stdio.h>

int main(void)
{
    const int lengths[] = { 5, 0, -1 };

    printf("sizeof(int) = %zu, sizeof(size_t) = %zu\n", sizeof(int), sizeof(size_t));

    for (size_t i = 0; i < sizeof(lengths) / sizeof(lengths[0]); ++i) {
        size_t converted = (size_t)lengths[i];
        const char *is_zero = (converted == 0) ? "true" : "false";

        printf("int %2d -> size_t %zu, (%zu == 0) ? %s\n",
               lengths[i], converted, converted, is_zero);
    }

    return 0;
}
```

```bash
gcc -std=gnu11 -Wall -Wextra convert.c -o convert
./convert
```

x86-64 Arch Linux에서 실행한 출력은 다음과 같다. GCC 16.2.1 대신 Clang 23.1.7로 컴파일해도 출력은 같다.

```text
sizeof(int) = 4, sizeof(size_t) = 8
int  5 -> size_t 5, (5 == 0) ? false
int  0 -> size_t 0, (0 == 0) ? true
int -1 -> size_t 18446744073709551615, (18446744073709551615 == 0) ? false
```

`== 0` 검사의 결과로 정리하면 다음과 같다.

| `int` 값 | `size_t`로 변환한 값 | `== 0` 검사 |
|---|---|---|
| 5 | 5 | 통과 |
| 0 | 0 | 걸러짐 |
| -1 | 18446744073709551615(`SIZE_MAX`) | 통과 |

#### 음수 길이 처리

수정 전의 코드는 `int`로 `<= 0`을 검사했으므로 음수도 걸러 냈다. 따라서 타입을 바꾸면서 이 동작을 잃지 않아야 한다. 검사 없이 변환하면 음수가 큰 양수로 바뀌어 검사를 통과한다. 그러면 버퍼의 실제 크기보다 훨씬 큰 값이 길이로 쓰인다. 이 길이는 인용 6의 1544번째 줄에서 `sdsnewlen()`이 할당하고 복사할 크기로, 1567번째 줄에서 `memchr()`가 읽을 범위로 전달된다.

`asn1StringLength()`는 어느 버전에서든 이런 값이 나오지 않게 한다. 4.1 이상에서 호출하는 `ASN1_STRING_get_length()`는 반환형이 `size_t`이므로 항상 0 이상을 반환하며, 저장된 길이가 음수이면 0을 반환한다[^4].

<!-- source-ref project="OpenSSL" repo="https://github.com/openssl/openssl" path="crypto/asn1/asn1_lib.c" version="4.1.1" commit="e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39" start="636" -->
```c
size_t ASN1_STRING_get_length(const ASN1_STRING *x)
{
    return x->length >= 0 ? (size_t)x->length : 0U;
}
```

4.1 미만에서 호출하는 `ASN1_STRING_length()`는 `int`를 반환하므로 `len`이 음수일 수 있다. 그래서 인용 6의 1499번째 줄 `return len > 0 ? (size_t)len : 0;`은 값이 아직 `int`일 때 부호를 먼저 검사해, 양수만 `size_t`로 변환하고 음수이면 0을 반환한다. `int`의 양수는 모두 `size_t`로 나타낼 수 있으므로 변환해도 값이 달라지지 않는다. 결과적으로 두 경로는 같은 길이에 같은 값을 반환한다.

#### 호출하는 쪽의 변수와 검사

호출하는 쪽의 변수도 반환형에 맞춰 `int`에서 `size_t`로 바꿨다. `size_t` 값을 `int`에 저장할 때 `INT_MAX`보다 큰 값은 나타낼 수 없고, 이때의 결과는 구현이 정한다. 다만 OpenSSL 4.1.1은 길이를 다음과 같이 `int`로 저장하므로 실제로 이런 값이 나오지는 않는다[^4].

<!-- source-ref project="OpenSSL" repo="https://github.com/openssl/openssl" path="include/crypto/asn1.h" version="4.1.1" commit="e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39" start="42" -->
```c
struct asn1_string_st {
    int length;
    int type;
    unsigned char *data OPENSSL_NONSTRING;
    /*
     * The value of the following field depends on the type being held.  It
     * is mostly being used for BIT_STRING so if the input data has a
     * non-zero 'unused bits' value, it will be handled correctly
     */
    long flags;
};
```

그래도 타입을 맞추면 OpenSSL의 내부 구현에 기대지 않아도 된다.

검사는 `str_len <= 0`에서 `str_len == 0`으로 바꿨다. `size_t`는 음수가 될 수 없어서 `<= 0`이 참이 되는 값은 0뿐이므로 두 검사의 결과는 같다. `== 0`으로 쓰면 걸러 내는 값이 0뿐이라는 점이 코드에 그대로 드러난다. 음수는 `asn1StringLength()`에서 이미 0이 되므로, 어느 버전으로 빌드하든 비어 있거나 길이가 음수인 문자열은 이전처럼 걸러진다.

#### 문자열 복사와 해제

이렇게 구한 길이는 인증서의 문자열을 valkey의 문자열 타입인 `sds`로 복사할 때 쓴다. 예를 들어 인증서의 CN(Common Name)으로 사용자를 찾는 코드는 다음과 같이 복사한 문자열을 `cn`으로 받는다[^2].

<!-- source-ref repo="https://github.com/valkey-io/valkey" path="src/tls.c" commit="aee49d498e9d3048c79cb708db00f364ce27b89e" start="1618" -->
```c
        sds cn = getCertSubjectFieldByName(cert, "CN");
        if (!cn) {
            serverLog(LL_DEBUG, "TLS: Failed to extract CN in certificate subject");
            break;
        }
```

다이어그램 3은 CN이 `alice`인 인증서를 예로 든 것이다. 위쪽 글자에서 아래쪽 글자로 내려가는 화살표는 바이트의 복사를 나타내고, 나머지 화살표는 앞에서와 같이 참조 관계를 나타낸다. 빨간색 X 표시가 있는 점선 화살표는 복사되지 않는다는 뜻이다. `str`은 `ASN1_STRING_get0_data()`가 반환한 포인터이고, `cn`은 위의 코드에서 복사한 문자열을 받는 포인터이다. 파란색은 valkey가 새로 할당한 메모리이다.

```canvas
{
  "id": "asn1-string-to-sds",
  "label": "CN이 alice인 인증서에서 ASN1_STRING의 data와 valkey의 포인터 변수 str은 OpenSSL이 소유한 5바이트의 첫 글자를 참조한다. 이 5바이트 뒤의 NUL은 있다는 보장이 없어 점선 상자로 그렸고, 복사되지 않으므로 화살표에 X 표시를 했다. sdsnewlen()은 a, l, i, c, e 다섯 바이트를 새로 할당한 sds의 같은 순서 자리에 하나씩 복사하고 끝에 NUL을 넣는다. 포인터 변수 cn은 sds의 헤더 다음에 있는 첫 글자를 참조하며, valkey가 sdsfree()로 해제한다",
  "items": [
    {"box": "str", "x": 256.0, "y": -96, "w": 124, "h": 44, "label": "str"},
    {"text": "ASN1_STRING", "x": 75, "y": -20, "anchor": "middle"},
    {"column": "asn1", "x": 0, "y": 0, "w": 150, "cells": [{"h": 44, "label": "data", "id": "data"}, {"h": 44, "label": "type"}, {"h": 44, "label": "length = 5"}]},
    {"row": "buf", "x": 290, "y": 0, "h": 44, "cells": [{"w": 56, "label": "a", "id": "b0"}, {"w": 56, "label": "l", "id": "b1"}, {"w": 56, "label": "i", "id": "b2"}, {"w": 56, "label": "c", "id": "b3"}, {"w": 56, "label": "e", "id": "b4"}, {"w": 56, "label": "\\0", "line": "dashed", "id": "b5"}]},
    {"text": ["OpenSSL이 소유", "valkey는 읽기만 함", "항상 \\0이 있는 것은 아님"], "x": 646, "y": 22, "role": "note"},
    {"text": ["sdsnewlen()이", "str_len(5)만큼 복사"], "x": 646, "y": 100, "role": "note"},
    {"row": "sds", "x": 186, "y": 156, "h": 44, "cells": [{"w": 104, "label": "header", "fill": "blue"}, {"w": 56, "label": "a", "id": "s0", "fill": "blue"}, {"w": 56, "label": "l", "id": "s1", "fill": "blue"}, {"w": 56, "label": "i", "id": "s2", "fill": "blue"}, {"w": 56, "label": "c", "id": "s3", "fill": "blue"}, {"w": 56, "label": "e", "id": "s4", "fill": "blue"}, {"w": 56, "label": "\\0", "fill": "blue", "id": "s5"}]},
    {"text": ["valkey가 할당", "sdsfree()로 해제"], "x": 646, "y": 178, "role": "note"},
    {"box": "cn", "x": 256.0, "y": 252, "w": 124, "h": 44, "label": "cn"},
    {"arrow": ["str.bottom", "b0.top"]},
    {"arrow": ["data.right", "buf.left"]},
    {"arrow": ["cn.top", "s0.bottom"], "tone": "blue"},
    {"arrow": ["b0.bottom", "s0.top"]},
    {"arrow": ["b1.bottom", "s1.top"]},
    {"arrow": ["b2.bottom", "s2.top"]},
    {"arrow": ["b3.bottom", "s3.top"]},
    {"arrow": ["b4.bottom", "s4.top"]},
    {"arrow": ["b5.bottom", "s5.top"], "dash": true},
    {"line": [[589.0, 91], [607.0, 109]], "tone": "red", "weight": "marker"},
    {"line": [[607.0, 91], [589.0, 109]], "tone": "red", "weight": "marker"}
  ]
}
```

`str`은 OpenSSL이 소유한 메모리를 가리키므로 valkey가 해제하면 안 된다. `getCertSubjectFieldByName()`은 인용 6의 1544번째 줄과 같이 `sdsnewlen()`으로 `str_len`바이트를 새 메모리에 복사해 반환하고, 이 `sds`는 valkey가 다 쓴 뒤 `sdsfree()`로 해제한다. `sdsnewlen()`은 다음 함수를 호출해 헤더와 문자열, 끝의 NUL까지 담을 메모리를 할당한다[^2].

<!-- source-ref repo="https://github.com/valkey-io/valkey" path="src/sds.c" commit="aee49d498e9d3048c79cb708db00f364ce27b89e" start="91" -->
```c
sds _sdsnewlen(const void *init, size_t initlen, int trymalloc) {
    void *sh;
    char type = sdsReqType(initlen);
    /* Empty strings are usually created in order to append. Use type 8
     * since type 5 is not good at this. */
    if (type == SDS_TYPE_5 && initlen == 0) type = SDS_TYPE_8;
    int hdrlen = sdsHdrSize(type);
    size_t bufsize;

    if (trymalloc) {
        if (initlen + hdrlen + 1 <= initlen) return NULL; /* Don't assert size_t overflow */
        sh = s_trymalloc_usable(hdrlen + initlen + 1, &bufsize);
    } else {
        assert(initlen + hdrlen + 1 > initlen); /* Catch size_t overflow */
        sh = s_malloc_usable(hdrlen + initlen + 1, &bufsize);
    }
    if (sh == NULL) return NULL;

    adjustTypeIfNeeded(&type, &hdrlen, bufsize);
    return sdswrite(sh, bufsize, type, init, initlen);
}
```

할당한 메모리를 채우는 `sdswrite()`는 `memcpy()`로 문자열을 복사한 다음 끝에 `\0`을 넣는다[^2].

<!-- source-ref repo="https://github.com/valkey-io/valkey" path="src/sds.c" commit="aee49d498e9d3048c79cb708db00f364ce27b89e" start="163" -->
```c
    if (init == SDS_NOINIT)
        init = NULL;
    else if (!init)
        memset(s, 0, initlen);
    if (initlen && init) memcpy(s, init, initlen);
    s[initlen] = '\0';
    return s;
```

원본 문자열의 끝에는 NUL이 있다는 보장이 없어서 다이어그램 3에서 점선 상자로 나타냈다. OpenSSL의 변경 기록에도 이 점이 적혀 있다([`CHANGES.md:623`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/CHANGES.md?plain=1#L623))[^4].

> `ASN1_STRING_get0_data()` may return data not followed by an out-of-`ASN1_STRING_get_length()` bounds NUL byte (whose presence has never been guaranteed there by API contract) in more cases than it used to before.

`sdsnewlen()`은 원본의 NUL을 찾지 않고 `str_len`만큼만 복사하므로 길이를 정확히 구해야 한다. deprecated된 것은 길이를 구하는 함수뿐이므로, 이 문자열을 `sds`로 복사하고 해제하는 코드는 바꿀 필요가 없었다.

### 백포팅 현황

2026년 12월 17일 기준으로 이 수정은 `unstable` 브랜치에만 있고 정식 릴리스에는 아직 포함되지 않았다. 다만 백포팅 대상으로 지정되어, [PR 페이지](https://github.com/valkey-io/valkey/pull/5740)의 프로젝트 보드에 valkey 9.0, 9.1, 9.2가 모두 “To be backported” 상태로 표시되어 있다[^1]. 세 버전에서 백포팅이 필요한 부분은 `ASN1_STRING_length()` 수정이다. `X509_STORE_get0_objects()`를 호출하는 코드는 현재 세 버전의 브랜치에 없다.

## 앞으로의 계획

우선은 valkey의 소스 코드를 계속 분석하면서 PR도 꾸준히 시도할 생각이다. 리눅스 생태계의 다른 오픈소스 중에서는 systemd, NetworkManager, nginx, HAProxy 등에도 관심이 많다. U-Boot, OpenSBI, NCCL 같은 프로젝트에도 기여해 보고 싶다. 다만 이런 프로젝트는 정도의 차이는 있어도 실제 디바이스가 없으면 코드를 상상(?)으로 읽거나 QEMU 같은 에뮬레이터에 의존해야 해서 고민이다.

리눅스 커널의 dma 서브시스템과 Intel ice NIC 디바이스 드라이버의 소스 코드를 공부하면서도 같은 고민을 한다. 특정 API 함수의 사용법을 기계적으로 가져다 쓰는 일은 AI 에이전트에게 시키면 3분이면 끝난다. 정말 배우는 것이 있는 부분은 멀티코어 환경의 cache coherency나 memory ordering처럼 미묘한 시간차로 동작이 달라질 수 있는 문제를 직접 테스트하며 시행착오를 겪는 과정이라고 생각한다. 그런데 이런 실습을 할 환경을 어떻게 구축할지가 고민이다.

물론 하드웨어 없이 기여하시는 분들도 있다. 하지만 나는 가능하면 코어 로직을 수정하는 데 관심이 있고, 하드웨어와 깊이 얽힌 코드에 기여하려고 할 때마다 이 문제가 발목을 잡는다. 아마 이것이 유저모드 쪽 오픈소스로 방향이 기우는 이유인 것 같기도 하다.

## References

[^1]: Yugeun Song, “[Fix TLS build with OpenSSL 4.0 and 4.1 deprecations](https://github.com/valkey-io/valkey/pull/5740),” valkey-io/valkey PR #5740, 2026.
[^2]: Valkey, [commit `aee49d498e9d3048c79cb708db00f364ce27b89e`](https://github.com/valkey-io/valkey/tree/aee49d498e9d3048c79cb708db00f364ce27b89e), 2026.
[^3]: OpenSSL Library, “[Release Strategy](https://openssl-library.org/policies/releasestrat/index.html),” 2026년 12월 17일 열람.
[^4]: OpenSSL, [OpenSSL 4.1.1 commit `e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39`](https://github.com/openssl/openssl/tree/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39), 2026.
[^5]: Madelyn Olson, “[\[9.2\] Revert fail-fast TLS certificate checks (#2999, #3522)](https://github.com/valkey-io/valkey/pull/5550),” valkey-io/valkey PR #5550, 2026.
[^6]: Arch Linux, [valkey 9.2.2-1 패키지 commit `fbe9bf6ca5215a27ca76ea63acc03d03bed26f45`](https://gitlab.archlinux.org/archlinux/packaging/packages/valkey/-/tree/fbe9bf6ca5215a27ca76ea63acc03d03bed26f45), 2026.
[^7]: Homebrew, [brew commit `893c4f5394e7b09e074132cfc639bcab40ef9402`](https://github.com/Homebrew/brew/tree/893c4f5394e7b09e074132cfc639bcab40ef9402), 2026.
[^8]: Remi Collet, “[drop OpenSSL 4 patch merged upstream](https://src.fedoraproject.org/rpms/valkey/c/8087d28f4f43f58f5d5299d547cc20cb97584dc2),” Fedora valkey 패키지 commit `8087d28f4f43f58f5d5299d547cc20cb97584dc2`, 2026.
[^9]: pkhartsk, “[Fix build warnings with OpenSSL 4.0](https://github.com/valkey-io/valkey/pull/4016),” valkey-io/valkey PR #4016, 2026.
[^10]: whispers, “[openssl: 3.5 -> 4.1](https://github.com/NixOS/nixpkgs/pull/600497),” NixOS/nixpkgs PR #600497, 2026.
[^11]: OpenSSL, [OpenSSL 4.0.0 commit `11b7b6ea3b65a584e1d31408ed1bdb139465cffd`](https://github.com/openssl/openssl/tree/11b7b6ea3b65a584e1d31408ed1bdb139465cffd), 2026.
[^12]: D. Cooper, S. Santesson, S. Farrell, S. Boeyen, R. Housley, and W. Polk, “[Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile](https://www.rfc-editor.org/rfc/rfc5280),” RFC 5280, 2008.
[^13]: ISO/IEC JTC 1/SC 22/WG 14, “[Programming Languages — C](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf),” N1570, Committee Draft, 2011.
