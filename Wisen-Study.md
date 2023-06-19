# Open sdio debug
```
1.scm2020_attach()--->memcpy(ic->ic_macaddr, "\x64\xf9\x47\xf0\x01\x20", IEEE80211_ADDR_LEN);

2.int sdio_vendor_pre_in(uint8_t itf, uint8_t bufidx, void *pinfo)
{
	int err;
	uint16_t data_len = 0;
	u8 dat_offset = 0;
	u8 chan = SDPCM_CONTROL_CHANNEL;
	struct sdio_netif_context *ctx = &sdio_netif_ctx;
	struct device *dev = ctx->dev;
	sdio_fifo_buffer_info_t *pfinfo = (sdio_fifo_buffer_info_t *)pinfo;

	sdio_dump_data(pfinfo->ptr_lin, pfinfo->len_lin);
#ifdef SDIO_RX_DEBUG
	g_sdio_debug_rxidx++;


3.#ifdef SDIO_TRX_DUMP ---> #if 1
```

# Data Path
https://github.com/Senscomm/wise/issues/341#issue-866611473  
Call sequence in Tx path is listed as below.
```C
(1) low_level_output()
(2) ifp->if_output() = ieee80211_output()
(3) ieee80211_vap_xmitpkt()
(4) ifp->if_transmit() = ieee80211_vap_transmit()
(5) ieee80211_start_pkt()
(6) ieee80211_vap_pkt_send_dest()
(7) ieee80211_parent_xmitpkt()
(8) ic->ic_transmit() = scm2020_transmit()
(9) ifp->if_transmit() = if_transmit()
(10) IFQ_HANDOFF_ADJ()
(11) if_start()
(12) ifp->if_start() = scm2020_start()
```

In the above call sequence, scm2020_start() should now pass mbufs to driver only when the driver is idle.
And driver should pull mbufs from in ifp->if_snd queue when it's done with the current txop, i.e., in scm2020_tx_complete()
to schedule the next txop.  
[Tx path](https://github.com/Senscomm/wise/issues/341)

```C
scm2020_handle_rx_done
while (rx_desc_is_ready(sc, desc, &frag)) {
	scm2020_process_rx_frame(sc, m0);
}
rx = (struct ieee80211_rx_params *)(mtag + 1);
memcpy(&rx->params, rxs, sizeof(*rxs));
m_tag_prepend(m, mtag);
ieee80211_input_mimo(ni, m) or ieee80211_input_mimo_all(ic, m);
ni->ni_vap->iv_input(ni, m, &rxs, rxs.c_rssi, rxs.c_nf);
vap->iv_input = sta_input;
ieee80211_deliver_data(vap, ni, m);
```

# [ROMization](https://github.com/Senscomm/wise/pull/956#issue-1252205076)