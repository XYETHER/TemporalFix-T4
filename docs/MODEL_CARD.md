# TemporalFix T4 model card

Public release, dated 2026-12-27.

## Artifact

| Artifact | Bytes | SHA-256 |
|---|---:|---|
| `MoRE-SR-Reduce-Random-Noise.xyether` | 5,507,200 | `6c5409f12a96a01cda6ded8fd5f2a303c9f9191c11641051bcefbdace6d799ed` |

## Model

- 1x video post-filter for temporal shimmer and fine-texture instability.
- Not an upscaler and not an image filter.
- 84 float32 tensors, 496,750 parameters.
- The release copy has `needs = MoRE-SR-2-Experts.xyether`.

## Source and changes

TemporalFix by pifroggi and contributors, Apache-2.0: https://github.com/pifroggi/vs_temporalfix

Changes by Xyether: a smaller layout, weights retrained to copy the original model at strength 2, and new Tesla T4 CUDA kernels.

The source weight file is `more-t4-kernels/work/tfdata/small2_s2.pt`. The release package was checked for its header, tensor count, parameter count, and dependency name in the original release audit.

## Verification status

- Original release audit: package hash, header, tensor count, and static notebook checks passed.
- Original release audit: T4 smoke tests passed for short HEVC and H264 clips.
- These results were not re-run for this repo split.
- Long videos, 1080p/4K clips, and T4 speed benchmarks are not checked here.

## Rights

See `NOTICE.md` and `NOTICE-TemporalFix.txt` for credits and license scope.

<img src="https://cdn.simpleicons.org/mistralai/FA520F" alt="Mistral AI" width="16" height="16" /> made with NemoCHONK nano
