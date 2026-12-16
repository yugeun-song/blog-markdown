# valkey에 인생 첫 오픈소스 컨트리뷰션을 하다

이전부터 C/C++나 Rust로 작성된 대형 오픈소스에 실질적인 기여를 하고 싶었다. 가장 먼저 생각한 것은 리눅스 커널의 net이나 dma 같은 메인 서브시스템이었는데, 어쩌다 보니 Redis에서 fork된 인메모리 데이터베이스인 valkey의 소스 코드를 수정해 첫 기여를 했다.

Redis는 이전부터 알고 있었다. Nginx나 Redis의 코드를 한 줄씩 분석해 보고 싶다는 생각도 있었지만 매번 중도에 포기했다. 주변 분들의 말씀을 들어 보면 2026년 12월 기준으로 아직은 Redis의 점유율이 확실히 높은 것 같다. 그럼에도 valkey를 고른 이유는 몇 가지가 있다.

1. C 기반 리눅스 시스템 프로그래밍에 관심이 많다.
2. 멀티스레드 기반 네트워크와 I/O 이벤트 처리 기법에 관심이 있다.
3. 그동안 공부한 것을 유의미한 결과물로 만들어 보고 싶었다.
4. Redis에 오픈소스 라이선스와 관련된 이슈가 있었다.

C 코드를 수정하는 데서 그치지 않고 Git과 GitHub에서 PR이 처리되는 과정을 알 수 있어서 재미있었다. 리뷰와 머지를 맡은 메인테이너분들과 시차가 꽤 있어서 반강제로 아침형 인간이 된 것도 재미있는 경험이었다.

## 기여 내역

기여한 PR은 [valkey-io/valkey#5740, “Fix TLS build with OpenSSL 4.0 and 4.1 deprecations”](https://github.com/valkey-io/valkey/pull/5740)이다[^1]. OpenSSL 4.0과 4.1에서 deprecated된 함수 때문에 valkey의 TLS 빌드가 실패하는 문제를 고쳤다. 한국 시각으로 2026년 12월 4일에 PR을 열었고, 12월 8일에 승인을 받아 12월 12일에 머지됐다.

![PR #5740이 unstable 브랜치에 머지된 화면](./pr-merged.png)

변경 내용은 커밋 [`aee49d498e9d3048c79cb708db00f364ce27b89e`](https://github.com/valkey-io/valkey/commit/aee49d498e9d3048c79cb708db00f364ce27b89e)로 `unstable` 브랜치에 들어갔다[^2]. `src/tls.c` 파일 하나에 31줄을 추가하고 6줄을 삭제한 작은 수정이다. 전체 커밋 중에 내 커밋이 가장 상단에 있다는게 인상적이었다.

![unstable 브랜치의 커밋 목록 맨 위에 올라온 커밋](./commit-list.png)

## 빌드가 깨진 이유

2026년 12월 기준으로 OpenSSL의 최신 LTS는 3.5이다([OpenSSL Release Strategy](https://openssl-library.org/policies/releasestrat/index.html))[^3]. 나는 Arch Linux에 Hyprland 환경을 구축해 쓰고 있어서, 데비안이나 우분투 계열 배포판을 쓰는 일반적인 리눅스 데스크톱 사용자와는 패키지 버전과 옵션이 꽤 다르다. Arch Linux의 OpenSSL은 LTS가 아닌 4.1.1이다.

그래서 이 버그는 운 좋게 걸린 것에 가깝다. valkey를 공부하려고 CLI 스크립트의 옵션을 살펴보고 빌드도 해 보았는데 빌드가 깨졌다. 원인은 최신 OpenSSL과 `-Werror=deprecated-declarations` 플래그의 조합이었다. OpenSSL은 deprecated된 함수의 선언에 컴파일러의 `deprecated` 속성을 붙이고([`include/openssl/macros.h:59`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/include/openssl/macros.h#L59), `OSSL_DEPRECATED_FOR`)[^4], valkey의 Makefile은 이 속성 때문에 나오는 경고를 오류로 바꾼다([`src/Makefile:50`](https://github.com/valkey-io/valkey/blob/aee49d498e9d3048c79cb708db00f364ce27b89e/src/Makefile#L50), `WARN`)[^2]. 함수가 제거된 것은 아니므로 이 플래그가 없으면 경고만 나오고 빌드는 된다.

글을 쓰면서 Arch Linux 컨테이너에서 같은 문제를 다시 재현했다. 수정 직전 커밋을 Clang으로 빌드하면 다음 오류가 나온다. 출력에서 `tls.c`의 오류와 `make`의 종료 메시지만 추렸다.

```bash
make BUILD_TLS=yes CC=clang
```

```text
tls.c:590:35: error: 'X509_STORE_get0_objects' is deprecated: Since OpenSSL 4.0; use X509_STORE_get1_objects() [-Werror,-Wdeprecated-declarations]
tls.c:1516:19: error: 'ASN1_STRING_length' is deprecated: Since OpenSSL 4.1; use ASN1_STRING_get_length() [-Werror,-Wdeprecated-declarations]
tls.c:1540:27: error: 'ASN1_STRING_length' is deprecated: Since OpenSSL 4.1; use ASN1_STRING_get_length() [-Werror,-Wdeprecated-declarations]
3 errors generated.
make[1]: *** [Makefile:834: tls.o] Error 1
make: *** [Makefile:6: all] Error 2
```

OpenSSL 4.1.1에서 GCC 16.2.1과 Clang 23.1.7로 빌드한 결과는 다음과 같다.

| valkey | GCC | Clang |
|---|---|---|
| 9.2.2 릴리스 | 실패(오류 2개) | 실패(오류 2개) |
| 수정 직전 커밋 | 실패(오류 2개) | 실패(오류 3개) |
| 수정 커밋 `aee49d498e9d3048c79cb708db00f364ce27b89e` | 성공 | 성공 |

수정 직전 커밋에서 GCC는 `X509_STORE_get0_objects()`를 보고하지 않았다. 같은 헤더를 시스템 경로가 아닌 디렉터리에 복사하고 `-I`로 지정하면 GCC도 세 오류를 모두 보고한다. 9.2.2에서 두 컴파일러의 오류가 모두 2개인 것은 이 버전에 `X509_STORE_get0_objects()`를 호출하는 코드가 없기 때문이다. 이 코드는 9.2.0 릴리스에 포함됐다가 9.2.1에서 [되돌려졌고](https://github.com/valkey-io/valkey/pull/5550), `unstable` 브랜치에는 그대로 남아 있었다[^5].

## 배포판별 현황과 대응

2026년 12월 16일에 x86-64 패키지를 기준으로 조사한 현황은 다음과 같다. OpenSSL과 valkey 열의 버전은 각 배포판의 패키지 정보로, TLS 열의 `BUILD_TLS` 값은 빌드 스크립트로 연결된다. 마지막 열은 배포판이 valkey를 빌드할 때 `-Werror=deprecated-declarations`를 그대로 두는지를 나타낸다.

| 배포판 | OpenSSL | valkey | TLS | 플래그 |
|---|---|---|---|---|
| Arch Linux | [4.1.1](https://archlinux.org/packages/core/x86_64/openssl/) | [9.2.2](https://archlinux.org/packages/extra/x86_64/valkey/) | [`yes`](https://gitlab.archlinux.org/archlinux/packaging/packages/valkey/-/blob/fbe9bf6ca5215a27ca76ea63acc03d03bed26f45/PKGBUILD#L79) | [제거](https://gitlab.archlinux.org/archlinux/packaging/packages/valkey/-/blob/fbe9bf6ca5215a27ca76ea63acc03d03bed26f45/PKGBUILD#L72) |
| Homebrew | [4.1.1](https://formulae.brew.sh/formula/openssl@4) | [9.2.2](https://formulae.brew.sh/formula/valkey) | [`yes`](https://github.com/Homebrew/homebrew-core/blob/343e8e224cc5a5d46bcea47ab0f5fb21d3db66d7/Formula/v/valkey.rb#L32) | [제거](https://github.com/Homebrew/brew/blob/893c4f5394e7b09e074132cfc639bcab40ef9402/Library/Homebrew/shims/super/cc#L244) |
| Fedora Rawhide | [4.0.4](https://bodhi.fedoraproject.org/updates/FEDORA-2026-bab3a6a147) | [9.2.2](https://bodhi.fedoraproject.org/updates/FEDORA-2026-9742f1eb75) | [`yes`](https://src.fedoraproject.org/rpms/valkey/blob/b29f661ea470e9deb4a1ffc5a13d30112ce49f29/f/valkey.spec) | [유지](https://kojipkgs.fedoraproject.org/packages/valkey/9.2.2/1.fc46/data/logs/x86_64/build.log) |
| Fedora 45 | [4.0.4](https://bodhi.fedoraproject.org/updates/FEDORA-2026-61d65ce769) | [9.1.4](https://bodhi.fedoraproject.org/updates/FEDORA-2026-c313fda799) | [`yes`](https://src.fedoraproject.org/rpms/valkey/blob/44b863bbe7e16ae9ed00bbdf3fe61bc4ea893aa7/f/valkey.spec) | [유지](https://kojipkgs.fedoraproject.org/packages/valkey/9.1.4/1.fc45/data/logs/x86_64/build.log) |
| Ubuntu 26.10 | [4.0.3](https://launchpad.net/ubuntu/stonking/+source/openssl) | [9.1.2](https://launchpad.net/ubuntu/stonking/+source/valkey) | `yes` | [유지](https://launchpad.net/ubuntu/+source/valkey/9.1.2-0ubuntu1/+build/33564290) |
| Ubuntu 26.04 LTS | [3.5.5](https://launchpad.net/ubuntu/resolute/+source/openssl) | [9.0.6](https://launchpad.net/ubuntu/resolute/+source/valkey) | `yes` | [유지](https://launchpad.net/ubuntu/+source/valkey/9.0.6-0ubuntu0.1/+build/33918838) |
| Debian unstable | [3.6.5](https://packages.debian.org/sid/openssl) | [9.2.2](https://packages.debian.org/sid/valkey-server) | [`yes`](https://sources.debian.org/src/valkey/9.2.2-1/debian/rules/) | [유지](https://buildd.debian.org/status/fetch.php?pkg=valkey&arch=amd64&ver=9.2.2-1&stamp=1796833468&raw=0) |
| Debian 13 | [3.5.10](https://packages.debian.org/trixie/openssl) | [8.1.1](https://packages.debian.org/trixie/valkey-server) | [`yes`](https://sources.debian.org/src/valkey/8.1.1%2Bdfsg1-3%2Bdeb13u3/debian/rules/) | 유지 |
| Alpine 3.24 | [3.5.10](https://pkgs.alpinelinux.org/package/v3.24/main/x86_64/openssl) | [9.0.8](https://pkgs.alpinelinux.org/package/v3.24/main/x86_64/valkey) | [`module`](https://gitlab.alpinelinux.org/alpine/aports/-/blob/b3cc0517b0ac0720095ebbb2231f1317d853ddba/main/valkey/APKBUILD#L94) | [유지](https://build.alpinelinux.org/buildlogs/build-3-24-x86_64/main/valkey/valkey-9.0.8-r0.log) |
| NixOS 26.11 | [3.5.9](https://github.com/NixOS/nixpkgs/blob/58ac2f0e900fb9d4929b18f4e4c5864aeabeb978/pkgs/development/libraries/openssl/default.nix#L417) | [9.2.0](https://github.com/NixOS/nixpkgs/blob/58ac2f0e900fb9d4929b18f4e4c5864aeabeb978/pkgs/by-name/va/valkey/package.nix#L27) | [`yes`](https://github.com/NixOS/nixpkgs/blob/58ac2f0e900fb9d4929b18f4e4c5864aeabeb978/pkgs/by-name/va/valkey/package.nix#L60) | [유지](https://cache.nixos.org/log/nb555nkqsp7f3z8b5n3r0djd92jvpgan-valkey-9.2.0.drv) |

Ubuntu의 `BUILD_TLS` 값과 플래그는 연결된 페이지의 빌드 로그에서 확인했다. Debian 13은 해당 버전의 공개 빌드 로그를 찾지 못해, 공식 소스 패키지를 Debian 13 컨테이너에서 직접 빌드해 확인했다.

조사한 배포판 중 OpenSSL 4.1을 쓰는 곳은 모두 플래그를 제거해 문제를 피한다. Arch Linux는 빌드하기 전에 `sed`로 valkey의 Makefile에서 이 플래그를 지운다([`PKGBUILD:72`](https://gitlab.archlinux.org/archlinux/packaging/packages/valkey/-/blob/fbe9bf6ca5215a27ca76ea63acc03d03bed26f45/PKGBUILD#L72))[^6]. Homebrew는 valkey에만 따로 조치하지 않는다. 패키지를 빌드할 때 기본으로 쓰는 컴파일러 래퍼가 `-W`로 시작하는 옵션을 대부분 걸러 내면서 이 플래그도 함께 사라진다([`Library/Homebrew/shims/super/cc:244`](https://github.com/Homebrew/brew/blob/893c4f5394e7b09e074132cfc639bcab40ef9402/Library/Homebrew/shims/super/cc#L244))[^7].

OpenSSL 4.0을 쓰는 Fedora와 Ubuntu 26.10은 플래그를 유지하고도 빌드에 성공했다. 두 배포판의 valkey 버전에서 오류를 내는 함수는 `ASN1_STRING_length()`뿐인데, 이 함수는 4.1에서야 deprecated됐기 때문이다. Fedora는 한동안 OpenSSL 4용 패치를 따로 적용하다가, 같은 내용이 valkey에 반영되자 [패치를 제거했다](https://src.fedoraproject.org/rpms/valkey/c/8087d28f4f43f58f5d5299d547cc20cb97584dc2)[^8]. 이때 반영된 [#4016](https://github.com/valkey-io/valkey/pull/4016)은 OpenSSL 4.0에서 deprecated된 다른 함수를 먼저 정리한 PR이다[^9].

나머지 배포판은 아직 OpenSSL 3.x를 쓰므로 이 문제가 생기지 않는다. 다만 nixpkgs에서는 OpenSSL을 3.5에서 4.1로 올리는 [PR](https://github.com/NixOS/nixpkgs/pull/600497)이 진행 중이다[^10]. 공교롭게도 이 PR에서 내 PR이 인용됐다. 한 참여자가 valkey의 빌드 실패를 알리면서 해결 방법 중 하나로 내 PR을 [언급했고](https://github.com/NixOS/nixpkgs/pull/600497#issuecomment-7621078225), 이후 내 커밋을 패치로 가져와 적용하는 [커밋](https://github.com/NixOS/nixpkgs/commit/6d8ea32a41fb7d0888b44145ada8121a22f7e086)도 이 PR에 추가됐다[^10].

![nixpkgs의 OpenSSL 4.1 전환 PR에서 PR #5740을 언급한 기록](./nixpkgs-mention.png)

첫 기여가 다른 프로젝트에서 바로 참고 자료로 쓰이는 것을 보니 신기하고 재미있었다.

## 소스 코드 수정

수정의 핵심은 OpenSSL 버전에 따라 호출할 함수를 컴파일할 때 고르는 것이다. 두 함수가 deprecated된 버전과 대체 함수가 추가된 버전은 다음과 같다.

| 기존 함수 | deprecated된 버전 | 대체 함수 | 추가된 버전 |
|---|---|---|---|
| `X509_STORE_get0_objects()` | 4.0.0(2026-04-14) | `X509_STORE_get1_objects()` | 3.3.0(2024-04-09) |
| `ASN1_STRING_length()` | 4.1.0(2026-10-23) | `ASN1_STRING_get_length()` | 4.1.0(2026-10-23) |

분기 조건에는 `OPENSSL_VERSION_NUMBER`를 쓴다. 이 매크로는 버전을 `0xMNN00PP0L` 형식으로 나타내므로([`include/openssl/opensslv.h.in:113`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/include/openssl/opensslv.h.in#L113))[^4], 4.0.0은 `0x40000000L`이고 4.1.0은 `0x40100000L`이다. 두 함수가 deprecated된 버전이 다르므로 분기의 경계도 다르다. 다이어그램 1과 같이 4.0.x에서는 인증서 목록을 얻는 함수만 바뀌고, 4.1부터는 두 함수가 모두 바뀐다.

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

`X509_STORE_get0_objects()`는 인증서 저장소인 `X509_STORE`에 들어 있는 객체의 목록을 반환하는 함수이며, OpenSSL 4.0.0에서 deprecated됐다([`include/openssl/x509_vfy.h.in:429`](https://github.com/openssl/openssl/blob/11b7b6ea3b65a584e1d31408ed1bdb139465cffd/include/openssl/x509_vfy.h.in#L429))[^11]. 이 함수는 저장소 내부의 목록을 가리키는 포인터를 그대로 반환한다. 그래서 여러 스레드가 저장소를 공유하면 호출하기 전에 `X509_STORE_lock()`으로 잠가야 한다([`doc/man3/X509_STORE_get0_param.pod:32`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/doc/man3/X509_STORE_get0_param.pod?plain=1#L32))[^4]. 대체 함수 `X509_STORE_get1_objects()`는 이 문제를 피하려고 3.3.0에 추가됐다([`CHANGES.md:4158`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/CHANGES.md?plain=1#L4158))[^4]. 새 함수는 목록의 스냅샷을 반환하고, 호출한 쪽이 이 스냅샷을 해제해야 한다.

valkey에서는 CA 인증서가 모두 유효한지 검사하는 `areAllCaCertsValid()`가 이 함수를 호출한다.

<!-- source-ref repo="https://github.com/valkey-io/valkey" path="src/tls.c" commit="aee49d498e9d3048c79cb708db00f364ce27b89e" start="587" -->
```c
static bool areAllCaCertsValid(SSL_CTX *ctx) {
    X509_STORE *store = SSL_CTX_get_cert_store(ctx);
    if (!store) return false;
#if OPENSSL_VERSION_NUMBER >= 0x40000000L
    /* X509_STORE_get0_objects() is deprecated in OpenSSL 4.0. */
    STACK_OF(X509_OBJECT) *objs = X509_STORE_get1_objects(store);
#else
    STACK_OF(X509_OBJECT) *objs = X509_STORE_get0_objects(store);
#endif
    if (!objs) return false;
    bool valid = true;
    for (int i = 0; i < sk_X509_OBJECT_num(objs); i++) {
        X509_OBJECT *obj = sk_X509_OBJECT_value(objs, i);
        int type = X509_OBJECT_get_type(obj);
        if (type == X509_LU_X509) {
            X509 *ca_cert = X509_OBJECT_get0_X509(obj);
            if (ca_cert && !isCertValid(ca_cert)) {
                valid = false;
                break;
            }
        }
    }
#if OPENSSL_VERSION_NUMBER >= 0x40000000L
    sk_X509_OBJECT_pop_free(objs, X509_OBJECT_free);
#endif
    return valid;
}
```

함수 이름만 바꾸면 메모리가 누수된다. 기존 코드는 유효하지 않은 인증서를 찾으면 반복문 안에서 바로 `false`를 반환했다. 새 함수를 쓸 때는 반환하기 전에 목록을 해제해야 하므로, 결과를 `valid`에 저장하고 `break`로 빠져나와 한곳에서 해제하도록 바꿨다. 대체 함수는 3.3.0부터 쓸 수 있지만, 4.0 미만에서는 기존 동작이 달라지지 않도록 원래 함수를 그대로 호출한다.

새 함수를 쓸 때 해제할 범위는 다이어그램 2의 파란색 부분이다. `X509_STORE_get1_objects()`는 목록과 그 안의 `X509_OBJECT`를 새로 할당한다. 인증서인 `X509`는 복사하지 않고 참조 횟수만 늘려 공유한다([`crypto/x509/x509_lu.c:732`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/crypto/x509/x509_lu.c#L732), `x509_object_dup()`)[^4]. `sk_X509_OBJECT_pop_free()`는 스냅샷의 목록과 `X509_OBJECT`를 해제하면서 늘렸던 참조 횟수를 다시 줄인다. 따라서 `X509_STORE`가 쓰는 인증서는 그대로 남는다.

```canvas
{
  "id": "x509-store-objects-ownership",
  "label": "X509_STORE_get0_objects()는 X509_STORE가 소유한 목록을 그대로 가리킨다. X509_STORE_get1_objects()는 목록과 X509_OBJECT를 새로 할당한 스냅샷을 반환하며, 두 목록의 X509_OBJECT는 같은 X509 인증서를 가리킨다. 스냅샷은 호출한 쪽이 sk_X509_OBJECT_pop_free()로 해제한다",
  "items": [
    {"text": "X509_STORE_get0_objects()", "x": 110, "y": 0, "anchor": "middle"},
    {"arrow": [[110, 18], "own.top"]},
    {"column": "own", "x": 0, "y": 76, "w": 220, "cells": [
      {"h": 72, "label": "X509_OBJECT", "id": "own0"},
      {"h": 72, "label": "X509_OBJECT", "id": "own1"}
    ]},
    {"text": "X509_STORE의 목록", "x": 110, "y": 250, "anchor": "middle"},
    {"text": "X509_STORE가 해제", "x": 110, "y": 278, "anchor": "middle", "role": "note"},
    {"box": "ca0", "x": 290, "y": 88, "w": 110, "h": 48, "label": "X509"},
    {"box": "ca1", "x": 290, "y": 160, "w": 110, "h": 48, "label": "X509"},
    {"text": "공유하는 인증서", "x": 345, "y": 250, "anchor": "middle"},
    {"text": "참조 횟수로 관리", "x": 345, "y": 278, "anchor": "middle", "role": "note"},
    {"text": "X509_STORE_get1_objects()", "x": 580, "y": 0, "anchor": "middle"},
    {"arrow": [[580, 18], "snap.top"], "tone": "blue"},
    {"column": "snap", "x": 470, "y": 76, "w": 220, "cells": [
      {"h": 72, "label": "X509_OBJECT", "id": "snap0", "fill": "blue"},
      {"h": 72, "label": "X509_OBJECT", "id": "snap1", "fill": "blue"}
    ]},
    {"text": "스냅샷", "x": 580, "y": 250, "anchor": "middle"},
    {"text": "호출한 쪽이 해제", "x": 580, "y": 278, "anchor": "middle", "role": "note"},
    {"arrow": ["own0.right", "ca0.left"]},
    {"arrow": ["own1.right", "ca1.left"]},
    {"arrow": ["snap0.left", "ca0.right"], "tone": "blue"},
    {"arrow": ["snap1.left", "ca1.right"], "tone": "blue"}
  ]
}
```

### ASN1_STRING_length()

`ASN1_STRING_length()`는 ASN.1 문자열의 길이를 반환하는 함수이며, OpenSSL 4.1.0에서 deprecated됐다([`include/openssl/asn1.h.in:546`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/include/openssl/asn1.h.in#L546))[^4]. 대체 함수 `ASN1_STRING_get_length()`도 같은 4.1.0에 추가됐다([`CHANGES.md:618`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/CHANGES.md?plain=1#L618))[^4]. 반환형이 `int`에서 `size_t`로 바뀌었고, 길이가 음수처럼 `size_t`로 나타낼 수 없는 값이면 0을 반환한다([`doc/man3/ASN1_STRING_length.pod:65`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/doc/man3/ASN1_STRING_length.pod?plain=1#L65))[^4].

valkey에서는 인증서의 subject 필드를 읽는 `getCertSubjectFieldByName()`과 SAN URI로 사용자를 찾는 `getValidUserFromCertSanUri()`가 이 함수를 호출했다. 두 곳에 같은 분기를 넣는 대신 `asn1StringLength()`라는 작은 함수를 만들어 함께 쓰게 했다.

<!-- source-ref repo="https://github.com/valkey-io/valkey" path="src/tls.c" commit="aee49d498e9d3048c79cb708db00f364ce27b89e" start="1488" -->
```c
/* Return the length in bytes of the content of s, or 0 if it has none.
 *
 * ASN1_STRING_length() is deprecated in OpenSSL 4.1 in favor of
 * ASN1_STRING_get_length(), which returns a size_t and reports a length
 * that does not fit (a negative one) as 0. Older versions only have the
 * int variant, so a negative length is mapped to 0 the same way. */
static size_t asn1StringLength(const ASN1_STRING *s) {
#if OPENSSL_VERSION_NUMBER >= 0x40100000L
    return ASN1_STRING_get_length(s);
#else
    int len = ASN1_STRING_length(s);
    return len > 0 ? (size_t)len : 0;
#endif
}
```

4.1 미만에서는 `int`로 받은 음수 길이를 0으로 바꿔 새 함수와 같은 결과를 낸다. 호출하는 쪽의 검사도 `str_len <= 0`에서 `str_len == 0`으로 바꿨다. 그래서 어느 버전으로 빌드하든 비어 있거나 길이가 잘못된 문자열은 이전처럼 걸러진다.

이렇게 구한 길이는 인증서의 문자열을 valkey의 문자열 타입인 `sds`로 복사할 때 쓴다. 다이어그램 3은 CN이 `alice`인 인증서를 예로 든 것이다. `ASN1_STRING_get0_data()`가 반환하는 포인터는 OpenSSL이 소유한 메모리를 가리키므로 valkey가 해제하면 안 된다. `getCertSubjectFieldByName()`은 `sdsnewlen()`으로 `str_len`바이트를 새 메모리에 복사해 반환하고([`src/tls.c:1544`](https://github.com/valkey-io/valkey/blob/aee49d498e9d3048c79cb708db00f364ce27b89e/src/tls.c#L1544))[^2], 이 `sds`는 valkey가 다 쓴 뒤 `sdsfree()`로 해제한다. 원본 문자열의 끝에 NUL이 있다는 보장은 없으므로([`CHANGES.md:618`](https://github.com/openssl/openssl/blob/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39/CHANGES.md?plain=1#L618))[^4] 길이를 정확히 구해야 한다. deprecated된 것은 길이를 구하는 함수뿐이므로, 이 문자열을 `sds`로 복사하고 해제하는 코드는 바꿀 필요가 없었다.

```canvas
{
  "id": "asn1-string-to-sds",
  "label": "CN이 alice인 인증서에서 ASN1_STRING의 data는 OpenSSL이 소유한 5바이트를 가리킨다. sdsnewlen()은 이 5바이트를 새로 할당한 sds에 복사하고 끝에 NUL을 붙인다. 반환된 cn은 헤더 다음의 첫 글자를 가리키며 valkey가 sdsfree()로 해제한다",
  "items": [
    {"text": "ASN1_STRING", "x": 65, "y": -20, "anchor": "middle"},
    {"column": "asn1", "x": 0, "y": 0, "w": 130, "cells": [
      {"h": 44, "label": "data", "id": "data"},
      {"h": 44, "label": "type"},
      {"h": 44, "label": "length = 5"}
    ]},
    {"row": "buf", "x": 260, "y": 0, "h": 44, "cells": [
      {"w": 44, "label": "a"}, {"w": 44, "label": "l"}, {"w": 44, "label": "i"}, {"w": 44, "label": "c"}, {"w": 44, "label": "e"}
    ]},
    {"arrow": ["data.right", "buf.left"]},
    {"line": ["buf|0.top", [260, -26]]},
    {"line": ["buf|5.top", [480, -26]]},
    {"dimension": [[260, -14], [480, -14]], "label": "str_len = 5"},
    {"text": ["OpenSSL이 소유", "valkey는 읽기만 함"], "x": 544, "y": 22, "role": "note"},
    {"arrow": [[370, 44], [370, 150]], "tone": "blue", "label": {"text": "sdsnewlen(str, str_len)", "side": "right"}},
    {"row": "sds", "x": 170, "y": 150, "h": 44, "cells": [
      {"w": 90, "label": "header", "fill": "blue"},
      {"w": 44, "label": "a", "fill": "blue"}, {"w": 44, "label": "l", "fill": "blue"}, {"w": 44, "label": "i", "fill": "blue"}, {"w": 44, "label": "c", "fill": "blue"}, {"w": 44, "label": "e", "fill": "blue"},
      {"w": 44, "label": "\\0", "fill": "blue"}
    ]},
    {"text": ["valkey가 할당", "sdsfree()로 해제"], "x": 544, "y": 172, "role": "note"},
    {"text": "cn", "x": 260, "y": 240, "anchor": "middle", "tone": "blue", "id": "cn"},
    {"arrow": ["cn.top", "sds|1.bottom"], "tone": "blue"}
  ]
}
```

2026년 12월 16일 기준으로 이 수정은 `unstable` 브랜치에만 있고 정식 릴리스에는 아직 포함되지 않았다. 다만 백포팅 대상으로 지정되어, [PR 페이지](https://github.com/valkey-io/valkey/pull/5740)의 프로젝트 보드에 valkey 9.0, 9.1, 9.2가 모두 “To be backported” 상태로 표시되어 있다[^1]. 세 버전에서 백포팅이 필요한 부분은 `ASN1_STRING_length()` 수정이다. `X509_STORE_get0_objects()`를 호출하는 코드는 현재 세 버전의 브랜치에 없다.

## 앞으로의 계획

우선은 valkey의 소스 코드를 계속 분석하면서 PR도 꾸준히 시도할 생각이다. 리눅스 생태계의 다른 오픈소스 중에서는 systemd, NetworkManager, nginx, HAProxy 등에도 관심이 많다. U-Boot, OpenSBI, NCCL 같은 프로젝트에도 기여해 보고 싶다. 다만 이런 프로젝트는 정도의 차이는 있어도 실제 디바이스가 없으면 코드를 상상(?)으로 읽거나 QEMU 같은 에뮬레이터에 의존해야 해서 고민이다.

리눅스 커널의 dma 서브시스템과 Intel ice NIC 디바이스 드라이버의 소스 코드를 공부하면서도 같은 고민을 한다. 특정 API 함수의 사용법을 기계적으로 가져다 쓰는 일은 AI 에이전트에게 시키면 3분이면 끝난다. 정말 배우는 것이 있는 부분은 멀티코어 환경의 cache coherency나 memory ordering처럼 미묘한 시간차로 동작이 달라질 수 있는 문제를 직접 테스트하며 시행착오를 겪는 과정이라고 생각한다. 그런데 이런 실습을 할 환경을 어떻게 구축할지가 고민이다.

물론 하드웨어 없이 기여하시는 분들도 있다. 하지만 나는 가능하면 코어 로직을 수정하는 데 관심이 있고, 하드웨어와 깊이 얽힌 코드에 기여하려고 할 때마다 이 문제가 발목을 잡는다. 아마 이것이 유저 모드 쪽 오픈소스로 방향이 기우는 이유인 것 같기도 하다.

## References

[^1]: Y. Song, “[Fix TLS build with OpenSSL 4.0 and 4.1 deprecations](https://github.com/valkey-io/valkey/pull/5740),” valkey-io/valkey PR #5740, 2026.
[^2]: Valkey, [commit `aee49d498e9d3048c79cb708db00f364ce27b89e`](https://github.com/valkey-io/valkey/tree/aee49d498e9d3048c79cb708db00f364ce27b89e), 2026.
[^3]: OpenSSL Library, “[Release Strategy](https://openssl-library.org/policies/releasestrat/index.html),” 2026년 12월 16일 열람.
[^4]: OpenSSL, [OpenSSL 4.1.1 commit `e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39`](https://github.com/openssl/openssl/tree/e6d19b7ea82019f3b12f1dc6c291e4d7bda36e39), 2026.
[^5]: M. Olson, “[\[9.2\] Revert fail-fast TLS certificate checks (#2999, #3522)](https://github.com/valkey-io/valkey/pull/5550),” valkey-io/valkey PR #5550, 2026.
[^6]: Arch Linux, [valkey 9.2.2-1 패키지 commit `fbe9bf6ca5215a27ca76ea63acc03d03bed26f45`](https://gitlab.archlinux.org/archlinux/packaging/packages/valkey/-/tree/fbe9bf6ca5215a27ca76ea63acc03d03bed26f45), 2026.
[^7]: Homebrew, [brew commit `893c4f5394e7b09e074132cfc639bcab40ef9402`](https://github.com/Homebrew/brew/tree/893c4f5394e7b09e074132cfc639bcab40ef9402), 2026.
[^8]: R. Collet, “[drop OpenSSL 4 patch merged upstream](https://src.fedoraproject.org/rpms/valkey/c/8087d28f4f43f58f5d5299d547cc20cb97584dc2),” Fedora valkey 패키지 commit `8087d28f4f43f58f5d5299d547cc20cb97584dc2`, 2026.
[^9]: P. Khartskhaev, “[Fix build warnings with OpenSSL 4.0](https://github.com/valkey-io/valkey/pull/4016),” valkey-io/valkey PR #4016, 2026.
[^10]: NixOS, “[openssl: 3.5 -> 4.1](https://github.com/NixOS/nixpkgs/pull/600497),” NixOS/nixpkgs PR #600497, 2026.
[^11]: OpenSSL, [OpenSSL 4.0.0 commit `11b7b6ea3b65a584e1d31408ed1bdb139465cffd`](https://github.com/openssl/openssl/tree/11b7b6ea3b65a584e1d31408ed1bdb139465cffd), 2026.
