## Please Support This Project!

I would appreciate a donation if you found it useful.

[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=53CD2WNX3698E&lc=US&item_name=TechByteTips&item_number=Synology%2dNAS%2dSeries&currency_code=USD&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHosted)

You can also support me by sending a BitCoin donation to the following address:

```
19JXFGfRUV4NedS5tBGfJhkfRrN2EQtxVo
```

# How to Serve 4 Different Models Concurrently

This guide covers building a local AI inference server using Ubuntu Server 24.04 on the AMD Strix Halo platform.

The system hosts four different LLMs using llama.cpp. Each model runs as an independent server with its own model file, context allocation, and API port.

The production configuration provides six total inference slots, allowing multiple agents to use the same model simultaneously.

Three of the four models also support multimodal input. This guide configures llama.cpp to process images and videos using the models' multimodal projector files.

## System Overview

- **Platform:** AMD Strix Halo (Ryzen AI Max+ 395)
- **GPU:** Radeon 8060S (`gfx1151`)
- **Memory:** 128 GB unified memory
- **Operating system:** Ubuntu Server 24.04
- **GPU compute:** ROCm 10.2.0
- **Inference engine:** llama.cpp
- **GPU backend:** HIP/ROCm
- **Optimization:** Flash Attention
- **Architecture:** Four independent llama.cpp server instances
- **Total concurrency:** Six inference slots
- **Multimodal support:** Images and video through `libmtmd`

ROCm 10.2.0 and the Radeon 8060S have already been installed and configured.

## Model Capabilities

The four models do not all support the same input types.

| Model | Text | Images | Video |
|---|---|---|---|
| GPT-OSS-20B | Yes | No | No |
| Qwen4-35B-A3B | Yes | Yes | Yes |
| Qwen3.8-27B | Yes | Yes | Yes |
| Inkling-2-Mini | Yes | Yes | Not documented |

The three multimodal models require separate vision projector files (`mmproj`) in addition to their language-model GGUF files.

PDF documents are not directly processed as PDF files by llama.cpp. Their text must be extracted, or their pages rendered as images, by the client before being submitted to a model.

# 1. Prepare Ubuntu

Update the system and install the required development tools, including FFmpeg for video processing.

```bash
sudo apt update -y
sudo apt upgrade -y

sudo apt install -y \
    build-essential \
    cmake \
    git \
    curl \
    wget \
    ninja-build \
    pkg-config \
    libcurl4-openssl-dev \
    libssl-dev \
    jq \
    htop \
    sysstat \
    pipx \
    ffmpeg

sudo reboot
```

## Configure GPU permissions

The account running llama.cpp needs access to the AMD GPU devices.

```bash
sudo usermod -aG render,video "$USER"
```

Log out and back in for the group changes to take effect.

Confirm that the GPU devices are available:

```bash
ls -l /dev/kfd /dev/dri/renderD128
```

Verify FFmpeg:

```bash
ffmpeg -version
ffprobe -version
```

## 2. Configure the ROCm Environment

ROCm 10.2 is installed under:

```text
/opt/rocm/core-10.2
```

Set the environment variables:

```bash
export ROCM_PATH=/opt/rocm/core-10.2
export PATH="$ROCM_PATH/bin:$ROCM_PATH/lib/llvm/bin:$PATH"
```

Verify the installation:

```bash
hipcc --version
amd-smi version
rocminfo
```

The GPU should be detected as:

```text
AMD RYZEN AI MAX+ 395 w/ Radeon 8060S
gfx1151
```

The `gfx1151` architecture identifier is used when compiling llama.cpp.

# 3. Download and Build llama.cpp

Clone the official llama.cpp repository:

```bash
cd /opt

sudo git clone https://github.com/ggml-org/llama.cpp.git

sudo chown -R "$USER":"$USER" /opt/llama.cpp

cd /opt/llama.cpp
```

## Configure the ROCm build

Configure llama.cpp with HIP support and Flash Attention enabled.

```bash
export ROCM_PATH=/opt/rocm/core-10.2
export PATH="$ROCM_PATH/bin:$ROCM_PATH/lib/llvm/bin:$PATH"

cd /opt/llama.cpp

cmake -S . -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_COMPILER="$ROCM_PATH/lib/llvm/bin/amdclang" \
    -DCMAKE_CXX_COMPILER="$ROCM_PATH/bin/amdclang++" \
    -DCMAKE_HIP_COMPILER="$ROCM_PATH/bin/amdclang++" \
    -DCMAKE_PREFIX_PATH="$ROCM_PATH" \
    -DGGML_HIP=ON \
    -DAMDGPU_TARGETS=gfx1151 \
    -DGGML_CUDA_FA=ON
```

The important build options are:

| Option | Purpose |
|---|---|
| `GGML_HIP=ON` | Enables the AMD GPU backend |
| `AMDGPU_TARGETS=gfx1151` | Compiles for the Radeon 8060S |
| `GGML_CUDA_FA=ON` | Enables Flash Attention support |
| `CMAKE_BUILD_TYPE=Release` | Builds optimized binaries |

Compile llama.cpp:

```bash
cmake --build build \
    --config Release \
    -j$(nproc) \
    --target llama-server llama-cli llama-bench llama-mtmd-cli
```

The resulting executables are located in:

```text
/opt/llama.cpp/build/bin/llama-server
/opt/llama.cpp/build/bin/llama-cli
/opt/llama.cpp/build/bin/llama-bench
/opt/llama.cpp/build/bin/llama-mtmd-cli
```

`llama-mtmd-cli` is the multimodal command-line utility used to test image and video input independently of the HTTP API.

# 4. Configure Model Storage

Create a dedicated directory for GGUF model files.

```bash
sudo mkdir -p /opt/models
sudo chown -R "$USER":"$USER" /opt/models
```

Check available storage:

```bash
df -h /opt/models
```

All four model files and their multimodal projector files will be stored in this directory.

# 5. Download the Four Models

Install the Hugging Face CLI:

```bash
pipx install huggingface_hub
```

Verify the installation:

```bash
hf --version
```

## Model 1: Qwen3.8-27B Q4_K_M

```bash
cd /opt/models

curl -L --fail --retry 5 --retry-delay 3 \
    -C - \
    -o Qwen3.8-27B-Q4_K_M.gguf \
    https://huggingface.co/ggml-org/Qwen3.8-27B-GGUF/resolve/main/Qwen3.8-27B-Q4_K_M.gguf
```

Verify the downloaded file:

```bash
sha256sum Qwen3.8-27B-Q4_K_M.gguf
```

Expected SHA256:

```text
53c76c79094c8f908c185c12a7b341454be014f18bf43f140c4589890657c8cb
```

## Model 2: GPT-OSS-20B Q4_K_M

```bash
hf download bartowski/openai_gpt-oss-20b-GGUF \
    openai_gpt-oss-20b-Q4_K_M.gguf \
    --local-dir /opt/models
```

## Model 3: Qwen4-35B-A3B IQ4_XS

```bash
hf download bartowski/Qwen4-35B-A3B-GGUF \
    Qwen4-35B-A3B-IQ4_XS.gguf \
    --local-dir /opt/models
```

## Model 4: Inkling-2-Mini Q4_K_M

```bash
hf download bartowski/Inkling-2-Mini-GGUF \
    Inkling-2-Mini-Q4_K_M.gguf \
    --local-dir /opt/models
```

# 6. Download the Multimodal Projectors

The language-model GGUF files do not contain all the components needed for image understanding.

llama.cpp uses `libmtmd` to process multimodal input. The separate projector file converts visual input into representations the language model can understand.

Download the projector files for the three supported models.

## Qwen3.8-27B

```bash
hf download ggml-org/Qwen3.8-27B-GGUF \
    mmproj-Qwen3.8-27B-Q8_0.gguf \
    --local-dir /opt/models
```

## Qwen4-35B-A3B

```bash
hf download ggml-org/Qwen4-35B-A3B-GGUF \
    mmproj-Qwen4-35B-A3B-Q8_0.gguf \
    --local-dir /opt/models
```

## Inkling-2-Mini

```bash
hf download ggml-org/Inkling-2-Mini-GGUF \
    mmproj-Inkling-2-Mini-Q8_0.gguf \
    --local-dir /opt/models
```

The Q8_0 projectors provide a good balance between size and precision.

GPT-OSS-20B does not require a projector because it does not support image input.

Verify that all model and projector files are present:

```bash
ls -lh /opt/models/
```

The directory should contain:

| File | Purpose |
|---|---|
| `openai_gpt-oss-20b-Q4_K_M.gguf` | GPT-OSS language model |
| `Qwen4-35B-A3B-IQ4_XS.gguf` | Qwen4 language model |
| `Qwen3.8-27B-Q4_K_M.gguf` | Qwen3.8 language model |
| `Inkling-2-Mini-Q4_K_M.gguf` | Inkling language model |
| `mmproj-Qwen4-35B-A3B-Q8_0.gguf` | Qwen4 vision projector |
| `mmproj-Qwen3.8-27B-Q8_0.gguf` | Qwen3.8 vision projector |
| `mmproj-Inkling-2-Mini-Q8_0.gguf` | Inkling vision projector |

# 7. Deploy the Models as Production Services

Each model will run as an independent systemd service. This allows the servers to start automatically when Ubuntu boots and restart after failures.

All four servers listen on `0.0.0.0` so that a separate machine running Claude Code Router (CCR) can access them over the network.

**Network security:** Restrict access to ports 8001–8004 to trusted machines using the Ubuntu firewall or network firewall. Do not expose these API ports directly to the internet.

## 7.1 Production Configuration

The following settings reflect the final tested configuration:

| Service | Model | Total Context | Slots | Context per Slot | Port |
|---|---|---:|---:|---:|---:|
| `llama-gpt-oss` | GPT-OSS-20B | 65,536 | 2 | 32,768 | 8001 |
| `llama-qwen4` | Qwen4-35B-A3B | 262,144 | 2 | 131,072 | 8002 |
| `llama-qwen38` | Qwen3.8-27B | 131,072 | 1 | 131,072 | 8003 |
| `llama-inkling` | Inkling-2-Mini | 131,072 | 1 | 131,072 | 8004 |

The `-np` parameter controls the number of parallel inference slots. The total context specified by `-c` is divided among those slots.

This configuration provides six inference slots across four models.

**Multimodal resource consideration:** Loading a projector adds memory usage. Processing images and videos also requires additional memory for visual tokens and intermediate computations. The existing six-slot configuration is retained, but multimodal workloads must be validated against available unified memory before increasing concurrency.

## 7.2 Create the systemd Services

Create four service files under:

```text
sudo nano /etc/systemd/system/llama-gpt-oss.service
sudo nano /etc/systemd/system/llama-inkling.service
sudo nano /etc/systemd/system/llama-qwen4.service
sudo nano /etc/systemd/system/llama-qwen38.service
```

Use this common service configuration, replacing the description and `ExecStart` with the corresponding values below:

```ini
[Unit]
Description=llama.cpp <model> Server
After=network.target

[Service]
Type=simple
User=<username>
Group=<username>
SupplementaryGroups=video render
WorkingDirectory=/opt/llama.cpp
Environment="ROCM_PATH=/opt/rocm/core-10.2"
Environment="PATH=/opt/rocm/core-10.2/bin:/opt/rocm/core-10.2/lib/llvm/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin"
ExecStart=<model command>
Restart=on-failure
RestartSec=5
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

Use these exact `ExecStart` commands:

**GPT-OSS-20B — Port 8001**

```bash
/opt/llama.cpp/build/bin/llama-server -m /opt/models/openai_gpt-oss-20b-Q4_K_M.gguf --alias 'ai-server\gpt-oss-20b' -ngl 999 -c 65536 -np 2 -fa on --host 0.0.0.0 --port 8001
```

**Qwen4-35B-A3B — Port 8002**

```bash
/opt/llama.cpp/build/bin/llama-server -m /opt/models/Qwen4-35B-A3B-IQ4_XS.gguf --mmproj /opt/models/mmproj-Qwen4-35B-A3B-Q8_0.gguf --alias 'ai-server\qwen-4-35b-a3b' -ngl 999 -c 262144 -np 2 -fa on --host 0.0.0.0 --port 8002
```

**Qwen3.8-27B — Port 8003**

```bash
/opt/llama.cpp/build/bin/llama-server -m /opt/models/Qwen3.8-27B-Q4_K_M.gguf --mmproj /opt/models/mmproj-Qwen3.8-27B-Q8_0.gguf --alias 'ai-server\qwen-3.8-27b' -ngl 999 -c 131072 -np 1 -fa on --host 0.0.0.0 --port 8003
```

**Inkling-2-Mini — Port 8004**

```bash
/opt/llama.cpp/build/bin/llama-server -m /opt/models/Inkling-2-Mini-Q4_K_M.gguf --mmproj /opt/models/mmproj-Inkling-2-Mini-Q8_0.gguf --alias 'ai-server\inkling-2-mini' -ngl 999 -c 131072 -np 1 -fa on --host 0.0.0.0 --port 8004
```

The `--mmproj` argument enables the multimodal projector. It is not required for GPT-OSS.

## 7.3 Configure Sequential Startup

The system has limited memory headroom when all four models are loaded. Configure systemd to start the models in sequence rather than attempting to load them simultaneously.

Create a readiness script:

```bash
sudo tee /usr/local/bin/wait-for-llama-health > /dev/null <<'EOF'
#!/bin/bash

PORT="$1"
URL="http://127.0.0.1:${PORT}/health"

for ((i=1; i<=300; i++)); do
    if /usr/bin/curl -fsS --max-time 2 "$URL" 2>/dev/null | grep -q '"status":"ok"'; then
        echo "llama.cpp API on port ${PORT} is healthy."
        exit 0
    fi
    sleep 1
done

echo "ERROR: llama.cpp API on port ${PORT} did not become healthy within 300 seconds." >&2
exit 1
EOF

sudo chmod 755 /usr/local/bin/wait-for-llama-health
```

Create the systemd drop-in directories:

```bash
sudo mkdir -p /etc/systemd/system/llama-qwen4.service.d
sudo mkdir -p /etc/systemd/system/llama-qwen38.service.d
sudo mkdir -p /etc/systemd/system/llama-inkling.service.d
```

Configure the startup dependencies.

**Qwen4 waits for GPT-OSS:**

```ini
[Unit]
Requires=llama-gpt-oss.service
After=llama-gpt-oss.service

[Service]
ExecStartPre=/usr/local/bin/wait-for-llama-health 8001
TimeoutStartSec=360
```

Save as:

```text
/etc/systemd/system/llama-qwen4.service.d/startup-order.conf
```

**Qwen3.8 waits for Qwen4:**

```ini
[Unit]
Requires=llama-qwen4.service
After=llama-qwen4.service

[Service]
ExecStartPre=/usr/local/bin/wait-for-llama-health 8002
TimeoutStartSec=360
```

Save as:

```text
/etc/systemd/system/llama-qwen38.service.d/startup-order.conf
```

**Inkling waits for Qwen3.8:**

```ini
[Unit]
Requires=llama-qwen38.service
After=llama-qwen38.service

[Service]
ExecStartPre=/usr/local/bin/wait-for-llama-health 8003
TimeoutStartSec=360
```

Save as:

```text
/etc/systemd/system/llama-inkling.service.d/startup-order.conf
```

Each dependent service waits until the preceding model's API reports healthy before starting its own model.

Reload systemd:

```bash
sudo systemctl daemon-reload
```

## 7.4 Enable Automatic Startup

Enable all four services:

```bash
sudo systemctl enable \
    llama-gpt-oss \
    llama-qwen4 \
    llama-qwen38 \
    llama-inkling
```

Start the services:

```bash
sudo systemctl start llama-gpt-oss
sudo systemctl start llama-qwen4
sudo systemctl start llama-qwen38
sudo systemctl start llama-inkling
```

The dependency configuration ensures that the models load in sequence.

# 8. Verify the Deployment

Check that all four services are active:

```bash
systemctl is-active \
    llama-gpt-oss \
    llama-qwen4 \
    llama-qwen38 \
    llama-inkling
```

Check the API health endpoints:

```bash
for port in 8001 8002 8003 8004; do
    printf "Port %s: " "$port"
    curl -s --max-time 5 "http://127.0.0.1:$port/health"
    echo
done
```

Each endpoint should return:

```json
{"status":"ok"}
```

Check GPU memory:

```bash
amd-smi monitor --gpu 0
```

Check system memory:

```bash
free -h
```

The API endpoints are accessible from the CCR machine using:

```text
http://INFERENCE_SERVER_LAN_IP:8001/v1
http://INFERENCE_SERVER_LAN_IP:8002/v1
http://INFERENCE_SERVER_LAN_IP:8003/v1
http://INFERENCE_SERVER_LAN_IP:8004/v1
```

Replace `INFERENCE_SERVER_LAN_IP` with the Ubuntu server's actual LAN IP address.

# 9. Test Multimodal Inference

Before connecting the models to Claude Code, verify that llama.cpp can load the projectors and process visual input independently.

These tests use `llama-mtmd-cli`, which provides a direct way to test multimodal inference without relying on an API client.

## 9.1 Test Image Understanding

Use a known image file on the inference server.

**Qwen4:**

```bash
/opt/llama.cpp/build/bin/llama-mtmd-cli \
    -m /opt/models/Qwen4-35B-A3B-IQ4_XS.gguf \
    --mmproj /opt/models/mmproj-Qwen4-35B-A3B-Q8_0.gguf \
    -ngl 999 \
    -c 8192 \
    -n 256 \
    --image /path/to/test-image.jpg \
    -p "Describe this image in detail."
```

**Qwen3.8:**

```bash
/opt/llama.cpp/build/bin/llama-mtmd-cli \
    -m /opt/models/Qwen3.8-27B-Q4_K_M.gguf \
    --mmproj /opt/models/mmproj-Qwen3.8-27B-Q8_0.gguf \
    -ngl 999 \
    -c 8192 \
    -n 256 \
    --image /path/to/test-image.jpg \
    -p "Describe this image in detail."
```

**Inkling:**

```bash
/opt/llama.cpp/build/bin/llama-mtmd-cli \
    -m /opt/models/Inkling-2-Mini-Q4_K_M.gguf \
    --mmproj /opt/models/mmproj-Inkling-2-Mini-Q8_0.gguf \
    -ngl 999 \
    -c 8192 \
    -n 256 \
    --jinja \
    --image /path/to/test-image.jpg \
    -p "Describe this image in detail."
```

Each model should load its language model and projector, process the image, and return a description.

## 9.2 Test Video Understanding

Qwen4 and Qwen3.8 support video understanding. llama.cpp uses FFmpeg to decode video and extract frames.

Test Qwen4:

```bash
/opt/llama.cpp/build/bin/llama-mtmd-cli \
    -m /opt/models/Qwen4-35B-A3B-IQ4_XS.gguf \
    --mmproj /opt/models/mmproj-Qwen4-35B-A3B-Q8_0.gguf \
    -ngl 999 \
    -c 16384 \
    -n 512 \
    --video /path/to/test-video.mp4 \
    -p "Describe the events in this video in chronological order."
```

Test Qwen3.8:

```bash
/opt/llama.cpp/build/bin/llama-mtmd-cli \
    -m /opt/models/Qwen3.8-27B-Q4_K_M.gguf \
    --mmproj /opt/models/mmproj-Qwen3.8-27B-Q8_0.gguf \
    -ngl 999 \
    -c 16384 \
    -n 512 \
    --video /path/to/test-video.mp4 \
    -p "Describe the events in this video in chronological order."
```

Video processing can consume substantial context because frames are converted into visual tokens. The amount of video detail depends on the sampling rate and available context.

The server also provides video sampling options such as `--video-fps` and `--video-timestamp-interval`.

Inkling is not included in the video test because video input is not documented for the selected model.

## 9.3 PDF Handling

PDF files are not a native llama.cpp multimodal input format.

To analyze a PDF, the client must first:

1. Extract the document's text and send it to the model; or
2. Render relevant pages as images and send those images to a vision-enabled model.

Text-based PDFs can generally be handled through text extraction. Scanned documents, diagrams, and image-heavy pages require OCR or image rendering.

This processing is separate from the llama.cpp inference server. The server provides the model's image-understanding capability, while the client handles PDF extraction and conversion.

## 9.4 Validate the API Client

Once direct multimodal inference works, test the same capabilities through the actual client.

For Claude Code, verify that:

- Image attachments reach a vision-enabled model.
- The model receives the image rather than only its filename or text description.
- PDF text can be extracted and supplied to the model.
- PDF pages can be rendered and supplied as images when necessary.
- Video frames can be extracted and supplied through a compatible workflow.

A successful `llama-mtmd-cli` test proves that llama.cpp can load and run the model's multimodal components. It does not, by itself, prove that every API client forwards every media type correctly.

# 10. Model Testing and Evaluation Summary

Before finalizing the production configuration, each model was evaluated using llama.cpp and its OpenAI-compatible API.

Testing focused on the following areas:

- **Model loading and GPU inference:** Confirmed that each GGUF model loaded and ran using the ROCm backend.
- **Performance:** Measured prompt-processing and text-generation throughput.
- **API compatibility:** Tested chat completion requests and API responses.
- **Context handling:** Used long prompts containing unique verification markers to check retrieval at different context lengths.
- **Concurrency:** Submitted simultaneous requests to determine whether multiple inference slots worked correctly.
- **Agent capabilities:** Evaluated tool calling, structured output, troubleshooting, instruction following, and operational reliability where applicable.
- **Image understanding:** Verify that each multimodal projector loads and that the model can interpret image content.
- **Video understanding:** Verify video decoding and frame interpretation using Qwen4 and Qwen3.8.
- **Client integration:** Verify that Claude Code forwards supported visual inputs correctly.

### Results by Model

| Model | Evaluation Highlights | Production Configuration |
|---|---|---|
| GPT-OSS-20B | Strong tool calling, structured output, retrieval, and troubleshooting. Some inconsistency with technical commands and infrastructure assumptions. Text-only. | 2 slots, 32K each |
| Qwen4-35B-A3B | Successful API and long-context retrieval at 128K and 256K. Two simultaneous requests passed. Image/video support configured through mmproj. | 2 slots, 128K each |
| Qwen3.8-27B | Strong prompt processing and long-context retrieval. Four simultaneous requests passed in a separate 32K test. Image/video support configured through mmproj. | 1 slot, 128K |
| Inkling-2-Mini | Successful GPU inference, API requests, and long-context retrieval. Image support configured through mmproj. | 1 slot, 128K |

### Evaluation Conclusions

- **GPT-OSS-20B:** A capable agent-oriented model with useful tool-calling and troubleshooting abilities. Technical commands and system-changing recommendations should still be validated.
- **Qwen4-35B-A3B:** Demonstrated strong long-context handling and successfully served two simultaneous requests. Selected for the Sonnet tier.
- **Qwen3.8-27B:** Demonstrated strong prompt processing and retrieval capabilities. Selected for the Opus tier with a 128K production context.
- **Inkling-2-Mini:** Successfully demonstrated reliable inference and retrieval at the tested context length. Selected for the Fable tier.

Multimodal tests must be completed separately before marking image and video support as validated.

The production configuration was selected by balancing context capacity, inference performance, concurrency, and available unified memory.

# Success!

The Ubuntu inference server now runs four independent llama.cpp services using the AMD Strix Halo platform.

The final deployment provides six inference slots across four models, with network-accessible OpenAI-compatible APIs ready for integration with Claude Code.

Three models have multimodal projector support configured for image input. Qwen4 and Qwen3.8 also support video input through llama.cpp's multimodal processing system.

PDF processing remains a client-side responsibility, using text extraction or page rendering before submitting content to the model.

## Sources

- [llama.cpp — Official GitHub Repository](https://github.com/ggml-org/llama.cpp)
- [llama.cpp — Multimodal Documentation](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md)
- [llama.cpp — Server Documentation](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)
- [Qwen3.8-27B GGUF and Vision Projector](https://huggingface.co/ggml-org/Qwen3.8-27B-GGUF)
- [Qwen4-35B-A3B GGUF and Vision Projector](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF)
- [Inkling-2-Mini GGUF](https://huggingface.co/InterpreticAI/Inkling-2-Mini-GGUF)
- [Inkling-2-Mini Vision Projector](https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF)