# Ethernet Header 분석

'Ethernet'은 뜻이 하나로 정해진 용어 같지만, 실제로는 유선 LAN 통신에 관여하는 HW/SW 규격 전체를 넓게 의미하는 말이다. 표준 규격은 IEEE 802.3('IEEE Standard for Ethernet')에 정리되어 있다[^1]. 이 글은 Ethernet 프레임의 구조와 헤더의 각 필드를 리눅스 커널과 glibc의 정의로 살펴보고, 실제로 캡처한 프레임에서 그 값을 확인한 뒤, 캡처에 나타나지 않는 FCS와 물리 신호를 다룬다.

## Ethernet Frame

Ethernet 프레임과 Ethernet 헤더는 구별해야 한다. 프레임은 MAC 계층이 주고받는 데이터 단위이고, 헤더는 그 프레임의 앞부분이다. VLAN 태그가 없는 프레임에서는 맨 앞 14바이트가 헤더에 해당하며, IEEE 802.1Q VLAN 태그가 붙은 프레임의 구조는 뒤의 'VLAN 태그와 EtherType' 절에서 다룬다. 'Ethernet 헤더'와 'Ethernet 프레임 헤더'는 같은 것을 의미한다. 리눅스 커널의 `struct ethhdr`([`include/uapi/linux/if_ether.h:164`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/uapi/linux/if_ether.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n164)) 주석도 이 헤더를 'Ethernet frame header'라고 부른다[^2]. VLAN 태그가 없는 프레임의 구조는 다이어그램 1과 같다.

```canvas
{"label": "An untagged Ethernet frame on the wire: a 7-octet preamble and a 1-octet SFD come before the MAC frame of 64 to 1518 octets, whose first 14 octets (destination, source and Length/Type) are the Ethernet header, followed by 46 to 1500 octets of data and a 4-octet FCS",
 "items": [
  {"row": "wire", "x": 0, "y": 60, "h": 56, "cells": [
   {"w": 104, "label": ["Preamble", "7"], "fill": "gap"},
   {"w": 64, "label": ["SFD", "1"], "fill": "gap"},
   {"w": 124, "label": ["Destination", "6"], "fill": "area"},
   {"w": 96, "label": ["Source", "6"], "fill": "area"},
   {"w": 124, "label": ["Length/Type", "2"], "fill": "area"},
   {"w": 124, "label": ["Data", "46-1500"]},
   {"w": 64, "label": ["FCS", "4"]}
  ]},
  {"line": ["wire|2.top", [168, 16]]},
  {"line": ["wire|5.top", [512, 16]]},
  {"dimension": [[168, 24], [512, 24]], "label": "Ethernet header (14 bytes)"},
  {"line": ["wire|0.bottom", [0, 204]]},
  {"line": ["wire|2.bottom", [168, 160]]},
  {"line": ["wire|7.bottom", [700, 204]]},
  {"dimension": [[168, 152], [700, 152]], "label": "MAC frame (64-1518 bytes)", "side": "below"},
  {"dimension": [[0, 196], [700, 196]], "label": "on the wire (72-1526 bytes)", "side": "below"}
 ]}
```

### Preamble과 SFD

프레임 앞에는 7바이트 preamble과 1바이트 SFD(Start Frame Delimiter)라는 값이 붙는다[^3][^4]. preamble은 받는 쪽 네트워크 장비의 물리 계층 회로가 장비로 들어오는 프레임의 타이밍에 동기화를 맞추도록 하는 필드이다[^3].

preamble의 비트열은 `10101010`이 7번 연속으로 이어진 것이고, SFD는 `10101011`이다[^4]. 두 비트열은 각 바이트의 LSB부터 적었다([RFC 9542 1.1절](https://www.rfc-editor.org/rfc/rfc9542.html#section-1.1))[^4][^5]. 바이트 값으로 읽으면 preamble의 각 바이트는 `0x55`, SFD는 `0xD5`이며, 비트열은 다이어그램 2와 같다.

```canvas
{"label": "The preamble and SFD in MAC transmit order: seven octets of 10101010 (0x55), octets 3 to 6 elided, then the SFD 10101011 (0xD5), each written from its LSB, the first bit sent",
 "items": [
  {"row": "pre", "x": 0, "y": 60, "h": 56, "cells": [
   {"w": 120, "label": ["10101010", "0x55"]},
   {"w": 120, "label": ["10101010", "0x55"]},
   {"w": 104, "label": "...", "line": "dashed"},
   {"w": 120, "label": ["10101010", "0x55"]},
   {"w": 144, "label": ["10101011", "0xD5"], "fill": "area"}
  ]},
  {"line": ["pre|0.top", [0, 16]]},
  {"line": ["pre|4.top", [464, 16]]},
  {"line": ["pre|5.top", [608, 16]]},
  {"dimension": [[0, 24], [464, 24]], "label": "Preamble (7 bytes)"},
  {"dimension": [[464, 24], [608, 24]], "label": "SFD (1 byte)"},
  {"arrow": [[0, 152], [608, 152]], "label": {"text": "transmit order, LSB first", "side": "below"}}
 ]}
```

### MAC 프레임의 경계와 길이

이 8바이트 값들은 MAC 프레임에 해당되지 않는다. 다이어그램 1에서 보았다시피, 바이트 위치를 0부터 세면 0~7번은 preamble과 SFD이고, MAC 프레임은 8번부터 시작한다. IEEE 802.3의 MAC 의사코드 명세에서는 MAC 계층이 데이터를 보낼 때 프레임 앞에 이 8바이트를 먼저 내보내고, 받을 때는 이 8바이트를 떼어 낸 뒤 프레임을 읽는다[^4].

MAC 프레임의 구조는 Destination MAC address 필드부터 FCS(Frame Check Sequence)까지이다[^4]. VLAN 태그가 없는 프레임의 길이는 최소 64바이트, 최대 1518바이트이며, VLAN 태그가 붙은 프레임의 길이는 뒤의 'VLAN 태그와 EtherType' 절에서 다룬다[^6][^7]. Length/Type 다음의 데이터 필드는 최소 46바이트이고, 데이터가 이보다 짧으면 패딩을 덧붙여 최소 데이터 길이를 맞춘다[^8][^4]. 최대 길이 1518바이트에서 헤더 14바이트와 FCS 4바이트를 빼면, 데이터 필드의 최대 길이는 1500바이트이다. 리눅스 커널과 glibc가 이 길이들을 정의하는 상수는 이 절의 끝에서 다룬다.

#### FCS의 범위와 CRC 검사

마지막 FCS는 Destination MAC address부터 패딩까지를 덮는 32비트 CRC 값이다[^4]. 보내는 쪽 MAC은 이 범위의 CRC를 계산해 FCS 필드에 넣고, 받는 쪽 MAC은 받은 프레임의 CRC를 다시 계산해 FCS와 다르면 그 프레임을 오류(`frameCheckError`)로 처리한다[^4]. VLAN 태그가 붙은 프레임에서는 VLAN 태그도 이 범위에 들어간다.

FCS의 CRC는 흔히 IEEE CRC-32라고 부르는 32비트 CRC이다. CRC-32라는 이름이 붙은 CRC에도 생성 다항식이 다른 변형이 있어서, 리눅스 커널은 Ethernet에서 널리 쓰이는 IEEE CRC-32를 `crc32_le()`로, 다항식이 다른 CRC-32C(Castagnoli CRC)를 `crc32c()`로 따로 계산한다([`include/linux/crc32.h:15`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/crc32.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n15), [`include/linux/crc32.h:68`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/crc32.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n68))[^2]. 두 CRC의 생성 다항식은 인용 1과 같다.

<!-- source-ref id="crc32" -->
```c
/**
 * crc32_le() - Compute least-significant-bit-first IEEE CRC-32

/* ... */

 * This implements the CRC variant that is often known as the IEEE CRC-32, or /* [!hl] */
 * simply CRC-32, and is widely used in Ethernet and other applications: /* [!hl] */
 *
 * - Polynomial: x^32 + x^26 + x^23 + x^22 + x^16 + x^12 + x^11 + x^10 + x^8 + /* [!hl] */
 *		 x^7 + x^5 + x^4 + x^2 + x^1 + x^0
 * - Bit order: Least-significant-bit-first
 * - Polynomial in integer form: 0xedb88320

/* ... */

u32 crc32_le(u32 crc, const void *p, size_t len);

/* ... */

/**
 * crc32c() - Compute CRC-32C

/* ... */

 * This implements CRC-32C, i.e. the Castagnoli CRC.  This is the recommended /* [!hl] */
 * CRC variant to use in new applications that want a 32-bit CRC.
 *
 * - Polynomial: x^32 + x^28 + x^27 + x^26 + x^25 + x^23 + x^22 + x^20 + x^19 + /* [!hl] */
 *		 x^18 + x^14 + x^13 + x^11 + x^10 + x^9 + x^8 + x^6 + x^0
 * - Bit order: Least-significant-bit-first
 * - Polynomial in integer form: 0x82f63b78

/* ... */

u32 crc32c(u32 crc, const void *p, size_t len);
```

일부 프레임의 FCS를 NIC 대신 소프트웨어로 만드는 드라이버도 이 CRC를 쓴다. Cadence MACB/GEM Ethernet 컨트롤러 드라이버의 `macb_pad_and_fcs()`는 짧은 프레임에 패딩을 붙인 뒤, `crc32_le()`의 결과를 반전한 값을 하위 바이트부터 프레임 끝에 FCS로 덧붙인다([`drivers/net/ethernet/cadence/macb_main.c:2375`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/cadence/macb_main.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n2375))[^2]. 해당 코드는 인용 2와 같다.

<!-- source-ref id="macb_pad_and_fcs" -->
```c
static int macb_pad_and_fcs(struct sk_buff **skb, struct net_device *ndev)

/* ... */

add_fcs:
	/* set FCS to packet */
	fcs = crc32_le(~0, (*skb)->data, (*skb)->len); /* [!hl] */
	fcs = ~fcs; /* [!hl] */

	skb_put_u8(*skb, fcs		& 0xff);
	skb_put_u8(*skb, (fcs >> 8)	& 0xff);
	skb_put_u8(*skb, (fcs >> 16)	& 0xff);
	skb_put_u8(*skb, (fcs >> 24)	& 0xff);

	return 0;
}
```

FCS 검사를 넓은 의미로 체크섬 검사라고 부르기도 하며, 리눅스 커널 문서도 FCS를 'Ethernet Frame Checksum'이라고 적는다([`Documentation/networking/netdev-features.rst:151`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/networking/netdev-features.rst?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n151))[^2]. 하지만 계산 방식으로 보면 CRC 검사이다. IP, UDP, TCP가 쓰는 인터넷 체크섬은 바이트 두 개씩 묶은 16비트 정수들의 1의 보수 합으로 구하므로([RFC 1071 1절](https://www.rfc-editor.org/rfc/rfc1071.html#section-1))[^9], 생성 다항식으로 계산하는 CRC와 다르다. ethtool에서도 수신 체크섬 기능 `rx-checksum`과 FCS 기능 `rx-fcs`는 서로 다른 기능이다([`net/ethtool/common.c:60`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/ethtool/common.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n60))[^2]. 그래서 이 글에서는 이 과정을 CRC 검사라고 부른다.

#### 리눅스 커널과 glibc의 프레임 길이 상수

리눅스 커널은 UAPI 헤더 `include/uapi/linux/if_ether.h`에서 preamble, SFD, FCS를 뺀 프레임 길이를 정의한다. 따라서 `ETH_ZLEN`은 60바이트, `ETH_FRAME_LEN`은 1514바이트이다. 데이터 필드의 최대 길이 1500바이트는 `ETH_DATA_LEN`이다. 같은 파일의 `struct ethhdr`에는 프레임 앞 14바이트에 해당하는 필드만 있다. v6.18의 길이 상수와 헤더 정의는 인용 3과 같다.

<!-- source-ref id="if_ether" -->
```c
/*
 *	IEEE 802.3 Ethernet magic constants.  The frame sizes omit the preamble /* [!hl] */
 *	and FCS/CRC (frame check sequence). /* [!hl] */
 */

#define ETH_ALEN	6		/* Octets in one ethernet addr	 */
#define ETH_TLEN	2		/* Octets in ethernet type field */
#define ETH_HLEN	14		/* Total octets in header.	 */ /* [!hl] */
#define ETH_ZLEN	60		/* Min. octets in frame sans FCS */
#define ETH_DATA_LEN	1500		/* Max. octets in payload	 */
#define ETH_FRAME_LEN	1514		/* Max. octets in frame sans FCS */
#define ETH_FCS_LEN	4		/* Octets in the FCS		 */

/* ... */

#define ETH_P_802_3_MIN	0x0600		/* If the value in the ethernet type is more than this value
					 * then the frame is Ethernet II. Else it is 802.3 */

/* ... */

/*
 *	This is an Ethernet frame header. /* [!hl] */
 */

/* ... */

struct ethhdr {
	unsigned char	h_dest[ETH_ALEN];	/* destination eth addr	*/
	unsigned char	h_source[ETH_ALEN];	/* source ether addr	*/
	__be16		h_proto;		/* packet type ID field	*/
} __attribute__((packed));
```

glibc의 `<net/ethernet.h>`는 이 UAPI 헤더를 include하고, 커널 상수에 FCS 길이 `ETHER_CRC_LEN`(4바이트)을 더해 VLAN 태그가 없는 프레임의 최소 길이 `ETHER_MIN_LEN`(64바이트)과 최대 길이 `ETHER_MAX_LEN`(1518바이트)을 정의한다[^10]. glibc 2.44의 정의는 인용 4와 같다.

<!-- source-ref project="glibc" repo="https://sourceware.org/git/?p=glibc.git" path="sysdeps/unix/sysv/linux/net/ethernet.h" version="2.44" commit="c3a3a9808ad3ab4a3336836833f83288b672ccbf" start="61" -->
```c
#define	ETHER_CRC_LEN	4                        /* bytes in CRC field */
#define	ETHER_HDR_LEN	ETH_HLEN                 /* total octets in header */
#define	ETHER_MIN_LEN	(ETH_ZLEN + ETHER_CRC_LEN) /* min packet length */
#define	ETHER_MAX_LEN	(ETH_FRAME_LEN + ETHER_CRC_LEN) /* max packet length */
```

## Ethernet 헤더

### 헤더 구조와 바이트 순서

VLAN 태그가 없는 Ethernet 헤더는 Destination MAC address 6바이트, Source MAC address 6바이트, Length/Type 2바이트로 이루어진다. 인용 3의 `struct ethhdr`는 세 필드를 이 순서로 정의하며, `h_proto`가 Length/Type에 해당한다. 세 필드의 배치는 다이어그램 3과 같다.

```canvas
{"label": "struct ethhdr, the 14-byte base Ethernet header: h_dest holds bits 0 to 47, h_source bits 48 to 95, and h_proto, a big-endian 16-bit Length/Type field, bits 96 to 111",
 "items": [
  {"row": "hdr", "x": 0, "y": 60, "h": 56, "cells": [
   {"w": 240, "label": ["h_dest", "unsigned char[6]"], "fill": "area"},
   {"w": 240, "label": ["h_source", "unsigned char[6]"], "fill": "area"},
   {"w": 140, "label": ["h_proto", "__be16"], "fill": "area"}
  ]},
  {"line": ["hdr|0.top", [0, 16]]},
  {"line": ["hdr|1.top", [240, 16]]},
  {"line": ["hdr|2.top", [480, 16]]},
  {"line": ["hdr|3.top", [620, 16]]},
  {"dimension": [[0, 24], [240, 24]], "label": "bits 0-47"},
  {"dimension": [[240, 24], [480, 24]], "label": "bits 48-95"},
  {"dimension": [[480, 24], [620, 24]], "label": "bits 96-111"}
 ]}
```

유저 모드 프로그램도 `<linux/if_ether.h>`를 include해 인용 3에서 본 `struct ethhdr`와 헤더 길이 상수 `ETH_HLEN`을 쓴다. `struct ethhdr`는 `__attribute__((packed))`로 정의되어 필드 사이에 패딩이 없고, 크기가 `ETH_HLEN`과 같은 14바이트이다.

packet 소켓의 `SOCK_RAW`는 장치 드라이버가 넘긴 패킷 데이터를 그대로 유저 모드 프로그램에 전달한다([`man/man7/packet.7:57`](https://git.kernel.org/pub/scm/docs/man-pages/man-pages.git/tree/man/man7/packet.7?id=1bffe43b9ff4a4d8f73d33f6bd24743f4c1254d6#n57))[^11]. man 페이지 원문의 해당 부분은 인용 5와 같다.

<!-- source-ref project="man-pages" repo="https://git.kernel.org/pub/scm/docs/man-pages/man-pages.git" path="man/man7/packet.7" version="6.20" commit="1bffe43b9ff4a4d8f73d33f6bd24743f4c1254d6" start="57" -->
```text
.B SOCK_RAW
packets are passed to and from the device driver without any changes in
the packet data.
```

엔디언은 이렇게 담긴 여러 바이트를 정수 하나로 읽을 때만 생기는 문제이다. `h_dest`와 `h_source`는 정수가 아닌 바이트 배열이므로 엔디언이 없고, 그래서 `__be` 표시도 없다. 반면 `h_proto`는 두 바이트를 16비트 정수 하나로 읽는 필드이고, 인용 3에서 보았다시피, 리눅스 커널은 이 필드를 `__be16`, 즉 상위 바이트가 먼저 오는 빅 엔디언 16비트 값으로 정의한다. 따라서 CPU의 바이트 순서와 상관없이 `ntohs()`로 읽어야 하며, `__be16`은 sparse 검사에만 쓰이는 표시라서 저장 형식은 `__u16`과 같다([`include/uapi/linux/types.h:37`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/uapi/linux/types.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n37))[^2]. `__be16`의 정의는 인용 6과 같다.

<!-- source-ref id="types_be16" -->
```c
/* sparse defines __CHECKER__; see Documentation/dev-tools/sparse.rst */
#ifdef __CHECKER__
#define __bitwise	__attribute__((bitwise))
#else
#define __bitwise
#endif

/* ... */

typedef __u16 __bitwise __le16;
typedef __u16 __bitwise __be16; /* [!hl] */
```

sparse는 `bitwise` 속성이 붙은 타입끼리 섞이는지 검사해, 리틀 엔디언 값과 빅 엔디언 값을 섞어 쓰는 실수를 잡는다([`Documentation/dev-tools/sparse.rst:51`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/dev-tools/sparse.rst?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n51))[^2]. 해당 문서의 설명은 인용 7과 같다.

<!-- source-ref id="sparse_rst" -->
```text
One small note: the constant integer "0" is special. You can use a
constant zero as a bitwise integer type without sparse ever complaining.
This is because "bitwise" (as the name implies) was designed for making
sure that bitwise types don't get mixed up (little-endian vs big-endian
vs cpu-endian vs whatever), and there the constant "0" really _is_
special.
```

glibc의 `<net/ethernet.h>`에도 같은 방식으로 `struct ether_header`를 정의했다[^10]. `ether_type`은 `__be16` 표시 없이 `uint16_t`로 두지만 담기는 바이트는 `h_proto`와 같으므로, 이 값도 `ntohs()`로 읽어야 한다. glibc 2.44의 정의는 인용 8과 같다.

<!-- source-ref project="glibc" repo="https://sourceware.org/git/?p=glibc.git" path="sysdeps/unix/sysv/linux/net/ethernet.h" version="2.44" commit="c3a3a9808ad3ab4a3336836833f83288b672ccbf" start="38" -->
```c
/* 10Mb/s ethernet header */
struct ether_header
{
  uint8_t  ether_dhost[ETH_ALEN];	/* destination eth addr	*/
  uint8_t  ether_shost[ETH_ALEN];	/* source ether addr	*/
  uint16_t ether_type;		        /* packet type ID field	*/
} __attribute__ ((__packed__));
```

### 목적지와 출발지 MAC 주소의 공통 형식

#### U/L 및 I/G 비트

Ethernet 헤더의 목적지 MAC 주소와 출발지 MAC 주소는 각각 6바이트이며 같은 형식으로 해석한다. 첫 바이트를 최상위 비트부터 세면 7번째와 8번째 비트가 주소의 종류를 나타낸다. 7번째 비트는 U/L(Universal/Local) 비트로, 0이면 전역 주소이고 1이면 관리자나 소프트웨어가 정한 로컬 주소이다. 8번째 비트는 **I/G(Individual/Group) 비트로, 0이면 장치 하나를 가리키는 개별 주소이고 1이면 여러 장치를 함께 가리키는 그룹 주소이다**[^12]. 두 비트는 서로 독립이므로 주소 유형은 전역 개별, 전역 그룹, 로컬 개별, 로컬 그룹으로 나뉜다.

리눅스 커널에서는 `is_multicast_ether_addr()`([`include/linux/etherdevice.h:130`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/etherdevice.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n130))가 I/G 비트를, `is_local_ether_addr()`([`include/linux/etherdevice.h:163`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/etherdevice.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n163))가 U/L 비트를 검사한다[^2]. `is_multicast_ether_addr()`는 주소의 앞 바이트들을 정수 하나로 읽기 때문에, CPU가 빅 엔디언인지에 따라 첫 바이트의 위치를 다르게 계산한다. v6.18의 두 함수는 인용 9와 같다.

<!-- source-ref id="etherdevice" -->
```c
/**
 * is_multicast_ether_addr - Determine if the Ethernet address is a multicast.
 * @addr: Pointer to a six-byte array containing the Ethernet address
 *
 * Return: true if the address is a multicast address.
 * By definition the broadcast address is also a multicast address.
 */
static inline bool is_multicast_ether_addr(const u8 *addr)
{
#if defined(CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS)
	u32 a = *(const u32 *)addr;
#else
	u16 a = *(const u16 *)addr;
#endif
#ifdef __BIG_ENDIAN
	return 0x01 & (a >> ((sizeof(a) * 8) - 8)); /* [!hl] */
#else
	return 0x01 & a; /* [!hl] */
#endif
}

/* ... */

/**
 * is_local_ether_addr - Determine if the Ethernet address is locally-assigned one (IEEE 802).
 * @addr: Pointer to a six-byte array containing the Ethernet address
 *
 * Return: true if the address is a local address.
 */
static inline bool is_local_ether_addr(const u8 *addr)
{
	return 0x02 & addr[0]; /* [!hl] */
}
```

#### 주소 유형과 쓸 수 있는 필드

목적지 주소에는 네 종류가 모두 올 수 있다. 반면 그룹 주소는 장치 하나의 주소가 될 수 없으므로, 출발지 주소에는 I/G 비트가 0인 두 종류만 온다. 네 조합을 정리하면 표 1과 같다.

| U/L | I/G | 종류 | 예 | 목적지 | 출발지 |
|---|---|---|---|---|---|
| 0 | 0 | 전역 개별 주소 | NIC 제조사가 할당한 주소 | 가능 | 가능 |
| 0 | 1 | 전역 그룹 주소 | IPv4 멀티캐스트 `01:00:5E:…` | 가능 | 불가능 |
| 1 | 0 | 로컬 개별 주소 | 리눅스 커널이 veth에 무작위로 할당한 주소 | 가능 | 가능 |
| 1 | 1 | 로컬 그룹 주소 | IPv6 멀티캐스트 `33:33:…`, 브로드캐스트 | 가능 | 불가능 |

그룹 주소는 목적지에만 쓰이므로, 그룹 주소의 대역과 수신 쪽 커널이 목적지 주소로 프레임을 분류하는 과정은 Destination MAC address 절에서 다룬다. 출발지 주소가 개별 주소인지 검사하는 코드는 Source MAC address 절에서 다룬다.

### Destination MAC address

Destination MAC address는 프레임을 받을 개별 장치나 그룹을 지정한다. 브로드캐스트 주소를 쓰면 같은 Ethernet의 모든 장치가 수신 대상이다. 주소 형식은 출발지와 같지만 그룹 주소는 목적지에만 올 수 있으므로, 이 절은 그룹 주소의 대역과 수신 쪽 커널이 목적지 주소로 프레임을 분류하는 과정을 다룬다.

#### 브로드캐스트와 멀티캐스트 주소 대역

그룹 주소 가운데 일부는 용도가 정해져 있으며, 잘 알려진 주소와 대역은 표 2와 같다.

| 주소(대역) 및 마스크 | 용도 |
|---|---|
| `FF:FF:FF:FF:FF:FF` (`FF:FF:FF:FF:FF:FF`) | 브로드캐스트 |
| `01:00:5E:00:00:00`~`01:00:5E:7F:FF:FF` (`FF:FF:FF:80:00:00`) | IPv4 멀티캐스트 |
| `33:33:00:00:00:00`~`33:33:FF:FF:FF:FF` (`FF:FF:00:00:00:00`) | IPv6 멀티캐스트 |

브로드캐스트 주소는 모든 비트가 1인 주소이므로 I/G 비트도 1이다[^8]. ARP는 IPv4 주소에 대응하는 MAC 주소를 묻는 요청을 이 주소로 보내, 같은 Ethernet의 모든 장치가 받게 한다[^13].

IPv4 멀티캐스트 주소는 `01:00:5E:00:00:00`의 하위 23비트에 IPv4 그룹 주소의 하위 23비트를 넣어 만든다([RFC 1112 6.4절](https://www.rfc-editor.org/rfc/rfc1112.html#section-6.4))[^14]. 그래서 넷째 바이트의 최상위 비트는 늘 0이고, 대역은 `01:00:5E:7F:FF:FF`에서 끝난다. IPv6 멀티캐스트 주소는 `33:33` 뒤에 IPv6 그룹 주소의 마지막 4바이트를 넣는다([RFC 2464 7절](https://www.rfc-editor.org/rfc/rfc2464.html#section-7))[^15].

표 2에서 본 IPv4 멀티캐스트 대역은 U/L이 0인 전역 그룹 주소이다([RFC 9542 2.1.3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-2.1.3))[^5]. IPv6 멀티캐스트 대역은 I/G와 U/L이 모두 1인 로컬 그룹 주소이다([RFC 9542 2.3.1절](https://www.rfc-editor.org/rfc/rfc9542.html#section-2.3.1))[^5]. 브로드캐스트 주소도 두 비트가 모두 1인 그룹 주소이다[^12].

#### 브로드캐스트 초기화와 수신 분류

리눅스 커널 v6.18.60에서 `ether_setup()`은 Ethernet 장치를 초기화하면서 `dev->broadcast`를 `eth_broadcast_addr()`에 넘긴다([`net/ethernet/eth.c:356`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/ethernet/eth.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n356))[^2].

<!-- source-ref id="ether_setup" -->
```c
void ether_setup(struct net_device *dev)
{

/* ... */

	dev->flags		= IFF_BROADCAST|IFF_MULTICAST;
	dev->priv_flags		|= IFF_TX_SKB_SHARING;

	eth_broadcast_addr(dev->broadcast); /* [!hl] */

}
```

`eth_broadcast_addr()`는 주소의 6바이트를 모두 `0xFF`로 채운다([`include/linux/etherdevice.h:250`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/etherdevice.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n250))[^2].

<!-- source-ref id="eth_broadcast_addr" -->
```c
static inline void eth_broadcast_addr(u8 *addr)
{
	memset(addr, 0xff, ETH_ALEN); /* [!hl] */
}
```

수신 경로의 `eth_type_trans()`는 Ethernet 헤더를 꺼낸 뒤 `eth_skb_pkt_type()`을 호출한다([`net/ethernet/eth.c:165`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/ethernet/eth.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n165))[^2].

<!-- source-ref id="eth_type_trans" -->
```c
__be16 eth_type_trans(struct sk_buff *skb, struct net_device *dev)
{
	unsigned short _service_access_point;
	const unsigned short *sap;
	const struct ethhdr *eth;

	skb->dev = dev;
	skb_reset_mac_header(skb);

	eth = eth_skb_pull_mac(skb);
	eth_skb_pkt_type(skb, dev); /* [!hl] */
```

`eth_skb_pkt_type()`은 목적지 주소가 장치 주소와 다르고 I/G 비트가 1이면 그 주소를 `dev->broadcast`와 비교한다. 일치하면 `PACKET_BROADCAST`, 그 밖의 그룹 주소는 `PACKET_MULTICAST`로 분류한다([`include/linux/etherdevice.h:623`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/etherdevice.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n623))[^2].

<!-- source-ref id="eth_skb_pkt_type" -->
```c
static inline void eth_skb_pkt_type(struct sk_buff *skb,
				    const struct net_device *dev)
{
	const struct ethhdr *eth = eth_hdr(skb);

	if (unlikely(!ether_addr_equal_64bits(eth->h_dest, dev->dev_addr))) {
		if (unlikely(is_multicast_ether_addr_64bits(eth->h_dest))) { /* [!hl] */
			if (ether_addr_equal_64bits(eth->h_dest, dev->broadcast)) /* [!hl] */
				skb->pkt_type = PACKET_BROADCAST; /* [!hl] */
			else
				skb->pkt_type = PACKET_MULTICAST; /* [!hl] */
		} else {
			skb->pkt_type = PACKET_OTHERHOST;
		}
	}
}
```

#### IPv4 멀티캐스트 주소 매핑

IPv4에서 `arp_mc_map()`은 Ethernet 장치의 멀티캐스트 주소를 매핑할 때 `ip_eth_mc_map()`을 호출한다([`net/ipv4/arp.c:187`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/ipv4/arp.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n187))[^2].

<!-- source-ref id="arp_mc_map" -->
```c
int arp_mc_map(__be32 addr, u8 *haddr, struct net_device *dev, int dir)
{
	switch (dev->type) {
	case ARPHRD_ETHER:
	case ARPHRD_FDDI:
	case ARPHRD_IEEE802:
		ip_eth_mc_map(addr, haddr); /* [!hl] */
		return 0;

/* ... */

	}
	return -EINVAL;
}
```

`ip_eth_mc_map()`은 앞 3바이트를 `01:00:5E`로 채우고 IPv4 주소의 하위 23비트를 붙인다. `addr & 0x7F`는 넷째 바이트에 들어갈 하위 7비트를 고른다([`include/net/ip.h:651`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/net/ip.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n651))[^2]. 표 2에서 본 마스크 `FF:FF:FF:80:00:00`은 값이 고정된 25비트의 위치를 나타낸다.

<!-- source-ref id="ip_eth_mc_map" -->
```c
static inline void ip_eth_mc_map(__be32 naddr, char *buf)
{
	__u32 addr=ntohl(naddr);
	buf[0]=0x01;
	buf[1]=0x00;
	buf[2]=0x5e;
	buf[5]=addr&0xFF;
	addr>>=8;
	buf[4]=addr&0xFF;
	addr>>=8;
	buf[3]=addr&0x7F; /* [!hl] */
}
```

#### IPv6 멀티캐스트 주소 매핑

IPv6에서 `ndisc_mc_map()`은 Ethernet 장치의 멀티캐스트 주소를 매핑할 때 `ipv6_eth_mc_map()`을 호출한다([`net/ipv6/ndisc.c:287`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/ipv6/ndisc.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n287))[^2].

<!-- source-ref id="ndisc_mc_map" -->
```c
int ndisc_mc_map(const struct in6_addr *addr, char *buf, struct net_device *dev, int dir)
{
	switch (dev->type) {
	case ARPHRD_ETHER:
	case ARPHRD_IEEE802:	/* Not sure. Check it later. --ANK */
	case ARPHRD_FDDI:
		ipv6_eth_mc_map(addr, buf); /* [!hl] */
		return 0;

/* ... */

	}
	return -EINVAL;
}
```

`ipv6_eth_mc_map()`은 앞 2바이트에 `33:33`을 쓰고 IPv6 주소의 마지막 4바이트를 복사한다([`include/net/if_inet6.h:222`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/net/if_inet6.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n222))[^2]. 표 2에서 본 마스크 `FF:FF:00:00:00:00`은 `33:33`에 해당하는 앞 16비트의 위치를 나타낸다.

<!-- source-ref id="ipv6_eth_mc_map" -->
```c
static inline void ipv6_eth_mc_map(const struct in6_addr *addr, char *buf)
{
	/*
	 *	+-------+-------+-------+-------+-------+-------+
	 *      |   33  |   33  | DST13 | DST14 | DST15 | DST16 |
	 *      +-------+-------+-------+-------+-------+-------+
	 */

	buf[0]= 0x33; /* [!hl] */
	buf[1]= 0x33; /* [!hl] */

	memcpy(buf + 2, &addr->s6_addr32[3], sizeof(__u32)); /* [!hl] */
}
```

### Source MAC address

Source MAC address는 6바이트로, 프레임을 보낸 장치의 MAC 주소이다. 주소의 형식은 Destination MAC address와 같지만, 표 1에서 보았다시피 I/G 비트가 0인 두 종류만 쓴다. 리눅스 커널의 브리지([`net/bridge/br_input.c:347`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/bridge/br_input.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n347), `br_handle_frame()`)는 Source MAC address가 그룹 주소이거나 모든 비트가 0인 프레임은 받지 않고 버린다[^2]. `br_handle_frame()`은 `is_valid_ether_addr()`로 Source MAC address를 검사하며, 해당 코드는 인용 18과 같다.

<!-- source-ref id="br_handle_frame" -->
```c
static rx_handler_result_t br_handle_frame(struct sk_buff **pskb)
{
	enum skb_drop_reason reason = SKB_DROP_REASON_NOT_SPECIFIED;
	struct net_bridge_port *p;
	struct sk_buff *skb = *pskb;
	const unsigned char *dest = eth_hdr(skb)->h_dest;

	if (unlikely(skb->pkt_type == PACKET_LOOPBACK))
		return RX_HANDLER_PASS;

	if (!is_valid_ether_addr(eth_hdr(skb)->h_source)) { /* [!hl] */
		reason = SKB_DROP_REASON_MAC_INVALID_SOURCE; /* [!hl] */
		goto drop;
	}
```

### EtherType

VLAN 태그가 없는 프레임에서 EtherType은 2바이트로, 헤더 뒤의 데이터에 담긴 상위 프로토콜을 식별한다([RFC 9542 3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-3))[^5]. Ethernet은 L2 프로토콜이므로, 그 프로토콜은 IPv4·IPv6 같은 L3 프로토콜일 수도 있고 LLDP처럼 같은 L2에서 동작하는 프로토콜일 수도 있다.

#### Length와 EtherType의 구분

IEEE 802.3은 이 필드를 Length/Type 필드라고 부르고[^16], MAC 의사코드에서는 길이나 타입을 담는 `lengthOrTypeField`로 둔다[^4]. 값이 1500(0x05DC) 이하이면 데이터 필드의 길이이고, 1536(0x0600) 이상이면 EtherType이다([RFC 9542 3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-3))[^5]. 리눅스 커널도 인용 3에서 본 `ETH_P_802_3_MIN`(0x0600)을 경계로 두 경우를 나눈다.

값이 길이이면 데이터 필드는 LLC(Logical Link Control) 헤더로 시작하고, 프로토콜은 그 안의 DSAP와 SSAP가 나타낸다. DSAP와 SSAP는 각각 받는 쪽과 보내는 쪽 프로토콜을 가리키는 8비트 식별자이고, 그 뒤에 1바이트나 2바이트의 Control 필드가 온다([RFC 9542 3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-3); [`include/net/llc_pdu.h:18`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/net/llc_pdu.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n18), `LLC_PDU_LEN_I`, `LLC_PDU_LEN_U`)[^5][^2]. 리눅스 커널이 정의한 LLC 헤더 길이는 인용 19와 같다.

<!-- source-ref id="llc_pdu" -->
```c
/* Lengths of frame formats */
#define LLC_PDU_LEN_I		4       /* header and 2 control bytes */ /* [!hl] */
#define LLC_PDU_LEN_S		4
#define LLC_PDU_LEN_U		3       /* header and 1 control byte */ /* [!hl] */
```

리눅스 커널의 `eth_type_trans()`([`net/ethernet/eth.c:155`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/ethernet/eth.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n155))는 길이로 해석되는 LLC 프레임을 `ETH_P_802_2`로 분류하고, 값이 EtherType이면 그 값을 그대로 프레임의 프로토콜 ID로 돌려준다[^2]. 잘 알려진 EtherType 값과 리눅스 커널 상수([`include/uapi/linux/if_ether.h:44`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/uapi/linux/if_ether.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n44), `ETH_P_*`)는 표 3과 같다[^17][^18][^2].

| EtherType | 프로토콜 | 정의 | 리눅스 커널 상수 |
|---|---|---|---|
| `0x0800` | IPv4 | RFC 894 | `ETH_P_IP` |
| `0x0806` | ARP | RFC 826 | `ETH_P_ARP` |
| `0x8100` | VLAN 태그 (C-TAG) | IEEE 802.1Q | `ETH_P_8021Q` |
| `0x86DD` | IPv6 | RFC 2464 | `ETH_P_IPV6` |
| `0x8809` | Slow Protocols | IEEE 802.3 | `ETH_P_SLOW` |
| `0x8847` | MPLS | RFC 3032 | `ETH_P_MPLS_UC` |
| `0x8864` | PPPoE 세션 | RFC 2516 | `ETH_P_PPP_SES` |
| `0x888E` | EAPOL (802.1X) | IEEE 802.1X | `ETH_P_PAE` |
| `0x88A8` | 서비스 VLAN 태그 (S-TAG, 802.1ad) | IEEE 802.1Q | `ETH_P_8021AD` |
| `0x88CC` | LLDP | IEEE 802.1AB | `ETH_P_LLDP` |

표 3의 리눅스 커널 상수는 `include/uapi/linux/if_ether.h`에 인용 20과 같이 정의되어 있다.

<!-- source-ref id="if_ether_eth_p" -->
```c
/*
 *	These are the defined Ethernet Protocol ID's.
 */

/* ... */

#define ETH_P_IP	0x0800		/* Internet Protocol packet	*/ /* [!hl] */
#define ETH_P_X25	0x0805		/* CCITT X.25			*/
#define ETH_P_ARP	0x0806		/* Address Resolution packet	*/ /* [!hl] */

/* ... */

#define ETH_P_8021Q	0x8100          /* 802.1Q VLAN Extended Header  */ /* [!hl] */
#define ETH_P_ERSPAN	0x88BE		/* ERSPAN type II		*/
#define ETH_P_IPX	0x8137		/* IPX over DIX			*/
#define ETH_P_IPV6	0x86DD		/* IPv6 over bluebook		*/ /* [!hl] */
#define ETH_P_PAUSE	0x8808		/* IEEE Pause frames. See 802.3 31B */
#define ETH_P_SLOW	0x8809		/* Slow Protocol. See 802.3ad 43B */ /* [!hl] */

/* ... */

#define ETH_P_MPLS_UC	0x8847		/* MPLS Unicast traffic		*/ /* [!hl] */

/* ... */

#define ETH_P_PPP_SES	0x8864		/* PPPoE session messages	*/ /* [!hl] */

/* ... */

#define ETH_P_PAE	0x888E		/* Port Access Entity (IEEE 802.1X) */ /* [!hl] */

/* ... */

#define ETH_P_8021AD	0x88A8          /* 802.1ad Service VLAN		*/ /* [!hl] */

/* ... */

#define ETH_P_LLDP	0x88CC		/* Link Layer Discovery Protocol */ /* [!hl] */
```

#### VLAN 태그와 EtherType

802.1Q는 Source MAC address와 기존 Length/Type 필드 사이에 4바이트 VLAN 태그를 넣는다([RFC 9542 3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-3), [`include/linux/if_vlan.h:19`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/if_vlan.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n19), `VLAN_HLEN`, `VLAN_ETH_HLEN`)[^5][^2]. 다이어그램 4는 같은 IPv4 데이터를 담은 프레임을 VLAN 태그 유무에 따라 비교한다. 바이트 오프셋은 Destination MAC address의 첫 바이트를 0으로 센 값이다. 두 MAC 주소는 두 형식 모두 오프셋 0~11에 있다. VLAN 태그가 오프셋 12~15에 들어가면 기존 EtherType의 시작점은 12에서 16으로, IPv4 데이터의 시작점은 14에서 18로 이동한다.

```canvas
{"label": "Untagged Ethernet and Ethernet with one 802.1Q C-tag, with byte offsets from the destination MAC. Both keep their MAC addresses in bytes 0-11. In the untagged frame IPv4 EtherType 0x0800 is at bytes 12-13 and IPv4 starts at 14. In the tagged frame TPID 0x8100 fills bytes 12-13, TCI 0xA064 fills bytes 14-15, the same EtherType is at bytes 16-17, and IPv4 starts at 18.",
 "items": [
  {"text": "Untagged (14-byte header, byte offsets)", "x": 0, "y": 0},
  {"row": "untagged", "x": 0, "y": 17, "h": 70, "cells": [
   {"w": 96, "label": ["Dst MAC", "0-5 B"]},
   {"w": 96, "label": ["Src MAC", "6-11 B"]},
   {"w": 112, "label": ["EtherType", "0x0800", "12-13 B"], "fill": "blue"},
   {"w": 96, "label": ["IPv4", "14+ B"], "fill": "gap"}
  ]},
  {"text": "802.1Q C-tag (18-byte header, byte offsets)", "x": 0, "y": 108},
  {"row": "tagged", "x": 0, "y": 125, "h": 70, "cells": [
   {"w": 96, "label": ["Dst MAC", "0-5 B"]},
   {"w": 96, "label": ["Src MAC", "6-11 B"]},
   {"w": 112, "label": ["TPID", "0x8100", "12-13 B"], "fill": "purple"},
   {"w": 112, "label": ["TCI", "0xA064", "14-15 B"], "fill": "purple"},
   {"w": 112, "label": ["EtherType", "0x0800", "16-17 B"], "fill": "blue"},
   {"w": 96, "label": ["IPv4", "18+ B"], "fill": "gap"}
  ]},
  {"line": ["tagged|2.bottom", [192, 215]]},
  {"line": ["tagged|4.bottom", [416, 215]]},
  {"dimension": [[192, 208], [416, 208]], "label": "VLAN tag (4 bytes)", "side": "below"}
 ]}
```

VLAN 태그 앞 2바이트는 TPID(Tag Protocol Identifier)이다. 오프셋 12의 값이 `0x8100`이면 C-TAG, `0x88A8`이면 S-TAG를 뜻한다[^18]. VLAN 태그가 하나일 때는 TPID 다음의 TCI 2바이트를 읽고, 오프셋 16에서 원래의 Length/Type을 읽는다. 다이어그램 4의 두 프레임에서 `0x0800`은 모두 IPv4를 가리킨다[^18]. 따라서 헤더 길이는 14바이트에서 18바이트로, FCS를 포함한 MAC 프레임의 표준 최대 길이는 1518바이트에서 1522바이트로 늘어난다[^7].

TCI(Tag Control Information)는 우선순위를 나타내는 PCP(Priority Code Point) 3비트, DEI(Drop Eligible Indicator) 1비트, VLAN 번호를 나타내는 VID(VLAN Identifier) 12비트로 나뉜다([`include/linux/if_vlan.h:73`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/if_vlan.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n73), `VLAN_PRIO_MASK`, `VLAN_CFI_MASK`, `VLAN_VID_MASK`)[^2]. 예시의 TCI `0xA064`에서는 PCP가 5, DEI가 0, VID가 100이다. VLAN 태그의 **비트** 배치는 다이어그램 5와 같다.

```memory-table
{"label": "The 4-byte 802.1Q tag shown as two 16-bit words. The first word is the TPID (16 bits). The second word is the TCI, with PCP (3 bits) in bits 15-13, DEI (1 bit) in bit 12 and VID (12 bits) in bits 11-0.", "unit": "bit", "cols": 16, "order": "desc", "fields": [["TPID (16 bits)", 16], ["VID (12 bits)", 12, "purple"], ["DEI", 1, "purple"], ["PCP (3 bits)", 3, "purple"]]}
```

TCI 마스크와 `VLAN_ETH_HLEN`의 정의는 인용 21과 같다.

<!-- source-ref id="if_vlan" -->
```c
#define VLAN_HLEN	4		/* The additional bytes required by VLAN
					 * (in addition to the Ethernet header)
					 */
#define VLAN_ETH_HLEN	18		/* Total octets in header.	 */ /* [!hl] */

/* ... */

#define VLAN_PRIO_MASK		0xe000 /* Priority Code Point */ /* [!hl] */
#define VLAN_PRIO_SHIFT		13
#define VLAN_CFI_MASK		0x1000 /* Canonical Format Indicator / Drop Eligible Indicator */ /* [!hl] */
#define VLAN_VID_MASK		0x0fff /* VLAN Identifier */ /* [!hl] */
```

## MAC 주소 블록과 장치 주소 설정

### IEEE 주소 블록 할당

IEEE RA(Registration Authority)는 MA-L(MAC Address Block Large)에서 조직에 앞 24비트인 OUI를 할당한다. OUI(Organizationally Unique Identifier)는 블록을 할당받은 조직을 식별한다. 조직은 뒤 24비트인 extension을 정해 주소를 최대 $2^{24}$개 만들 수 있다[^12]. MA-L 주소의 비트 배치와 첫 바이트의 U/L 및 I/G 위치는 다이어그램 6과 같다.

```canvas
{"label": "A 48-bit MAC address from an MA-L assignment: the first three bytes are the OUI and the last three are the extension. Counting from the most significant bit of the first byte, the 7th bit is U/L and the 8th bit is I/G.",
 "items": [
  {"row": "addr", "x": 0, "y": 60, "h": 52, "cells": [
   {"w": 100, "label": "byte 1"},
   {"w": 100, "label": "byte 2"},
   {"w": 100, "label": "byte 3"},
   {"w": 100, "label": "byte 4"},
   {"w": 100, "label": "byte 5"},
   {"w": 100, "label": "byte 6"}
  ]},
  {"line": ["addr|0.top", [0, 16]]},
  {"line": ["addr|3.top", [300, 16]]},
  {"line": ["addr|6.top", [600, 16]]},
  {"dimension": [[0, 24], [300, 24]], "label": "MA-L prefix (24-bit OUI)"},
  {"dimension": [[300, 24], [600, 24]], "label": "extension (24 bits)"},
  {"row": "bits", "x": 0, "y": 200, "h": 52, "cells": [
   {"w": 200, "label": "1st–6th bits"},
   {"w": 100, "label": ["U/L", "7th bit"], "fill": "area"},
   {"w": 100, "label": ["I/G", "8th bit"], "fill": "area"}
  ]},
  {"line": ["addr|0.bottom", "bits|0.top"], "dash": true},
  {"line": ["addr|1.bottom", "bits|3.top"], "dash": true}
 ]}
```

OUI는 MA-L 공개 할당 목록에서 확인할 수 있다[^12][^19]. IEEE RA가 할당하는 24비트 OUI에서 첫 바이트의 하위 두 비트는 모두 0으로 확정된다. 즉, 조직이 OUI를 그대로 MAC 주소의 앞 3바이트에 쓰면 I/G 비트와 U/L 비트가 모두 0인, 전역적이면서도 개별 장치를 식별할 수 있는 주소가 된다[^12].

OUI를 받은 조직은 첫 바이트의 I/G 비트를 1로 바꿔 자기 블록에 대응하는 전역 그룹 주소를 만들 수 있다[^12]. 표 2에서 본 IPv4 멀티캐스트 대역은 IANA의 OUI `00:00:5E`에서 I/G 비트를 1로 바꾼 예이다([RFC 9542 2.1.3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-2.1.3))[^5].

주소의 뒤 3바이트인 extension은 OUI를 받은 조직이 자기 블록 안에서 정한다. 조직은 전역 개별 주소가 서로 겹치지 않도록 인터페이스마다 다른 extension을 할당한다[^12].

비유하면 OUI는 제조사를, extension은 그 제조사가 개별 장비마다 매기는 일련번호를 가리키는 셈이며, 이 비유는 전역 개별 주소에만 맞는다. 다만 번호는 제품 하나가 아니라 인터페이스 하나마다 붙어 포트가 여럿인 NIC는 주소도 여럿이고, IEEE RA는 extension의 할당 방식을 통제하지 않으므로 번호를 매기는 방식과 순서, 유일성 관리는 모두 번호를 할당받은 조직의 몫이다[^12].

한 조직이 OUI를 여러 개 받기도 해서, 같은 목록에서 Cisco Systems는 1,000개가 넘고 Intel은 600개가 넘는다[^19]. 유선 NIC과 무선 AP로 잘 알려진 제조사의 OUI를 하나씩 들면 표 4와 같다.

| OUI | 등록 조직 |
|---|---|
| `00:00:0C` | Cisco Systems, Inc |
| `00:09:5B` | NETGEAR |
| `00:0C:E7` | MediaTek Inc |
| `00:10:18` | Broadcom |
| `00:1B:21` | Intel Corporate |
| `00:A0:C6` | Qualcomm Inc. |
| `00:E0:4C` | REALTEK SEMICONDUCTOR CORP. |
| `24:A4:3C` | Ubiquiti Inc |
| `50:C7:BF` | TP-LINK TECHNOLOGIES CO.,LTD. |

MA-M(MAC Address Block Medium)에서 IEEE RA는 자신이 보유한 24비트 OUI로 시작하는 28비트 접두부를 조직에 할당한다. 조직이 정하는 extension은 뒤 20비트이며, 주소를 최대 $2^{20}$개 만들 수 있다([IEEE RA 지침 7쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=7), [8쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=8))[^12]. MA-M 주소의 비트 배치는 다이어그램 7과 같다.

```canvas
{"label": "MA-M: the struck-through label marks the IEEE RA's 24-bit OUI as insufficient for lookup. The registry lookup uses the full 28-bit prefix. The organization sets the remaining 20 bits.",
 "items": [
  {"row": "addr", "x": 0, "y": 60, "h": 52, "cells": [
   {"w": 350, "label": ["MA-M prefix", "28 bits"], "fill": "area"},
   {"w": 250, "label": ["extension", "20 bits"]}
  ]},
  {"line": ["addr|0.top", [0, 16]], "tone": "red"},
  {"line": ["addr.top", [300, 16]], "tone": "red"},
  {"dimension": [[0, 24], [300, 24]], "label": "IEEE RA OUI (24 bits)", "tone": "red"},
  {"line": [[57, 11], [243, 11]], "tone": "red"},
  {"line": ["addr|0.bottom", "addr|0.top", "addr|2.top", "addr|2.bottom", "addr|0.bottom"]}
 ]}
```

MA-S(MAC Address Block Small)에서 IEEE RA는 자신이 보유한 24비트 OUI로 시작하는 36비트 접두부(OUI-36)를 조직에 할당한다. 조직이 정하는 extension은 뒤 12비트이며, 주소를 최대 $2^{12}$개 만들 수 있다([IEEE RA 지침 7쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=7))[^12]. MA-S 주소의 비트 배치는 다이어그램 8과 같다.

```canvas
{"label": "MA-S: the struck-through label marks the IEEE RA's 24-bit OUI as insufficient for lookup. The registry lookup uses the full 36-bit prefix (OUI-36). The organization sets the remaining 12 bits.",
 "items": [
  {"row": "addr", "x": 0, "y": 60, "h": 52, "cells": [
   {"w": 450, "label": ["MA-S prefix", "36 bits"], "fill": "area"},
   {"w": 150, "label": ["extension", "12 bits"]}
  ]},
  {"line": ["addr|0.top", [0, 16]], "tone": "red"},
  {"line": ["addr.top", [300, 16]], "tone": "red"},
  {"dimension": [[0, 24], [300, 24]], "label": "IEEE RA OUI (24 bits)", "tone": "red"},
  {"line": [[57, 11], [243, 11]], "tone": "red"},
  {"line": ["addr|0.bottom", "addr|0.top", "addr|2.top", "addr|2.bottom", "addr|0.bottom"]}
 ]}
```

Large·Medium·Small은 각 블록에서 만들 수 있는 주소 수를 가리킨다. MAC 주소는 48비트이므로, IEEE가 정하는 접두부가 짧을수록 조직이 정할 수 있는 비트가 많아진다. 표 5에서 볼 수 있듯이 **MA-L은 접두부가 가장 짧고 주소 블록은 가장 크다**[^20].

| 블록 | IEEE가 정하는 접두부 | 조직이 정하는 비트 | 주소 수 |
|---|---|---|---|
| MA-L | 24비트 | 24비트 | $2^{24}$ = 16,777,216개 |
| MA-M | 28비트 | 20비트 | $2^{20}$ = 1,048,576개 |
| MA-S | 36비트 | 12비트 | $2^{12}$ = 4,096개 |

### MA-L, MA-M, MA-S 조회 순서

48비트 전역 개별 MAC 주소의 할당 유형은 IEEE 공개 할당 목록에서 접두부를 대조해 확인한다. **먼저 일치한 블록에서 조회를 마치려면 조직에 할당한 48비트 주소 범위가 서로 겹치지 않아야 한다.** 예를 들어 이미 조직에 할당한 28비트 MA-M 접두부 아래에 별도의 36비트 MA-S 블록을 할당하면, MA-S의 주소 전체가 그 MA-M 범위에 들어간다.

IEEE RA는 MA-M과 MA-S에 쓰는 24비트 OUI를 자신이 보유해 일반 조직에 할당하는 MA-L 범위와 구분한다([IEEE RA 지침 4쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=4), [7쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=7), [8쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=8))[^12]. IEEE RA는 할당이 겹치지 않도록 관리하며, 지침에는 실제 중복이 발생할 가능성도 명시한다([IEEE RA 지침 2쪽 각주 1](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=2))[^12].

이 글에서는 **MA-L → MA-M → MA-S** 순서로 조회한다([IEEE RA 지침 9쪽 각주 4](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=9))[^12].

1. **MA-L** 목록에서 앞 **24비트**를 찾는다. 조직에 할당한 항목과 일치하면 그 조직을 확인하고 조회를 마친다. IEEE RA가 소규모 블록 할당에 쓰는 OUI와 일치하거나 일치 항목이 없으면 MA-M으로 넘어간다.
2. **MA-M** 목록에서 앞 **28비트**를 찾는다. 일치하는 항목이 있으면 조회를 마친다. 일치 항목이 없으면 MA-S로 넘어간다.
3. **MA-S** 목록에서 앞 **36비트**를 찾는다. 일치하는 항목이 있으면 조회를 마친다. 일치 항목이 없으면 세 공개 할당 목록에서 해당 블록을 찾지 못한 것이다.

### 리눅스 커널의 장치 MAC 주소 설정

#### 장치 MAC 주소의 유효성 검사

Ethernet 장치에 개별 주소를 설정할 때는 I/G 비트가 0이어야 한다. 장치의 주소를 바꾸는 `eth_prepare_mac_addr_change()`는 `is_valid_ether_addr()`로 새 주소를 검사하고 유효하지 않으면 `-EADDRNOTAVAIL`을 돌려준다([`net/ethernet/eth.c:272`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/ethernet/eth.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n272))[^2].

<!-- source-ref id="eth_prepare_mac_addr_change" -->
```c
int eth_prepare_mac_addr_change(struct net_device *dev, void *p)
{
	struct sockaddr *addr = p;

	if (!(dev->priv_flags & IFF_LIVE_ADDR_CHANGE) && netif_running(dev))
		return -EBUSY;
	if (!is_valid_ether_addr(addr->sa_data)) /* [!hl] */
		return -EADDRNOTAVAIL; /* [!hl] */
	return 0;
}
```

`is_valid_ether_addr()`는 브로드캐스트를 포함한 그룹 주소와 모든 비트가 0인 주소를 걸러 낸다([`include/linux/etherdevice.h:205`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/etherdevice.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n205))[^2].

<!-- source-ref id="is_valid_ether_addr" -->
```c
static inline bool is_valid_ether_addr(const u8 *addr)
{
	/* FF:FF:FF:FF:FF:FF is a multicast address so we don't need to
	 * explicitly check for it here. */
	return !is_multicast_ether_addr(addr) && !is_zero_ether_addr(addr); /* [!hl] */
}
```

#### veth의 로컬 주소 할당

U/L 비트가 1인 로컬 주소는 전역에서 유일하지 않으며, 쓰이는 범위 안에서 겹치지 않게 하는 일은 네트워크 관리자의 몫이다[^12]. 리눅스 커널의 veth처럼 소프트웨어로 만든 가상 Ethernet 장치에는 제조사가 기록한 주소가 없다. 그래서 주소를 지정하지 않고 veth 쌍을 만들면, veth 드라이버는 `eth_hw_addr_random()`으로 두 장치에 로컬 개별 주소를 무작위로 할당한다([`drivers/net/veth.c:1865`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/veth.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1865), [`drivers/net/veth.c:1894`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/veth.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1894), `veth_newlink()`)[^2].

<!-- source-ref id="veth_newlink" -->
```c
static int veth_newlink(struct net_device *dev,
			struct rtnl_newlink_params *params,
			struct netlink_ext_ack *extack)
{
	struct net *peer_net = rtnl_newlink_peer_net(params);
	struct nlattr **data = params->data;
	struct nlattr **tb = params->tb;

/* ... */

	if (!ifmp || !tbp[IFLA_ADDRESS])
		eth_hw_addr_random(peer); /* [!hl] */

/* ... */

	if (tb[IFLA_ADDRESS] == NULL)
		eth_hw_addr_random(dev); /* [!hl] */
```

`eth_hw_addr_random()`([`include/linux/etherdevice.h:275`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/etherdevice.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n275))은 `eth_random_addr()`가 만든 주소를 장치에 넣는다[^2]. `eth_random_addr()`([`include/linux/etherdevice.h:237`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/etherdevice.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n237))는 리눅스 커널이 MAC 주소를 무작위로 만드는 함수이다[^2]. 이 함수는 난수 6바이트를 만든 뒤 I/G 비트를 0으로, U/L 비트를 1로 바꾼다.

<!-- source-ref id="eth_random_addr" -->
```c
static inline void eth_random_addr(u8 *addr)
{
	get_random_bytes(addr, ETH_ALEN);
	addr[0] &= 0xfe;	/* clear multicast bit */ /* [!hl] */
	addr[0] |= 0x02;	/* set local assignment bit (IEEE802) */ /* [!hl] */
}

/* ... */

static inline void eth_hw_addr_random(struct net_device *dev)
{
	u8 addr[ETH_ALEN];

	eth_random_addr(addr); /* [!hl] */
	__dev_addr_set(dev, addr, ETH_ALEN); /* [!hl] */
	dev->addr_assign_type = NET_ADDR_RANDOM;
}
```

## 패킷 캡처로 보는 헤더와 캡슐화

앞에서 다룬 필드를 실제로 주고받은 프레임에서 확인한다. Ethernet과 L2 계층 분석에는 tcpdump, TShark(Wireshark), arping 세 도구를 쓴다. TShark는 Wireshark의 명령행 패킷 분석기로, 네트워크에서 패킷을 캡처하거나 저장된 캡처 파일을 읽어 해석한 결과를 출력한다([TShark 매뉴얼 DESCRIPTION](https://www.wireshark.org/docs/man-pages/tshark.html#_description))[^21]. tcpdump로 저장한 파일은 TShark와 Wireshark 화면에서 그대로 열 수 있다.

### 실습 환경

이 실습의 요지는 Ethernet 프레임을 주고받는 두 장치를 가상으로 만드는 것이다. 캡처에 실제 장비의 주소가 들어가지 않도록, 이 글을 쓴 리눅스 호스트에서 docker 컨테이너 두 개를 띄우고 외부로 나가는 경로가 없는 브리지 네트워크에 연결했다. `--internal`로 만든 네트워크는 외부 접근이 막힌다([docker network create](https://docs.docker.com/reference/cli/docker/network/create/))[^22]. IP 주소는 문서용으로 예약된 TEST-NET-1 대역 `192.0.2.0/24`에서 골랐다([RFC 5737 3절](https://www.rfc-editor.org/rfc/rfc5737.html#section-3))[^23]. 호스트 안의 구성은 다이어그램 9와 같다. 컨테이너 C는 뒤의 TCP와 HTTP 예시에서 HTTP 서버로만 쓴다.

```canvas
{"label": "The capture setup on the Linux host with docker: containers A (eth0, 192.0.2.10, 3a:e8:d8:f0:71:d5), B (eth0, 192.0.2.20, 32:ce:10:ba:98:b3) and C (eth0, 192.0.2.30, 62:7d:31:ad:e1:41, the HTTP server) each connect through a veth pair to the docker bridge br-c36541697d32 (192.0.2.1/24) in the host network namespace. The network is internal, so no route leads from the bridge to the host NIC. tcpdump captures on eth0 of container A.",
 "items": [
  {"line": [[0, 0], [700, 0], [700, 450], [0, 450], [0, 0]]},
  {"text": "Linux host (host network namespace)", "x": 16, "y": 22, "role": "note"},
  {"box": "br", "x": 230, "y": 56, "w": 240, "h": 96, "label": ["docker bridge", "br-c36541697d32", "192.0.2.1/24"], "fill": "area"},
  {"row": "a", "x": 20, "y": 260, "h": 96, "cells": [{"w": 200, "label": ["container A eth0", "192.0.2.10", "3a:e8:d8:f0:71:d5"], "line": "dashed"}]},
  {"row": "b", "x": 250, "y": 260, "h": 96, "cells": [{"w": 200, "label": ["container B eth0", "192.0.2.20", "32:ce:10:ba:98:b3"], "line": "dashed"}]},
  {"row": "c", "x": 480, "y": 260, "h": 96, "cells": [{"w": 200, "label": ["container C eth0", "192.0.2.30", "62:7d:31:ad:e1:41"], "line": "dashed"}]},
  {"arrow": ["br.left", [120, 104], [120, 260]], "head": "none", "label": {"text": "veth8497b47", "segment": 1, "side": "left"}},
  {"arrow": ["br.bottom", [350, 260]], "head": "none", "label": {"text": "vethd09e28f", "side": "right"}},
  {"arrow": ["br.right", [580, 104], [580, 260]], "head": "none", "label": {"text": "veth035de73", "segment": 1, "side": "right"}},
  {"text": "tcpdump -i eth0", "x": 120, "y": 384, "anchor": "middle", "role": "note"},
  {"box": "nic", "x": 500, "y": 384, "w": 180, "h": 44, "label": "host NIC"},
  {"text": "no route (internal)", "x": 486, "y": 406, "anchor": "end", "role": "note"}
 ]}
```

두 컨테이너는 각자의 network namespace를 쓰므로, 같은 Ethernet 브리지에 연결된 별개의 장치처럼 동작한다. 컨테이너 쪽 `eth0`는 veth 쌍의 한쪽 끝이고, 다른 끝은 docker가 호스트에 만든 브리지 `br-c36541697d32`에 붙어 있다. 이 구성은 다음 명령으로 만들었다. `$NET`, `$A`, `$B`, `$C`는 네트워크와 세 컨테이너의 이름이다. `$IMG`는 Ubuntu 26.04에 iproute2, iputils-ping, iputils-arping, tcpdump, tshark를 설치한 이미지이고, `$IMG2`는 `$IMG`에 python3를 더하고 `/srv/index.html`에 `hello`를 써 둔 이미지이다. C는 이 이미지의 Python `http.server`로 HTTP 서버를 실행한다. 관리용 label 옵션은 생략했다.

```bash
docker network create --internal --subnet 192.0.2.0/24 "$NET"
docker run -d --name "$A" --network "$NET" --ip 192.0.2.10 --cap-add NET_RAW --cap-add NET_ADMIN "$IMG" sleep infinity
docker run -d --name "$B" --network "$NET" --ip 192.0.2.20 --cap-add NET_RAW --cap-add NET_ADMIN "$IMG" sleep infinity
docker run -d --name "$C" --network "$NET" --ip 192.0.2.30 --cap-add NET_RAW --cap-add NET_ADMIN "$IMG2" python3 -m http.server 80 -d /srv
```

`--ip`는 컨테이너의 IPv4 주소를 고정하고, `--cap-add`는 컨테이너에 Linux capability를 더한다([docker container run](https://docs.docker.com/reference/cli/docker/container/run/))[^24]. 이후의 명령은 모두 `docker exec`로 실행 중인 컨테이너 안에서 실행한다([docker container exec](https://docs.docker.com/reference/cli/docker/container/exec/))[^25]. podman에서도 `docker`를 `podman`으로 바꾸면 이 장의 명령이 그대로 동작한다. podman CLI도 `network create`의 `--internal`과 `--subnet`, `run`의 `--ip`와 `--cap-add`, `exec`의 `-d`를 같은 뜻으로 받는다([podman-network-create `--internal`](https://docs.podman.io/en/v6.2.1/markdown/podman-network-create.1.html#internal); [podman-run `--ip`](https://docs.podman.io/en/v6.2.1/markdown/podman-run.1.html#ip-ipv4); [podman-exec DESCRIPTION](https://docs.podman.io/en/v6.2.1/markdown/podman-exec.1.html#description))[^26][^27][^28]. `--cap-add`는 두 CLI에서 모두 받는 형태로, 능력마다 한 번씩 적었다. 차이는 브리지의 위치이다. 이 호스트에서 확인한 결과, docker 29.10은 브리지를 호스트의 network namespace에 만들었고, root 권한 없이 실행한 podman 6.2는 브리지 `podman1`을 podman이 따로 만든 network namespace 안에 두었다. 컨테이너 쪽의 `eth0`와 이 장의 캡처 결과는 두 경우에 같은 구조였다.

토폴로지에 나온 인터페이스는 `ifconfig`로 확인할 수 있다. `ifconfig`는 net-tools 패키지에 들어 있으므로, 이 실습에서는 컨테이너에 net-tools를 더 설치했다. 세 컨테이너의 `eth0`는 다음과 같다.

```bash
docker exec "$A" ifconfig eth0
docker exec "$B" ifconfig eth0
docker exec "$C" ifconfig eth0
```

```text
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.0.2.10  netmask 255.255.255.0  broadcast 192.0.2.255
        ether 3a:e8:d8:f0:71:d5  txqueuelen 0  (Ethernet)
        RX packets 74  bytes 7750 (7.7 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 14  bytes 803 (803.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.0.2.20  netmask 255.255.255.0  broadcast 192.0.2.255
        ether 32:ce:10:ba:98:b3  txqueuelen 0  (Ethernet)
        RX packets 64  bytes 6908 (6.9 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 6  bytes 260 (260.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.0.2.30  netmask 255.255.255.0  broadcast 192.0.2.255
        ether 62:7d:31:ad:e1:41  txqueuelen 0  (Ethernet)
        RX packets 68  bytes 7275 (7.2 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 11  bytes 804 (804.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

브리지는 컨테이너가 아니라 호스트에 있으므로, 호스트에서 `ifconfig`를 실행한다. 브리지의 주소 `192.0.2.1`은 `docker network inspect`가 이 네트워크의 게이트웨이로 보여 주는 주소와 같다.

```bash
ifconfig br-c36541697d32
```

```text
br-c36541697d32: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.0.2.1  netmask 255.255.255.0  broadcast 192.0.2.255
        inet6 fe80::7422:87ff:feb7:87ff  prefixlen 64  scopeid 0x20<link>
        ether 76:22:87:b7:87:ff  txqueuelen 0  (Ethernet)
        RX packets 11  bytes 308 (308.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 46  bytes 5820 (5.6 KiB)
        TX errors 0  dropped 1 overruns 0  carrier 0  collisions 0
```

컨테이너 A의 `eth0` MAC 주소 `3a:e8:d8:f0:71:d5`와 컨테이너 B의 `eth0` MAC 주소 `32:ce:10:ba:98:b3`에서 첫 바이트 `0x3A`(`00111010`)와 `0x32`(`00110010`)는 최상위 비트부터 센 7번째 비트(U/L)가 1이고 8번째 비트(I/G)가 0이다. 즉, 두 주소는 제조사가 할당한 주소가 아니라 소프트웨어가 정한 로컬 개별 주소이며, 표 1에서 보았다시피 목적지와 출발지에 모두 쓸 수 있는 종류이다.

### tcpdump로 헤더 읽기

컨테이너 A의 tcpdump로 `eth0`의 프레임을 파일에 저장하는 동안, A에서 B로 ping을 한 번 보냈다. `docker exec -d`는 명령을 백그라운드에서 실행한다[^25]. tcpdump의 `-w`는 패킷을 해석하지 않고 파일에 그대로 쓰고, 필터 `arp or icmp`는 ARP 패킷과 IPv4 ICMP 패킷만 남긴다. `-nn`은 주소와 포트 번호를 이름으로 바꾸지 않게 한다([tcpdump 매뉴얼 OPTIONS](https://www.tcpdump.org/manpages/tcpdump.1.html#lbAE))[^29]. `ping`의 `-s 8`은 ICMP 데이터를 8바이트로 줄여 프레임을 짧게 만든다.

```bash
docker exec -d "$A" tcpdump -i eth0 -nn -w /tmp/eth.pcap 'arp or icmp'
docker exec "$A" ping -c 1 -s 8 192.0.2.20
```

```text
PING 192.0.2.20 (192.0.2.20) 8(36) bytes of data.
16 bytes from 192.0.2.20: icmp_seq=1 ttl=64

--- 192.0.2.20 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
```

몇 초 뒤 `docker exec "$A" pkill -INT -x tcpdump`로 캡처를 멈추고, 저장한 파일을 `-r`로 읽었다. `-e`는 줄마다 MAC 주소 같은 링크 계층 헤더를 출력하고, `-xx`는 링크 계층 헤더를 포함한 패킷 데이터를 16진수로 출력한다[^29]. 파일에는 프레임 6개가 저장됐으며, 처음 두 프레임은 ARP 요청과 응답이다.

```bash
docker exec "$A" tcpdump -r /tmp/eth.pcap -e -nn -xx
```

```text
00:59:20.575121 3a:e8:d8:f0:71:d5 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.0.2.20 tell 192.0.2.10, length 28
	0x0000:  ffff ffff ffff 3ae8 d8f0 71d5 0806 0001
	0x0010:  0800 0604 0001 3ae8 d8f0 71d5 c000 020a
	0x0020:  0000 0000 0000 c000 0214
00:59:20.575167 32:ce:10:ba:98:b3 > 3a:e8:d8:f0:71:d5, ethertype ARP (0x0806), length 42: Reply 192.0.2.20 is-at 32:ce:10:ba:98:b3, length 28
	0x0000:  3ae8 d8f0 71d5 32ce 10ba 98b3 0806 0001
	0x0010:  0800 0604 0002 32ce 10ba 98b3 c000 0214
	0x0020:  3ae8 d8f0 71d5 c000 020a
```

요약 줄은 출발지 주소를 `>` 앞에 먼저 적지만, 16진수 덤프는 프레임에 담긴 순서 그대로 목적지 6바이트 `ffff ffff ffff`, 출발지 6바이트 `3ae8 d8f0 71d5`, EtherType 2바이트 `0806`으로 시작한다. A는 `192.0.2.20`의 MAC 주소를 모르므로 ARP 요청의 목적지를 브로드캐스트 주소로 두어 같은 Ethernet의 모든 장치가 받게 하고, B는 응답을 A의 개별 주소 `3a:e8:d8:f0:71:d5`로 보낸다[^13]. 표 3에서 보았다시피, 두 프레임의 EtherType `0x0806`은 헤더 뒤의 데이터가 ARP 패킷이라는 뜻이다.

ARP 패킷의 두 번째 필드 `0800`은 ARP가 찾는 주소의 프로토콜 종류이며, Ethernet에서는 EtherType 값을 그대로 쓴다([RFC 826 Packet format](https://www.rfc-editor.org/rfc/rfc826.html))[^13]. 즉, `0x0800`은 Ethernet 헤더에서는 데이터가 IPv4 패킷이라는 뜻이고, ARP 패킷 안에서는 찾는 주소가 IPv4 주소라는 뜻이다. A의 MAC 주소는 ARP 패킷 안의 보낸 쪽 하드웨어 주소 필드(`3ae8 d8f0 71d5`)에 한 번 더 들어 있다. 약 5초 뒤에는 B가 `192.0.2.10`을 묻는 ARP 요청과 A의 응답이 더 캡처됐다. 이 요청의 목적지는 브로드캐스트 주소가 아니라 A의 개별 주소였다.

두 ARP 프레임의 길이는 Ethernet 헤더 14바이트와 ARP 패킷 28바이트를 더한 42바이트이다. 인용 3에서 본 최소 길이 `ETH_ZLEN`(60바이트)보다 짧은데도 패딩이 없고, 프레임 앞의 preamble과 SFD, 끝의 FCS도 없다. 실제 NIC에서 FCS까지 캡처하는 방법은 다음 장에서 다룬다.

### TShark로 필드 해석하기

TShark에 `-V`를 주면 패킷마다 필드를 펼친 상세 보기를 출력한다([TShark 매뉴얼 OPTIONS](https://www.wireshark.org/docs/man-pages/tshark.html#_options))[^21]. 같은 파일에서 프레임 1의 Ethernet 부분은 다음과 같다.

```bash
docker exec "$A" tshark -r /tmp/eth.pcap -V
```

```text
Ethernet II, Src: 3a:e8:d8:f0:71:d5 (3a:e8:d8:f0:71:d5), Dst: Broadcast (ff:ff:ff:ff:ff:ff)
    Destination: Broadcast (ff:ff:ff:ff:ff:ff)
        .... ..1. .... .... .... .... = LG bit: Locally administered address (this is NOT the factory default)
        .... ...1 .... .... .... .... = IG bit: Group address (multicast/broadcast)
    Source: 3a:e8:d8:f0:71:d5 (3a:e8:d8:f0:71:d5)
        .... ..1. .... .... .... .... = LG bit: Locally administered address (this is NOT the factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Type: ARP (0x0806)
```

`LG bit`는 U/L 비트이고 `IG bit`는 I/G 비트이다. TShark는 목적지 주소와 출발지 주소의 두 비트를 똑같이 해석한다. 표 1에서 보았다시피, 목적지 브로드캐스트 주소는 두 비트가 모두 1인 로컬 그룹 주소이고, 출발지 주소는 U/L 비트만 1인 로컬 개별 주소이다.

### arping으로 L2 확인하기와 세 도구 비교

앞의 두 도구인 tcpdump와 TShark는 인터페이스를 지나가는 프레임을 수동으로 받아 읽는다. 따라서 트래픽이 발생하지 않으면 아무것도 잡지 못하며, 이웃 캐시에 `192.0.2.20`의 MAC 주소가 이미 들어 있으면 `ping`은 ARP를 다시 보내지 않고 곧바로 ICMP(`0x0800`) 프레임만 보낸다. 반면 `arping`은 상위 IP 계층의 ICMP를 거치지 않고 지정한 인터페이스로 ARP 요청 프레임(`0x0806`)을 직접 만들어 보내는 능동 도구이다. `-I`는 송신 인터페이스를, `-c`는 요청 횟수를 지정한다.

```bash
docker exec "$A" arping -I eth0 -c 2 192.0.2.20
```

같은 케이스에서 A가 B(`192.0.2.20`)에 `arping`을 보내면 첫 요청은 목적지 MAC 주소가 브로드캐스트(`ff:ff:ff:ff:ff:ff`)인 ARP 요청 프레임으로 나간다. B가 응답해 MAC 주소 `32:ce:10:ba:98:b3`을 알려 주면, 두 번째 요청부터는 목적지를 그 개별 MAC 주소로 바꿔 보낸다. 모든 요청을 브로드캐스트로 유지하려면 `-b`를 붙이고, 응답을 기다리지 않고 같은 링크의 이웃 ARP 캐시를 갱신하는 무요청(unsolicited) ARP를 보내려면 요청 형식에 `-U`, 응답 형식에 `-A`를 쓴다. 상대 방화벽이 ICMP를 차단하거나 이웃 캐시가 이미 채워져 있어도 `arping`으로 L2 도달성과 IP–MAC 매핑을 바로 확인할 수 있다.

컨테이너 A가 B의 MAC 주소를 확인하는 같은 L2 ARP 케이스에서 세 도구가 다루는 범위와 출력의 차이는 표 6과 같다.

| 도구 | 동작 방식 | 같은 케이스(A→B ARP)에서 보여 주는 내용 | 적합한 용도 |
|---|---|---|---|
| `tcpdump` | 수동 캡처 | `-e -nn -xx`로 요약 줄(`출발지 > 목적지`, `ethertype`, 길이)과 프레임 전체의 원시 16진수 바이트 | 서버에서 빠르게 L2 프레임을 확인하거나 `.pcap`으로 저장할 때 |
| `TShark` (Wireshark) | 수동 캡처·해석 | `-V`로 Ethernet 헤더의 U/L·I/G 비트, EtherType, ARP 필드와 중첩 계층을 트리 구조로 풀어 표시 | 비트 플래그나 여러 계층이 겹친 프레임을 정밀하게 해부할 때 |
| `arping` | 능동 프로브 | ARP 요청(`0x0806`)을 직접 전송해 응답한 상대의 MAC 주소와 왕복 시간을 출력 | ICMP 차단·캐시 상태와 무관하게 L2 도달성과 MAC 매핑을 시험할 때 |

세 도구는 서로 대체하기보다 역할이 나뉜다. L2 링크에서 어느 MAC 주소가 응답하는지 먼저 시험할 때는 `arping`을 쓰고, 실제로 오간 바이트와 프레임 순서를 가볍게 기록할 때는 `tcpdump`를, 저장한 `.pcap`의 비트 필드와 상위 계층 캡슐화까지 풀어 볼 때는 `TShark`나 Wireshark를 쓴다.

### ICMP 프레임의 캡슐화

프레임 3은 ping의 ICMP echo 요청이다. TShark는 이 프레임의 프로토콜 계층을 `eth:ethertype:ip:icmp:data`로 표시한다. Ethernet 프레임의 데이터에 IPv4 패킷이 있고, IPv4 패킷의 데이터에 ICMP 메시지가 있으며, ICMP 메시지의 데이터에 ping이 채운 8바이트가 있다는 뜻이다. tcpdump가 출력한 프레임 3은 다음과 같다.

```text
00:59:20.575170 3a:e8:d8:f0:71:d5 > 32:ce:10:ba:98:b3, ethertype IPv4 (0x0800), length 50: 192.0.2.10 > 192.0.2.20: ICMP echo request, id 44613, seq 1, length 16
	0x0000:  32ce 10ba 98b3 3ae8 d8f0 71d5 0800 4500
	0x0010:  0024 5e05 4000 4001 58b5 c000 020a c000
	0x0020:  0214 0800 3da9 ae45 0001 0001 0203 0405
	0x0030:  0607
```

50바이트에서 각 계층이 앞 계층의 데이터 안에 들어가는 모양은 다이어그램 10과 같다.

```canvas
{"label": "Frame 3, a 50-byte ICMP echo request, as nested layers: a 14-byte Ethernet header whose EtherType 0x0800 marks its 36-byte data as an IPv4 packet; a 20-byte IPv4 header whose Protocol 1 marks its 16-byte data as an ICMP message; an 8-byte ICMP header followed by 8 bytes of ping data",
 "items": [
  {"row": "eth", "x": 0, "y": 60, "h": 56, "cells": [{"w": 196, "label": ["Ethernet header", "14 bytes"], "fill": "blue"}, {"w": 504, "label": ["data: IPv4 packet", "36 bytes"]}]},
  {"row": "ip", "x": 196, "y": 160, "h": 56, "cells": [{"w": 280, "label": ["IPv4 header", "20 bytes"], "fill": "green"}, {"w": 224, "label": ["data: ICMP", "16 bytes"]}]},
  {"row": "icmp", "x": 476, "y": 260, "h": 56, "cells": [{"w": 112, "label": ["ICMP", "8 bytes"], "fill": "orange"}, {"w": 112, "label": ["data", "8 bytes"], "fill": "purple"}]},
  {"line": [[196, 116], [196, 160]], "dash": true},
  {"line": [[700, 116], [700, 160]], "dash": true},
  {"line": [[476, 216], [476, 260]], "dash": true},
  {"line": [[700, 216], [700, 260]], "dash": true},
  {"text": "EtherType 0x0800", "x": 182, "y": 188, "anchor": "end", "role": "note"},
  {"text": "Protocol 1", "x": 462, "y": 288, "anchor": "end", "role": "note"}
 ]}
```

각 계층의 머리 부분에는 그 계층의 데이터에 무엇이 들었는지 알리는 값이 있다. 표 3에서 보았다시피 Ethernet 헤더의 EtherType `0x0800`은 데이터가 IPv4 패킷임을 알리고, IPv4 헤더의 Protocol `1`은 데이터가 ICMP 메시지임을 알린다([RFC 791 3.1절](https://www.rfc-editor.org/rfc/rfc791.html#section-3.1); [RFC 792 2쪽](https://www.rfc-editor.org/rfc/rfc792.html#page-2))[^30][^31]. ICMP 헤더의 Type `8`은 이 메시지가 echo 요청이라는 뜻이다([RFC 792 14쪽](https://www.rfc-editor.org/rfc/rfc792.html#page-14))[^31]. 프레임 3의 필드 값은 표 7과 같다.

| 오프셋 | 계층 | 필드 | 값 | 의미 |
|---|---|---|---|---|
| 0–5 | Ethernet | Destination | `32:ce:10:ba:98:b3` | B의 `eth0` |
| 6–11 | Ethernet | Source | `3a:e8:d8:f0:71:d5` | A의 `eth0` |
| 12–13 | Ethernet | EtherType | `0x0800` | 데이터는 IPv4 패킷 |
| 14 | IPv4 | Version, IHL | `0x45` | 버전 4, 헤더 5 × 4 = 20바이트 |
| 15 | IPv4 | Type of Service | `0x00` | 기본값 |
| 16–17 | IPv4 | Total Length | `0x0024` | IPv4 패킷 36바이트 |
| 18–19 | IPv4 | Identification | `0x5E05` | 조각 재조립용 식별자 |
| 20–21 | IPv4 | Flags, Fragment Offset | `0x4000` | Don't Fragment, 오프셋 0 |
| 22 | IPv4 | Time to Live | `0x40` | 64 |
| 23 | IPv4 | Protocol | `0x01` | 데이터는 ICMP 메시지 |
| 24–25 | IPv4 | Header Checksum | `0x58B5` | 헤더 체크섬 |
| 26–29 | IPv4 | Source Address | `c0 00 02 0a` | `192.0.2.10` |
| 30–33 | IPv4 | Destination Address | `c0 00 02 14` | `192.0.2.20` |
| 34 | ICMP | Type | `0x08` | echo 요청 |
| 35 | ICMP | Code | `0x00` | 0 |
| 36–37 | ICMP | Checksum | `0x3DA9` | ICMP 메시지 체크섬 |
| 38–39 | ICMP | Identifier | `0xAE45` | 요청과 응답을 짝짓는 값 44613 |
| 40–41 | ICMP | Sequence Number | `0x0001` | 1 |
| 42–49 | 데이터 | — | `00 01 … 07` | ping이 채운 8바이트 |

IHL은 헤더 길이를 32비트 단위로 센 값이므로 5는 20바이트이다. Total Length 36은 IPv4 헤더 20바이트와 ICMP 메시지 16바이트(ICMP 헤더 8바이트와 데이터 8바이트)를 더한 값이다[^30]. ping 출력의 `8(36) bytes`도 데이터 8바이트와 IPv4 패킷 36바이트를 가리키며, 여기에 Ethernet 헤더 14바이트를 더하면 프레임 길이 50바이트가 된다.

IPv4 헤더 체크섬은 FCS와 달리 CRC가 아니다. 헤더를 16비트 단어로 나눠 1의 보수 합을 구하고, 그 합의 1의 보수를 체크섬으로 쓴다. 계산할 때 체크섬 필드는 0으로 둔다([RFC 791 3.1절](https://www.rfc-editor.org/rfc/rfc791.html#section-3.1))[^30]. 1의 보수 합에서는 16비트를 넘친 자리올림을 하위 16비트에 다시 더한다([RFC 1071 1절](https://www.rfc-editor.org/rfc/rfc1071.html#section-1))[^9]. 프레임 3의 IPv4 헤더 20바이트로 계산하면 캡처한 값 `0x58B5`가 나온다.

$$
\begin{aligned}
S &= \mathtt{4500} + \mathtt{0024} + \mathtt{5E05} \\
  &\quad + \mathtt{4000} + \mathtt{4001} + \mathtt{0000} \\
  &\quad + \mathtt{C000} + \mathtt{020A} + \mathtt{C000} \\
  &\quad + \mathtt{0214} = \mathtt{2A748} \\
S' &= \mathtt{A748} + \mathtt{2} = \mathtt{A74A} \\
C &= \mathtt{FFFF} - S' = \mathtt{58B5}
\end{aligned}
$$

모든 값은 16진수이다. $S$는 16비트 단어의 합, $S'$는 자리올림을 더한 1의 보수 합, $C$는 체크섬이며, 여섯 번째 단어 `0000`이 0으로 둔 체크섬 필드이다. 프레임 4의 echo 응답은 Type이 0이고, 요청의 출발지와 목적지 주소를 서로 바꾸고 체크섬을 다시 계산한 메시지이다([RFC 792 14쪽](https://www.rfc-editor.org/rfc/rfc792.html#page-14))[^31]. 캡처에서도 응답 프레임은 Ethernet 주소와 IPv4 주소가 모두 요청과 반대이다. Type 바이트가 `0x08`에서 `0x00`으로 바뀌어 첫 16비트 단어가 `0x0800` 줄었으므로, 응답의 ICMP 체크섬 `0x45A9`는 요청의 `0x3DA9`보다 `0x0800` 크다.

### TCP와 HTTP의 캡슐화

ICMP 대신 TCP 위에서 HTTP 요청을 보내도 계층은 같은 방식으로 쌓인다. 다이어그램 9에서 본 컨테이너 C(`192.0.2.30`)의 HTTP 서버를 쓰며, A에서 bash의 `/dev/tcp`로 서버에 연결해 HTTP 요청을 보냈다. 요청은 미리 파일에 써 두고 `cat`으로 한 번에 보내, 요청 전체가 TCP 세그먼트 하나에 담기게 했다.

```bash
docker exec "$A" bash -c 'printf "GET / HTTP/1.1\r\nHost: 192.0.2.30\r\nConnection: close\r\n\r\n" > /tmp/req.txt'
docker exec -d "$A" tcpdump -i eth0 -nn -w /tmp/web.pcap 'tcp port 80'
docker exec "$A" bash -c 'exec 3<>/dev/tcp/192.0.2.30/80; cat /tmp/req.txt >&3; cat <&3'
```

```text
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.14.4
Date: Thu, 03 Dec 2026 00:59:30 GMT
Content-type: text/html
Content-Length: 6
Last-Modified: Thu, 03 Dec 2026 00:58:53 GMT

hello
```

캡처를 멈춘 뒤, 저장된 프레임 12개 가운데 HTTP 요청이 든 프레임만 TShark로 골라 길이와 각 계층의 값을 출력했다.

```bash
docker exec "$A" tshark -r /tmp/web.pcap -Y http.request -T fields -e frame.len -e frame.protocols -e eth.type -e ip.proto -e tcp.dstport -e tcp.hdr_len -e tcp.len
```

```text
121	eth:ethertype:ip:tcp:http	0x0800	6	80	32	55
```

이 프레임의 계층은 `eth:ethertype:ip:tcp:http`이다. EtherType `0x0800`은 데이터가 IPv4 패킷임을 알리고, IPv4 헤더의 Protocol `6`은 데이터가 TCP 세그먼트임을 알린다([IANA Protocol Numbers](https://www.iana.org/assignments/protocol-numbers/))[^32]. TCP 헤더의 길이는 Data Offset 필드가 32비트 단위로 나타내며([RFC 9293 3.1절](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.1))[^33], 이 세그먼트는 기본 헤더 20바이트에 타임스탬프 옵션 12바이트가 붙어 32바이트이다. 나머지 55바이트가 `GET / HTTP/1.1`로 시작하는 HTTP 요청 전체이다. 각 계층의 길이를 더하면 14 + 20 + 32 + 55 = 121바이트로 프레임 길이와 같고, 계층이 쌓인 모양은 다이어그램 11과 같다.

```canvas
{"label": "Frame 4 of the HTTP capture, 121 bytes, as nested layers: a 14-byte Ethernet header whose EtherType 0x0800 marks its 107-byte data as an IPv4 packet; a 20-byte IPv4 header whose Protocol 6 marks its 87-byte data as a TCP segment; a 32-byte TCP header followed by the 55-byte HTTP request. The boxes are not drawn to scale.",
 "items": [
  {"row": "eth", "x": 0, "y": 60, "h": 56, "cells": [
   {"w": 180, "label": ["Ethernet header", "14 bytes"], "fill": "blue"},
   {"w": 520, "label": ["data: IPv4 packet", "107 bytes"]}]},
  {"row": "ip", "x": 180, "y": 160, "h": 56, "cells": [
   {"w": 180, "label": ["IPv4 header", "20 bytes"], "fill": "green"},
   {"w": 340, "label": ["data: TCP segment", "87 bytes"]}]},
  {"row": "tcp", "x": 360, "y": 260, "h": 56, "cells": [
   {"w": 160, "label": ["TCP header", "32 bytes"], "fill": "orange"},
   {"w": 180, "label": ["HTTP request", "55 bytes"], "fill": "purple"}]},
  {"line": [[180, 116], [180, 160]], "dash": true},
  {"line": [[700, 116], [700, 160]], "dash": true},
  {"line": [[360, 216], [360, 260]], "dash": true},
  {"line": [[700, 216], [700, 260]], "dash": true},
  {"text": "EtherType 0x0800", "x": 166, "y": 188, "anchor": "end", "role": "note"},
  {"text": "Protocol 6", "x": 346, "y": 288, "anchor": "end", "role": "note"}
 ]}
```

ICMP 예시와 달라진 것은 IPv4의 Protocol 값과 그 안의 계층뿐이다. Ethernet 헤더는 같은 형식으로 목적지 주소, 출발지 주소, EtherType만 담고, 그 뒤의 데이터가 IPv4 패킷이라는 것만 알린다. IPv4 패킷 안이 ICMP인지 TCP인지는 IPv4 헤더의 Protocol이 알린다. 반면 TCP 헤더에는 데이터의 프로토콜을 나타내는 필드가 없으며[^33], 이 프레임에서 TShark는 목적지 포트 80의 데이터를 HTTP로 해석했다.

## 캡처에 보이지 않는 FCS와 물리 신호

앞 장의 캡처에는 preamble, SFD, FCS가 없었다. 이 장에서는 수신 프레임의 FCS를 캡처에 남기는 리눅스 커널과 드라이버의 설정을 살펴보고, preamble과 SFD가 선로에서 어떤 신호가 되는지 다룬다.

### 리눅스 커널의 수신 FCS 처리

수신 프레임 끝의 FCS 4바이트까지 캡처하려면, 해당 기능을 지원하는 인터페이스에서 관리자가 `rx-fcs`를 켠다. 예를 들어 인터페이스 이름이 `eth0`이면 `ethtool -K eth0 rx-fcs on`을 실행한다. 리눅스 커널은 `rx-fcs`를 `NETIF_F_RXFCS`로 다룬다([`net/ethtool/common.c:63`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/ethtool/common.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n63))[^2]. `rx-fcs`의 ethtool 이름과 커널 상수는 인용 26과 같다.

<!-- source-ref id="netdev_features_strings" -->
```c
const char netdev_features_strings[NETDEV_FEATURE_COUNT][ETH_GSTRING_LEN] = {

/* ... */

	[NETIF_F_RXCSUM_BIT] =           "rx-checksum",

/* ... */

	[NETIF_F_RXFCS_BIT] =            "rx-fcs", /* [!hl] */
	[NETIF_F_RXALL_BIT] =            "rx-all", /* [!hl] */
```

이 기능이 꺼져 있으면 수신 데이터에서 FCS가 빠지고, 켜져 있으면 프레임 뒤에 FCS가 남는다([`Documentation/networking/netdev-features.rst:149`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/networking/netdev-features.rst?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n149))[^2]. FCS 오류가 있는 프레임까지 받으려면 그 기능을 지원하는 장치에서 별도로 `rx-all`(`NETIF_F_RXALL`)을 켠다([`Documentation/networking/netdev-features.rst:155`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/networking/netdev-features.rst?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n155))[^2]. 커널 문서의 두 기능 설명은 인용 27과 같다.

<!-- source-ref id="netdev_features_rst" -->
```text
*  rx-fcs

This requests that the NIC append the Ethernet Frame Checksum (FCS)
to the end of the skb data.  This allows sniffers and other tools to
read the CRC recorded by the NIC on receipt of the packet.

*  rx-all

This requests that the NIC receive all possible frames, including errored
frames (such as bad FCS, etc).  This can be helpful when sniffing a link with
bad packets on it.  Some NICs may receive more packets if also put into normal
PROMISC mode.
```

#### Intel ice 드라이버의 수신 설정 변경

Intel ice 드라이버를 쓰는 최신 Intel E800 계열 NIC에서 `rx-fcs`를 켜면, 드라이버의 `ice_set_features()`가 `ice_vsi_cfg_crc_strip()`을 호출해 해당 인터페이스의 모든 수신 ring에 `ICE_RX_FLAGS_CRC_STRIP_DIS`를 설정한다. 이 플래그는 수신 프레임의 FCS를 보존하라는 뜻이다. 인터페이스가 동작 중이면 드라이버는 `ice_down_up()`으로 송수신 큐를 멈췄다가 다시 설정해 새 플래그를 적용한다([`drivers/net/ethernet/intel/ice/ice_main.c:6544`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_main.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n6544), [`drivers/net/ethernet/intel/ice/ice_lib.c:1482`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_lib.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1482), [`drivers/net/ethernet/intel/ice/ice_main.c:7332`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_main.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n7332))[^2]. 인용 28에서 볼 수 있듯이 VLAN 태그 제거가 켜져 있으면 드라이버는 `rx-fcs` 활성화 요청을 거절한다.

<!-- source-ref id="ice_set_features" -->
```c
static int
ice_set_features(struct net_device *netdev, netdev_features_t features)
{
	netdev_features_t changed = netdev->features ^ features;
	struct ice_netdev_priv *np = netdev_priv(netdev);
	struct ice_vsi *vsi = np->vsi;

/* ... */

	/* Turn on receive of FCS aka CRC, and after setting this
	 * flag the packet data will have the 4 byte CRC appended
	 */
	if (changed & NETIF_F_RXFCS) {
		if ((features & NETIF_F_RXFCS) &&
		    (features & NETIF_VLAN_STRIPPING_FEATURES)) {
			dev_err(ice_pf_to_dev(vsi->back),
				"To disable FCS/CRC stripping, you must first disable VLAN stripping\n");
			return -EIO;
		}

		ice_vsi_cfg_crc_strip(vsi, !!(features & NETIF_F_RXFCS)); /* [!hl] */
		ret = ice_down_up(vsi); /* [!hl] */
		if (ret)
			return ret;
	}
```

`ice_vsi_cfg_crc_strip()`이 수신 ring마다 플래그를 세우는 코드는 인용 29와 같다.

<!-- source-ref id="ice_vsi_cfg_crc_strip" -->
```c
void ice_vsi_cfg_crc_strip(struct ice_vsi *vsi, bool disable)
{
	int i;

	ice_for_each_rxq(vsi, i)
		if (disable)
			vsi->rx_rings[i]->flags |= ICE_RX_FLAGS_CRC_STRIP_DIS; /* [!hl] */
		else
			vsi->rx_rings[i]->flags &= ~ICE_RX_FLAGS_CRC_STRIP_DIS;
}
```

`ice_down_up()`은 송수신 큐를 멈췄다가 다시 설정하며, 인터페이스가 이미 내려가 있으면(`ICE_VSI_DOWN`) 아무 일도 하지 않는다. 해당 코드는 인용 30과 같다.

<!-- source-ref id="ice_down_up" -->
```c
int ice_down_up(struct ice_vsi *vsi)
{
	int ret;

	/* if DOWN already set, nothing to do */
	if (test_and_set_bit(ICE_VSI_DOWN, vsi->state)) /* [!hl] */
		return 0;

	ret = ice_down(vsi); /* [!hl] */
	if (ret)
		return ret;

	ret = ice_up(vsi); /* [!hl] */
	if (ret) {
		netdev_err(vsi->netdev, "reallocating resources failed during netdev features change, may need to reload driver\n");
		return ret;
	}

	return 0;
}
```

수신 큐를 준비할 때 `ice_setup_rx_ctx()`는 드라이버의 플래그를 NIC이 읽는 설정값 `crcstrip`으로 바꾼다. `crcstrip`이 **1이면 FCS를 제거하고, 0이면 FCS를 보존한다.** 따라서 `ICE_RX_FLAGS_CRC_STRIP_DIS`가 설정돼 있으면 `crcstrip`에 0을 넣는다. 인용 31에서 `ice_write_rxq_ctx()`에 넘기는 `rlan_ctx`는 이 값을 포함한 수신 큐 설정이다([`drivers/net/ethernet/intel/ice/ice_base.c:510`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_base.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n510), [`drivers/net/ethernet/intel/ice/ice_base.c:569`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_base.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n569))[^2].

<!-- source-ref id="ice_setup_rx_ctx" -->
```c
static int ice_setup_rx_ctx(struct ice_rx_ring *ring)
{

/* ... */

	/* Strip the Ethernet CRC bytes before the packet is posted to host
	 * memory.
	 */
	rlan_ctx.crcstrip = !(ring->flags & ICE_RX_FLAGS_CRC_STRIP_DIS); /* [!hl] */

/* ... */

	/* Absolute queue number out of 2K needs to be passed */
	err = ice_write_rxq_ctx(hw, &rlan_ctx, pf_q); /* [!hl] */
```

인용 32의 `QRX_CONTEXT`는 **NIC 내부의 하드웨어 설정 레지스터**이다. Intel E800은 수신 큐마다 여러 개의 32비트 레지스터에 설정을 보관한다. 드라이버는 NIC의 PCIe 레지스터 영역을 CPU가 접근할 수 있는 주소에 매핑한다. 이런 접근 방식이 MMIO(Memory-Mapped I/O)이다. `ice_write_rxq_ctx()`가 큐 설정을 하드웨어 형식으로 묶으면, `ice_copy_rxq_ctx_to_hw()`는 `wr32()`를 호출해 그 설정을 NIC에 32비트씩 쓴다([`drivers/net/ethernet/intel/ice/ice_main.c:5257`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_main.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n5257), [`drivers/net/ethernet/intel/ice/ice_osdep.h:22`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_osdep.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n22), [`drivers/net/ethernet/intel/ice/ice_common.c:1393`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_common.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1393))[^2].

`ICE_CTX_STORE(..., crcstrip, 1, 117)`은 **Intel E800의 수신 큐 설정 형식**에서 FCS 제거 스위치가 어디에 놓이는지 알려 준다. `1`은 스위치가 차지하는 비트 수이고, `117`은 설정 묶음 전체에서 0부터 센 비트 번호이다. 117은 $32 \times 3 + 21$이므로, 인용 32의 반복문에서 `i = 3`일 때 쓰는 **네 번째 32비트 레지스터의 21번 비트**(최하위 비트가 0번)에 해당한다. 드라이버는 그 자리에 FCS를 제거하려면 1을, 보존하려면 0을 쓴다([`drivers/net/ethernet/intel/ice/ice_common.c:1433`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_common.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1433), [`drivers/net/ethernet/intel/ice/ice_common.c:1455`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_common.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1455))[^2].

<!-- source-ref id="ice_write_rxq_ctx" -->
```c
static void ice_copy_rxq_ctx_to_hw(struct ice_hw *hw,
				   const ice_rxq_ctx_buf_t *rxq_ctx,
				   u32 rxq_index)
{
	/* Copy each dword separately to HW */
	for (int i = 0; i < ICE_RXQ_CTX_SIZE_DWORDS; i++) {
		u32 ctx = ((const u32 *)rxq_ctx)[i];

		wr32(hw, QRX_CONTEXT(i, rxq_index), ctx); /* [!hl] */

		ice_debug(hw, ICE_DBG_QCTX, "qrxdata[%d]: %08X\n", i, ctx);
	}
}

/* ... */

/* LAN Rx Queue Context */
static const struct packed_field_u8 ice_rlan_ctx_fields[] = {
				 /* Field		Width	LSB */

/* ... */

	ICE_CTX_STORE(ice_rlan_ctx, crcstrip,		1,	117), /* [!hl] */

/* ... */

static void ice_pack_rxq_ctx(const struct ice_rlan_ctx *ctx,
			     ice_rxq_ctx_buf_t *buf)
{
	pack_fields(buf, sizeof(*buf), ctx, ice_rlan_ctx_fields, /* [!hl] */
		    QUIRK_LITTLE_ENDIAN | QUIRK_LSW32_IS_FIRST);
}

/* ... */

int ice_write_rxq_ctx(struct ice_hw *hw, struct ice_rlan_ctx *rlan_ctx,
		      u32 rxq_index)
{
	ice_rxq_ctx_buf_t buf = {};

	if (rxq_index > QRX_CTRL_MAX_INDEX)
		return -EINVAL;

	ice_pack_rxq_ctx(rlan_ctx, &buf); /* [!hl] */
	ice_copy_rxq_ctx_to_hw(hw, &buf, rxq_index);

	return 0;
}
```

`ice_probe()`가 NIC의 레지스터 영역(BAR0)을 매핑하는 코드는 인용 33과 같다.

<!-- source-ref id="ice_probe" -->
```c
static int
ice_probe(struct pci_dev *pdev, const struct pci_device_id __always_unused *ent)
{

/* ... */

	err = pcim_iomap_regions(pdev, BIT(ICE_BAR0), dev_driver_string(dev)); /* [!hl] */
	if (err) {
		dev_err(dev, "BAR0 I/O map error %d\n", err);
		return err;
	}

/* ... */

	hw->hw_addr = pcim_iomap_table(pdev)[ICE_BAR0]; /* [!hl] */
```

`wr32()` 매크로는 매핑한 주소에 레지스터 오프셋을 더해 `writel()`로 32비트 값을 쓰며, 정의는 인용 34와 같다.

<!-- source-ref id="ice_osdep" -->
```c
#define wr32(a, reg, value)	writel((value), ((a)->hw_addr + (reg))) /* [!hl] */
#define rd32(a, reg)		readl((a)->hw_addr + (reg))
```

#### 프레임 수신과 FCS 보존

설정을 마친 뒤 상대 장치가 Ethernet 프레임을 보내면, **로컬 NIC는 수신한 프레임을 호스트 메모리의 수신 버퍼에 쓴다.** 이때 NIC은 해당 큐의 `crcstrip` 값에 따라 FCS를 제외하거나 포함하고, 버퍼에 쓴 데이터의 길이를 수신 디스크립터에 기록한다. 예를 들어 정상적인 64바이트 Ethernet 프레임을 받으면 FCS 제거 설정에서는 60바이트, FCS 보존 설정에서는 64바이트가 수신 버퍼에 들어간다[^2].

이어서 드라이버의 `ice_clean_rx_irq()`가 수신 완료 디스크립터를 읽는다. 드라이버는 정상 수신 데이터의 길이를 디스크립터의 `pkt_len`에서 꺼내 버퍼를 처리한다. 일반 수신 경로에서는 그 데이터로 `sk_buff`를 만들어 커널 네트워크 스택에 올린다. 이 과정에서 드라이버는 FCS 4바이트를 따로 빼지 않는다. 인용 35에서 길이를 읽는 줄과 패킷을 스택에 넘기는 줄을 볼 수 있다([`drivers/net/ethernet/intel/ice/ice_txrx.c:948`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_txrx.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n948), [`drivers/net/ethernet/intel/ice/ice_txrx.c:960`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_txrx.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n960), [`drivers/net/ethernet/intel/ice/ice_txrx.c:1012`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_txrx.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1012))[^2].

<!-- source-ref id="ice_clean_rx_irq" -->
```c
static int ice_clean_rx_irq(struct ice_rx_ring *rx_ring, int budget)
{

/* ... */

		/* get the Rx desc from Rx ring based on 'next_to_clean' */
		rx_desc = ICE_RX_DESC(rx_ring, ntc);

/* ... */

		stat_err_bits = BIT(ICE_RX_FLEX_DESC_STATUS0_DD_S); /* [!hl] */
		if (!ice_test_staterr(rx_desc->wb.status_error0, stat_err_bits))
			break;

/* ... */

		dma_rmb();

/* ... */

		size = le16_to_cpu(rx_desc->wb.pkt_len) & /* [!hl] */
			ICE_RX_FLX_DESC_PKT_LEN_M;

		stat_err_bits = BIT(ICE_RX_FLEX_DESC_STATUS0_RXE_S);
		if (unlikely(ice_test_staterr(rx_desc->wb.status_error0,
					      stat_err_bits)))
			size = 0;

		/* retrieve a buffer from the ring */
		rx_buf = &rx_ring->rx_fqes[ntc];
		libeth_xdp_process_buff(xdp, rx_buf, size); /* [!hl] */

/* ... */

		xdp_verdict = ice_run_xdp(rx_ring, xdp, xdp_prog, xdp_ring, rx_desc);
		if (xdp_verdict == ICE_XDP_PASS)
			goto construct_skb;

/* ... */

construct_skb:
		skb = xdp_build_skb_from_buff(&xdp->base); /* [!hl] */

/* ... */

		/* populate checksum, VLAN, and protocol */
		ice_process_skb_fields(rx_ring, rx_desc, skb);

		ice_trace(clean_rx_irq_indicate, rx_ring, rx_desc, skb);
		/* send completed skb up the stack */
		ice_receive_skb(rx_ring, skb, vlan_tci); /* [!hl] */
```

### PHY의 신호 변환

#### 100GBASE-DR의 PAM4 광 신호

물리 계층(PHY)은 다이어그램 2에서 본 preamble과 SFD의 바이트를 링크 규격에 따라 전기 신호나 광 신호로 바꾼다. 최신 고대역폭 서버 NIC가 비트를 광 신호로 바꾸는 대표 사례로 **100GBASE-DR**을 든다. Intel E835-CQDA2와 NVIDIA Mellanox ConnectX-7은 호환 광 모듈을 장착해 이 링크를 구성할 수 있다([Intel 제품 자료 3쪽](https://cdrdv2-public.intel.com/834086/Intel%20Ethernet%20Network%20Adapter%20E835%20CCQDA1_CQDA2.pdf#page=3), [NVIDIA 호환 모듈 목록 77쪽](https://docs.nvidia.com/networking/display/nvidia-connectx-7-adapter-cards-firmware-release-notes-v28-48-1000-february-2026-ga-release.pdf#page=77))[^34][^35].

MAC이 내보낸 preamble은 `0x55` 7바이트이다. MAC과 PHY 사이의 논리 인터페이스인 CGMII(100 Gigabit Media Independent Interface)에서는 첫 `0x55` 자리를 시작 제어 문자 `/S/`가 차지한다. 나머지 `0x55` 6바이트와 SFD `0xD5`가 뒤따른다([IEEE 802.3 연구반 자료 7쪽](https://www.ieee802.org/3/EMS/public/26_01/ran_ems_01a_2601.pdf#page=7))[^36].

PHY의 PCS(Physical Coding Sublayer)는 이 제어 문자와 바이트를 64b/66b 블록으로 부호화한다. RS-FEC(Reed–Solomon Forward Error Correction) 단계에서는 66비트 블록 4개를 257비트 블록 하나로 바꾸고, 수신 쪽에서 전송 오류를 고칠 수 있도록 패리티를 더한다([IEEE 802.3ca 작업반 자료 2쪽](https://www.ieee802.org/3/ca/public/meeting_archive/2018/01/kramer_3ca_1_0118.pdf#page=2))[^37]. 광 송신부는 부호화된 비트를 두 개씩 묶어 **광 세기 네 단계 중 한 단계**에 대응시킨다. 이 방식이 PAM4이며, 100GBASE-DR은 광 레인 하나로 초당 531억 2,500만 개의 기호(53.125 GBd)를 보낸다([IEEE 802.3 연구반 비교표 5쪽](https://www.ieee802.org/3/B10K/public/17_09/ghiasi_b10k_01_0917.pdf#page=5))[^38]. MAC의 preamble과 SFD가 광 신호로 바뀌는 과정은 다이어그램 12와 같다.

```canvas
{"label": "100GBASE-DR transmit path. The MAC sends seven 0x55 preamble bytes followed by the SFD 0xD5. At the CGMII the start control character /S/ replaces the first 0x55. The PCS applies 64b/66b encoding. The RS-FEC stage transcodes the blocks to 256b/257b and adds parity. One optical lane carries PAM4 at 53.125 GBd.",
 "items": [
  {"row": "mac", "x": 0, "y": 16, "h": 48, "cells": [
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0xD5"}
  ]},
  {"row": "cgmii", "x": 0, "y": 85, "h": 48, "cells": [
   {"w": 70, "label": "/S/", "fill": "area"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0x55"},
   {"w": 70, "label": "0xD5"}
  ]},
  {"text": "MAC", "x": -14, "y": 40, "anchor": "end", "role": "note"},
  {"text": "CGMII", "x": -14, "y": 109, "anchor": "end", "role": "note"},
  {"box": "pcs", "x": 0, "y": 187, "w": 160, "h": 56, "label": ["PCS", "64b/66b"]},
  {"box": "fec", "x": 200, "y": 187, "w": 160, "h": 56, "label": ["RS-FEC", "256b/257b"]},
  {"box": "pam4", "x": 400, "y": 187, "w": 160, "h": 56, "label": ["Optical PAM4", "53.125 GBd"], "fill": "area"},
  {"arrow": [[280, 133], [280, 156], [80, 156], "pcs.top"]},
  {"arrow": ["pcs.right", "fec.left"]},
  {"arrow": ["fec.right", "pam4.left"]}
 ]}
```

광 송신부는 비트 두 개를 Gray 부호로 광 세기 단계에 대응시킨다. `00`은 0단계, `01`은 1단계, `11`은 2단계, `10`은 3단계이며, 이웃한 두 단계는 비트 하나만 다르다([IEEE 802.3cd 작업반 자료 6쪽](https://www.ieee802.org/3/cd/public/May16/anslow_3cd_01_0516.pdf#page=6))[^39]. 따라서 잡음 때문에 수신부가 이웃한 단계로 잘못 읽어도 두 비트 가운데 하나만 틀린다([5쪽](https://www.ieee802.org/3/cd/public/May16/anslow_3cd_01_0516.pdf#page=5))[^39]. 선로에 나가는 비트는 scrambler와 RS-FEC를 거친 값이므로 preamble의 `0x55` 무늬가 그대로 보이지 않는다. 그래서 다이어그램 13은 임의의 예시 비트열 `0001111001100011`을 PAM4로 보낼 때 광 세기가 바뀌는 모양을 보여 준다.

```canvas
{"label": "An example bit stream 00 01 11 10 01 10 00 11 sent as PAM4. Each pair of bits picks one of four optical power levels by Gray coding: 00 is level 0, 01 is level 1, 11 is level 2 and 10 is level 3, so adjacent levels differ in one bit. The power steps to 0, 1, 2, 3, 1, 3, 0 and 2, one level per symbol.",
 "items": [
  {"line": [[0, 70], [0, 212]], "dash": true, "weight": "marker"},
  {"line": [[72, 70], [72, 212]], "dash": true, "weight": "marker"},
  {"line": [[144, 70], [144, 212]], "dash": true, "weight": "marker"},
  {"line": [[216, 70], [216, 212]], "dash": true, "weight": "marker"},
  {"line": [[288, 70], [288, 212]], "dash": true, "weight": "marker"},
  {"line": [[360, 70], [360, 212]], "dash": true, "weight": "marker"},
  {"line": [[432, 70], [432, 212]], "dash": true, "weight": "marker"},
  {"line": [[504, 70], [504, 212]], "dash": true, "weight": "marker"},
  {"line": [[576, 70], [576, 212]], "dash": true, "weight": "marker"},
  {"line": [[0, 90], [576, 90]], "dash": true, "weight": "marker"},
  {"line": [[0, 126], [576, 126]], "dash": true, "weight": "marker"},
  {"line": [[0, 162], [576, 162]], "dash": true, "weight": "marker"},
  {"line": [[0, 198], [576, 198]], "dash": true, "weight": "marker"},
  {"text": "00", "x": 36, "y": 56, "anchor": "middle"},
  {"text": "01", "x": 108, "y": 56, "anchor": "middle"},
  {"text": "11", "x": 180, "y": 56, "anchor": "middle"},
  {"text": "10", "x": 252, "y": 56, "anchor": "middle"},
  {"text": "01", "x": 324, "y": 56, "anchor": "middle"},
  {"text": "10", "x": 396, "y": 56, "anchor": "middle"},
  {"text": "00", "x": 468, "y": 56, "anchor": "middle"},
  {"text": "11", "x": 540, "y": 56, "anchor": "middle"},
  {"line": [[0, 198], [72, 198], [72, 162], [144, 162], [144, 126], [216, 126], [216, 90], [288, 90], [288, 162], [360, 162], [360, 90], [432, 90], [432, 198], [504, 198], [504, 126], [576, 126]], "weight": "marker", "tone": "accent"},
  {"text": "bits", "x": -14, "y": 56, "anchor": "end", "role": "note"},
  {"text": "3 = 10", "x": -14, "y": 90, "anchor": "end", "role": "note"},
  {"text": "2 = 11", "x": -14, "y": 126, "anchor": "end", "role": "note"},
  {"text": "1 = 01", "x": -14, "y": 162, "anchor": "end", "role": "note"},
  {"text": "0 = 00", "x": -14, "y": 198, "anchor": "end", "role": "note"}
 ]}
```

#### 링크 규격에 따른 신호 방식

400GBASE-DR4도 광 레인마다 같은 속도의 PAM4를 쓰며, 광 레인 네 개를 병렬로 써서 400 Gb/s를 낸다. 같은 100 Gb/s 링크라도 100GBASE-SR4의 광 신호는 방식이 다르다. SR4는 광 레인 네 개에 각각 광 세기 두 단계의 NRZ 신호를 25.78125 GBd로 보낸다([IEEE 802.3 연구반 비교표 5쪽](https://www.ieee802.org/3/B10K/public/17_09/ghiasi_b10k_01_0917.pdf#page=5))[^38].

반면 휴대폰이 주로 쓰는 Wi-Fi는 꼬임쌍선, 광섬유 같은 유선 매체를 다루는 802.3의 물리 계층이 아니므로 이 값과 관계가 없다[^1]. 다만 모든 Ethernet 규격과 장비에서 preamble과 SFD가 항상 이 값으로만 구성되는 것은 아니다([`Documentation/networking/phy.rst:311`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/networking/phy.rst?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n311), `PHY_INTERFACE_MODE_QUSGMII`)[^2][^4]. 예를 들어 Cisco QUSGMII 모드는 7바이트 preamble 자리에 포트 번호 등을 담은 PCH(Packet Control Header)를 넣으며, 리눅스 커널 문서의 설명은 인용 36과 같다.

<!-- source-ref id="phy_rst" -->
```text
``PHY_INTERFACE_MODE_QUSGMII``
    This defines the Cisco the Quad USGMII mode, which is the Quad variant of
    the USGMII (Universal SGMII) link. It's very similar to QSGMII, but uses
    a Packet Control Header (PCH) instead of the 7 bytes preamble to carry not
    only the port id, but also so-called "extensions". The only documented
    extension so-far in the specification is the inclusion of timestamps, for
    PTP-enabled PHYs. This mode isn't compatible with QSGMII, but offers the
    same capabilities in terms of link speed and negotiation.
```

## References

[^1]: IEEE, "[IEEE Standard for Ethernet](https://doi.org/10.1109/IEEESTD.2022.9844436)," IEEE Std 802.3-2022.
[^2]: Linux v6.18.60, commit `f45ed76d6791cf72ff1265ee93511175bbbc2f18`, [`stable/linux.git`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18).
[^3]: S. Muller, "[802.3 Revision Request 1067](https://www.ieee802.org/3/maint/requests/maint_1067.pdf)," IEEE 802.3 Working Group, Sep. 2000.
[^4]: IEEE 802.3z Task Force, "[P802.3z/D0, Clause 4 MAC pseudocode (4.2.7–4.2.9)](https://www.ieee802.org/3/z/public/presentations/nov1996/MMbstpas.pdf)," Nov. 1996.
[^5]: D. Eastlake 3rd, J. Abley, and Y. Li, "[IANA Considerations and IETF Protocol and Documentation Usage for IEEE 802 Parameters](https://www.rfc-editor.org/rfc/rfc9542)," RFC 9542, 2024.
[^6]: N. Finn, "[Suggested changes to Clause 12, IEEE P802.1AC-REV/D2.1](https://grouper.ieee.org/groups/802/1/files/public/docs2014/acrev-nfinn-comment33-0914-v01.pdf)," IEEE 802.1 Working Group, Sep. 2014.
[^7]: IEEE Standards Association, "[IEEE Standards Interpretation for IEEE Std 802.1D-1999, IEEE Std 802.1Q-1998 and IEEE Std 802.3, 2000 Edition](https://standards.ieee.org/wp-content/uploads/import/documents/interpretations/802.1D_802.1Q_802.3_interp.pdf)," Jul. 2002.
[^8]: C. Hornig, "[A Standard for the Transmission of IP Datagrams over Ethernet Networks](https://www.rfc-editor.org/rfc/rfc894)," RFC 894, 1984.
[^9]: R. Braden, D. Borman, and C. Partridge, "[Computing the Internet Checksum](https://www.rfc-editor.org/rfc/rfc1071)," RFC 1071, 1988.
[^10]: GNU C Library 2.44, commit `c3a3a9808ad3ab4a3336836833f83288b672ccbf`, [`sysdeps/unix/sysv/linux/net/ethernet.h`](https://sourceware.org/git/?p=glibc.git;a=blob;f=sysdeps/unix/sysv/linux/net/ethernet.h;hb=c3a3a9808ad3ab4a3336836833f83288b672ccbf).
[^11]: Linux man-pages 6.20, commit `1bffe43b9ff4a4d8f73d33f6bd24743f4c1254d6`, [`man-pages.git`](https://git.kernel.org/pub/scm/docs/man-pages/man-pages.git/tree/?id=1bffe43b9ff4a4d8f73d33f6bd24743f4c1254d6).
[^12]: IEEE Registration Authority, "[Guidelines for Use of Extended Unique Identifier (EUI), Organizationally Unique Identifier (OUI), and Company ID (CID)](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf)," 2017.
[^13]: D. C. Plummer, "[An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)," RFC 826, 1982.
[^14]: S. Deering, "[Host Extensions for IP Multicasting](https://www.rfc-editor.org/rfc/rfc1112)," RFC 1112, 1989.
[^15]: M. Crawford, "[Transmission of IPv6 Packets over Ethernet Networks](https://www.rfc-editor.org/rfc/rfc2464)," RFC 2464, 1998.
[^16]: T. Jeffree, "[802.3 Revision Request 1095](https://www.ieee802.org/3/maint/requests/maint_1095.pdf)," IEEE 802.3 Working Group, Jun. 2002.
[^17]: IEEE Registration Authority, "[EtherType public listing](https://standards-oui.ieee.org/ethertype/eth.txt)."
[^18]: IANA, "[IEEE 802 Numbers](https://www.iana.org/assignments/ieee-802-numbers/)," 2024.
[^19]: IEEE Registration Authority, "[MA-L public listing](https://standards-oui.ieee.org/oui/oui.txt)."
[^20]: IEEE Standards Association, "[IEEE Registration Authority FAQs](https://standards.ieee.org/faqs/regauth/)."
[^21]: The Wireshark Foundation, "[tshark(1) Manual Page](https://www.wireshark.org/docs/man-pages/tshark.html)."
[^22]: Docker Inc., "[docker network create](https://docs.docker.com/reference/cli/docker/network/create/)," Docker Docs.
[^23]: J. Arkko, M. Cotton, and L. Vegoda, "[IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737)," RFC 5737, 2010.
[^24]: Docker Inc., "[docker container run](https://docs.docker.com/reference/cli/docker/container/run/)," Docker Docs.
[^25]: Docker Inc., "[docker container exec](https://docs.docker.com/reference/cli/docker/container/exec/)," Docker Docs.
[^26]: Podman Project, "[podman-network-create(1)](https://docs.podman.io/en/v6.2.1/markdown/podman-network-create.1.html)," Podman v6.2.1.
[^27]: Podman Project, "[podman-run(1)](https://docs.podman.io/en/v6.2.1/markdown/podman-run.1.html)," Podman v6.2.1.
[^28]: Podman Project, "[podman-exec(1)](https://docs.podman.io/en/v6.2.1/markdown/podman-exec.1.html)," Podman v6.2.1.
[^29]: The Tcpdump Group, "[tcpdump(1) Manual Page](https://www.tcpdump.org/manpages/tcpdump.1.html)."
[^30]: J. Postel, "[Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)," RFC 791, 1981.
[^31]: J. Postel, "[Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792)," RFC 792, 1981.
[^32]: IANA, "[Assigned Internet Protocol Numbers](https://www.iana.org/assignments/protocol-numbers/)."
[^33]: W. Eddy, Ed., "[Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)," RFC 9293, 2022.
[^34]: Intel, "[Intel Ethernet Network Adapter E835 CCQDA1 and CQDA2 Product Brief](https://cdrdv2-public.intel.com/834086/Intel%20Ethernet%20Network%20Adapter%20E835%20CCQDA1_CQDA2.pdf)," May 2026.
[^35]: NVIDIA, "[NVIDIA ConnectX-7 Adapter Cards Firmware Release Notes v28.48.1000](https://docs.nvidia.com/networking/display/nvidia-connectx-7-adapter-cards-firmware-release-notes-v28-48-1000-february-2026-ga-release.pdf)," Feb. 2026.
[^36]: A. Ran, "[Overview of potential additions to 802.3 to support metadata transmission](https://www.ieee802.org/3/EMS/public/26_01/ran_ems_01a_2601.pdf)," IEEE 802.3 Ethernet Metadata Services Study Group, Jan. 2026.
[^37]: G. Kramer, "[FEC Codeword Format and Alignment Mechanism](https://www.ieee802.org/3/ca/public/meeting_archive/2018/01/kramer_3ca_1_0118.pdf)," IEEE P802.3ca Task Force, Jan. 2018.
[^38]: A. Ghiasi and X. Wang, "[Eco-system Considerations in Defining Beyond 10km PHYs](https://www.ieee802.org/3/B10K/public/17_09/ghiasi_b10k_01_0917.pdf)," IEEE P802.3 Beyond 10 km Optical PHYs Study Group, Sep. 2017.
[^39]: P. Anslow, "[RS(544,514) FEC performance](https://www.ieee802.org/3/cd/public/May16/anslow_3cd_01_0516.pdf)," IEEE P802.3cd Task Force, May 2016.
