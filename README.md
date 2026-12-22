# Real or AI-generated image? Detection with a CNN and transfer learning

Can a CNN tell a real photo from an AI-generated image, **even when the image comes from a generator it has never seen**? This project fine-tunes a ResNet50 to answer that question, with a preprocessing pipeline designed to stop the model from cheating on file format or image size.

*Course project, Neural Networks & Deep Learning, ESILV (2026–2027).*

**Team:** Thierno Diallo (team lead) · Joe Vaseekaran · Lisandru Zuccarelli · Noé Payan

## Key results

| | |
| --- | --- |
| AUC on two generators never seen in training (Midjourney + BigGAN) | **0.98** |
| BigGAN images detected (never seen) | **94%** |
| Midjourney images detected (never seen) | **85%** |
| Real photos wrongly flagged after JPEG compression or slight blur | from **~40%** down to **~15%** thanks to data augmentation |

📄 [Full report](docs/rapport_projet_en.docx) · 📊 [Slides](docs/presentation_en.pptx) · 📓 [Executed notebook](notebooks/real-vs-generated_executed2_en.ipynb)

## Contents

- [The problem](#the-problem)
- [The trap: format and size biases](#the-trap-format-and-size-biases)
- [Dataset](#dataset)
- [Method](#method)
- [Results](#results)
- [Limitations and next steps](#limitations-and-next-steps)
- [Getting started](#getting-started)
- [Repository structure](#repository-structure)
- [References](#references)

## The problem

- **Task:** classify an image as **real** (a photo taken with a camera or a phone) or **generated** (entirely produced by an AI model such as Stable Diffusion, Midjourney or a GAN).
- **Goal:** recognise a generated image **whatever the generator**, including one that was never seen in training.
- **Course constraints:** CNN and transfer learning, with TensorFlow / Keras, on free Colab or Kaggle GPUs.
- **Out of scope:** deepfakes, retouched images, drawings and Vision Transformers.

| Term | Meaning |
| --- | --- |
| **Generator** | The AI model that produced a generated image (e.g. Stable Diffusion 1.5) |
| **Held-out generator** | A generator with no image in the training set, used only to test generalisation (here Midjourney and BigGAN) |

## The trap: format and size biases

GenImage is the reference dataset for this task, but it contains a well-documented trap:

- **Format.** Real images are JPEG files, while generated images are uncompressed PNG files. A model can learn "JPEG = real" instead of "photo = real" ([Grommelt et al.](https://arxiv.org/abs/2403.17608)).
- **Size.** Each generator has a fixed image size. Resizing everything to the same dimensions is not enough, because each class is then scaled by a different factor and this leaves usable traces ([Rajan et al.](https://arxiv.org/abs/2410.11835)).

In the literature, fixing these biases improves accuracy on unseen generators by about 11 points (ResNet50: from 71.7% to 82.7%). Preprocessing therefore matters more than the choice of backbone.

## Dataset

We use [unbiased-tiny-genimage](https://www.kaggle.com/datasets/cartografia/unbiased-tiny-genimage) (Kaggle, 2.5 GB, CC BY-NC-SA 4.0), a reduced version of GenImage in which every image is already a JPEG of quality 96.

| Folder | Class | Images | Size |
| --- | --- | --- | --- |
| `Nature` | real (ImageNet) | 5,828 | ~450–500 px, variable |
| `BigGAN` | generated | 2,500 | 128 × 128 |
| `ADM`, `glide`, `VQDM` | generated | 2,500 each | 256 × 256 |
| `stable_diffusion_v_1_5`, `wukong` | generated | 2,500 each | 512 × 512 |
| `Midjourney` | generated | 2,500 | 1024 × 1024 |

Both classes show the same ImageNet subjects (animals, objects), so the content does not give the class away.

## Method

### Two experiments, one model

Both experiments are balanced 50/50: all 5,828 real images, plus generated images sampled equally from each generator with a fixed seed.

| | "All generators" | "Held-out generators" |
| --- | --- | --- |
| Generators in training | all 7 | ADM, GLIDE, VQDM, SD 1.5, Wukong |
| Generated images per generator | ~833 | ~1,165 |
| Evaluation | standard test split | standard test split, plus all 2,500 Midjourney and 2,500 BigGAN images |
| Question | How well does it work when every generator is known? | Does it recognise generators it has never seen? |

Midjourney and BigGAN are held out because they have the two extreme image sizes and belong to two different families: a recent commercial generator and a GAN.

### Preprocessing without size bias

![Preprocessing pipeline](docs/figures/rapport/preprocessing_pipeline_en.png)

1. **Decoding** to RGB pixels, which removes the metadata.
2. **128 × 128 px crop at native resolution**, with no prior resizing: random in training, centred in validation and test.
3. **Upscaling to 224 × 224 px** with the **same ×1.75 factor for every image**.
4. **Normalisation** with the ResNet50 `preprocess_input` function.

In training only, both classes also receive a random Gaussian blur (p = 0.5, σ from 0 to 2) and a random JPEG recompression (p = 0.5, quality from 50 to 100). We added this augmentation after the first training run, which had learned "sharp = real".

### Model and training

- **Backbone:** ResNet50 pre-trained on ImageNet.
- **Head:** GlobalAveragePooling2D → Dropout(0.3) → Dense(1, sigmoid), with binary cross-entropy.
- **Phase 1, frozen backbone:** Adam, learning rate 1e-3, up to 10 epochs.
- **Phase 2, last block (`conv5`) unfrozen:** Adam, learning rate 1e-5, up to 30 epochs.
- **Early stopping** in both phases (patience of 4 epochs, best weights restored).
- Batch size of 64, mixed precision, BatchNorm in inference mode, fixed seed, no hyperparameter search.

### Evaluation

- **Split:** 70 / 15 / 15 (train / validation / test), stratified by class and generator.
- **Metrics:** accuracy, F1, ROC AUC, confusion matrix and detection rate per generator, with a decision threshold of 0.5.
- **Two evaluation modes:** a single centred crop, and the average probability over a 3 × 3 grid of crops.
- **Anti-shortcut checks:** scores per generator, and a perturbation test that applies the same JPEG compression or blur to both classes.
- **Explainability:** Grad-CAM on `conv5_block3_out`.

## Results

Final model (second training run, with augmentation):

| Experiment → evaluated on | Images | Single crop: accuracy / F1 / AUC | 3 × 3 grid: accuracy / F1 / AUC |
| --- | --- | --- | --- |
| All generators → test | 1,748 | 0.929 / 0.927 / 0.981 | **0.945 / 0.943 / 0.987** |
| Held-out generators → test | 1,748 | 0.936 / 0.935 / 0.984 | **0.947 / 0.945 / 0.991** |
| Held-out generators → Midjourney + BigGAN (never seen) | 5,874 | **0.902 / 0.939** / 0.980 | 0.799 / 0.867 / **0.982** |

The last test set is unbalanced (5,000 generated images for 874 real ones), so AUC and detection rates are more meaningful than accuracy there.

**What we learned**

- **A high score can hide a shortcut.** The first run reached 95% accuracy, but about 40% of real photos were flagged as generated once slightly blurred or recompressed. Augmentation brought this down to about 15%, for a cost of about 2 accuracy points on clean images.
- **The model generalises.** With a single crop, it detects 94% of BigGAN and 85% of Midjourney images without ever having seen these generators.
- **Averaging several crops cuts both ways.** The 3 × 3 grid improves the standard tests, but detection of unseen Midjourney images drops from 85% to 60%, while the AUC stays at 0.98. The ranking is still good: the 0.5 threshold is no longer suitable.

Details are in the [full report](docs/rapport_projet_en.docx).

## Limitations and next steps

- **Strong blur still fools the model:** at σ = 2.5, beyond the training range, about half of the real photos are flagged as generated.
- **A single crop sees very little of a large image:** 1.6% of a 1024 px Midjourney image. A plain or dark area may contain no usable clue.
- **Limited content:** the dataset only covers ImageNet subjects.

Next steps, without retraining: choose the threshold on the validation set, aggregate the crops with the maximum instead of the mean, and report the AUC per generator.

## Getting started

Training needs a GPU, so the simplest option is to run [the notebook](notebooks/real_vs_generated.ipynb) (code comments in French) on Kaggle or Colab.

- **Kaggle:** add the `cartografia/unbiased-tiny-genimage` dataset ("Add Input"), enable a GPU and run all cells.
- **Colab:** enable a GPU and run all cells. The dataset is downloaded with `kagglehub`. On free Colab (~12 GB of RAM), set `CACHE_DECODED_IMAGES = False` in section 4.
- **Locally**, with [uv](https://docs.astral.sh/uv/) and Python 3.13+:

```bash
git clone https://github.com/diallothierno0223/nn_and_deep_learning_project_esilv.git
cd nn_and_deep_learning_project_esilv
uv sync
```

On Windows, TensorFlow only uses the GPU through WSL2.

**Quick check:** set the environment variable `SMOKE_TEST=1` to run a miniature version (60 images per folder, 1 epoch per phase, no pre-trained weights). It only checks that everything runs.

Trained models and their histories are saved in `outputs/`. If a model is already there, it is reloaded instead of being retrained.

## Repository structure

| Path | Content |
| --- | --- |
| [notebooks/real-vs-generated_executed2_en.ipynb](notebooks/real-vs-generated_executed2_en.ipynb) | Executed notebook of the final run, in English |
| [notebooks/real_vs_generated.ipynb](notebooks/real_vs_generated.ipynb) | Source notebook, in French |
| [docs/rapport_projet_en.docx](docs/rapport_projet_en.docx) | Full project report, in English |
| [docs/presentation_en.pptx](docs/presentation_en.pptx) | Slides, in English |
| [docs/rapport_train1.md](docs/rapport_train1.md), [docs/rapport_train2.md](docs/rapport_train2.md) | Detailed reports of both training runs, in French |
| [docs/cadrage.md](docs/cadrage.md) | Design decisions and their justification, in French |
| [GLOSSARY.md](GLOSSARY.md) | Project vocabulary, in French |

## References

- Grommelt et al., *Fake or JPEG?*, [arXiv:2403.17608](https://arxiv.org/abs/2403.17608)
- Rajan et al., [arXiv:2410.11835](https://arxiv.org/abs/2410.11835)
- GenImage, NeurIPS 2023
- Dataset: [cartografia/unbiased-tiny-genimage](https://www.kaggle.com/datasets/cartografia/unbiased-tiny-genimage), CC BY-NC-SA 4.0