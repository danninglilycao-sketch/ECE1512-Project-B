# ECE1512 Project B

Digital Image Processing and Applications · JPEG restoration and learned image compression

## Start here

Open the notebooks, source code, and saved results directly on GitHub. The [complete project ZIP](https://github.com/danninglilycao-sketch/ECE1512-Project-B/raw/refs/heads/main/ECE1512-Project-B-TA.zip) is also available.

| Part | Code | Saved results |
| --- | --- | --- |
| **2 · JPEG artifact removal** | [Notebook](part2/Part2_JPEG_Restoration_Completed_Colab-2.ipynb) | [Metrics table](part2/results/metrics_table.csv) · [Gains over JPEG](part2/results/gains_over_jpeg.csv) · [All Part 2 results](part2/results/) |
| **3 · Learned image compression** | [Notebook](part3/DNN_Compression_Completed_Colab.ipynb) · [Python source](part3/) | [Test metrics](results/part3_test_metrics.json) · [Rate–distortion curve](results/part3_rate_distortion.png) · [Per-image results](results/part3_per_image.csv) |
| **4 · Teacher BPP evaluation** | [Notebook](results/DNN_Compression_Completed_Colab_P4_Teacher_BPP-2.ipynb) | [Summary table](results/part4_summary.csv) · [Ablation deltas](results/part4_ablation_deltas.csv) · [Rate–distortion curve](results/part4_rate_distortion.png) |

## Part 2 · JPEG restoration

At JPEG quality 10, CNN + L1 raised mean PSNR from **26.37 to 28.81 dB** and mean SSIM from **0.771 to 0.844** in the saved evaluation. [Training curves](part2/results/training_curves.png) · [Quality curves](part2/results/quality_curves.png)

![JPEG restoration comparison at quality 10](part2/results/comparison_000_q10.png)

## Part 3 · Learned image compression

The saved test summary reports **31.64 dB PSNR**, **0.9115 SSIM**, and **1.94 estimated bits per pixel**. The JPEG comparison uses the separately exported rate–distortion evaluation. [Rate–SSIM curve](results/part3_rate_ssim.png) · [Reconstruction examples](results/part3_reconstructions.png)

![Part 3 rate–distortion comparison with JPEG](results/part3_rate_distortion.png)

## Part 4 · Teacher BPP evaluation

The saved summary lists PSNR, SSIM, and bitrate for the evaluated methods. The ablation table records the change between configurations. [Reconstruction example 1](results/part4_reconstructions_000.png) · [Example 2](results/part4_reconstructions_001.png) · [Example 3](results/part4_reconstructions_002.png)

![Part 4 Teacher BPP rate–distortion curve](results/part4_rate_distortion.png)

## Rerun in Colab

Open the relevant notebook in Colab and update its dataset, starter-code, and checkpoint paths in the setup cells. Part 4 also uses the original Part 3 archive. Datasets and model checkpoints are stored separately. The figures and metrics above are exports from the completed runs.
