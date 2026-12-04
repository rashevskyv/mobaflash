# mobaflash

Web Bluetooth page for Mobapad M12 HD controller halves. Open it in Chrome (Android or desktop):
https://rashevskyv.github.io/mobaflash/

Stage 1 is read-only. It lists the GATT services and, for an M12 HD half, asks for the
firmware version (KR 0x84) and the battery level (KR 0x31). It does not flash anything.

The protocol comes from https://github.com/lonsdaleite/mobapad-custom-fw.
