# Claude Code + Claude Code Router with Two Remote Qwen Models

This guide configures a three-machine Windows environment:

- **Machine 1 — Agent workstation:** Claude Code and Claude Code Router (CCR).
- **Machine 2 — Fast inference server:** Qwen 3.5-4B, used for the Claude Code **Haiku** tier.
- **Machine 3 — Main inference server:** Qwen 3.6-35B-A3B, used for the Claude Code **Sonnet** tier.

The two inference machines expose OpenAI-compatible HTTP APIs on the local network. CCR runs on Machine 1 and sends requests to the appropriate inference server.

> **Scope:** This guide uses Windows 10/11 and `llama.cpp` for the inference servers, following the approach in the original guides. It uses the current CCR desktop application's provider and Agent Config interfaces rather than the older installer/profile workflow. Menu names can change between CCR releases.

> **Important model-file note:** This guide assumes you already have working GGUF files for both models, or can obtain the exact GGUF builds you intend to run. The precise repository, filename, quantization, context length, and hardware requirements depend on the files you have. Do not copy a model filename from this guide unless it matches your downloaded file.

---

## 1. Architecture

```text
                         MACHINE 1
                 Windows 10/11 workstation
       +---------------------------------------------+
       |                                             |
       |  Claude Code                                |
       |       |                                     |
       |       v                                     |
       |  Claude Code Router                         |
       |       |                                     |
       |       +------------------+                  |
       |                          |                  |
       +--------------------------|------------------+
                                  |
                      Local network (LAN)
                         HTTP / OpenAI API
                       /                  \
                      /                    \
           MACHINE 2                      MACHINE 3
       Qwen 3.5-4B server             Qwen 3.6-35B-A3B server
       llama.cpp                      llama.cpp
       TCP port 8002                  TCP port 8002
       Haiku tier                     Sonnet tier
```

### Model assignments

| Claude Code role | Model | Host |
|---|---|---|
| Default / main model | Qwen 3.6-35B-A3B | Machine 3 |
| Sonnet | Qwen 3.6-35B-A3B | Machine 3 |
| Haiku | Qwen 3.5-4B | Machine 2 |
| Opus | Not configured | — |
| Fable | Not configured | — |

The default model is set to the 35B-A3B model so ordinary Claude Code requests use the stronger model. The Haiku tier is explicitly assigned to the 4B model.

Opus and Fable are intentionally left unassigned. This guide does not configure an Anthropic-hosted fallback. Do not select or invoke those tiers unless you later decide to configure them.

### Example network addressing

Use static addresses or DHCP reservations so the inference-server addresses do not change.

| Machine | Example address | Service |
|---|---:|---|
| Machine 1 — Workstation | `192.168.1.10` | CCR gateway |
| Machine 2 — Qwen 4B | `192.168.1.20` | llama.cpp on `8002` |
| Machine 3 — Qwen 35B-A3B | `192.168.1.30` | llama.cpp on `8002` |

Replace these example addresses with your actual LAN addresses throughout the guide.

### Network and security considerations

- All three machines must be able to communicate over your private LAN.
- Do not expose either inference server directly to the public internet.
- Do not configure router port forwarding for port `8002`.
- Use an API key on each llama.cpp server.
- Restrict the Windows Firewall rule for each inference server to the workstation's IP address.
- CCR's gateway should remain bound to the workstation's loopback interface unless you have a specific reason to expose it to other devices.

---

## 2. Prerequisites

### Machine 1 — Agent workstation

- Windows 10 or Windows 11, 64-bit.
- Internet access for installing Claude Code and CCR.
- Git for Windows recommended for Claude Code's Bash-based tooling: <https://git-scm.com/download/win>
- A stable LAN connection to both inference servers.

### Machines 2 and 3 — Inference servers

Each inference machine needs:

- Windows 10 or Windows 11, 64-bit.
- A GPU/CPU configuration capable of running its assigned model.
- Sufficient system RAM and VRAM for the model, quantization, context, and KV cache.
- Current GPU drivers appropriate for the `llama.cpp` build.
- `llama.cpp` with `llama-server.exe`.
- The model's GGUF file(s).

**Do not assume the same context size will work on both machines.** Start with a context size that fits the available memory and increase it only after testing. The 35B-A3B model has 35 billion total parameters even though it activates only a subset per token; quantization and runtime memory still matter.

### Information to collect before proceeding

Record the following values:

| Setting | Machine 2 — 4B | Machine 3 — 35B-A3B |
|---|---|---|
| LAN IP | `192.168.1.20` | `192.168.1.30` |
| Model file | `C:\llama-server\models\<4B-model>.gguf` | `C:\llama-server\models\<35B-model>.gguf` |
| Model alias | `Qwen3.6-4B` | `Qwen3.6-35B-A3B` |
| API port | `8002` | `8002` |
| API key | Set your own unique key | Set your own unique key |
| Context size | Choose for hardware | Choose for hardware |

Use different API keys for the two inference servers. The examples below use obvious placeholders; replace them with long, random values and do not publish them.

---

## 3. Install Claude Code on Machine 1 (Workstation)

Perform this section on the workstation machine.

Open PowerShell and run the official native installer:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Close and reopen PowerShell, then verify:

```powershell
claude --version
```

If Windows cannot find `claude`, it is not in the system path and you need to add it by doing the following:

1. Press the start button
2. Type 'environment' and click on the icon that says: `Edit the system environment variables`.
3. Click the `Environment Variables...` button at the bottom right.
4. Select the `Path` option in the `System variables` section (bottom) and then click the `Edit...` button.
5. Double click in the first empty space and enter:

    ```
    C:\User\<username>\.local\bin
    ```

6. Click the `OK` button.
7. Click the `OK` button.
8. Click the `OK` button.
9. Close and reopen PowerShell, then verify:

    ```powershell
    claude --version
    ```

You do not need to configure Claude Code to talk directly to either Qwen machine. CCR will be the single gateway between Claude Code and the inference servers.

---

## 4. Install Claude Code Router on Machine 1 (Workstation)

### 4.1 Download the desktop application

Open the official CCR GitHub repository:

<https://github.com/musistudio/claude-code-router>

Use the latest Windows desktop release linked from the repository. Download and run the Windows installer.

The CCR desktop application is recommended for this guide because it provides the Providers, Server, Agent Config, Routing, and Logs interfaces in one place.

### 4.2 Start CCR

Launch Claude Code Router.

The default local model gateway is:

```text
http://127.0.0.1:3456
```

The gateway runs on Machine 1. It does not need to be installed on Machines 2 or 3.

Open the **Server** section and start the gateway if it is not already running.

Keep the gateway bound to `127.0.0.1` for this setup. Claude Code is running on the same workstation, so it does not need the gateway exposed to the LAN.

---

## 5. Add the Qwen 3.5-4B provider to CCR

We will add the 4B model as its own provider.

In CCR, open:

**Providers → Add Provider**

Choose **Other / custom API endpoint** (the wording may vary slightly by version).

Configure the provider:

| Setting | Value |
|---|---|
| Name | `Haiku` |
| API endpoint | `http://192.168.1.20:8002/v1` |
| API key | local |
| Protocol | `OpenAI Chat` |

Replace `192.168.1.20` with Machine 2's actual address.

If CCR detects the model automatically, select the model whose ID matches the server's returned model ID. If it does not discover it, add a custom model using the exact ID returned by:

```powershell
Invoke-RestMethod -Uri "http://192.168.1.20:8002/v1/models" -Headers @{
    Authorization = "Bearer local"
}
```

For this guide, the intended model ID is:

```text
Qwen3.6-4B
```

Use the actual ID returned by your server if it differs.

### Provider options

- Select **OpenAI Chat** as the protocol.
- Set the model context window to the value you actually configured and tested on Machine 2 (131072), if CCR exposes a context-window field.
- Set pricing values for this self-hosted provider, if CCR displays pricing fields.  We are replicating Anthropic's Haiku prices to validate how much we save.

  | Field | Value |
  |---|---|
  | Input (1M tokens/$) | `0.5` |
  | Output (1M tokens/$) | `2.5` |
  | Cache read (1M tokens/$) | `0.05` |
  | Cache write 5m (1M tokens/$) | `0.625` |
  | Cache write 1h (1M tokens/$) | `1` |
- Reasoning Level: `Low` or `Medium`
- Fast Mode: `Unchecked`
- Web Search: `Unchecked`
- Image: `Unchecked` (Do not enable image/vision support for this initial text-only setup.)
- Do not add a fallback provider.

Use **Check Connection** and test only the 4B model. The connection check should succeed.

Save the provider.

---

## 6. Add the Qwen 3.6-35B-A3B provider to CCR

Open:

**Providers → Add Provider**

Choose **Other / custom API endpoint** again.

Configure:

| Setting | Value |
|---|---|
| Name | `Sonnet` |
| API endpoint | `http://192.168.1.30:8002/v1` |
| API key | local |
| Protocol | `OpenAI Chat` |

Replace `192.168.1.30` with Machine 3's actual address.

Select the model discovered by CCR. If discovery does not work, add a custom model with the exact ID returned by:

```powershell
Invoke-RestMethod -Uri "http://192.168.1.30:8002/v1/models" -Headers @{
    Authorization = "Bearer local"
}
```

For this guide, the intended model ID is:

```text
Qwen3.6-35B-A3B
```

Use the actual ID returned by your server if it differs.

### Provider options

- Select **OpenAI Chat**.
- Set the context window to the value configured and tested on Machine 3 (262144), if CCR exposes a context-window field.
- Set pricing values for this self-hosted provider, if CCR displays pricing fields.  We are replicating Anthropic's Sonnet prices to validate how much we save.

  | Field | Value |
  |---|---|
  | Input (1M tokens/$) | `0.5` |
  | Output (1M tokens/$) | `2.5` |
  | Cache read (1M tokens/$) | `0.05` |
  | Cache write 5m (1M tokens/$) | `0.625` |
  | Cache write 1h (1M tokens/$) | `1` |
- Reasoning Level: `Medium` or `High`
- Fast Mode: `Unchecked`
- Web Search: `Unchecked`
- Image: `Unchecked` (Do not enable image/vision support for this initial text-only setup.)
- Do not add a fallback provider.

Use **Check Connection** and test only the 35B-A3B model. Save the provider after the check succeeds.

At this point, CCR should have two independent providers:

| CCR provider | API endpoint | Model |
|---|---|---|
| `Haiku` | `http://192.168.1.20:8002/v1` | `Qwen3.6-4B` |
| `Sonnet` | `http://192.168.1.30:8002/v1` | `Qwen3.6-35B-A3B` |

The provider/model selector will generally display models in this form:

```text
Haiku/Qwen3.6-4B-Q4_K_M.gguf
Sonnet/Qwen3.6-35B-A3B-Q4_K_M.gguf
```

Use the exact provider/model entries shown by your CCR installation.

---

## 7. Configure the Claude Code profile and model tiers

This is the most important configuration step.

In CCR, open:

**Agent Config → Add Profile**

Choose **Claude Code**.

Configure the profile as follows:

| Setting | Value |
|---|---|
| Agent | Claude Code |
| Config name | `Claude` |
| Enabled | On |
| Effect scope | `Only opened from CCR` |
| Entry mode | `CLI only` |
| Default Model | `Sonnet/Qwen3.6-35B-A3B-Q4_K_M.gguf` |
| Sonnet model | `Sonnet/Qwen3.6-35B-A3B-Q4_K_M.gguf` |
| Haiku model | `Haiku/Qwen3.6-4B-Q4_K_M.gguf` |
| Opus model | Leave empty |
| Fable model | Leave empty |

**Important:** The provider/model values above are examples based on the provider names and aliases used in this guide. Select the exact entries displayed by your CCR installation.

### Why configure both Model and Sonnet?

The profile's **Default Model** field establishes the default model for the profile. The **Sonnet model** field explicitly assigns the Sonnet tier to the 35B-A3B server.

The **Haiku model** field assigns the small/fast tier to the 4B server.

Opus and Fable remain unassigned because they are not part of this setup.

### Advanced settings

For the first run:

- Leave environment-variable overrides empty.
- Leave other advanced settings at their defaults.
- Do not configure external or hosted fallback providers.
- Keep the effect scope set to **Only opened from CCR**.

Save the profile.

CCR's Agent Config interface supports a default model plus separate Fable, Opus, Sonnet, and Haiku model assignments. This is why we can route the two tiers independently without maintaining a custom launcher script containing model environment variables.

---

## 8. Create a custom Claude Code launcher script

1. Open the folder where Claude Code is usually found:

   ```
   C:\Users\<user>\.local\bin
   ```

   If it is not found there, find out where it is by running:

   ```
   where.exe claude.exe
   ```

2. In there, create a file named `myclaude.cmd` with the following contents:

   **NOTE: Make sure to change <user> to the appropriate user value.  Also check that all of the files referenced in the script are in the appropriate folders or change the paths.**

    ```
    @echo off
    setlocal

    rem ============================================================
    rem Claude Code + Claude Code Router + Remote Qwen Models
    rem ============================================================

    rem CCR gateway authentication
    set "CCR_TOKEN_FILE=%APPDATA%\claude-code-router\bin\ccr-claude-code-wif-token-default-claude-code.txt"

    if not exist "%CCR_TOKEN_FILE%" (
        echo ERROR: CCR credential file was not found:
        echo %CCR_TOKEN_FILE%
        exit /b 1
    )

    set /p ANTHROPIC_API_KEY=<"%CCR_TOKEN_FILE%"

    if not defined ANTHROPIC_API_KEY (
        echo ERROR: CCR credential file is empty.
        exit /b 1
    )

    rem ------------------------------------------------------------
    rem CCR Gateway
    rem ------------------------------------------------------------

    set "ANTHROPIC_BASE_URL=http://127.0.0.1:3456"
    set "ANTHROPIC_AUTH_TOKEN="

    rem ------------------------------------------------------------
    rem Model selection
    rem ------------------------------------------------------------

    rem Default model: Qwen 3.6 35B-A3B
    set "ANTHROPIC_MODEL=Sonnet/REPLACE_WITH_35B_MODEL_ID"

    rem Sonnet: Qwen 3.6 35B-A3B
    set "ANTHROPIC_DEFAULT_SONNET_MODEL=Sonnet/REPLACE_WITH_35B_MODEL_ID"

    rem Haiku: Qwen 3.5 4B
    set "ANTHROPIC_DEFAULT_HAIKU_MODEL=Haiku/REPLACE_WITH_4B_MODEL_ID"

    rem ------------------------------------------------------------
    rem Model discovery
    rem ------------------------------------------------------------

    set "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1"

    rem ------------------------------------------------------------
    rem Launch Claude Code
    rem ------------------------------------------------------------

    echo.
    echo Starting Claude Code through CCR...
    echo Default: Qwen 3.6 35B-A3B
    echo Sonnet:  Qwen 3.6 35B-A3B
    echo Haiku:   Qwen 3.5 4B
    echo.

    "%USERPROFILE%\.local\bin\claude.exe" %*

    set "CLAUDE_EXIT_CODE=%ERRORLEVEL%"
    endlocal & exit /b %CLAUDE_EXIT_CODE%
    ```

   *NOTE: If Claude Code Router didn't create a .txt file like this one:*

   ```
   C:\Users\\<user\>\AppData\Roaming\claude-code-router\bin\ccr-claude-code-wif-token-default-claude-code.txt
   ```

   Create the .txt file and add the API Key from API KEYS in the Claude Code Router interface. You can create a new key for it.

### 8.1 Start Claude Code

To start Claude Code, we use the launcher script that we created previously.

1. Open a new PowerShell window and run:

   ```
   myclaude
   ```

---

## 9. Verify model routing

We want to verify that requests reach the correct inference machine.

### 9.1 Verify the default / Sonnet model

In Claude Code, ask a question that requires a normal main-agent response, such as:

```text
Explain the purpose of the files in this project and identify the main entry point. Do not modify anything.
```

Open CCR's **Logs** or **Request logs** page.

Confirm that the request was routed to:

```text
Sonnet / Qwen3.6-35B-A3B
```

Also look at Machine 3's llama.cpp console. You should see the request arriving there.

### 9.2 Verify the Haiku model

The Haiku tier is commonly used for smaller/fast subagent or helper work. To test it, use a Claude Code operation that actually invokes a Haiku-tier request or subagent, if the current Claude Code version and task trigger one.

Then inspect CCR's request logs.

Confirm that the request was routed to:

```text
Haiku / Qwen3.6-4B
```

Check Machine 2's llama.cpp console for the incoming request.

**Do not assume every short response uses Haiku.** The main conversation normally uses the default/main model. The Haiku assignment is used when Claude Code requests that tier.

### 9.3 Confirm that no hosted fallback is configured

In CCR:

- Review the provider list.
- Confirm that only the two local Qwen providers are configured for this profile.
- Review Routing and remove any fallback route that points to a hosted provider.
- Confirm that the Agent Config profile has only the two intended tier assignments.
- Leave Opus and Fable empty.

If a request asks for an unconfigured model tier, the desired behavior is for it to fail rather than silently use a hosted model. Test this carefully if you later change the routing configuration.

---

## 10. Troubleshooting

### CCR cannot connect to an inference server

On Machine 1:

```powershell
Test-NetConnection 192.168.1.20 -Port 8002
Test-NetConnection 192.168.1.30 -Port 8002
```

If `TcpTestSucceeded` is false:

- Confirm the inference server is running.
- Confirm its `--host` setting is `0.0.0.0`.
- Confirm the IP address is correct.
- Confirm the Windows network profile is Private.
- Confirm the inbound firewall rule allows Machine 1's IP address.
- Confirm that no other service is using port `8002`.

### The model appears in `/v1/models`, but CCR's connection check fails

Check:

- The API key matches the key configured on that inference server.
- The endpoint ends with `/v1`.
- The selected protocol is **OpenAI Chat**.
- The model ID in CCR exactly matches the ID returned by `/v1/models`.
- The server can complete a direct `/v1/chat/completions` request from Machine 1.

### The request reaches the wrong model

Check:

- The Claude Code profile you launched is the correct one.
- The profile is enabled.
- The default Model field points to the 35B-A3B provider.
- Sonnet points to the 35B-A3B provider.
- Haiku points to the 4B provider.
- No Routing rule is rewriting the selected model.
- The request log's resolved provider/model matches the intended route.

### Claude Code asks you to sign in to Anthropic

Make sure you launched Claude Code through the CCR profile. A directly launched Claude Code instance may not inherit the CCR profile when the effect scope is `Only opened from CCR`.

Do not add Anthropic credentials as a workaround if your goal is to keep inference local.

### The model loads but runs out of memory

Reduce the context size in the relevant launch script. The KV cache can consume substantial memory, especially at large context sizes. Also consider a smaller quantization or more CPU offload if your hardware supports it.

Restart the inference server after changing its launcher.

### Tool calls do not work reliably

A model successfully answering a simple chat prompt does not prove that it can reliably use Claude Code tools. Test it with low-risk tasks first:

1. Read a file.
2. List files in a project.
3. Search for a string.
4. Ask it to make a small edit.
5. Ask it to run a harmless command.

If tool calls fail, verify the model's chat template and llama.cpp compatibility, then check CCR's request logs and the inference-server console.

### Image input is not working

This guide intentionally configures text-only inference. Image support requires a compatible model build, any required multimodal projector, a working llama.cpp multimodal path, and compatible forwarding through CCR. Do not enable the Image option in CCR until the complete image path has been independently tested.

---

Enjoy your local multi-machine Claude Code setup!