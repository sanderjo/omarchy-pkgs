Test build only, not for merging. It builds the kernel of the `simpledrm-interconnects` branch on a
GitHub ARM runner, in two variants:

- `pr`: the package exactly as in the pull request (7.3.8-41).
- `live37`: the 7.3.8-37 recipe plus the same three simpledrm patches (`to-7.3.8-37.diff`), so the
  kernel fits the drivers already on the 2026.12.28 edge image. It also accepts drivers whose BTF
  type data came from another build (`CONFIG_MODULE_ALLOW_BTF_MISMATCH`).
