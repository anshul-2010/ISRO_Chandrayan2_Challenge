<<<<<<< HEAD
# ISRO_Chandrayan2_Challenge
ISRO: The Chandrayaan Moon Mapping Challenge at the Inter IIT Tech Meet 
=======
# ISRO Chandrayaan-2 Lunar Super-Resolution Challenge

This repository presents our solution to the Moon Mapping challenge conducted during Inter IIT Tech Meet 11.0. The project explores deep-learning-based super-resolution of imagery from Chandrayaan-2, with a primary focus on enhancing Terrain Mapping Camera-2 (TMC-2) observations.

Chandrayaan-2 was launched by ISRO on July 22, 2019. The TMC-2 instrument captures panchromatic lunar imagery in the 0.5–0.8 micron range at a nominal spatial resolution of 5 m. The Orbiter High Resolution Camera (OHRC) provides higher-resolution optical imagery used to support lunar mapping and scientific analysis.

## Achievement

Our team secured the **Bronze Medal** in the challenge.

<p align="center">
  <img src="assets/sample1.png" alt="Lunar super-resolution sample 1" width="48%">
  <img src="assets/sample2.png" alt="Lunar super-resolution sample 2" width="48%">
</p>

## Table of Contents

- [Part 1: TMC Super-Resolution](#part-1-tmc-super-resolution)
  - [Pretrained Weights](#pretrained-weights)
  - [Training](#training)
  - [Validation](#validation)
  - [Test and Inference](#test-and-inference)
  - [Solution Development](#solution-development)
  - [Loss Functions](#loss-functions)
- [Part 2: Lunar Mapping](#part-2-lunar-mapping)
- [Demo Notebook](#demo-notebook)
- [References](#references)

## Part 1: TMC Super-Resolution

### Pretrained Weights

Download both pretrained models before running the SRUN pipeline:

- [SRUN weights](https://drive.google.com/file/d/1jDtWT_fbT9O2xmU-Mb5ycEl6ARF0Q5FZ/view?usp=share_link)
  — super-resolution model
- [SORTN weights](https://drive.google.com/file/d/15ImRmGoORsCLSIy4tMJxtbH9NXLXGvVV/view?usp=share_link)
  — optical-guide network required by the training and inference pipeline

Place the downloaded checkpoint files at the paths specified by `BEST_CKPT` and `PRETRAINED_SORTN` in `config.yaml`.

### Training

The training set contains approximately 18,000 paired TMC and ortho-derived optical patches, organized in 400 × 400 pixel patches. The data is derived from [browse_derived.zip](https://pradan.issdc.gov.in/ch2/protected/downloadFile/tmc2/browse_derived.zip) provided through PRADAN, ISRO. 

Download the prepared training dataset and install the dependencies:

```bash
gdown --no-cookies 1oa8qAHleja_HelWXiq24Ombf0UkFSMcB
pip install -r requirements.txt
./run_script.sh train
```

The prepared [training dataset](https://drive.google.com/file/d/1oa8qAHleja_HelWXiq24Ombf0UkFSMcB/view?usp=share_link) uses paired TMC observations and ortho-derived images. Before training, update `DATASET_PATH`, checkpoint paths, and output directories in `config.yaml` if needed. The pipeline creates missing result directories automatically.

### Validation

| Final resolution | PSNR | SSIM |
|:----------------:|-----:|-----:|
| 4x | 28.26 | 0.790 |
| 16x | 22.21 | 0.702 |

Download and prepare the validation dataset:

```bash
gdown --no-cookies 1vWCmwifFBENYm5LrrjJen9aJM4-fcJO4
pip install -r requirements.txt
./run_script.sh validate
```

The prepared [validation dataset](https://drive.google.com/file/d/1vWCmwifFBENYm5LrrjJen9aJM4-fcJO4/view?usp=share_link) is derived from [browse_calibrated_2022.zip](https://pradan.issdc.gov.in/ch2/protected/downloadFile/tmc2/browse_calibrated_2022.zip) available through PRADAN, ISRO. Set `DATASET_PATH` in `config.yaml` to the directory containing the validation images, and ensure that the TMC images use the JPEG format.

### Test and Inference

Place the TMC images to be processed in `INFERENCE_SAR_DIR` (set to
`Inference_Input` by default), then run:

```bash
pip install -r requirements.txt
./run_script.sh inference
```

The inference pipeline reads `.jpeg` images, divides each image into patches, super-resolves the patches, and stitches them back together. Generated PNG images are written to `INFERENCE_SAVE_DIR` (`Inference_Output` by default). Set `FINAL_RESOLUTION` to `4` or `16` in `config.yaml` to select the output scale.

### Solution Development

- **SRUN** is the primary super-resolution network. It follows a U-Net-style architecture and includes spatial attention modules.
- **SORTN** is the optical-guided network used to generate an ortho-derived image from the TMC input.
- Training uses 400 × 400 pixel patches from approximately 18,000 TMC–ortho pairs. 
- The inference workflow normalizes and patches each input, super-resolves the patches, and reconstructs the complete image.

### Loss Functions

- **SRUN**

  $$\mathcal{L}_{SRUN} =
  \mathcal{L}_{content} +
  0.1 \mathcal{L}_{evaluation}$$

- **SORTN**

  $$\mathcal{L}_{SORTN} =
  \mathcal{L}_{cGAN} +
  100 \mathcal{L}_{1}$$

  Here, $\mathcal{L}_{1}$ measures the difference between optical ground truth and the optical image generated from the TMC input.

## Part 2: Lunar Mapping

The lunar-atlas extension uses the OGSRN approach to divide large imagery into 400 × 400 pixel tiles and super-resolve 4x tiles to 6400 × 6400 patches. A complete TMC coverage map proved difficult to assemble because the available TMC observations did not overlap consistently and contained considerable gaps. More than 300 GB of data was downloaded, but staggered acquisitions and exposure gaps left the coverage incomplete.

As an alternative demonstration, NASA LRO public-domain imagery was tiled and super-resolved. Example raster outputs are available from the [project drive folder](https://drive.google.com/drive/folders/1nQu0MQKTxLMYdhEf1dvx1tSTZPjtJN4W?usp=sharing).

## Demo Notebook

[`Super_Resolution_Demo.ipynb`](Super_Resolution_Demo.ipynb) provides an interactive workflow for model setup, validation, and inference.

## References

- OGSRN: *Optical-guided super-resolution network for SAR image* (2022), [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1000936121003459)

>>>>>>> ebfad6c (README file)
