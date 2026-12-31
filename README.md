# SAREVO client files

Two files taken byte-for-byte from the owner's own SAREVO client archive
(`SAREVO-GameFull.rar`), with no modification of any kind.

| file | bytes | md5 | path in the archive |
|---|---|---|---|
| `CShell.dll` | 3,973,120 | `5467eece716992ec2b609c45b88ea035` | `SAREVO\game\CShell.dll` |
| `MISSION.TXT` | 51,184 | `ac1c165fd5c35eb63ee65d24d2c588bc` | `SAREVO\game\SA_PS\SA_SCRIPTS\MISSION.TXT` |

Notes:

- `CShell.dll` is the game's own client shell, the one the client loads. It is
  not the launcher's `CShell.dll`, which sits one level up at the SAREVO root
  and is 4,669,440 bytes (md5 `4d06d83cb2f4939b7a9e690e5b2390e1`). Same file
  name, two different binaries.
- `MISSION.TXT` is the mission registry as the client ships it. It is not plain
  text: it is base64-armoured, and its first line is `doF+Xr9+QqIncA==`. It has
  been copied here exactly as it was found - not decoded, not decrypted, not
  re-encoded.
- Nothing here has been patched, rebuilt or opened for editing.

This repository is private. It exists so the owner can have the files
themselves rather than a description of them.
