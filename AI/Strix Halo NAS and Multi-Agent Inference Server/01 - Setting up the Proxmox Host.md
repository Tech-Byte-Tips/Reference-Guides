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

## 11. Installing ROCm 10.2

We need to install AMD ROCm to run our llama.cpp inference server using the integrated Radeon 8060S GPU in the AMD Ryzen AI Max+ 395 (Strix Halo) system.

We will use **ROCm 10.2.0**, which supports the `gfx1151` GPU architecture.

Unlike the older ROCm installation method, ROCm 10.2 uses AMD's newer package repository and `amdrocm-*` packages.

### 1. Install the Ubuntu Hardware Enablement kernel

Strix Halo requires specific Linux kernel fixes for GPU compute, memory management, and GPU queue creation.

For Ubuntu 24.04, AMD's current guidance requires the HWE kernel. The minimum supported HWE kernel for this platform is `6.17.0-19.19~24.04.2` or later.

Install the HWE kernel:

```
sudo apt update -y
sudo apt install -y linux-generic-hwe-24.04
sudo reboot
```

### 2. Verify the active kernel

After rebooting, verify the installed kernel:

```
uname -r
```

Our system is currently running:

```
7.0.0-44-generic
```

This satisfies the kernel requirement.

### 3. Install the ROCm installation prerequisites

Install the basic tools required to configure the AMD repository and build software:

```
sudo apt update -y
sudo apt install -y build-essential wget gpg
```

We are using Ubuntu's built-in AMDGPU kernel driver. Do not install a separate AMDGPU DKMS driver for this Strix Halo configuration.

### 4. Add the official AMD ROCm 10.2 repository

Create the directory for APT signing keys:

```
sudo mkdir --parents --mode=0755 /etc/apt/keyrings
```

Download and install AMD's ROCm repository signing key:

```
wget https://stable.repo.amd.com/rocm/gpg/packages.gpg -O - | \
    gpg --dearmor | \
    sudo tee /etc/apt/keyrings/amdrocm.gpg > /dev/null
```

Create the ROCm repository configuration:

```
sudo tee /etc/apt/sources.list.d/amdrocm-stable.sources << 'EOF'
X-Repo-Id: amdrocm-stable
Types: deb
URIs: https://stable.repo.amd.com/rocm/core/packages/ubuntu2404/
Suites: stable
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/amdrocm.gpg
Enabled: yes
EOF
```

Update the package lists:

```
sudo apt update -y
```

### 5. Install ROCm 10.2 for gfx1151

Because we intend to compile llama.cpp with GPU acceleration, we need the ROCm development package rather than just the runtime.

Install the ROCm 10.2 development stack for the `gfx1151` architecture:

```
sudo apt install -y amdrocm-core-dev10.2-gfx1151
```

This installs the ROCm compiler, HIP development tools, runtime components, and required GPU libraries.

### 6. Add our user to the required groups

The user running llama.cpp needs access to the GPU device nodes.

Add the current user to the `render` and `video` groups:

```
sudo usermod -a -G render,video "$USER"
```

Reboot to ensure the new group memberships are active:

```
sudo reboot
```

After reconnecting, verify group membership:

```
groups
```

You should see both `render` and `video` in the output.

### 7. Verify the ROCm compiler

Check the installed HIP compiler:

```
hipcc --version
```

The compiler should identify the ROCm 10.2 toolchain and AMD Clang 24.x.

For example:

```
HIP version: 7.17.x
AMD clang version 24.0.0
```

Note that the HIP component version does not necessarily match the overall ROCm version. Verify the ROCm installation separately:

```
cat /opt/rocm/.info/version 2>/dev/null
```

### 8. Verify ROCm detects the GPU

Run:

```
rocminfo | grep -A 15 -B 5 gfx1151
```

You should see an entry similar to:

```
*******
Agent 2
*******
  Name:                    gfx1151
  Uuid:                    GPU-XX
  Marketing Name:          AMD Radeon Graphics
  Vendor Name:             AMD
```

*NOTE: If you don't get a response, you might have to reboot the Proxmox host.*

The important value is `gfx1151`, which identifies the GPU architecture used by the Radeon 8060S.

### 9. Verify the ROCm agents

Run:

```
rocminfo | grep -E 'Agent|Name:|Marketing Name:'
```

You should see output similar to:

```
HSA Agents
Agent 1
  Name:                    AMD RYZEN AI MAX+ 395 w/ Radeon 8060S
  Marketing Name:          AMD RYZEN AI MAX+ 395 w/ Radeon 8060S
  Vendor Name:             CPU

Agent 2
  Name:                    gfx1151
  Marketing Name:          AMD Radeon Graphics
  Vendor Name:             AMD
      Name:                    amdgcn-amd-amdhsa--gfx1151
      Name:                    amdgcn-amd-amdhsa--gfx11-generic
```

The first agent represents the CPU, while the second agent represents the AMD GPU.

### 10. Verify GPU device permissions

Run:

```
ls -l /dev/kfd /dev/dri/renderD128
```

You should see something similar to:

```
crw-rw---- 1 root render 226, 128 Dec 11 00:19 /dev/dri/renderD128
crw-rw---- 1 root render 236,   0 Dec 11 00:19 /dev/kfd
```

These device nodes provide access to the AMD GPU compute and rendering interfaces.

Their presence, together with the correct group permissions, confirms that the GPU is accessible to our Ubuntu user.

### 11. Test HIP compilation and GPU execution

Before compiling llama.cpp, we can verify that the ROCm compiler can build and execute a simple GPU kernel.

Create a test program:

```
cat > /tmp/hiptest.cpp <<'EOF'
#include <hip/hip_runtime.h>
#include <cstdio>

__global__ void test_kernel(int *data) {
    data[0] = 12345;
}

int main() {
    int device_count = 0;
    hipError_t err = hipGetDeviceCount(&device_count);

    if (err != hipSuccess) {
        printf("GPU detection failed: %s\n", hipGetErrorString(err));
        return 1;
    }

    printf("GPU devices detected: %d\n", device_count);

    int *data = nullptr;
    err = hipMalloc(&data, sizeof(int));

    if (err != hipSuccess) {
        printf("hipMalloc failed: %s\n", hipGetErrorString(err));
        return 1;
    }

    test_kernel<<<1, 1>>>(data);

    err = hipDeviceSynchronize();
    if (err != hipSuccess) {
        printf("Kernel execution failed: %s\n", hipGetErrorString(err));
        hipFree(data);
        return 1;
    }

    int result = 0;
    hipMemcpy(&result, data, sizeof(int), hipMemcpyDeviceToHost);

    printf("GPU kernel result: %d\n", result);

    hipFree(data);
    return result == 12345 ? 0 : 1;
}
EOF
```

Compile it for the Strix Halo GPU:

```
/opt/rocm/core-10.2/bin/hipcc \
    --offload-arch=gfx1151 \
    /tmp/hiptest.cpp \
    -o /tmp/hiptest
```

Run the test:

```
/tmp/hiptest
```

Expected output:

```
GPU devices detected: 1
GPU kernel result: 12345
```

If both results appear, we have verified that the ROCm compiler can detect the GPU, allocate unified memory, execute a GPU kernel, and retrieve its result.

### 12. Monitor unified GPU memory with AMD SMI

Strix Halo uses unified memory shared between the CPU and GPU. Consequently, traditional VRAM reporting does not represent the GPU's total available memory.

ROCm 10.2 includes AMD SMI, which can report GPU-accessible GTT memory.

Check the AMD SMI version:

```
amd-smi version
```

Monitor GPU memory:

```
amd-smi monitor --gpu 0
```

For example, our system reports:

```
GPU  XCP  POWER   GPU_T   MEM_T   GFX_CLK   GFX%   MEM%   ENC%   DEC%       GTT_USAGE
  0    0   19 W   39 °C     N/A   645 MHz    0 %    N/A    N/A    N/A   20.3/ 96.0 GB
```

The `GTT_USAGE` column reports GPU-accessible unified memory usage.

In this example, 20.3 GB is being used out of 96 GB available.

### ROCm installation complete

At this point, we have:

- Ubuntu 24.04 with a supported HWE kernel.
- AMD's built-in GPU kernel driver.
- ROCm 10.2.0 development environment.
- HIP compiler targeting `gfx1151`.
- GPU detection through `rocminfo`.
- GPU device access through `/dev/kfd` and `/dev/dri/renderD128`.
- Successful HIP compilation and GPU kernel execution.
- AMD SMI monitoring of unified GPU memory.

We are now ready to configure and compile llama.cpp with the ROCm HIP backend.

# Success!

At this point, our Strix Halo machine is running Proxmox and we have an Ubuntu VM with full control of our GPU and a pool of 96GB of the unified RAM for use.

# *Sources:*

*https://www.amd.com/en/developer/resources/technical-articles/2026/gpu-passthrough-on-proxmox-ve.html*