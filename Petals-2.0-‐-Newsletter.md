Hi everyone,

We're excited to announce **Petals 2.0** — our largest release to date!

As a reminder, Petals is "BitTorrent for LLMs" — it allows you to run largest open LLMs available right from your desktop computer or Google Colab by joining forces with other people like you, all hosting different parts of the model on their GPUs.

## What's new?

🦙 **Support for Llama 2 and Stable Beluga.** Our [public swarm](https://health.petals.dev/) now hosts Stable Beluga 2, Llama 2 (70B, 70B-Chat) and Llama-65B — one of the strongest open source models available today. You can also load any other Llama-based model from 🤗 [Model Hub](https://huggingface.co/models) out of the box.

- You can try these models in our 💬 **[chatbot web app](https://chat.petals.dev)** or in the 🚀 **[Colab tutorial](https://colab.research.google.com/drive/1uCphNY7gfAUkdDrTx21dZZwCOUDCMPw8?usp=sharing)**. The single-batch inference speed reaches **5-6 tokens/sec**.

- Check out available models and servers hosting them in our 🖥️ **[swarm monitor](https://health.petals.dev)**. You can show your name or a social media link there if you join!

- Fine-tuning is supported too - here is our 🏋️ **[prompt-tuning tutorial](https://colab.research.google.com/github/bigscience-workshop/petals/blob/main/examples/prompt-tuning-sst2.ipynb)** for Llama.

🗜️ **4-bit quantization.** We integrated efficient 4-bit quantization from the recent [QLoRA](https://arxiv.org/abs/2305.14314) paper. This allows to use ~40% less GPU memory (thus, **~40% less servers**) to fit all model blocks and have **~2x speedup** for token-by-token inference compared to 8-bit we used before, with only a small quality loss.

🔌 **Pre-loading LoRA adapters (e.g. Guanaco).** Petals servers may pre-load LoRA adapters, activated at a client's request. Thanks to this, we host instruction-finetuned [Guanaco-65B](https://huggingface.co/timdettmers/guanaco-65b) on the same set of machines that host standard Llama-65B.

🛣️ **Shortest-path routing for inference.** Now, Petals clients build an actual graph with all client-server and server-server latencies and compute times, then look for the fastest path - this makes the system fast even when servers are spread across different continents.

➡️ **Direct server-to-server communication.** Now, Petals servers send data directly to the next server, which saves round-trip time and makes inference much faster for clients located far away from servers they're using.

🛣️ **Inference of longer sequences.** You can now inference sequences of up to 8192 tokens using Llama 2 or Stable Beluga 2, thanks to multi-query attention reducing GPU memory usage.

🪟 **Running server on Windows.** We made a [guide](https://github.com/bigscience-workshop/petals/wiki/Run-Petals-server-on-Windows) for running a server in WSL (Windows Subsystem for Linux).