# uv Project Environments, Hardware Backends, and Storage Doctrine

## Source of Truth: pyproject.toml + uv.lock
- Every persistent Python environment is governed by its `pyproject.toml` and its locked state `uv.lock`.
- Never rely on one-off commands, ad-hoc flags or manual directory tampering to construct an environment.
- Always use open, tolerant requirements (`>=` when a lower bound is required, unversioned otherwise). Never freeze exact versions (`==`) unless strictly mandated by a course constraint.
- Never pin Python versions via `.python-version` or strict `requires-python` unless explicitly requested. Keep `requires-python = ">=3.12"` to avoid redundant interpreter installations.

## Version Convergence & Non-Duplication Doctrine
- When dependencies across distinct projects specify open bounds (`>=`), running `uv lock --upgrade` aligns their resolved versions in `uv.lock`.
- Result of our systematic alignment:
  - `numpy`: converged to a **single version `2.5.3`** across all non-academic projects (`lab`, `sciencurious`, `k-com`, `nobg`, `openvino`, `O/engine`, `OSTRAL`, `inkterop`).
  - `transformers`: converged to a **single version `5.17.0`** across all AI projects.
  - `scipy`: converged to a **single version `1.18.1`**.
  - `pandas`: converged to a **single version `3.0.6`**.
  - `accelerate`: converged to a **single version `1.15.0`**.
- This enables uv to share identical physical files across every project on the workstation via hardlinks, eliminating duplicate wheel storage in `~/.cache/uv/archive-v0/`.

## Hardware Selection (Architecture Model from lab/nobg)
To support multi-platform portability without polluting local machines with unused GPU runtimes:
1. Define optional profiles for backends (`cpu`, `xpu`, `cuda`):
   ```toml
   [project.optional-dependencies]
   cpu = ["torch>=2.0", "torchvision>=0.15"]
   xpu = ["torch>=2.0", "torchvision>=0.15"]
   cuda = ["torch>=2.0", "torchvision>=0.15"]
   ```
2. Configure PyTorch repository indexes:
   ```toml
   [[tool.uv.index]]
   name = "pytorch-cpu"
   url = "https://download.pytorch.org/whl/cpu"
   explicit = true

   [[tool.uv.index]]
   name = "pytorch-xpu"
   url = "https://download.pytorch.org/whl/xpu"

   [[tool.uv.index]]
   name = "pytorch-cuda"
   url = "https://download.pytorch.org/whl/cu126"
   explicit = true
   ```
3. Bind sources per extra:
   ```toml
   [tool.uv.sources]
   torch = [
       { index = "pytorch-cpu", extra = "cpu" },
       { index = "pytorch-xpu", extra = "xpu" },
       { index = "pytorch-cuda", extra = "cuda" },
   ]
   torchvision = [
       { index = "pytorch-cpu", extra = "cpu" },
       { index = "pytorch-xpu", extra = "xpu" },
       { index = "pytorch-cuda", extra = "cuda" },
   ]
   ```
4. Enforce strict mutual exclusion:
   ```toml
   [tool.uv]
   conflicts = [
       [{ extra = "cpu" }, { extra = "xpu" }, { extra = "cuda" }],
   ]
   ```

## Native Intel Arc XPU Verification
On KpihX-Ubuntu (Intel Core Ultra / Arc Graphics iGPU):
- Default to XPU installation (`--extra xpu` or tool installation specifying XPU).
- Verify that `torch.__version__` contains `+xpu`.
- Verify that `torch.xpu.is_available()` returns `True`.
- Verify that zero CUDA/NVIDIA distributions are present in the environment.

## Disk Space and Hardlink Accounting
- `uv` stores global wheels in `~/.cache/uv/archive-v0/` and links them into environments via hardlinks.
- A single physical file shares an inode between the cache and all referencing environments.
- Running `du -sh` on individual virtual environments reports the apparent size of all files present, double-counting files shared across multiple environments.
- True disk consumption is measured via filesystem available space (`df -h`).
- To safely purge dead archives:
  1. Audit unreferenced directory trees in `~/.cache/uv/archive-v0/` that share 0 inodes with any active tool or project venv.
  2. Purge unreferenced archive directories (eliminated 5.67 GB of dead CUDA/NVIDIA/IPEX wheels in one pass).
  3. Align project dependency locks to eliminate stale intermediate versions.
