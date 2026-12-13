# tdesktop-authkey-win

Windows x64 build of Telegram Desktop **v7.5.3** with an extra sign-in method:
authorization by a ready MTProto auth key + data center id.

## Contents

- `tdesktop-authkey-login.patch` — 349 lines, 8 files, applies to clean `v7.5.3`
- `.github/workflows/build-win.yml` — builds `Telegram.exe` on `windows-latest`

## What the patch adds

| File | Change |
|---|---|
| `main/main_account.h/.cpp` | `setMtpAuthorizationKey(dcId, key)` — stores the key and restarts MTP on the given DC |
| `intro/intro_key.h/.cpp` | new intro step: key field, DC field, hex/base64 parsing, `getFullUser` request, error handling |
| `intro/intro_start.h/.cpp` | "Sign in with auth key" link on the start screen |
| `intro/intro.style` | field styles |
| `Telegram/CMakeLists.txt` | registers the new sources |

The key is accepted as 512 hex characters, `0x`-prefixed hex, base64 or base64url;
whitespace, newlines, `:` and `,` are stripped, so a raw dump can be pasted as is.

## Build

Trigger the `Build Windows` workflow manually (Actions → Run workflow) or push to `main`.
Output: artifact `Telegram-win64-authkey` with a self-contained `Telegram.exe`
(Qt is built statically with `-static-runtime`, so no DLLs are needed).
