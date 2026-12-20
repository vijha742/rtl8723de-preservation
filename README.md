# RTL8723DE Wi-Fi driver preservation (Linux 7.0 fix)

Archival copy of the Realtek RTL8723DE out-of-tree driver
(`v5.1.1.8_21285.20171026_COEX20170111-1414`) after the changes made on
2026-12-20 to make it build and initialize its regulatory domain on
Ubuntu/Mint kernel `7.0.0-48-generic`.

## Contents

| Path | What it is |
| --- | --- |
| `rtl8723de-5.1.1.8_21285.20171026_COEX20170111-1414/` | Complete modified source tree used by DKMS (copy of `/usr/src/...`) |
| `rtl8723de-backup-20261220/` | Original pre-patch copies of the 4 touched files |
| `rtl8723de-7.0-fix.patch` | Unified diff, original (`a/`) to modified (`b/`); applies with `patch -p1` to the baseline tree |
| `upstream/rtl8723de-kernel-7x.bundle` | Local git history of the source tree prior to these changes (5 commits, branches `kernel-7x` and `master`) |
| `upstream/git-log.txt` | Human-readable log of the bundled history |
| `machine/system-record.md` | OS, kernel, hardware, module metadata, DKMS status, relevant kernel config |
| `machine/dkms.conf` | DKMS package definition |
| `machine/dkms-make.log` | Full build log from the successful DKMS build |
| `artifacts/rtl8723de.ko.zst` | Compiled module for `7.0.0-48-generic` (supporting evidence only; rebuild from source on kernel changes) |

## What changed

- `include/rtw_wifi_regd.h`, `os_dep/linux/wifi_regd.c`,
  `os_dep/linux/ioctl_cfg80211.c`: `rtw_regd_init()` now takes `struct wiphy *`
  and is called from `rtw_wiphy_register()` just before `wiphy_register()`
  (moved out of `rtw_cfg80211_init_wiphy()`), because regulatory setup takes
  RTNL internally and must run before `wiphy_register()`.
- `Makefile` was copied for comparison only; it is identical to the baseline,
  so it does not appear in the patch.

## Provenance / upstream

The source tree in `/usr/src` had a local git repository with **no configured
remote** and no tags. Its 5 baseline commits are authored by
`Kernel Port <port@local>` (baseline 6.8 fixes plus 6.7-7.0 cfg80211/timer/
SHA256/pointer-type fixes). The upstream repository URL and release commit
have not been verified; do not assume one. The patch records the delta from
that local baseline only.

## Restore / rebuild on a fresh install or kernel upgrade

```bash
VER=5.1.1.8_21285.20171026_COEX20170111-1414
sudo rm -rf /usr/src/rtl8723de-$VER
sudo cp -a ~/rtl8723de-preservation/rtl8723de-$VER /usr/src/
sudo dkms add -m rtl8723de -v $VER          # skip if already registered
sudo dkms build -m rtl8723de -v $VER -k "$(uname -r)"
sudo dkms install -m rtl8723de -v $VER -k "$(uname -r)"
sudo update-initramfs -u -k "$(uname -r)"
```

To recreate this modified tree from the baseline instead, restore the
`kernel-7x` branch from the bundle and apply the patch:

```bash
git clone upstream/rtl8723de-kernel-7x.bundle rtl8723de-src
cd rtl8723de-src && git checkout kernel-7x
patch -p1 < ../rtl8723de-7.0-fix.patch
```
