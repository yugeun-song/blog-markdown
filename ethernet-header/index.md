# Ethernet Header 분석

'Ethernet'은 뜻이 하나로 정해진 용어 같지만, 실제로는 유선 LAN 통신에 관여하는 HW/SW 규격 전체를 넓게 의미하는 말이다. 표준 규격은 IEEE 802.3('IEEE Standard for Ethernet')에 정리되어 있다[^1]. 이 글은 Ethernet 프레임의 구조와 헤더의 각 필드를 리눅스 커널과 glibc의 정의로 살펴보고, 실제로 캡처한 프레임에서 그 값을 확인한 뒤, 캡처에 나타나지 않는 FCS와 물리 신호를 다룬다.

## Ethernet Frame

Ethernet 프레임과 Ethernet 헤더는 구별해야 한다. 프레임은 MAC 계층이 주고받는 단위이고, 헤더는 그 프레임의 맨 앞 14바이트이다. 즉, 프레임이 큰 틀이고 헤더는 그 안의 일부이다. 'Ethernet 헤더'와 'Ethernet 프레임 헤더'는 같은 것을 가리키며, 리눅스 커널의 `struct ethhdr`([`include/uapi/linux/if_ether.h:164`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/uapi/linux/if_ether.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n164)) 주석도 이 헤더를 'Ethernet frame header'라고 부른다[^2]. 프레임의 전체 구조는 다이어그램 1과 같다.

```canvas
{"label": "An Ethernet frame on the wire: a 7-octet preamble and a 1-octet SFD come before the MAC frame of 64 to 1518 octets, whose first 14 octets (destination, source and Length/Type) are the Ethernet header, followed by 46 to 1500 octets of data and a 4-octet FCS",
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

프레임 앞에 7바이트 preamble과 1바이트 SFD(Start Frame Delimiter)가 붙는다[^3][^4]. preamble은 받는 쪽 네트워크 장비의 물리 계층 회로가 장비로 들어오는 프레임의 타이밍에 동기를 맞추도록 하는 필드이다[^3].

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

이 8바이트는 MAC 프레임에 들어가지 않는다. 다이어그램 1에서 바이트 위치를 0부터 세면 0~7번은 preamble과 SFD이고, MAC 프레임은 8번부터 시작한다. IEEE 802.3의 MAC 의사코드에서는 MAC 계층이 보낼 때 프레임 앞에 이 8바이트를 먼저 내보내고, 받을 때는 이 8바이트를 떼어 낸 뒤 프레임을 읽는다[^4]. 따라서 커널을 포함한 소프트웨어는 preamble과 SFD를 보지 못한다.

MAC 프레임은 Destination MAC address에서 시작해 FCS(Frame Check Sequence)로 끝난다[^4]. 태그가 없는 프레임의 길이는 최소 64바이트, 최대 1518바이트이며[^6][^7], glibc는 이 두 값을 `ETHER_MIN_LEN`과 `ETHER_MAX_LEN`으로 정의한다[^8]. Length/Type 다음의 데이터 필드는 최소 46바이트이고, 데이터가 이보다 짧으면 패딩을 덧붙여 최소 길이를 맞춘다[^9][^4]. 데이터 필드의 최대 길이는 1500바이트이다(인용 1의 `ETH_DATA_LEN`).

#### FCS의 범위와 CRC 검사

마지막 FCS는 Destination MAC address부터 패딩까지를 덮는 32비트 CRC 값이다[^4]. 보내는 쪽 MAC은 이 범위의 CRC를 계산해 FCS에 넣고, 받는 쪽 MAC은 받은 프레임의 CRC를 다시 계산해 FCS와 다르면 그 프레임을 오류(`frameCheckError`)로 처리한다[^4]. 즉, FCS는 받는 쪽이 프레임을 검사하는 데 쓰는 값으로 프레임 맨 끝에 붙으며, 맨 앞 14바이트인 Ethernet 헤더에는 속하지 않는다.

#### 리눅스 커널의 프레임 길이 상수

리눅스 커널은 UAPI 헤더 `include/uapi/linux/if_ether.h`에서 preamble, SFD, FCS를 뺀 프레임 길이를 정의한다. 따라서 `ETH_ZLEN`은 60바이트, `ETH_FRAME_LEN`은 1514바이트이다. 같은 파일의 `struct ethhdr`에는 프레임 앞 14바이트에 해당하는 필드만 있다. v6.18의 길이 상수와 헤더 정의는 인용 1과 같다.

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

### 리눅스 커널의 수신 FCS 처리

리눅스 커널은 받은 프레임을 FCS를 뺀 채 올리고, `NETIF_F_RXFCS`([`include/linux/netdev_features.h:67`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/netdev_features.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n67), `NETIF_F_RXFCS_BIT`)를 켠 장치만 FCS를 데이터 뒤에 붙인다[^2]. FCS가 맞지 않는 프레임은 장치가 버리며, `NETIF_F_RXALL`을 켠 장치만 이런 프레임까지 받는다([`Documentation/networking/netdev-features.rst:155`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/networking/netdev-features.rst?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n155))[^2]. 이 동작은 장치 드라이버가 구현하므로 세부 방식은 드라이버마다 다르다.

#### Intel ice 드라이버의 FCS 제거 설정

Intel E800 계열 NIC의 ice 드라이버에서 `NETIF_F_RXFCS`를 켜면 `ice_set_features()`가 `ice_vsi_cfg_crc_strip()`으로 모든 수신 링에 `ICE_RX_FLAGS_CRC_STRIP_DIS` 플래그를 세우고 수신 큐를 다시 시작한다([`drivers/net/ethernet/intel/ice/ice_main.c:6541`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_main.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n6541), [`drivers/net/ethernet/intel/ice/ice_lib.c:1482`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_lib.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1482))[^2]. v6.18.60의 `ice_set_features()`는 인용 2와 같다.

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

수신 큐를 설정할 때 `ice_setup_rx_ctx()`는 `ICE_RX_FLAGS_CRC_STRIP_DIS` 플래그가 없으면 큐 문맥의 `crcstrip`을 켠다([`drivers/net/ethernet/intel/ice/ice_base.c:510`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_base.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n510))[^2]. 플래그가 있으면 `crcstrip`을 끄므로, NIC가 호스트 메모리에 쓴 프레임 데이터 뒤에 FCS 4바이트가 남는다. 수신 큐 설정은 인용 3과 같다.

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

NIC 하드웨어는 수신 큐 문맥에 따라 FCS를 떼고 프레임을 호스트 메모리에 쓴다. 드라이버는 `ice_write_rxq_ctx()`로 수신 큐 문맥을 하드웨어 형식으로 묶어 NIC의 `QRX_CONTEXT` 레지스터에 쓴다. `crcstrip`은 이 문맥에서 0부터 센 117번 비트이다([`drivers/net/ethernet/intel/ice/ice_base.c:569`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_base.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n569), [`drivers/net/ethernet/intel/ice/ice_common.c:1393`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_common.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1393), [`drivers/net/ethernet/intel/ice/ice_common.c:1433`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_common.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1433))[^2]. 레지스터에 수신 큐 문맥을 쓰는 과정은 인용 4와 같다.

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

받는 경로의 `ice_clean_rx_irq()`도 NIC가 수신 디스크립터에 적어 준 길이를 그대로 쓰고, FCS 4바이트를 따로 빼지 않는다([`drivers/net/ethernet/intel/ice/ice_txrx.c:960`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/intel/ice/ice_txrx.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n960))[^2].

### PHY의 신호 변환

#### 10BASE-T의 Manchester 부호

물리 계층(PHY)은 다이어그램 2의 바이트를 링크 규격에 따라 전기 신호나 광 신호로 바꾼다. 비트가 전압 변화로 어떻게 나타나는지 보여 주는 예로 10 Mb/s의 10BASE-T를 들 수 있다. 10BASE-T는 Manchester 부호를 사용한다. 비트 구간의 가운데에서 전압이 높은 쪽에서 낮은 쪽으로 바뀌면 0, 낮은 쪽에서 높은 쪽으로 바뀌면 1이다([UNH 10BASE-T 자료 8쪽](https://www.iol.unh.edu/sites/default/files/knowledgebase/ethernet/10basetmau.pdf#page=8))[^10]. preamble의 마지막 바이트와 SFD를 이 부호로 나타내면 다이어그램 3과 같다.

```canvas
{"label": "The last preamble byte 10101010 and the SFD 10101011 in transmit order, as bits, as a data level and as a 10BASE-T Manchester signal, where a 0 falls and a 1 rises in the middle of its bit, so the alternating preamble changes only mid-bit and the final 11 of the SFD adds a change at a bit boundary",
 "items": [
  {"line": [[0, 16], [0, 40]]},
  {"line": [[288, 16], [288, 40]]},
  {"line": [[576, 16], [576, 40]]},
  {"dimension": [[0, 24], [288, 24]], "label": "Preamble 0x55"},
  {"dimension": [[288, 24], [576, 24]], "label": "SFD 0xD5"},
  {"line": [[0, 70], [0, 186]], "dash": true, "weight": "marker"},
  {"line": [[36, 70], [36, 186]], "dash": true, "weight": "marker"},
  {"line": [[72, 70], [72, 186]], "dash": true, "weight": "marker"},
  {"line": [[108, 70], [108, 186]], "dash": true, "weight": "marker"},
  {"line": [[144, 70], [144, 186]], "dash": true, "weight": "marker"},
  {"line": [[180, 70], [180, 186]], "dash": true, "weight": "marker"},
  {"line": [[216, 70], [216, 186]], "dash": true, "weight": "marker"},
  {"line": [[252, 70], [252, 186]], "dash": true, "weight": "marker"},
  {"line": [[288, 70], [288, 186]], "dash": true, "weight": "marker"},
  {"line": [[324, 70], [324, 186]], "dash": true, "weight": "marker"},
  {"line": [[360, 70], [360, 186]], "dash": true, "weight": "marker"},
  {"line": [[396, 70], [396, 186]], "dash": true, "weight": "marker"},
  {"line": [[432, 70], [432, 186]], "dash": true, "weight": "marker"},
  {"line": [[468, 70], [468, 186]], "dash": true, "weight": "marker"},
  {"line": [[504, 70], [504, 186]], "dash": true, "weight": "marker"},
  {"line": [[540, 70], [540, 186]], "dash": true, "weight": "marker"},
  {"line": [[576, 70], [576, 186]], "dash": true, "weight": "marker"},
  {"text": "1", "x": 18, "y": 56, "anchor": "middle"},
  {"text": "0", "x": 54, "y": 56, "anchor": "middle"},
  {"text": "1", "x": 90, "y": 56, "anchor": "middle"},
  {"text": "0", "x": 126, "y": 56, "anchor": "middle"},
  {"text": "1", "x": 162, "y": 56, "anchor": "middle"},
  {"text": "0", "x": 198, "y": 56, "anchor": "middle"},
  {"text": "1", "x": 234, "y": 56, "anchor": "middle"},
  {"text": "0", "x": 270, "y": 56, "anchor": "middle"},
  {"text": "1", "x": 306, "y": 56, "anchor": "middle"},
  {"text": "0", "x": 342, "y": 56, "anchor": "middle"},
  {"text": "1", "x": 378, "y": 56, "anchor": "middle"},
  {"text": "0", "x": 414, "y": 56, "anchor": "middle"},
  {"text": "1", "x": 450, "y": 56, "anchor": "middle"},
  {"text": "0", "x": 486, "y": 56, "anchor": "middle"},
  {"text": "1", "x": 522, "y": 56, "anchor": "middle"},
  {"text": "1", "x": 558, "y": 56, "anchor": "middle"},
  {"line": [[0, 84], [36, 84], [36, 112], [72, 112], [72, 84], [108, 84], [108, 112], [144, 112], [144, 84], [180, 84], [180, 112], [216, 112], [216, 84], [252, 84], [252, 112], [288, 112], [288, 84], [324, 84], [324, 112], [360, 112], [360, 84], [396, 84], [396, 112], [432, 112], [432, 84], [468, 84], [468, 112], [504, 112], [504, 84], [576, 84]], "weight": "marker"},
  {"line": [[0, 174], [18, 174], [18, 146], [54, 146], [54, 174], [90, 174], [90, 146], [126, 146], [126, 174], [162, 174], [162, 146], [198, 146], [198, 174], [234, 174], [234, 146], [270, 146], [270, 174], [306, 174], [306, 146], [342, 146], [342, 174], [378, 174], [378, 146], [414, 146], [414, 174], [450, 174], [450, 146], [486, 146], [486, 174], [522, 174], [522, 146], [540, 146], [540, 174], [558, 174], [558, 146], [576, 146]], "weight": "marker", "tone": "accent"},
  {"text": "bits", "x": -14, "y": 56, "anchor": "end", "role": "note"},
  {"text": "data", "x": -14, "y": 98, "anchor": "end", "role": "note"},
  {"text": ["10BASE-T", "Manchester"], "x": -14, "y": 160, "anchor": "end", "role": "note"}
 ]}
```

#### 100GBASE-DR의 PAM4 광 신호

최신 고대역폭 서버 NIC가 비트를 광 신호로 바꾸는 대표 사례로 **100GBASE-DR**을 든다. Intel E835-CQDA2와 NVIDIA Mellanox ConnectX-7은 호환 광 모듈을 장착해 이 링크를 구성할 수 있다([Intel 제품 자료 3쪽](https://cdrdv2-public.intel.com/834086/Intel%20Ethernet%20Network%20Adapter%20E835%20CCQDA1_CQDA2.pdf#page=3), [NVIDIA 호환 모듈 목록 77쪽](https://docs.nvidia.com/networking/display/nvidia-connectx-7-adapter-cards-firmware-release-notes-v28-48-1000-february-2026-ga-release.pdf#page=77))[^11][^12].

MAC이 내보낸 preamble은 `0x55` 7바이트이다. MAC과 PHY 사이의 논리 인터페이스인 CGMII(100 Gigabit Media Independent Interface)에서는 첫 `0x55` 자리를 시작 제어 문자 `/S/`가 차지한다. 나머지 `0x55` 6바이트와 SFD `0xD5`가 뒤따른다([IEEE 802.3 연구반 자료 7쪽](https://www.ieee802.org/3/EMS/public/26_01/ran_ems_01a_2601.pdf#page=7))[^13].

PHY의 PCS(Physical Coding Sublayer)는 이 제어 문자와 바이트를 64b/66b 블록으로 부호화한다. RS-FEC(Reed–Solomon Forward Error Correction) 단계에서는 66비트 블록 4개를 257비트 블록 하나로 바꾸고, 수신 쪽에서 전송 오류를 고칠 수 있도록 패리티를 더한다([IEEE 802.3ca 작업반 자료 2쪽](https://www.ieee802.org/3/ca/public/meeting_archive/2018/01/kramer_3ca_1_0118.pdf#page=2))[^14]. 광 송신부는 부호화된 비트를 두 개씩 묶어 **광 세기 네 단계 중 한 단계**에 대응시킨다. 이 방식이 PAM4이며, 100GBASE-DR은 광 레인 하나로 초당 531억 2,500만 개의 기호(53.125 GBd)를 보낸다([IEEE 802.3 연구반 비교표 5쪽](https://www.ieee802.org/3/B10K/public/17_09/ghiasi_b10k_01_0917.pdf#page=5))[^15]. MAC의 preamble과 SFD가 광 신호로 바뀌는 과정은 다이어그램 4와 같다.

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

#### 링크 규격에 따른 신호 방식

400GBASE-DR4도 광 레인마다 같은 속도의 PAM4를 쓰며, 광 레인 네 개를 병렬로 써서 400 Gb/s를 낸다. 같은 100 Gb/s 링크라도 100GBASE-SR4의 광 신호는 방식이 다르다. SR4는 광 레인 네 개에 각각 광 세기 두 단계의 NRZ 신호를 25.78125 GBd로 보낸다([IEEE 802.3 연구반 비교표 5쪽](https://www.ieee802.org/3/B10K/public/17_09/ghiasi_b10k_01_0917.pdf#page=5))[^15].

반면 휴대폰이 주로 쓰는 Wi-Fi는 꼬임쌍선, 광섬유 같은 유선 매체를 다루는 802.3의 물리 계층이 아니므로 이 값과 관계가 없다[^1]. 다만 모든 Ethernet 규격과 장비에서 preamble과 SFD가 항상 이 값으로만 구성되는 것은 아니다([`Documentation/networking/phy.rst:311`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/networking/phy.rst?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n311), `PHY_INTERFACE_MODE_QUSGMII`)[^2][^4].

## Ethernet 헤더

### 헤더 구조와 바이트 순서

Ethernet 헤더는 14바이트로 이루어진 단순한 구조이다. 순서대로 Destination MAC address 6바이트, Source MAC address 6바이트, EtherType 2바이트의 세 필드로 나뉜다(인용 1). 레이아웃은 다이어그램 5와 같다.

```canvas
{"label": "struct ethhdr, the 14-byte Ethernet header: h_dest holds bits 0 to 47, h_source bits 48 to 95, and h_proto, a big-endian 16-bit EtherType, bits 96 to 111",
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

유저 모드 프로그램도 `<linux/if_ether.h>`를 include해 인용 1의 `struct ethhdr`와 헤더 길이 상수 `ETH_HLEN`을 쓴다. `struct ethhdr`는 `__attribute__((packed))`로 정의되어 필드 사이에 패딩이 없고, 크기가 `ETH_HLEN`과 같은 14바이트이다.

받은 프레임의 바이트는 물리 장비에서 보내고 받은 순서 그대로 버퍼에 담기며, packet 소켓도 이 데이터를 바꾸지 않고 유저 모드 프로그램에 넘긴다([`man/man7/packet.7:57`](https://git.kernel.org/pub/scm/docs/man-pages/man-pages.git/tree/man/man7/packet.7?id=1bffe43b9ff4a4d8f73d33f6bd24743f4c1254d6#n57))[^16].

엔디언은 이렇게 담긴 여러 바이트를 정수 하나로 읽을 때만 생기는 문제이다. `h_dest`와 `h_source`는 정수가 아닌 바이트 배열이므로 엔디언이 없고, 그래서 `__be` 표시도 없다. 반면 `h_proto`는 두 바이트를 16비트 정수 하나로 읽는 필드이고, 리눅스 커널은 이 필드를 `__be16`, 즉 상위 바이트가 먼저 오는 빅 엔디언 16비트 값으로 정의한다(인용 1). 따라서 CPU의 바이트 순서와 상관없이 `ntohs()`로 읽어야 하며, `__be16`은 sparse 검사에만 쓰이는 표시라서 저장 형식은 `__u16`과 같다([`include/uapi/linux/types.h:37`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/uapi/linux/types.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n37); [`Documentation/dev-tools/sparse.rst:51`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/dev-tools/sparse.rst?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n51))[^2].

glibc의 `<net/ethernet.h>`에도 같은 방식으로 `struct ether_header`를 정의했다[^8]. `ether_type`은 `__be16` 표시 없이 `uint16_t`로 두지만 담기는 바이트는 `h_proto`와 같으므로, 이 값도 `ntohs()`로 읽어야 한다. glibc 2.44의 정의는 인용 5와 같다.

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

### MAC 주소의 형식과 유형

#### U/L 및 I/G 비트

Ethernet 헤더의 목적지 MAC 주소와 출발지 MAC 주소는 각각 6바이트이며 같은 형식으로 해석한다. 첫 바이트를 최상위 비트부터 세면 7번째와 8번째 비트가 주소의 종류를 나타낸다. 7번째 비트는 U/L(Universal/Local) 비트로, 0이면 전역 주소이고 1이면 관리자나 소프트웨어가 정한 로컬 주소이다. 8번째 비트는 **I/G(Individual/Group) 비트로, 0이면 장치 하나를 가리키는 개별 주소이고 1이면 여러 장치를 함께 가리키는 그룹 주소이다**[^17]. 두 비트는 서로 독립이므로 주소 유형은 전역 개별, 전역 그룹, 로컬 개별, 로컬 그룹으로 나뉜다.

리눅스 커널에서는 `is_multicast_ether_addr()`([`include/linux/etherdevice.h:130`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/etherdevice.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n130))가 I/G 비트를, `is_local_ether_addr()`([`include/linux/etherdevice.h:163`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/etherdevice.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n163))가 U/L 비트를 검사한다[^2]. `is_multicast_ether_addr()`는 주소의 앞 바이트들을 정수 하나로 읽기 때문에, CPU가 빅 엔디언인지에 따라 첫 바이트의 위치를 다르게 계산한다. v6.18의 두 함수는 인용 6과 같다.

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

### Destination MAC address

Destination MAC address는 프레임을 받을 개별 장치나 그룹을 지정한다. 브로드캐스트 주소를 쓰면 같은 Ethernet의 모든 장치가 수신 대상이다.

#### 브로드캐스트와 멀티캐스트 주소 대역

그룹 주소 가운데 일부는 용도가 정해져 있으며, 잘 알려진 주소와 대역은 표 1과 같다.

| 주소(대역) 및 마스크 | 용도 |
|---|---|
| `FF:FF:FF:FF:FF:FF` (`FF:FF:FF:FF:FF:FF`) | 브로드캐스트 |
| `01:00:5E:00:00:00`~`01:00:5E:7F:FF:FF` (`FF:FF:FF:80:00:00`) | IPv4 멀티캐스트 |
| `33:33:00:00:00:00`~`33:33:FF:FF:FF:FF` (`FF:FF:00:00:00:00`) | IPv6 멀티캐스트 |

브로드캐스트 주소는 모든 비트가 1인 주소이므로 I/G 비트도 1이다[^9]. ARP는 IPv4 주소에 대응하는 MAC 주소를 묻는 요청을 이 주소로 보내, 같은 Ethernet의 모든 장치가 받게 한다[^18].

IPv4 멀티캐스트 주소는 `01:00:5E:00:00:00`의 하위 23비트에 IPv4 그룹 주소의 하위 23비트를 넣어 만든다([RFC 1112 6.4절](https://www.rfc-editor.org/rfc/rfc1112.html#section-6.4))[^19]. 그래서 넷째 바이트의 최상위 비트는 늘 0이고, 대역은 `01:00:5E:7F:FF:FF`에서 끝난다. IPv6 멀티캐스트 주소는 `33:33` 뒤에 IPv6 그룹 주소의 마지막 4바이트를 넣는다([RFC 2464 7절](https://www.rfc-editor.org/rfc/rfc2464.html#section-7))[^20].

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

`ip_eth_mc_map()`은 앞 3바이트를 `01:00:5E`로 채우고 IPv4 주소의 하위 23비트를 붙인다. `addr & 0x7F`는 넷째 바이트에 들어갈 하위 7비트를 고른다([`include/net/ip.h:651`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/net/ip.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n651))[^2]. 표 1의 마스크 `FF:FF:FF:80:00:00`은 값이 고정된 25비트의 위치를 나타낸다.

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

`ipv6_eth_mc_map()`은 앞 2바이트에 `33:33`을 쓰고 IPv6 주소의 마지막 4바이트를 복사한다([`include/net/if_inet6.h:222`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/net/if_inet6.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n222))[^2]. 표 1의 마스크 `FF:FF:00:00:00:00`은 `33:33`에 해당하는 앞 16비트의 위치를 나타낸다.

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

Source MAC address는 6바이트로, 프레임을 보낸 장치의 MAC 주소이다. 주소의 형식은 Destination MAC address와 같지만, 표 2에서 보았다시피 I/G 비트가 0인 두 종류만 쓴다. 리눅스 커널의 브리지([`net/bridge/br_input.c:347`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/bridge/br_input.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n347), `br_handle_frame()`)는 Source MAC address가 그룹 주소이거나 모든 비트가 0인 프레임은 받지 않고 버린다[^2].

### 목적지와 출발지에 쓸 수 있는 주소 유형

표 1의 IPv4 멀티캐스트 대역은 U/L이 0인 전역 그룹 주소이다([RFC 9542 2.1.3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-2.1.3))[^5]. IPv6 멀티캐스트 대역은 I/G와 U/L이 모두 1인 로컬 그룹 주소이다([RFC 9542 2.3.1절](https://www.rfc-editor.org/rfc/rfc9542.html#section-2.3.1))[^5]. 브로드캐스트 주소도 두 비트가 모두 1인 그룹 주소이다[^17].

목적지 주소에는 네 종류가 모두 올 수 있다. 반면 그룹 주소는 장치 하나의 주소가 될 수 없으므로, 출발지 주소에는 I/G 비트가 0인 두 종류만 온다. 네 조합을 정리하면 표 2와 같다.

| U/L | I/G | 종류 | 예 | 목적지 | 출발지 |
|---|---|---|---|---|---|
| 0 | 0 | 전역 개별 주소 | NIC 제조사가 할당한 주소 | 가능 | 가능 |
| 0 | 1 | 전역 그룹 주소 | IPv4 멀티캐스트 `01:00:5E:…` | 가능 | 불가능 |
| 1 | 0 | 로컬 개별 주소 | 리눅스 커널이 veth에 무작위로 할당한 주소 | 가능 | 가능 |
| 1 | 1 | 로컬 그룹 주소 | IPv6 멀티캐스트 `33:33:…`, 브로드캐스트 | 가능 | 불가능 |

### EtherType

EtherType은 2바이트로, 헤더 뒤의 데이터에 담긴 상위 프로토콜을 식별한다([RFC 9542 3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-3))[^5]. Ethernet은 L2 프로토콜이므로, 그 프로토콜은 IPv4·IPv6 같은 L3 프로토콜일 수도 있고 LLDP처럼 같은 L2에서 동작하는 프로토콜일 수도 있다.

#### Length와 EtherType의 구분

IEEE 802.3은 이 필드를 Length/Type 필드라고 부르고[^21], MAC 의사코드에서는 길이나 타입을 담는 `lengthOrTypeField`로 둔다[^4]. 값이 1500(0x05DC) 이하이면 데이터 필드의 길이이고, 1536(0x0600) 이상이면 EtherType이다([RFC 9542 3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-3))[^5]. 리눅스 커널도 `ETH_P_802_3_MIN`(0x0600)을 경계로 두 경우를 나눈다(인용 1).

값이 길이이면 데이터 필드는 LLC(Logical Link Control) 헤더로 시작하고, 프로토콜은 그 안의 DSAP와 SSAP가 나타낸다. DSAP와 SSAP는 각각 받는 쪽과 보내는 쪽 프로토콜을 가리키는 8비트 식별자이고, 그 뒤에 1바이트나 2바이트의 Control 필드가 온다([RFC 9542 3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-3); [`include/net/llc_pdu.h:18`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/net/llc_pdu.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n18), `LLC_PDU_LEN_I`, `LLC_PDU_LEN_U`)[^5][^2].

리눅스 커널의 `eth_type_trans()`([`net/ethernet/eth.c:155`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/ethernet/eth.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n155))는 길이로 해석되는 LLC 프레임을 `ETH_P_802_2`로 분류하고, 값이 EtherType이면 그 값을 그대로 프레임의 프로토콜 ID로 돌려준다[^2]. 잘 알려진 EtherType 값과 리눅스 커널 상수([`include/uapi/linux/if_ether.h:44`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/uapi/linux/if_ether.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n44), `ETH_P_*`)는 표 3과 같다[^22][^23][^2].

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

#### VLAN 태그와 EtherType

`0x8100`과 `0x88A8`은 EtherType 자리에 VLAN 태그가 들어왔다는 표시이다[^22]. 태그는 4바이트이며, 앞 2바이트는 태그의 종류를 나타내는 이 EtherType 값이고, 뒤 2바이트 TCI는 우선순위 PCP 3비트, DEI 1비트, VLAN 번호 VID 12비트로 나뉜다([`include/linux/if_vlan.h:73`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/if_vlan.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n73), `VLAN_PRIO_MASK`, `VLAN_CFI_MASK`, `VLAN_VID_MASK`)[^2].

데이터의 프로토콜을 나타내는 EtherType은 태그 다음에 오므로, 태그가 하나 붙은 프레임의 헤더는 18바이트이다([RFC 9542 3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-3); [`include/linux/if_vlan.h:19`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/if_vlan.h?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n19), `VLAN_ETH_HLEN`)[^5][^2]. 태그가 붙은 프레임의 최대 길이도 태그 4바이트만큼 늘어난 1522바이트이다[^7]. 태그의 비트 구성은 다이어그램 6과 같다.

```memory-table
{"label": "A 4-byte 802.1Q tag in two 16-bit rows: an EtherType value (0x8100 or 0x88A8) that names the tag, then the TCI with a 3-bit PCP, a 1-bit DEI and a 12-bit VID", "unit": "bit", "cols": 16, "order": "desc", "fields": [["EtherType", 16], ["VID", 12], ["DEI", 1], ["PCP", 3]]}
```

## MAC 주소 블록과 장치 주소 설정

### IEEE 주소 블록 할당

IEEE RA(Registration Authority)는 MA-L(MAC Address Block Large)에서 조직에 앞 24비트인 OUI를 할당한다. OUI(Organizationally Unique Identifier)는 블록을 할당받은 조직을 식별한다. 조직은 뒤 24비트인 extension을 정해 주소를 최대 $2^{24}$개 만들 수 있다[^17]. MA-L 주소의 비트 배치와 첫 바이트의 U/L 및 I/G 위치는 다이어그램 7과 같다.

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

OUI는 MA-L 공개 할당 목록에서 확인할 수 있다[^17][^24]. IEEE RA가 할당하는 24비트 OUI에서 첫 바이트의 하위 두 비트는 모두 0으로 확정된다. 즉, 조직이 OUI를 그대로 MAC 주소의 앞 3바이트에 쓰면 I/G 비트와 U/L 비트가 모두 0인, 전역적이면서도 개별 장치를 식별할 수 있는 주소가 된다[^17].

OUI를 받은 조직은 첫 바이트의 I/G 비트를 1로 바꿔 자기 블록에 대응하는 전역 그룹 주소를 만들 수 있다[^17]. 표 1의 IPv4 멀티캐스트 대역은 IANA의 OUI `00:00:5E`에서 I/G 비트를 1로 바꾼 예이다([RFC 9542 2.1.3절](https://www.rfc-editor.org/rfc/rfc9542.html#section-2.1.3))[^5].

주소의 뒤 3바이트인 extension은 OUI를 받은 조직이 자기 블록 안에서 정한다. 조직은 전역 개별 주소가 서로 겹치지 않도록 인터페이스마다 다른 extension을 할당한다[^17].

비유하면 OUI는 제조사를, extension은 그 제조사가 개별 장비마다 매기는 일련번호를 가리키는 셈이며, 이 비유는 전역 개별 주소에만 맞는다. 다만 번호는 제품 하나가 아니라 인터페이스 하나마다 붙어 포트가 여럿인 NIC는 주소도 여럿이고, IEEE RA는 extension의 할당 방식을 통제하지 않으므로 번호를 매기는 방식과 순서, 유일성 관리는 모두 번호를 할당받은 조직의 몫이다[^17].

한 조직이 OUI를 여러 개 받기도 해서, 같은 목록에서 Cisco Systems는 1,000개가 넘고 Intel은 600개가 넘는다[^24]. 유선 NIC과 무선 AP로 잘 알려진 제조사의 OUI를 하나씩 들면 표 4와 같다.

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

MA-M(MAC Address Block Medium)에서 IEEE RA는 자신이 보유한 24비트 OUI로 시작하는 28비트 접두부를 조직에 할당한다. 조직이 정하는 extension은 뒤 20비트이며, 주소를 최대 $2^{20}$개 만들 수 있다([IEEE RA 지침 7쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=7), [8쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=8))[^17]. MA-M 주소의 비트 배치는 다이어그램 8과 같다.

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

MA-S(MAC Address Block Small)에서 IEEE RA는 자신이 보유한 24비트 OUI로 시작하는 36비트 접두부(OUI-36)를 조직에 할당한다. 조직이 정하는 extension은 뒤 12비트이며, 주소를 최대 $2^{12}$개 만들 수 있다([IEEE RA 지침 7쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=7))[^17]. MA-S 주소의 비트 배치는 다이어그램 9와 같다.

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

Large·Medium·Small은 각 블록에서 만들 수 있는 주소 수를 가리킨다. MAC 주소는 48비트이므로, IEEE가 정하는 접두부가 짧을수록 조직이 정할 수 있는 비트가 많아진다. 표 5에서 볼 수 있듯이 **MA-L은 접두부가 가장 짧고 주소 블록은 가장 크다**[^25].

| 블록 | IEEE가 정하는 접두부 | 조직이 정하는 비트 | 주소 수 |
|---|---|---|---|
| MA-L | 24비트 | 24비트 | $2^{24}$ = 16,777,216개 |
| MA-M | 28비트 | 20비트 | $2^{20}$ = 1,048,576개 |
| MA-S | 36비트 | 12비트 | $2^{12}$ = 4,096개 |

### MA-L, MA-M, MA-S 조회 순서

48비트 전역 개별 MAC 주소의 할당 유형은 IEEE 공개 할당 목록에서 접두부를 대조해 확인한다. **먼저 일치한 블록에서 조회를 마치려면 조직에 할당한 48비트 주소 범위가 서로 겹치지 않아야 한다.** 예를 들어 이미 조직에 할당한 28비트 MA-M 접두부 아래에 별도의 36비트 MA-S 블록을 할당하면, MA-S의 주소 전체가 그 MA-M 범위에 들어간다.

IEEE RA는 MA-M과 MA-S에 쓰는 24비트 OUI를 자신이 보유해 일반 조직에 할당하는 MA-L 범위와 구분한다([IEEE RA 지침 4쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=4), [7쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=7), [8쪽](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=8))[^17]. IEEE RA는 할당이 겹치지 않도록 관리하며, 지침에는 실제 중복이 발생할 가능성도 명시한다([IEEE RA 지침 2쪽 각주 1](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=2))[^17].

이 글에서는 **MA-L → MA-M → MA-S** 순서로 조회한다([IEEE RA 지침 9쪽 각주 4](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf#page=9))[^17].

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

U/L 비트가 1인 로컬 주소는 전역에서 유일하지 않으며, 쓰이는 범위 안에서 겹치지 않게 하는 일은 네트워크 관리자의 몫이다[^17]. 리눅스 커널의 veth처럼 소프트웨어로 만든 가상 Ethernet 장치에는 제조사가 기록한 주소가 없다. 그래서 주소를 지정하지 않고 veth 쌍을 만들면, veth 드라이버는 `eth_hw_addr_random()`으로 두 장치에 로컬 개별 주소를 무작위로 할당한다([`drivers/net/veth.c:1865`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/veth.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1865), [`drivers/net/veth.c:1894`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/veth.c?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18#n1894), `veth_newlink()`)[^2].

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

## References

[^1]: IEEE, "[IEEE Standard for Ethernet](https://doi.org/10.1109/IEEESTD.2022.9844436)," IEEE Std 802.3-2022.
[^2]: Linux v6.18.60, commit `f45ed76d6791`, [`stable/linux.git`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/?id=f45ed76d6791cf72ff1265ee93511175bbbc2f18).
[^3]: S. Muller, "[802.3 Revision Request 1067](https://www.ieee802.org/3/maint/requests/maint_1067.pdf)," IEEE 802.3 Working Group, Sep. 2000.
[^4]: IEEE 802.3z Task Force, "[P802.3z/D0, Clause 4 MAC pseudocode (4.2.7–4.2.9)](https://www.ieee802.org/3/z/public/presentations/nov1996/MMbstpas.pdf)," Nov. 1996.
[^5]: D. Eastlake 3rd, J. Abley, and Y. Li, "[IANA Considerations and IETF Protocol and Documentation Usage for IEEE 802 Parameters](https://www.rfc-editor.org/rfc/rfc9542)," RFC 9542, 2024.
[^6]: N. Finn, "[Suggested changes to Clause 12, IEEE P802.1AC-REV/D2.1](https://grouper.ieee.org/groups/802/1/files/public/docs2014/acrev-nfinn-comment33-0914-v01.pdf)," IEEE 802.1 Working Group, Sep. 2014.
[^7]: IEEE Standards Association, "[IEEE Standards Interpretation for IEEE Std 802.1D-1999, IEEE Std 802.1Q-1998 and IEEE Std 802.3, 2000 Edition](https://standards.ieee.org/wp-content/uploads/import/documents/interpretations/802.1D_802.1Q_802.3_interp.pdf)," Jul. 2002.
[^8]: GNU C Library 2.44, commit `c3a3a9808ad3`, [`sysdeps/unix/sysv/linux/net/ethernet.h`](https://sourceware.org/git/?p=glibc.git;a=blob;f=sysdeps/unix/sysv/linux/net/ethernet.h;hb=c3a3a9808ad3ab4a3336836833f83288b672ccbf).
[^9]: C. Hornig, "[A Standard for the Transmission of IP Datagrams over Ethernet Networks](https://www.rfc-editor.org/rfc/rfc894)," RFC 894, 1984.
[^10]: UNH InterOperability Laboratory, "[10BASE-T Medium Attachment Unit](https://www.iol.unh.edu/sites/default/files/knowledgebase/ethernet/10basetmau.pdf)," University of New Hampshire.
[^11]: Intel, "[Intel Ethernet Network Adapter E835 CCQDA1 and CQDA2 Product Brief](https://cdrdv2-public.intel.com/834086/Intel%20Ethernet%20Network%20Adapter%20E835%20CCQDA1_CQDA2.pdf)," May 2026.
[^12]: NVIDIA, "[NVIDIA ConnectX-7 Adapter Cards Firmware Release Notes v28.48.1000](https://docs.nvidia.com/networking/display/nvidia-connectx-7-adapter-cards-firmware-release-notes-v28-48-1000-february-2026-ga-release.pdf)," Feb. 2026.
[^13]: A. Ran, "[Overview of potential additions to 802.3 to support metadata transmission](https://www.ieee802.org/3/EMS/public/26_01/ran_ems_01a_2601.pdf)," IEEE 802.3 Ethernet Metadata Services Study Group, Jan. 2026.
[^14]: G. Kramer, "[FEC Codeword Format and Alignment Mechanism](https://www.ieee802.org/3/ca/public/meeting_archive/2018/01/kramer_3ca_1_0118.pdf)," IEEE P802.3ca Task Force, Jan. 2018.
[^15]: A. Ghiasi and X. Wang, "[Eco-system Considerations in Defining Beyond 10km PHYs](https://www.ieee802.org/3/B10K/public/17_09/ghiasi_b10k_01_0917.pdf)," IEEE P802.3 Beyond 10 km Optical PHYs Study Group, Sep. 2017.
[^16]: Linux man-pages 6.20, commit `1bffe43b9ff4`, [`man-pages.git`](https://git.kernel.org/pub/scm/docs/man-pages/man-pages.git/tree/?id=1bffe43b9ff4a4d8f73d33f6bd24743f4c1254d6).
[^17]: IEEE Registration Authority, "[Guidelines for Use of Extended Unique Identifier (EUI), Organizationally Unique Identifier (OUI), and Company ID (CID)](https://standards.ieee.org/wp-content/uploads/import/documents/tutorials/eui.pdf)," 2017.
[^18]: D. C. Plummer, "[An Ethernet Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)," RFC 826, 1982.
[^19]: S. Deering, "[Host Extensions for IP Multicasting](https://www.rfc-editor.org/rfc/rfc1112)," RFC 1112, 1989.
[^20]: M. Crawford, "[Transmission of IPv6 Packets over Ethernet Networks](https://www.rfc-editor.org/rfc/rfc2464)," RFC 2464, 1998.
[^21]: T. Jeffree, "[802.3 Revision Request 1095](https://www.ieee802.org/3/maint/requests/maint_1095.pdf)," IEEE 802.3 Working Group, Jun. 2002.
[^22]: IEEE Registration Authority, "[EtherType public listing](https://standards-oui.ieee.org/ethertype/eth.txt)."
[^23]: IANA, "[IEEE 802 Numbers](https://www.iana.org/assignments/ieee-802-numbers/)," 2024.
[^24]: IEEE Registration Authority, "[MA-L public listing](https://standards-oui.ieee.org/oui/oui.txt)."
[^25]: IEEE Standards Association, "[IEEE Registration Authority FAQs](https://standards.ieee.org/faqs/regauth/)."
