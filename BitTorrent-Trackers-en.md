# BitTorrent trackers

## Discovery

Companion retrieves the trackers actually used by qBittorrent or rTorrent/ruTorrent, deduplicates them and removes passkeys, tokens and private path segments before storing or displaying them.

## Selection

In **Settings → BitTorrent**, each URL can be enabled or ignored. The list also provides **Check all** and **Uncheck all**, which is useful when discovery returns dozens or hundreds of trackers but only a few should be used as a reference set.

The **Checked trackers only** scope uses this selection. The **All discovered trackers** scope ignores the checkboxes.

## Checking

Checks cover DNS, port and tracker endpoint reachability. An HTTP `400`, `401`, `403` or `invalid request` response may count as reachable: the tracker rejects the test request but responds successfully.

The success threshold is configurable and defaults to `80%`. The result can become an eligibility criterion for automatic switches and pools.

## Gluetun DNS filtering

If `BLOCK_MALICIOUS=on` blocks a useful domain, a targeted `DNS_UNBLOCK_HOSTNAMES` exception is preferable to disabling DNS filtering globally.
