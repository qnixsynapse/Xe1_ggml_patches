# Xe1 ggml patches

Patches for [ggml](https://github.com/ggml-org/ggml) Vulkan backend adding support and tuning for Intel Xe1 (incl. Arc A-series) GPUs, plus a `--check-nan` option and llama MoE-cache fixes.

## Contents

| Patch | Subject |
|-------|---------|
| 0001 | vulkan: enable INT8 coopmat matmul and tuning for Intel Xe1 |
| 0002 | vulkan: restrict cm1 INT8 mmq on KSCALES==2 quants to TK <= 16 |
| 0003 | vulkan: enable Xe FA decode for GQA on Intel Xe1 |
| 0004 | args: add --check-nan option to detect nans |
| 0005 | llama: per-node views for host expert weights in loop passes |
| 0009 | llama: deduplicate physical experts in moe cache for looped layers |

## Applying

This is a set of [git-format-patch](https://git-scm.com/docs/git-format-patch)
patches against a llama.cpp checkout (which vendors ggml). From a llama.cpp repository:

```sh
git am /path/to/Xe1_ggml_patches/000*.patch
```


## License

Patches are provided under the MIT License; see [LICENSE](LICENSE).
