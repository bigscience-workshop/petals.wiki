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
- install petals: pip3 install --upgrade petals
- uninstall the bitandbytes module
- followed the instructions at the end of bitandbytes issue #47 to build and install version 37 of bitandbytes for rocm
  https://github.com/TimDettmers/bitsandbytes/issues/47 skipping the changes to the ops.chu file
- As per Alexander B's instructions on discord

bitsandbytes 0.37 doesn't support 4-bit quantization (default for Llama in Petals), so you will have to use --quant_type int8. You also need to edit Petals code to drop anything related to PEFT adapter support (HF PEFT library requires a newer bitsandbytes). This is fine since the only adapter hosted right now is Guanaco, we don't have any popular adapters for Llama 2 yet. The code should work after that.  

this entailed commenting out if blocks (search for from petals.utils.peft import and comment out the if containing the import)

    - lib/python3.11/site-packages/petals/server/server.py
       - search for from petals.utils.peft import and comment out the if containing the import

    - lib/python3.11/site-packages/petals/utils/convert_block.py
       - search for from petals.utils.peft import and comment out the if containing the import

    - lib/python3.11/site-packages/petals/server/backend.py
       - remove the import and assignment near the start of the file
       - comment out the calls for peft in def forward & def backward
       - comment out any references to the alias cache_tensors in def inference_mode 
         (I'm not at all sure it did this one correctly, far from a python expert here -
         the assert in this block claims hidden_states.ndim does not exist...)

- run petals using: python -m petals.cli.run_server enoch/llama-65b-hf --adapters timdettmers/guanaco-65b --quant_type int8

It seems to be working here.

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