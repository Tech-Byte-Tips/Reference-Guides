## Please Support This Project!

I would appreciate a donation if you found it useful.

[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=53CD2WNX3698E&lc=US&item_name=TechByteTips&item_number=Synology%2dNAS%2dSeries&currency_code=USD&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHosted)

You can also support me by sending a BitCoin donation to the following address:

```
19JXFGfRUV4NedS5tBGfJhkfRrN2EQtxVo
```

# How to set up our Strix Halo NAS with Proxmox and pass the GPU to an Ubuntu 24.04 VM

In this guide, we will setup Proxmox VE 9.3.1 in a Strix Halo machine (Minisforum N5 Max AI NAS) to use as a NAS as well as an AI inference server for Claude Code and/or LangGraph/OpenClaw/CrewAI.

We will be deploying Proxmox as the virtualization layer and inside it, we will be deploying 2 virtual machines:

  1. An Ubuntu 24.04 inference server (using the GPU that will be passed through)
  2. A virtual Synology NAS (with the Hard Disk Controller passed through)

We will make sure to assign the maximum amount of memory possible to the inference server to run a full set of models that should be capable of bursting service to 4 concurrent requests.  We want to give these models decent context windows also.

# Setting up Proxmox

In this section we will cover the BIOS configurations and how to install the virtualization platform.

## 1. Host Configuration

First, let's make sure that the system BIOS allows us full control of the hardware and that it matches our need for the system.

In the BIOS, make sure to have the following settings:

  1. Advanced > Onboard devices > Re-Size BAR Support = Enabled
  2. Advanced > Onboard devices > SR-IOV Support = Enabled
  3. Advanced > AMD CBS > NBIO > IOMMU = Enabled
  4. Advanced > AMD CBS > NBIO > GFX Configuration > IGPU Configuration = Auto
  5. Advanced > AMD CBS > NBIO > FCH > AC Power Loss > Ac Loss Control = Always on
  6. Boot > Boot Up Num Lock = On
  7. Boot > Quiet Boot = Checked
  8. Boot > Boot Option #1 = USB Device
  9. Boot > Boot Option #2 = CD/DVD
  10. Boot > Boot Option #3 = NVME drive
  11. Boot > Boot Option #4 = Hard Disk
  12. Boot > Boot Option #5 = Network
  13. Boot > UEFI NVME Drive BBS Priorities > Boot Option #1 = 128 GB Drive
  13. Boot > UEFI NVME Drive BBS Priorities > Boot Option #2 = Other Drive

## 2. Enable IOMMU in the Proxmox Kernel configuration

In the Proxmox OS, we need to make sure that we enable IOMMU (Input–Output Memory Management Unit) so that we can isolate the GPU and pass it on to a virtual machine as needed.

1. Edit the grub (bootloader) configuration:

    ```
    nano /etc/default/grub
    ```

2. Replace the `GRUB_CMDLINE_LINUX_DEFAULT` line (shown as commented below).

    ```
    #######################################################################################################################
    ## Enables passthrough mode, helps split IOMMU groups, and prevents the host from initializing the framebuffer on the GPU

    # Original line, removed to isolate GPU
    # GRUB_CMDLINE_LINUX_DEFAULT="quiet"

    # Updated line
    GRUB_CMDLINE_LINUX_DEFAULT="quiet splash amd_iommu=on iommu=pt video=efifb:off initcall_blacklist=sysfb_init amdgpu.isp=0"

    #######################################################################################################################
    ```

    Here is what each item in the line represents and does:

    | Parameter |	Purpose |
    |---|---|
    | amd_iommu=on | Enables AMD IOMMU support.	|
    | iommu=pt | Enables IOMMU passthrough mode.	|
    | video=efifb:off | Prevents the EFI framebuffer from claiming the GPU on the host. |
    | initcall_blacklist=sysfb_init | Prevents the system framebuffer from initializing. |
    | amdgpu.isp=0 | Disables the AMD ISP driver functionality. |

3. Apply and reboot:

    ```
    update-grub && reboot
    ```

4. Validate IOMMU is active:

    ```
    dmesg | grep -e IOMMU -e AMD-Vi
    ```

5. You should see that AMD IOMMU was detected and is enabled.

    ```
    [    0.454959] pci 0000:00:00.2: AMD-Vi: IOMMU performance counters supported
    [    0.457593] AMD-Vi: Extended features (0x246577efa2254afa, 0x10): PPR NX GT [5] IA GA PC GA_vAPIC
    [    0.457601] AMD-Vi: Interrupt remapping enabled
    [    0.457765] AMD-Vi: Virtual APIC enabled
    [    0.458410] perf/amd_iommu: Detected AMD IOMMU #0 (2 banks, 4 counters/bank).
    ```

## 3. Load VFIO Modules at boot

Next, we prepare the Proxmox kernel to hand physical PCIe devices over to virtual machines using VFIO (Virtual Function I/O).

- IOMMU provides hardware-level isolation of devices and their DMA memory access.
- VFIO provides the kernel framework that allows a virtual machine to take ownership of a physical device.
- vfio-pci is the driver that binds to the physical PCI device instead of the normal host driver.

We want VFIO available early during the Proxmox boot process.

This helps ensure that the GPU can be assigned to VFIO before another host driver claims it.

1. Run this command to create a file that will load the VFIO modules that will be used by the VMs:

    ```
    cat <<'EOF' > /etc/modules-load.d/vfio.conf
    vfio
    vfio_pci
    vfio_iommu_type1
    vfio_virqfd
    EOF
    ```

2. Rebuild the initramfs:

    ```
    update-initramfs -u -k all
    ```

## 4. Blacklist the Host GPU Drivers

We need to prevent Proxmox from claiming the AMD GPU before VFIO has a chance to assign it to a virtual machine.

In a Strix Halo configuration, the goal is to give the Radeon 8060S directly to an Ubuntu 24.04 VM, where you will use AMD's GPU drivers for AI workloads.

1. Run this command to blacklist the GPU from the host:

    ```
    cat <<'EOF' > /etc/modprobe.d/blacklist-amd.conf
    blacklist amdgpu
    blacklist radeon
    EOF
    ```

## 5. Bind the GPU to VFIO

This step tells Proxmox which physical PCI devices should be owned by VFIO instead of the normal Linux drivers.

It is one of the most important steps in GPU passthrough because loading VFIO modules alone does not tell Proxmox which hardware to assign to a virtual machine.

In our case, we want Proxmox to reserve the Strix Halo GPU and its associated PCI devices so that your Ubuntu 24.04 VM can take control of them.

1. Specify the hardware IDs that will be owned by VFIO:

    ```
    echo "options vfio-pci ids=1002:1640,1002:1586,1022:15e3" > /etc/modprobe.d/vfio.conf
    ```

2. Regenerate initramfs and reboot:

    ```
    update-initramfs -u -k all && reboot
    ```

## 6. Verify VFIO Binding

This step is a verification step. We are checking whether Proxmox successfully handed control of the Strix Halo GPU and its associated PCI devices to the VFIO driver.

In other words, we want to confirm that Proxmox has released the hardware so that the Ubuntu VM can take ownership of it.

1. Run the following command:

    ```
    lspci -nnk -s 8d:00.0
    ```

    Here is what each part means:

    |Parameter	| Meaning |
    |---|---|
    | lspci	| Lists PCI devices detected by Linux. |
    | -nn	| Displays device names and numeric vendor/device IDs. |
    | -k | Shows the kernel driver currently managing each device. |
    | -s 8d:00.0 | Selects the PCI device at that address. |

    The address `8d:00.0` is the PCI bus address of the GPU in this particular example. **Your address may be different.**

2. You should see something like this:

    ```
    8d:00.0 Display controller [0380]: Advanced Micro Devices, Inc. [AMD/ATI] Strix Halo [Radeon Graphics / Radeon 8050S Graphics / Radeon 8060S Graphics] [1002:1586] (rev c1)
            Subsystem: Device [1f4c:b027]
            Kernel driver in use: vfio-pci
            Kernel modules: amdgpu
    8d:00.1 Audio device [0403]: Advanced Micro Devices, Inc. [AMD/ATI] Radeon High Definition Audio Controller [Rembrandt/Strix] [1002:1640]
            Subsystem: Device [1f4c:b027]
            Kernel driver in use: vfio-pci
            Kernel modules: snd_hda_intel
    8e:00.2 Encryption controller [1080]: Advanced Micro Devices, Inc. [AMD] Strix/Krackan/Strix Halo CCP/ASP [1022:17e0]
            Subsystem: Device [1f4c:b027]
            Kernel driver in use: vfio-pci
            Kernel modules: ccp
    ```

# Setting up the VM

This section covers the elements related to the inference server virtual machine.

## 7. Create the AI Server VM:

Here are the required settings to get the GPU working inside an Ubuntu 24.04 VM.

| Setting | Value | Notes |
|---|---|---|
| Machine | q35 | Required for PCIe passthrough |
| BIOS | OVMF (UEFI) | Required for PCIe passthrough |
| CPU type | host | Exposes full CPU features to guest; required for ROCm |
| SCSI controller | VirtIO SCSI single | Best performance for virtual disks |
| Disk cache | Write back | Commonly optimal; adjust per storage backend |
| Discard/TRIM | Enabled | Recommended for thin-provisioned storage |
| IO thread | Enabled | Reduces latency for disk operations |
| CPU Threads | 8 | Enough for our use case |
| RAM | 112 GB | Max for our use case; reduce once you have a clear idea of the actual usage |
| Disk | PCIe disk | Passthrough the NVME |

I want to pass a 1TB NVME drive as the drive for this VM instead of creating a virtual disk.  To pass through the NVME drive, do the following:

1. Find the drive ID:

    ```
    ls -l /dev/disk/by-id/
    ```

2. Should see something like:

    ```
    lrwxrwxrwx 1 root root 13 Dec 10 01:03 nvme-SPCC_M.2_PCIe_SSD_AA260923N301TB04192 -> ../../nvme1n1
    ```

    This is the ID of the drive that we want to mount to the machine:

    `nvme-SPCC_M.2_PCIe_SSD_AA260923N301TB04192`

3. Attach the drive:

    ```
    qm set 100 -scsi1 /dev/disk/by-id/nvme-SPCC_M.2_PCIe_SSD_AA260923N301TB04192
    ```

## 8. Attach the GPU to the VM

1. Select the VM, navigate to `Hardware`
2. Click `Add`, the `PCI Device`, then `Raw Device`
3. Select the GPU's display function (the one bound to vfio-pci)
4. `All Functions`: Unchecked (We don't want it to pull all of the aspects of the GPU)
5. `PCI-Express`: Checked
6. `Primary GPU`: Unchecked during installation (keeps noVNC console usable)
7. Confirm `hostpci0` with pcie=1 appears in the hardware list
8. Repeat the same to add the Audio component of the GPU and the CCP/ASP.

    *NOTE: If the device list shows the GPU as 'in use' by amdgpu, revisit steps 5-6.  It should show as 'vfio-pci'.*

## 9. Install Ubuntu 24.04

1. Upload the Ubuntu 24.04 Server ISO to Proxmox.
2. Mount the ISO to the VM so that you can perform the installation.
3. Install Ubuntu.
4. After installing and you boot into the system, check that these results are accurate:

    ```
    lspci | grep -i amd
    ```

    Should show your AMD GPU

    ```
    nproc
    ```

    Should match the amount of vCPUs assigned

    ```
    free -h
    ```

    Should show the allocated RAM

5. Make sure to expand the LVM to occupy all the disk:

    ```
    df -h
    sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
    df -h
    ```

6. If the machine continues to boot from the PXE (net0) device, use the following command to assign the `SCSI1` as the boot target:

    ```
    qm set 100 --boot order=scsi1
    ```

## 10. Increase the amount of memory that can be used by the GPU inside the VM

At this point, we have a VM that can use the GPU but we need to make sure that our VM can use a lot of our available unified RAM.  These steps guarantee that our GPU can use as much as we need from the pool of 112GB assigned to the VM.

1. Install packages that will help us achieve this:

    ```
    sudo apt update -y
    sudo apt install -y pipx
    pipx ensurepath
    pipx install amd-debug-tools
    ```

2. Exit from the terminal and open a new ssh session.  Then check the result:

    ```
    amd-ttm
    ```

3. We should still see about ~54GB.  Let's increase it to 96GB.  That leaves us with 16GB for the system and 96GB for the GPU out of the total 112GB that we assigned.

    ```
    amd-ttm --set 96
    ```

4. Reboot when prompted.

5. Validate the update:

    ```
    amd-ttm
    ```

    It should now report 96 GB out of ~110GB:

    ```
    $ amd-ttm
    💻 Current TTM pages limit: 25165824 pages (96.00 GB)
    💻 Total system memory: 109.98 GB
    ```

6. Check the pages limit:

    ```
    cat /sys/module/ttm/parameters/pages_limit
    ```

7. Should also report: `25165824`

## 11. Installing ROCm

We need to install ROCm to run our Llama.cpp server with the best performance in an AMD GPU.

Our current kernel is not optimized for our AMD GPU.

```
uname -r
```

1. Make sure to have the kernel with the Hardware Enablement for amdgpu in the guest machine:

    ```
    sudo apt install -y linux-generic-hwe-24.04
    sudo reboot
    ```

2. After the reboot, verify that the kernel is active:

    ```
    uname -r
    ```

Should show `7.0.0-34-generic` or later instead of `6.8.x`.

3. Install the build pre-requisites:

    ```
    sudo apt update -y
    sudo apt install -y build-essential dkms linux-headers-$(uname -r)
    ```

4. Install the ROCm 7.2 stack:

    ```
    wget -q https://repo.radeon.com/amdgpu-install/7.2/ubuntu/noble/amdgpu-install_7.2.70200-1_all.deb -O /tmp/amdgpu-install.deb
    sudo apt install -y /tmp/amdgpu-install.deb
    sudo amdgpu-install -y --usecase=rocm --no-dkms
    ```

5. Add our user to the required groups:

    ```
    sudo usermod -a -G render,video $LOGNAME
    ```

6. Verify ROCm works:

    ```
    rocminfo | grep -A 15 -B 5 gfx1151
    ```

7. You should see something like:

    ```
    *******
    Agent 2
    *******
      Name:                    gfx1151                <-- Correct GPU ID
      Uuid:                    GPU-XX
      Marketing Name:          AMD Radeon Graphics
      Vendor Name:             AMD
    ```

8. Run this:

    ```
    rocminfo | grep -E 'Agent|Name:|Marketing Name:'
    ```

9. You should see something like:

    ```
    HSA Agents
    Agent 1
      Name:                    AMD RYZEN AI MAX+ 395 w/ Radeon 8060S
      Marketing Name:          AMD RYZEN AI MAX+ 395 w/ Radeon 8060S
      Vendor Name:             CPU
    Agent 2
      Name:                    gfx1151                <-- Correct GPU ID
      Marketing Name:          AMD Radeon Graphics
      Vendor Name:             AMD
          Name:                    amdgcn-amd-amdhsa--gfx1151
          Name:                    amdgcn-amd-amdhsa--gfx11-generic
    ```

10. Run this:

    ```
    ls -l /dev/kfd /dev/dri/renderD128
    ```

11. You should see something like:

    ```
    crw-rw---- 1 root render 226, 128 Dec 11 00:19 /dev/dri/renderD128
    crw-rw---- 1 root render 236,   0 Dec 11 00:19 /dev/kfd
    ```

    This means that the graphics card is properly accessible in Ubuntu.

# Success!

At this point, our Strix Halo machine is running Proxmox and we have an Ubuntu VM with full control of our GPU and a pool of 96GB of the unified RAM for use.

# *Sources:*

*https://www.amd.com/en/developer/resources/technical-articles/2026/gpu-passthrough-on-proxmox-ve.html*