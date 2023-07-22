Petals doesn't support Windows natively at the moment - you have to use WSL and/or Docker. In this guide, we'll show how to set up Petals on WSL.

## Tutorial

1. On Windows admin console, install WSL:

    ```cmd
    wsl --install
    ```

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

    ```
    python -m petals.cli.run_server enoch/llama-65b-hf --adapters timdettmers/guanaco-65b
    ```

    This will host a part of LLaMA-65B with optional [Guanaco](https://huggingface.co/timdettmers/guanaco-65b) adapters on your machine. You can also host `meta-llama/Llama-2-70b-hf`, `meta-llama/Llama-2-70b-chat-hf`, `bigscience/bloom`, `bigscience/bloomz`, and other compatible models from 🤗 [Model Hub](https://huggingface.co/models), or [add support](https://github.com/bigscience-workshop/petals/wiki/Run-a-custom-model-with-Petals) for new model architectures.

    If you want to share multiple GPUs, you should run a Petals server for each. Open a separate WSL console for each, then run this in the first console:

    ```
    CUDA_VISIBLE_DEVICES=0 python -m petals.cli.run_server enoch/llama-65b-hf --adapters timdettmers/guanaco-65b
    ```

    Do the same for each console, replacing `CUDA_VISIBLE_DEVICES=0` with `CUDA_VISIBLE_DEVICES=1`, `CUDA_VISIBLE_DEVICES=2`, etc.

8. Once all blocks are loaded, check that your server is available on https://health.petals.dev/

## Troubleshooting

### Troubleshooting

1. **I get this error:** `hivemind.dht.protocol.ValidationError: local time must be within 3 seconds  of others` **on WSL. What should I do?**

    Petals needs clocks on all nodes to be synchronized. Please set the date using an [NTP server](https://en.wikipedia.org/wiki/Network_Time_Protocol): `ntpdate pool.ntp.org`

1. **I get this error:** `torch.cuda.OutOfMemoryError: CUDA out of memory`. **What should I do?**

    If you use an Anaconda env, run this before starting the server:

    ```bash
    export PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:128
    ```

    If you use Docker, add this argument after `--rm` in the Docker command:

    ```bash
    -e "PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:128"
    ```