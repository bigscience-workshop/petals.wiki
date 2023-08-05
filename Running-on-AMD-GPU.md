## Petals 2.0.x, July 2023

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
- follow the instructions at the end of bitandbytes issue #47 to build and install version 37 of bitandbytes for rocm
  https://github.com/TimDettmers/bitsandbytes/issues/47 skip the changes to the ops.chu file
- As per [@borzunov](https://github.com/borzunov)'s instructions on discord

    > bitsandbytes 0.37 doesn't support 4-bit quantization (default for Llama in Petals), so you will have to use --quant_type int8. You also need to edit Petals code to drop anything related to PEFT adapter support (HF PEFT library requires a newer bitsandbytes). This is fine since the only adapter hosted right now is Guanaco, we don't have any popular adapters for Llama 2 yet. The code should work after that.  

    This entailed:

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

    - Update August 2023: I have the below lines (with line number included) commented out:

`       - $ awk '/^\#/ {print NR, }' site-packages/petals/server/backend.py `

`38 #        import petals.utils.peft as _peft_module`

`40 #        self._peft_module = _peft_module`

`101 #        with self._peft_module.using_adapter(active_adapter):`

`102 #            return super().forward(*inputs)`

`106 #        with self._peft_module.using_adapter(active_adapter):`

`107 #            return super().backward(*inputs)`

`122 #            self._reorder_cache_inplace(cache_tensors, hypo_ids)`

`129 #            layer_past = self._select_layer_past(cache_tensors, inference_info.prefix_length)`

`132 #                output_hidden_states_chunk, new_kvs = self.module.forward(`

`133 #                    hidden_states_chunk, layer_past=layer_past), use_cache=True  #peft?`

`134 #                if seq_len > max_chunk_length:`

`135 #                    output_hidden_states[:, offset : offset + max_chunk_length] = output_hidden_states_chunk`

`136 #                else:`

`137 #                    output_hidden_states = output_hidden_states_chunk  # saves one memcopy`

`138 #                layer_past = new_kvs`


`$ awk '/^\#/ {print NR, }' site-packages/petals/server/server.py `

`280 #        if self.adapters:`

`282 #            from petals.utils.peft import estimate_adapter_memory_per_block`

`284 #            total_memory_per_block += estimate_adapter_memory_per_block(`

`285 #                self.block_config,`

`286 #                self.torch_dtype,`

`287 #                self.adapters,`

`288 #                token=self.token,`

`289 #                cache_dir=self.cache_dir,`

`290 #                max_disk_space=self.max_disk_space,`

`291 #            )`


`$ awk '/^\#/ {print NR, }' site-packages/petals/utils/convert_block.py `

`61 #    if adapters:`

`62 #        from petals.utils.peft import add_adapter_to_block, create_lora_adapter, load_peft`

`63 #`

`64 #        create_lora_adapter(block, quant_type=quant_type)`

`65 #        for adapter_name in adapters:`

`66 #            adapter_config, adapter_state_dict = load_peft(`

`67 #                adapter_name,`

`68 #                block_idx=block_index,`

`69 #                **kwargs,`

`70 #            )`

`71 #            add_adapter_to_block(block, block_index, adapter_name, adapter_config, adapter_state_dict)`

- run petals using:

    ```bash
    python -m petals.cli.run_server stabilityai/StableBeluga2 --torch_dtype float16 --quant_type int8
    ```

It seems to be working here.

## Petals 1.0.x, April 2023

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