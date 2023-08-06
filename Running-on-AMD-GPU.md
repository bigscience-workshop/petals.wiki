## July 2023, tested on AMD 6600 XT

**Contributed by:** [@edt-xx](https://github.com/edt-xx)

AMD 6600 XT tested July 24th, 2023 on Arch Linux with Rocm 5.6.0, mesa 22.1.4

- used the mesa-clover and mesa-rusticl opencl variants 
- add HSA_OVERRIDE_GFX_VERSION=10.3.0 to your environment
- followed the arch GPGPU wiki article to install rocm.  See: https://wiki.archlinux.org/title/GPGPU
- create and activate a venv for petals using python 3.11
   - python -m venv \<yourvenvpath\>
   - cd \<yourvenvpath\>
   - source bin/activate
- in the venv install pytorch, nightly version, with the command generated on by the website: https://pytorch.org/get-started/locally/
- install the Petals version with AMD GPU support:

    ```bash
    pip install git+https://github.com/bigscience-workshop/petals@amd-gpus
    ```

    > This [branch](https://github.com/bigscience-workshop/petals/pull/436) uses an older version of `bitsandbytes` [patched](https://github.com/TimDettmers/bitsandbytes/issues/47#issuecomment-1598962222) to have AMD GPU support (developed by [@brontoc](https://github.com/broncotc) and [Titaniumtown](https://github.com/Titaniumtown)). This means that you won't be able to use the 4-bit qunatization (`--quant_type nf4`) and LoRA adapters (the `--adapters` argument). The server will use 8-bit quantization (int8) for all models by default.

- run petals using:

    ```bash
    python -m petals.cli.run_server stabilityai/StableBeluga2 --torch_dtype float16
    ```

It seems to be working here.

## April 2023, tested on AMD 6900 XT

**Contributed by:** [@bennmann](https://github.com/bennmann)

AMD 6900 XT tested April 18th, 2023 on bare metal Ubuntu 22.04 (no docker/anaconda/container). Tested with ROCM 5.4.2

- Add `export HSA_OVERRIDE_GFX_VERSION=10.3.0` to your startup scripts (`/home/user/.bashrc` on ubuntu - this tricks ROCM to work on more consumer based cards like the 6000 series)

- Once you have drivers and HIP/ROCM installed per AMD documentation, example AMD petals install should be:

    `pip3 install git+https://github.com/bigscience-workshop/petals@amd-gpus --extra-index-url https://download.pytorch.org/whl/rocm5.4.2`

- Manually set your fans to full speed or close to it before starting petals, the default Linux fan profile on AMD is garbage on my card at least `rocm-smi --setfan 99%`

- When running the server, disable 8bit unless you have a lot more experience with getting bitsandbytes working with AMD:

     `python3 -m petals.cli.run_server --load_in_8bit False bigscience/bloomz-petals`

- Because of the good work of AMD, CUDA code now "just works" through a translation layer (ROCM) - use the rest of this FAQ mostly seamlessly

- Monitor temperature and wattage with terminal:

    `rocm-smi;rocm-smi -t`

- Untested on 7000 series, however 7000s may have much better performance as AMD added machine learning tensor library and better hardware support (vs ray tracing only on 6000 series)