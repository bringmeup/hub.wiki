# status
- wip, not working
- all SW bits are in place (except for the proper firmware)
- ``/dev/ttymxc1`` is properly (?) configured in ``bt-kim``
- ``uim`` is not able to set the proper baudrate (via TTY command) or read the FW version (via TTY command)

## references
- the same problem: https://e2e.ti.com/support/wireless_connectivity/wilink_wifi_bluetooth/f/307/t/502646#pi320098=1  (they suggest different configuration RTS-RTS and CTS-CTS)
