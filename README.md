# machine-gotchas
This repo contains documents/findings for certain machines' weird behaviors/characteristics that should be known when working on them.

# Content and format
- Note explicitly about the kernel, driver and firmware versions (if relavent).
- Keep each entry compact and straight to the point.
- If possible, include a phenomenon's root cause and direct measurement evidence.

# Entry example
```
Under stock RADV, keep each Vulkan host import below 4 GiB.
Imports of ≥4 GiB either fail, or report success but map only part of the range. The first GPU access beyond the mapped part gives `VK_ERROR_DEVICE_LOST`.
- RADV Version: 25.0.7 (fixed in Mesa main by `align64`)
- Vulkan Version: 1.4.305
- Evidence: 4096 MiB import → `VK_ERROR_UNKNOWN`; 4100 MiB import → success, only 4 MiB mapped, first GPU write past 4 MiB → `VK_ERROR_DEVICE_LOST`.
- Root cause: RADV driver bug. `src/amd/common/ac_linux_drm.c`: `ac_drm_bo_va_op()` uses the 32-bit `ALIGN()` macro from `util/u_math.h` on a 64-bit size. Normal allocations use `radv_amdgpu_bo_va_op()` (`align64`) and are unaffected.
- Note: RADV advertises `maxMemoryAllocationSize` = 4 GiB − 4, so ≥4 GiB imports also exceed the advertised limit, but it should result in `VK_ERROR_OUT_OF_DEVICE_MEMORY` instead of a partial map.
```
