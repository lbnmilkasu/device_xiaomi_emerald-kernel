# emerald OS3 kernel prebuilts

Branch: `lineage-23.2-k6.12`. Install at `device/xiaomi/emerald-kernel` with
the matching device and vendor branches under https://github.com/lbnmilkasu.
Git LFS is required (`git lfs install`, then clone; `git lfs pull` if needed).

Pinned firmware: OS3.0.302.0.WNFMIXM / Android 16. Kernel version:
`6.12.30-android16-5-g6e872b4863d6-ab13847919-4k` (4 KiB pages).

These are original binary boot/DTBO/vendor_boot, extracted kernel Image/DTB,
configuration and signed kernel modules. This repository does not contain
rebuildable kernel C/Rust sources. The device tree rebuilds vendor_boot with
ROM recovery; the stock vendor_boot here is retained as input/reference.
`device/xiaomi/emerald/stock-artifacts.json` pins the original artifact hashes.
