This page lists common errors and ways to address them.

1. **I get this error:** `hivemind.dht.protocol.ValidationError: local time must be within 3 seconds  of others` **on WSL. What should I do?**

    Petals needs clocks on all nodes to be synchronized. Please set the date using an [NTP server](https://en.wikipedia.org/wiki/Network_Time_Protocol):

    ```bash
    sudo apt install ntpdate
    sudo ntpdate pool.ntp.org
    ```

1. **The server starts loading blocks and then prints:** `Killed`. **What should I do?**

    This happens since Windows doesn't allocate much RAM to WSL by default, so the server gets OOM-killed.

    To increase the memory limit, go to `C:/Users/username` and create the `.wslconfig` with this contents:

    ```ini
    [wsl2]
    memory=12GB
    ```

    Then reboot WSL (run `sudo reboot` in the WSL console) and it should work fine.

1. **I get this error:** `torch.cuda.OutOfMemoryError: CUDA out of memory`. **What should I do?**

    If you use an Anaconda env, run this before starting the server:

    ```bash
    export PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:128
    ```

    If you use Docker, add this argument after `--rm` in the Docker command:

    ```bash
    -e "PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:128"
    ```

1. WSL clock tends to get out of synch, which prevents Petals server launch with error `hivemind.dht.protocol.ValidationError: local time must be within 3 seconds of others`.

   To sync WSL clock run `sudo ntpdate pool.ntp.org`. See more fixes [discussed at stackverflow](https://stackoverflow.com/questions/65086856/wsl2-clock-is-out-of-sync-with-windows).

If your error is not covered there, let us know in [Discord](https://discord.gg/X7DgtxgMhc) and we will help!