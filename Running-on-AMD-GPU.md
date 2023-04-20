**Contributed by:** [@bennmann](https://github.com/bennmann)

AMD 6900 XT tested April 18th, 2023 on bare metal Ubuntu 22.04 (no docker/anaconda/container). Tested with ROCM 5.4.2

- Add `export HSA_OVERRIDE_GFX_VERSION=10.3.0` to your startup scripts (`/home/user/.bashrc` on ubuntu - this tricks ROCM to work on more consumer based cards like the 6000 series)

- Once you have drivers and HIP/ROCM installed per AMD documentation, example AMD petals install should be:

    `pip3 install --upgrade petals --extra-index-url https://download.pytorch.org/whl/rocm5.4.2`

- Manually set your fans to full speed or close to it before starting petals, the default Linux fan profile on AMD is garbage on my card at least `rocm-smi --setfan 99%`

- When running the server, disable 8bit unless you have a lot more experience with getting bitsandbytes working with AMD:

     `python3 -m petals.cli.run_server --load_in_8bit False bigscience/bloomz-petals`

- Because of the good work of AMD, CUDA code now "just works" through a translation layer (ROCM) - use the rest of this FAQ mostly seamlessly

- Monitor temperature and wattage with terminal:

    `rocm-smi;rocm-smi -t`

- Untested on 7000 series, however 7000s may have much better performance as AMD added machine learning tensor library and better hardware support (vs ray tracing only on 6000 series)