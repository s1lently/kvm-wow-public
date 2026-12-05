# kvm-wow

An x86 KVM patch series for Windows virtualization-based security (VBS) and the Hyper-V child partitions used by WSL 2 and Windows Sandbox.

Windows runs its normal kernel at Virtual Trust Level 0 (VTL0) and its secure kernel at VTL1. The goal is to let KVM enforce that boundary directly on an x86 host. Windows can then use VBS without running a second hypervisor inside the VM. WSL 2 and Sandbox also need child partitions, which KVM and a matching userspace virtual machine monitor (VMM) manage together.

## From a VSM prototype to a Windows boot

In 2023, AWS engineer Nicolas Saenz Julienne committed the scripts for a QEMU/KVM development environment and posted a 33-patch Virtual Secure Mode (VSM) RFC against Linux 6.6. Its cover letter records exactly how far the prototype got. A single-vCPU guest could boot Windows Server 2016 or 2019, but the author observed instability after boot. At KVM Forum 2024, Saenz Julienne presented work on per-page memory permissions and listed mode-based execute control (MBEC) as upcoming. A successful server boot was one milestone. Running memory integrity on a multiprocessor Windows 11 guest required more of the hypervisor interface. [Original script commit](https://github.com/vianpl/qemu-kvm-dev-env/commit/80904f32d47fe0f780962d48a290fd8d15d21c3e) · [2023 RFC](https://patchew.org/linux/20231108111806.92604-1-nsaenz@amazon.com/) · [KVM Forum 2024, slide 25](https://kvm-forum.qemu.org/2024/KVM_Forum_2024_-_VBSVSM_WSXE3pb.pdf#page=25)

The gap showed up during Windows 11 24H2 bring-up in this lab. In one 16-vCPU run, VTL1 started, but the guest still had not reached the desktop when the run timed out after 492 seconds. During driver initialization, Windows repeatedly asked the hypervisor to change page protections. With that operation handled inside KVM, the next recorded run reached the desktop with VBS and HVCI running. SSH was available 48 seconds after QEMU started. The result is specific to this integration. Other VSM work continued in parallel, including a November 2026 RFC that reported Windows Server 2016 through 2025 booting with Credential Guard on Intel and AMD. [In-kernel VTL and protection changes](patches/0004-hyperv-vtl-lifecycle.patch) · [Later upstream results](https://lkml.iu.edu/hypermail/linux/kernel/2611.1/19521.html)

## How Windows Server uses nested Hyper-V

One deployed configuration places KVM on the physical host (L0) and exposes hardware virtualization to a Windows Server VM. Hyper-V then runs inside that VM (L1) and can launch an L2 guest, such as the Linux VM used by WSL 2. Red Hat documents this arrangement for Windows Server 2019 and 2022 on RHEL 9. For VBS, a host hypervisor can also supply Guest VSM directly. Microsoft enables Guest VSM by default for Generation 2 VMs on Hyper-V. [Red Hat nested deployment guide, chapter 22](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/configuring_and_managing_virtualization/Red_Hat_Enterprise_Linux-9-Configuring_and_managing_virtualization-en-US.pdf#page=338) · [Microsoft VBS requirements](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-vbs)

### Measuring the cost of a nested exit

An intercepted instruction can require KVM to hand control back to the inner hypervisor, then restore guest state to resume execution. To measure a workload sensitive to that handoff, the lab timed batches of 26,000 `CPUID` loop iterations on a Core i9-12900HX. Both Windows 11 build 26100 runs used the same executable, pinned to logical CPU 10, with four warm-up batches and 32 measured batches. Elapsed time came from Windows' performance counter.

| Guest configuration | Median per batch | p95 per batch |
| --- | ---: | ---: |
| Windows on KVM, earlier non-nested run | 14.57 ms | 14.83 ms |
| Windows with nested Hyper-V on KVM | 126.63 ms | 139.34 ms |

The nested configuration took **8.69 times as long** at the median for this loop. Guest CPU feature flags and Hyper-V settings also differed between runs, so the ratio describes these two configurations. Application throughput and the effect of this patch series would each require a separate benchmark. In an independent Windows Server 2016 test, Vitaly Kuznetsov measured how much of the exit cost could be removed by sharing VM control state with Hyper-V. Enabling enlightened VMCS reduced the cost in his `CPUID` loop from 15,200 to 13,700 CPU cycles per nested exit. [KVM mailing-list benchmark](https://lkml.iu.edu/1808.1/00497.html)

## What changed in KVM

The project used the VSM plane infrastructure to give each trust level its own vCPU state and memory permissions. It fixed a boot hang by giving the highest runnable VTL priority, allowing a secure-kernel interrupt handler to finish. It also moved frequent VTL calls, returns, and page-protection updates into KVM. In boot traces from the direct VSM lab stack, handling VTL transitions in the kernel reduced Hyper-V exits forwarded to userspace from roughly **482,000 to 875 per boot**. In a separate set of five untraced cold boots, SSH became available in **14.0–16.3 seconds** (median **14.5 seconds**), with VBS and HVCI running in all five. These measurements cover the full Intel lab stack, including its userspace VMM. [VTL lifecycle patch](patches/0004-hyperv-vtl-lifecycle.patch)

## Source and attribution

The source directories contain unmodified x86 KVM code, common KVM code, and associated headers from Linux 7.1-rc7, commit `4549871118cf616eecdd2d939f78e3b9e1dddc48`. All implementation changes are in the patch series. [Linux baseline](https://github.com/torvalds/linux/tree/4549871118cf616eecdd2d939f78e3b9e1dddc48) · [Patches in application order](patches/series)

Patches 0001–0003 carry the common KVM plane infrastructure and the AMD SVM and Intel VMX backends from the Virtual Secure Mode (VSM) branch maintained by David Woodhouse and contributors, at commit `0d3b0d77a4f09382bf67c82ed7e64ff81d4fb803`. The subsequent patches build on that foundation to handle Windows VTL transitions, enforce execute permissions, manage child partitions, and synchronize permission changes with the VMM. [VSM source and author history](https://git.infradead.org/?p=users/dwmw2/linux.git;a=shortlog;h=0d3b0d77a4f09382bf67c82ed7e64ff81d4fb803)

## Kernel implementation

| Area | Patches | What KVM handles |
| --- | --- | --- |
| AMD SVM and Intel VMX | 0001–0003 | Both backends use a common plane interface for vCPU state, memory-permission faults, and register intercepts. |
| VTL transitions and isolation | 0004, 0012, 0014–0015 | Reset and switch VTLs, select the highest runnable trust level, protect registers, order permission updates, and check accesses during instruction emulation. |
| Execute permissions and shadow stacks | 0005, 0009 | Intel EPT mode-based execute control (MBEC) distinguishes user-mode from supervisor-mode instruction fetches for hypervisor-protected code integrity (HVCI). Patch 0009 covers supervisor shadow stacks and child-partition MMU support. |
| Hyper-V child partitions and WSL 2 | 0006, 0008, 0011, 0013 | Route selected Hyper-V exits to userspace, dispatch virtual processors, map guest memory, validate hypercall inputs, and deliver interrupts. |
| Windows Sandbox | 0010 | Track a child partition's own VTL state, determine when its virtual processors can run, and enforce access checks on protected memory. |
| Kernel Data Protection and device DMA | 0007, 0016 | Track per-page VTL protections and report permission changes to the VMM. For passthrough devices, the VMM must also update the IOMMU mappings to enforce the corresponding DMA restrictions. |

## Validation

**Public patch series.** All 16 patches applied in sequence to Linux 7.1-rc7. The resulting contents of all 63 affected paths matched the source used for the build. The x86-64 build linked `kvm.ko`, `kvm-intel.ko`, and `kvm-amd.ko`. A second configuration also built with AMD Secure Encrypted Virtualization (SEV) enabled.

**Hardware testing.** The full KVM/QEMU lab stack ran Windows with VBS and HVCI enabled on both an Intel Core i9-12900HX and an AMD Ryzen 9 9950X3D. On the Intel host, the Windows 11 24H2 Sandbox child partition also reported `VirtualizationBasedSecurityStatus = 2` (running) after restore. The public patch series includes the AMD SVM VTL backend and Intel EPT MBEC support. The full AMD port, including GMET support, is maintained separately.

## Apply the series

Run the following commands from the root of this repository to apply the patches to a fresh, complete Linux source tree. For a build, use the kernel's Kbuild system with `CONFIG_KVM_HYPERV=y` and enable the KVM backend for the target CPU.

```sh
patch_dir="$(pwd)/patches"
git clone --depth 1 --branch v7.1-rc7 https://github.com/torvalds/linux.git linux-7.1-rc7
(
    set -eu
    cd linux-7.1-rc7
    test "$(git rev-parse HEAD)" = 4549871118cf616eecdd2d939f78e3b9e1dddc48
    while IFS= read -r patch; do
        git apply --check "$patch_dir/$patch"
        git apply "$patch_dir/$patch"
    done < "$patch_dir/series"
)
```

## License

Upstream files retain their copyright notices, SPDX license identifiers, and applicable syscall exceptions. The project's original kernel contributions are licensed under GPL-2.0-only. Copyright remains with the respective authors. [Kernel license notice](COPYING) · [GPLv2 text](LICENSES/preferred/GPL-2.0)

README copyright © 2026 s1lently. All rights reserved.
