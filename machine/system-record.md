# Machine and driver configuration record

Captured: 2026-12-21T01:54:03+05:30

## OS / kernel
```
NAME="Linux Mint"
VERSION="27 (Adrien)"
ID=linuxmint
ID_LIKE="ubuntu debian"
PRETTY_NAME="Linux Mint 27"
Linux pegasus 7.0.0-48-generic #48-Ubuntu SMP PREEMPT_DYNAMIC Wed Dec  2 13:12:37 UTC 2026 x86_64 GNU/Linux
```

## Kernel command line
```
BOOT_IMAGE=/boot/vmlinuz-7.0.0-48-generic root=UUID=02536eef-6047-4b01-a7fc-bb2c22771a71 ro
```

## Wireless hardware
```
02:00.0 Network controller [0280]: Realtek Semiconductor Co., Ltd. RTL8723DE 802.11b/g/n PCIe Adapter [10ec:d723]
	DeviceName: WLAN
	Subsystem: Hewlett-Packard Company Device [103c:8319]
	Kernel driver in use: rtl8723de
--- USB ---
Bus 001 Device 003: ID 0bda:b009 Realtek Semiconductor Corp. Realtek Bluetooth 4.2 Adapter
```

## DKMS status
```
rtl8723de/5.1.1.8_21285.20171026_COEX20170111-1414, 7.0.0-48-generic, x86_64: installed
lrwxrwxrwx 1 root root 59 Dec 28  2025 /var/lib/dkms/rtl8723de/5.1.1.8_21285.20171026_COEX20170111-1414/source -> /usr/src/rtl8723de-5.1.1.8_21285.20171026_COEX20170111-1414
```

## Module metadata (running kernel 7.0.0-48-generic)
```
filename:       /lib/modules/7.0.0-48-generic/updates/dkms/rtl8723de.ko.zst
version:        v5.1.1.8_21285.20171026
srcversion:     990FFDEED92027EB8EA69C3
alias:          pci:v000010ECd0000D723sv*sd*bc*sc*i*
depends:        cfg80211
name:           8723de
vermagic:       7.0.0-48-generic SMP preempt mod_unload modversions 
signer:         localhost.localdomain Secure Boot Module Signature key
sig_hashalgo:   sha512
--- module file ---
-rw-r--r-- 1 root root 1024903 Dec 20 19:26 /lib/modules/7.0.0-48-generic/updates/dkms/rtl8723de.ko.zst
9668431b950aafd2ad4befa2de00532251f9c812ab0f6ce8f4b7364e66cf1d5a  /lib/modules/7.0.0-48-generic/updates/dkms/rtl8723de.ko.zst
--- loaded modules ---
8723de               2301952  0
btusb                  81920  0
btmtk                  40960  1 btusb
btrtl                  36864  1 btusb
btbcm                  24576  1 btusb
btintel                77824  1 btusb
cfg80211             1564672  1 8723de
bluetooth            1150976  44 btrtl,btmtk,btintel,btbcm,bnep,btusb,rfcomm
```

## Secure Boot / DKMS signing
```
SecureBoot disabled
(Module is signed by local DKMS MOK; Secure Boot currently disabled.)
```

## Relevant kernel config (/boot/config-7.0.0-48-generic)
```
CONFIG_LOCALVERSION=""
CONFIG_MODULE_SIG_FORMAT=y
CONFIG_MODVERSIONS=y
CONFIG_MODULE_SIG=y
CONFIG_MODULE_SIG_ALL=y
CONFIG_MODULE_SIG_SHA512=y
CONFIG_MODULE_SIG_HASH="sha512"
CONFIG_MODULE_COMPRESS=y
CONFIG_MODULE_COMPRESS_ZSTD=y
CONFIG_BT_HCIBTUSB_RTL=y
CONFIG_CFG80211=m
CONFIG_CFG80211_REQUIRE_SIGNED_REGDB=y
CONFIG_CFG80211_USE_KERNEL_REGDB_KEYS=y
CONFIG_CFG80211_DEFAULT_PS=y
CONFIG_CFG80211_DEBUGFS=y
CONFIG_CFG80211_CRDA_SUPPORT=y
CONFIG_CFG80211_WEXT=y
CONFIG_MAC80211=m
CONFIG_MAC80211_HAS_RC=y
CONFIG_MAC80211_RC_MINSTREL=y
CONFIG_MAC80211_RC_DEFAULT_MINSTREL=y
CONFIG_MAC80211_RC_DEFAULT="minstrel_ht"
CONFIG_MAC80211_MESH=y
CONFIG_MAC80211_LEDS=y
CONFIG_MAC80211_DEBUGFS=y
CONFIG_MAC80211_MESSAGE_TRACING=y
CONFIG_MAC80211_STA_HASH_MAX_SIZE=0
CONFIG_MAC80211_HWSIM=m
CONFIG_MODULE_SIG_KEY="certs/signing_key.pem"
CONFIG_MODULE_SIG_KEY_TYPE_RSA=y
```

## Relevant installed packages
```
dkms 3.2.2-1ubuntu1
libzstd1:amd64 1.5.7+dfsg-3ubuntu0.1
linux-headers-7.0.0-48 7.0.0-48.48
linux-headers-7.0.0-48-generic 7.0.0-48.48
linux-image-7.0.0-48-generic 7.0.0-48.48
v4l2loopback-dkms 0.15.3-1ubuntu2
zstd 1.5.7+dfsg-3ubuntu0.1
```

## Build and install commands used (from shell history)
```
sudo dkms build -m rtl8723de -v 5.1.1.8_21285.20171026_COEX20170111-1414 -k 7.0.0-48-generic --force
sudo dkms install -m rtl8723de -v 5.1.1.8_21285.20171026_COEX20170111-1414 -k 7.0.0-48-generic --force
sudo update-initramfs -u -k 7.0.0-48-generic
```

Build log is in `machine/dkms-make.log` (copied from `/var/lib/dkms/rtl8723de/5.1.1.8_21285.20171026_COEX20170111-1414/7.0.0-48-generic/x86_64/log/make.log`).
