<div align="center">

🌐 [English](README.md) &nbsp;|&nbsp; [简体中文](README_CN.md) &nbsp;|&nbsp; [日本語](README_JP.md) &nbsp;|&nbsp; [한국어](README_KO.md)

</div>

<div align="center">

# 🌀 GKI KSU Workflow

![License](https://img.shields.io/github/license/reF1nd/gki_ksu_workflow?style=flat-square&color=blue)
![Last Commit](https://img.shields.io/github/last-commit/reF1nd/gki_ksu_workflow?style=flat-square&color=green)
![Release](https://img.shields.io/github/v/release/reF1nd/gki_ksu_workflow?style=flat-square&color=orange)

![Android](https://img.shields.io/badge/Android-GKI-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kernel](https://img.shields.io/badge/Kernel-6.1_~_6.12-2F363D?style=for-the-badge&logo=linux&logoColor=white)
![Architecture](https://img.shields.io/badge/Arch-arm64-blue?style=for-the-badge)
![CI](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

*Automated GitHub Actions CI/CD pipeline for compiling and distributing GKI kernels.*

</div>

---

## 🚀 Overview

This repository implements a unified, config-driven build orchestration system that compiles multiple **KernelSU** variants across multiple kernel versions from a single workflow trigger. Each variant is encapsulated within its own isolated job, maximizing maintainability, simplifying fault isolation, and enabling seamless horizontal scaling for future variants and kernel versions.

---

## ⚙️ Configuration

All kernel version-specific settings are centralized in [`.github/config/kernel_versions.json`](.github/config/kernel_versions.json). A single `kernel_version` input at workflow dispatch drives the entire build matrix — including kernel version, sublevel, compiler, Rust support, and AnyKernel3 branch selection.

> [!NOTE]
> This fork retains kernel 6.12.23 in the default build matrix, together with its source configuration and patches.

---

## 📦 Build Variants

| Variant | SUSFS | Droidspaces | Hook Type |
| :--- | :---: | :---: | :--- |
| [KowSU](https://github.com/KOWX712/KernelSU) | ❌ | ❌ | `Tracepoint` |
| [KowSU-DS](https://github.com/KOWX712/KernelSU) | ❌ | ✅ | `Tracepoint` |
| [KowSU-SUSFS](https://github.com/KOWX712/KernelSU) | ✅ | ❌ | `Tracepoint` |
| [KowSU-SUSFS-DS](https://github.com/KOWX712/KernelSU) | ✅ | ✅ | `Tracepoint` |
| [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) | ❌ | ❌ | `Tracepoint` |
| [KernelSU-Next-DS](https://github.com/KernelSU-Next/KernelSU-Next) | ❌ | ✅ | `Tracepoint` |
| [KernelSU-Next-SUSFS](https://github.com/KernelSU-Next/KernelSU-Next) | ✅ | ❌ | `Tracepoint` |
| [KernelSU-Next-SUSFS-DS](https://github.com/KernelSU-Next/KernelSU-Next) | ✅ | ✅ | `Tracepoint` |
| [KernelSU-Official](https://github.com/tiann/KernelSU) | ❌ | ❌ | `Tracepoint` |
| [KernelSU-Official-DS](https://github.com/tiann/KernelSU) | ❌ | ✅ | `Tracepoint` |
| [KernelSU-Official-SUSFS](https://github.com/tiann/KernelSU) | ✅ | ❌ | `Tracepoint` |
| [KernelSU-Official-SUSFS-DS](https://github.com/tiann/KernelSU) | ✅ | ✅ | `Tracepoint` |
| [BakaSU](https://github.com/Baka-SU/BakaSU) | ❌ | ❌ | `Manual` |
| [BakaSU-DS](https://github.com/Baka-SU/BakaSU) | ❌ | ✅ | `Manual` |
| [BakaSU-SUSFS](https://github.com/Baka-SU/BakaSU) | ✅ | ❌ | `Manual` |
| [BakaSU-SUSFS-DS](https://github.com/Baka-SU/BakaSU) | ✅ | ✅ | `Manual` |
| [KernelSU-XX](https://github.com/RexxSU/KernelSU) | ❌ | ❌ | `Branch Link` |
| [KernelSU-XX-DS](https://github.com/RexxSU/KernelSU) | ❌ | ✅ | `Branch Link` |
| [KernelSU-XX-SUSFS](https://github.com/RexxSU/KernelSU) | ✅ | ❌ | `Branch Link` |
| [KernelSU-XX-SUSFS-DS](https://github.com/RexxSU/KernelSU) | ✅ | ✅ | `Branch Link` |
| NoKSU | ❌ | ❌ | `—` |
| NoKSU-DS | ❌ | ✅ | `—` |

> \* **BakaSU & KernelSU-XX Hook Type:** Runtime-configurable via `bakasu_hook_mode` and `kernelsu_xx_hook_mode`.
> - `bakasu_hook_mode` — `manual` (default) / `tracepoint`
> - `kernelsu_xx_hook_mode`:
>   - `branch link hijacking` — default for KernelSU-XX; uses `CONFIG_KSU_HACK_ARM64_BRANCH_LINK` to scan kernel text and overwrite call-site branch instructions (`b`/`bl`) directly to hooks, bypassing trampoline overhead and complying with ARM64 CFI
>   - `syscall table tampering` — uses `CONFIG_KSU_TAMPER_SYSCALL_TABLE` to directly tamper with `sys_call_table` entries, avoiding indirect branch (`blr`) overhead while complying with Clang CFI
>   - `manual` — manually-patched hooks via `scope-min-manual-hooks-v2.3.patch`
> - `kernelsu_xx_kpatch_compat` — with `branch link hijacking`, applies the KernelPatch compatibility fixes (execve fallback and syscall table mirror skip) to KernelSU-XX
> - `None` — select it from `ksu_variant` to build a kernel without any KernelSU driver; KernelSU, Extra Features & Fixes and SUSFS are skipped, and the other features (Re:Kernel, VPNHide, NoMount, fgetpriority, Droidspaces, ADIOS, etc.) are built as usual. Artifacts are named `NoKSU_Kernel-*.zip`. `None` is not part of `all` and must be selected on its own.
> - SUSFS variants use de-inlined SUSFS (SUSFS hooks moved out of inline `#ifdef CONFIG_KSU_SUSFS` blocks into a separate patch). This is not a hook type: they keep the same KernelSU hook type as their non-SUSFS counterpart.

> [!TIP]
> **Matrix Build Orchestration:** The matrix always produces exactly **1 artifact per variant** — the enabled features (Droidspaces and/or SUSFS) are applied to that single artifact. With all 5 variants selected, this yields **5 builds per sublevel for each kernel version**. Choosing `all` from the `kernel_version` dropdown compiles all configured sublevels across 6.1, 6.6 and 6.12 in parallel for a total of **45 concurrent jobs**.

---

## 📱 Managers

Use the manager distributed by the selected upstream: [KowSU](https://github.com/KOWX712/KernelSU), [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next), [KernelSU Official](https://github.com/tiann/KernelSU), [BakaSU](https://github.com/Baka-SU/BakaSU), or [KernelSU-XX](https://github.com/RexxSU/KernelSU). The workflow preserves each upstream's manager verification and does not bundle a universal manager APK.

---

## 🔧 Hook Type Reference

| Type | Mechanism & Characteristics |
| :--- | :--- |
| `Kprobes` | Dynamically instruments kernel functions at runtime via kprobe breakpoints, offering minimal kernel footprint and broad compatibility. |
| `Tracepoint` | Hooks into the kernel's static syscall tracepoint infrastructure (`sys_enter`/`sys_exit`) without modifying kernel source. |
| `Inline` | Compile-time injection via `#ifdef CONFIG_KSU_SUSFS` blocks embedded directly into kernel subsystem source. Uses `static_key` branches for runtime toggling with no reliance on kprobes or LSM hooks. Hardwired into VFS (`exec`, `open`, `stat`, `readdir`, `statfs`), SELinux (`avc`, `hooks`, `services`), input, mounts, and procfs. |
| `Manual` | Applies static kernel source patches to inject custom hooks directly into core kernel subsystems at compile time. |
| `Branch Link Hijacking` | Scans kernel text to overwrite call-site branch instructions (`b`/`bl`) directly to hooks without trampoline overhead. Complies with ARM64 Clang CFI. Enabled via `CONFIG_KSU_HACK_ARM64_BRANCH_LINK`. |
| `Syscall Table Tampering` | High-performance method that directly modifies function pointers in `sys_call_table` for sucompat and `sys_reboot`. Avoids indirect branch (`blr`) overhead and complies with Clang CFI. Enabled via `CONFIG_KSU_TAMPER_SYSCALL_TABLE`. |

---

## 🧩 Additional Features

| Feature | Description |
| :--- | :--- |
| **Kernel Version** | Select `6.1`, `6.6`, `6.12`, or `all` to compile one or all kernel versions. Sublevel, revision, compiler, and Rust settings are auto-resolved from the centralized config. |
| **Source Mirror** | Choose between Google's official AOSP mirror or a self-hosted mirror for kernel source and toolchain downloads. |
| **SUSFS Module** | When SUSFS is enabled, automatically fetches the latest [susfs4ksu-module](https://github.com/sidex15/susfs4ksu-module) and links it in the release notes. A single `susfs_commit` input controls SUSFS versions across variants. |
| **KSU Toolkit** | Kernel-side toolkit interfaces (for backslashxx's [ksu_toolkit](https://github.com/backslashxx/ksu_toolkit)) are enabled; because the upstream repository has been deleted, no separate module is linked in the release notes. |
| **Droidspaces** | Container support via [Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) — SYSVIPC, IPC_NS, PID_NS, DEVTMPFS, NTSync, and networking. Controlled per-variant by the `use_droidspaces` toggle. |
| **Re:Kernel(-X)** | Integrated [Re:Kernel](https://github.com/Sakion-Team/Re-Kernel) and [Re:Kernel-X](https://github.com/myflavor/ReKernel-X) compiled directly into the kernel. Provides tombstone freeze recovery, network-triggered unfreeze, and binder async cleanup. Controlled by the `use_rekernel` toggle. |
| **VPNHide Next** | Integrated [VPNHide Next](https://github.com/soranerai/vpnhide_next_backend) via in-tree kpatch (`CONFIG_VPNHIDE=y`), hiding VPN network interfaces, routing rules, and socket descriptors at the kernel level without relying on dynamic LKM. Links the companion `vpnhide-bridge.zip` module and manager APK (`vpnhide.apk`) from their upstream releases in the release notes. Controlled by the `use_vpnhide` toggle. |
| **NoMount** | Integrated [NoMount](https://github.com/maxsteeel/nomount) compiled directly into the kernel (`CONFIG_NOMOUNT=y`), a VFS path redirection framework that injects and hides module files without creating mounts or touching `/proc/mounts`. Links the companion `NoMount-*.zip` metamodule from its upstream release in the release notes. Controlled by the `use_nomount` toggle. |
| **fgetpriority** | Integrated [fgetpriority](https://github.com/aerath-stuff/fgetpriority) compiled directly into the kernel (`CONFIG_FGETPRIORITY=y`), hiding other app UIDs from `getpriority` / `setpriority` / `ioprio_get` / `ioprio_set` probes made by apps. No module installation is required. Controlled by the `use_fgetpriority` toggle (off by default: with Extra Features & Fixes, or on KernelSU-XX, KernelSU already includes the kernel-side fgetpriority interface which can be configured via a userspace toolkit; enable this toggle if you want standalone out-of-the-box hiding without a toolkit). |
| **RKP Boot State Green** | Integrates an in-tree feature (`CONFIG_RKPVB=y`) that works with the companion [RkpScope](https://github.com/midori01/RkpScope) module to report a green RKP verified-boot state to selected apps. Links the companion `RKP-Scope-*.zip` module from its upstream release in the release notes. Controlled by the `use_rkpvb` toggle. |
| **Unicode Bypass Fix (CVE-2024-43093)** | Always enabled. Patches kernel Unicode normalization to prevent filesystem bypass attacks via non-standard Unicode encodings. |
| **FUSE-BPF Leak Fix** | Always enabled. Runs the FUSE-BPF lookup filter on cached entries as well, so apps cannot probe other apps' `Android/data` and `Android/obb` directories. |
| **CVE Fixes** | Always enabled. Detects CVE-2026-43499 (rtmutex), CVE-2026-64560 (sighand / POSIX CPU timers) and CVE-2026-98260 (exec / POSIX CPU timers) in the kernel source and applies the fixes when missing; the result for each sublevel is shown in the release notes. |
| **Network & Filesystem** | Always enabled. TCP BBRv1 (`bbr`) and BBRv3 (`bbr3`), IPSET, enhanced NAT (IPv6 NAT and REDIRECT), and TMPFS xattr / POSIX ACL. |
| **TCP Congestion Control module** | Each release includes a standalone Magisk / KernelSU ZIP. Its WebUI lists the algorithms registered on the device. A selection takes effect for new TCP connections and is reapplied at boot. Choose **Follow system** to clear it. Updates preserve the selection and use KernelSU native hot installation or live activation on compatible file-based installers. On Magisk, open the module with a KernelSU-compatible WebUI host. Controlled by the `build_tcp_congestion_module` toggle (off by default). |
| **ADIOS I/O Scheduler** | Optionally integrates [ADIOS](https://github.com/firelzrd/adios) as the built-in default multi-queue I/O scheduler for kernel 6.6 and 6.12 builds. Enabled through the `use_adios` toggle; kernel 6.1 remains unchanged. The ADIOS module is built by its own `Build ADIOS Module` workflow, which loads ADIOS as an LKM on kernels without it (such as stock kernels with LKM-mode KernelSU), only manages scheduler selection when ADIOS is built in, and switches the default scheduler from its WebUI or Action button. The system scheduler is kept until another one is chosen. |
| **LZ4/ZSTD ZRAM Backends** | Optionally updates the kernel's LZ4 and ZSTD implementations from the official LZ4 1.10.0 and Zstandard 1.5.7 releases, with ZRAM backend support enabled for kernel 6.12 (only tested on 6.12.23). Controlled by the `use_lz4_zstd` toggle; 6.1 and 6.6 builds remain unchanged. |
| **Ccache** | Compiler cache integration with a 60-second wait guard for dependency installation, ensuring accelerated incremental rebuilds across workflow runs. |
| **Spoofed Build Metadata** | Customizable `kernel name`, `build timestamp`, `user`, and `host` strings for the compiled image. |
| **Extra Features & Fixes** | Applies the extra feature and fix commits carried on top of each [midori01/KernelSU](https://github.com/midori01/KernelSU) branch to the matching variant. Controlled by the `use_extra_features` toggle. |
| **KSU Debug** | Builds with `CONFIG_KSU_DEBUG=y` and uploads a zstd-compressed `vmlinux` artifact for eBPF debugging. Controlled by the `ksu_debug` toggle. |
| **Upstream Sync** | Updates kernel versions and sources in `kernel_versions.json` and regenerates SUSFS patches from upstream before the build. Controlled by the `sync_upstream` toggle. |
| **Release Type** | `release` publishes a release and keeps the latest 2 releases per kernel version, `pre-release` publishes a pre-release, and `no-release` only uploads build artifacts. |

---

## ✅ Tested Devices

The following devices have been confirmed to work with kernels built by this workflow:

| Brand | Model |
| :--- | :--- |
| Google | Pixel 7/8/9/10/11 series (Tensor) |
| Xiaomi | Xiaomi 17 series (Snapdragon) |
| Xiaomi | REDMI K90 Pro Max (Snapdragon) |
| Xiaomi | POCO F8 Ultra (Snapdragon) |
| Tecno | Tecno Camon 40 Pro 4G (Helio) |
| Motorola | Moto Edge 70 Max (Snapdragon) |
| Lenovo | Legion Y70 2026 (Snapdragon) |
| Lenovo | Legion Y700 Infinite (Snapdragon) |

> [!NOTE]
> **Compatibility Notes:**
> - All listed devices run Android 16+ with GKI kernels (6.1/6.6/6.12)
> - SUSFS and Droidspaces features have been tested on all device families
> - Users on stock ROMs are advised to flash the kernel via the manager provided by their selected KernelSU variant or Kernel Flasher

> [!TIP]
> **Have a device not listed?**
> If you've successfully tested a kernel on your device, feel free to open an issue or pull request to have it added to this list!

---
