You can use WSL or Docker to run Petals on Windows. In this guide, we will show how to set up Petals on WSL (Windows Subsystem for Linux).

## Requirements

Most of these are met if you have Windows 10/11 with a fresh WSL 2 installation, we're listing them just in case:

- NVIDIA GPU (Pascal micro-architecture or newer) with driver version >= 495 installed.
- Windows Subsystem for Linux (WSL) [installed](https://learn.microsoft.com/en-us/windows/wsl/install)/[upgraded](https://learn.microsoft.com/en-us/windows/wsl/install#upgrade-version-from-wsl-1-to-wsl-2) to version 2.

## Tutorial

1. This tutorial works on Windows 10-11 and NVIDIA GPUs with driver version >= 495 (this requirement is usually met for fresh installations).

   If you have an AMD GPU, please proceed until you have errors, then upgrade to a patched version of Petals mentioned in the [AMD GPU](https://github.com/bigscience-workshop/petals/wiki/Running-on-AMD-GPU) tutorial.

1. On Windows admin console, install WSL 2:

    ```cmd
    wsl --install
    ```

    If you previously had WSL 1, please upgrade as explained [here](https://learn.microsoft.com/en-us/windows/wsl/install)/[upgraded](https://learn.microsoft.com/en-us/windows/wsl/install#upgrade-version-from-wsl-1-to-wsl-2).

2. Open WSL, check that GPUs are available:

    ```bash
    nvidia-smi
    ```

3. In WSL, install basic Python stuff:

    ```bash
    sudo apt update
    sudo apt install python3-pip python-is-python3
    ```

4. Then, install Petals:

    ```bash
    python -m pip install git+https://github.com/bigscience-workshop/petals
    ```

5. Run the Petals server:

    ```bash
    python -m petals.cli.run_server stabilityai/StableBeluga2 --torch_dtype float16
    ```

    This will host a part of [Stable Beluga 2](https://huggingface.co/stabilityai/StableBeluga2) on your machine. You can also host `meta-llama/Llama-2-70b-hf`, `meta-llama/Llama-2-70b-chat-hf`, repos with LLaMA-65B, `bigscience/bloom`, `bigscience/bloomz`, and other compatible models from 🤗 [Model Hub](https://huggingface.co/models), or [add support](https://github.com/bigscience-workshop/petals/wiki/Run-a-custom-model-with-Petals) for new model architectures.

    ❓ **Got an error?** Check out the ["Troubleshooting"](https://github.com/bigscience-workshop/petals/wiki/Troubleshooting) page. Most errors are covered there and are easy to fix, including:

    - `hivemind.dht.protocol.ValidationError: local time must be within 3 seconds  of others`
    - `Killed`
    - `torch.cuda.OutOfMemoryError: CUDA out of memory`
    - If your error is not covered there, let us know in [Discord](https://discord.gg/X7DgtxgMhc) and we'll help!

    🦙 **Want to host LLaMA 2?** Request access to its weights at the ♾️ [Meta AI website](https://ai.meta.com/resources/models-and-libraries/llama-downloads/) and 🤗 [Model Hub](https://huggingface.co/meta-llama/Llama-2-70b-hf), generate an 🔑 [access token](https://huggingface.co/settings/tokens), then use this command:

    ```bash
    python -m petals.cli.run_server meta-llama/Llama-2-70b-chat-hf --token YOUR_TOKEN_HERE
    ```

    💪 **Want to share multiple GPUs?** In this case, you'd need to run a separate Petals server for each GPU. Open a separate WSL console for each GPU, then run this in the first console:

    ```bash
    CUDA_VISIBLE_DEVICES=0 python -m petals.cli.run_server stabilityai/StableBeluga2 --torch_dtype float16
    ```

    Do the same for each console, replacing `CUDA_VISIBLE_DEVICES=0` with `CUDA_VISIBLE_DEVICES=1`, `CUDA_VISIBLE_DEVICES=2`, etc.

8. Once all blocks are loaded, check that your server is available on https://health.petals.dev/

## Making the server directly available

Petals will use NAT traversal via relays by default, but you can make it available directly if your computer has a **public IP address.** We recommend doing it when possible, since this allows other peers to connect to your server significantly faster.

1. In WSL, find out the IP address of your WSL container (`172.X.X.X`):

    ```bash
    sudo apt install net-tools
    ifconfig
    ```

2. Allow traffic to be routed into the WSL container (replace `172.X.X.X` with your actual IP):

    ```cmd
    netsh interface portproxy add v4tov4 listenport=31330 listenaddress=0.0.0.0 connectport=31330 connectaddress=172.X.X.X
    ```

3. Set up your firewall (e.g., Windows Defender) to allow traffic from the outside world to the port 31330/tcp.

4. If you have a router, set it up to allow connections from the outside world (port 31330/tcp) to your computer (port 31330/tcp).

4. Run the Petals server with the parameter `--port 31330`:

    ```bash
    python -m petals.cli.run_server stabilityai/StableBeluga2 --torch_dtype float16 --port 31330
    ```

5. Ensure that the server prints `This server is available directly` (not `via relays`) after startup.
