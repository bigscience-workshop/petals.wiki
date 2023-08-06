Hi everyone,

We're excited to announce **Petals 2.0** — our largest release to date!

As a reminder, [Petals](https://github.com/bigscience-workshop/petals) is "BitTorrent for LLMs" — it allows you to run the largest open LLMs right from your desktop computer or Google Colab by joining forces with other people hosting parts of the model on their GPUs. This is a non-commercial open source project launched by the [BigScience](https://bigscience.huggingface.co/) research workshop.

## What's new?

🦙 **Support for LLaMA 2 and Stable Beluga.** Our public swarm now hosts Stable Beluga 2, LLaMA 2 (70B, 70B-Chat) and LLaMA-65B — one of the strongest open source models available today:

- You can try these models in our 💬 **[chatbot web app](https://chat.petals.dev)** or in the 🚀 **[Colab tutorial](https://colab.research.google.com/drive/1uCphNY7gfAUkdDrTx21dZZwCOUDCMPw8?usp=sharing)**. The single-batch inference speed reaches **5-6 tokens/sec**. Fine-tuning is supported too - here is our 🏋️ **[prompt-tuning tutorial](https://colab.research.google.com/github/bigscience-workshop/petals/blob/main/examples/prompt-tuning-sst2.ipynb)** for LLaMA.

- The models and servers hosting them are shown in our 🖥️ **[swarm monitor](https://health.petals.dev)** — we can show your name or a social media link there if you join! You can also host any other LLaMA-based models from 🤗 [Model Hub](https://huggingface.co/models) out of the box (no conversions needed).

🗜️ **4-bit quantization.** We integrated efficient 4-bit quantization from the recent [QLoRA](https://arxiv.org/abs/2305.14314) paper. This allows to use ~40% less GPU memory (thus, **~40% less servers**) to fit all model blocks and have **~2x speedup** for token-by-token inference compared to 8-bit we used before, with only a tiny quality loss.

🔌 **Pre-loading LoRA adapters (like Guanaco).** Petals servers may pre-load LoRA adapters, activated at a client's request. Thanks to this, we host instruction-finetuned [Guanaco-65B](https://huggingface.co/timdettmers/guanaco-65b) on the same set of machines that host standard LLaMA-65B.

🛣️ **Shortest-path routing for inference.** Now, Petals clients build an actual graph with all client-server and server-server latencies and compute times, then look for the fastest path - this makes the system fast even when servers are **spread across continents**. In turn, servers can send data directly to the next server, saving round-trip times for clients located far away from the servers.

🛣️ **Longer inference.** You can now inference sequences of up to 8192 tokens using LLaMA 2 or Stable Beluga 2, thanks to multi-query attention reducing GPU memory usage.

This list does not include minor features, bugfixes, and optimizations we made along the way — so that Petals run smoothly with a variety of software and hardware you may use.

We are also excited to see Petals integrations added to projects like 🔗 [Langchain](https://python.langchain.com/docs/integrations/llms/petals_example), 🐛 [InSeq](https://inseq.readthedocs.io/en/latest/examples/petals.html) and 💬 [ChatGPT-web UI](https://niek.github.io/chatgpt-web/) by [niek](https://github.com/niek), as well as to see Petals mentioned on [TechCrunch](https://techcrunch.com/2022/12/20/petals-is-creating-a-free-distributed-network-for-running-text-generating-ai/), the ACL 2023 [System Demo track](https://virtual2023.aclweb.org/paper_D141.html), and multiple [YouTube](https://www.youtube.com/watch?v=8jEGVaRKmFc) channels.

## How to participate?

🚀 **Build apps or conduct research with Petals.** We created Petals so that anyone can run LLMs without high-end GPUs. You're welcome to make apps using Petals under the hood or conduct research on LLM capabilities and safety! If you have any questions, check out the [Wiki](https://github.com/bigscience-workshop/petals/wiki/FAQ:-Frequently-asked-questions) and join our [Discord community](https://discord.gg/D9MwApKgWa) with hundreds of fellow developers.

💪 **Increase Petals capacity with your GPU.** Petals is a community-run system — we rely on people sharing their GPUs. Check out models on the [swarm monitor](https://health.petals.dev/) and [connect your GPU](https://github.com/bigscience-workshop/petals#connect-your-gpu-and-increase-petals-capacity) to help serving one of them! You can join using Linux, macOS, or Windows, running Anaconda, Docker, or WSL.

⭐ **Spread a word.** You can help Petals grow by giving us a star on [GitHub](https://github.com/bigscience-workshop/petals) or telling people about us on [social media](https://github.com/bigscience-workshop/petals/wiki/Media-on-Petals)!

Thank you for being with us,

Alex