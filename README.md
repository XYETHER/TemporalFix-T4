# TemporalFix T4 ✨

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/XYETHER/TemporalFix-T4/blob/main/notebooks/MoRE-SR-Reduce-Random-Noise-T4.ipynb)
![Tesla T4](https://img.shields.io/badge/Tesla-T4-76B900)
![1x Filter](https://img.shields.io/badge/filter-1x-7c3aed)
![xyether](https://img.shields.io/badge/package-xyether-2563eb)
![Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)

1x video post-filter for shimmering fine texture. This is not an upscaler.

## Files

- `MoRE-SR-Reduce-Random-Noise.xyether`: post-filter package.
- `notebooks/MoRE-SR-Reduce-Random-Noise-T4.ipynb`: Colab notebook.

## Run

[Open the Colab notebook](https://colab.research.google.com/github/XYETHER/TemporalFix-T4/blob/main/notebooks/MoRE-SR-Reduce-Random-Noise-T4.ipynb)

1. Open the notebook in Colab and choose **Tesla T4**.
2. Run the cell. It downloads the filter and required MoRE-SR runtime from their GitHub releases and checks their hashes.
3. Upload a video and run.

The filter requires `MoRE-SR-2-Experts.xyether`.

## Credits

TemporalFix: pifroggi and contributors, Apache-2.0. Changes by Xyether: a smaller layout, retrained weights, and T4 kernels. See `NOTICE-TemporalFix.txt` and `NOTICE.md`.
