# SSL_project_DeKickTech

## Concept

### 1. Introduction

The idea of this project is to make temporal action localisation (TAL) in a combat sport situation. For this, we compare a supervised baseline with two self-supervised approaches with fine-tuning. The fine-tuning is done with the same model as the supervised baseline.

Interestingly, I saw in the literature that TAL on inertial measurement unit (IMU) data with a self-supervised approach has not been tempted before. That is the main interest of this project.

TAL consists mainly in a combination of two tasks: action recognition and boundaries regression. Thus, the head at the end of the network have both goals, with a loss function combining them in a single equation.

### 2. Models

For the supervised part, we use [TemporalMaxer](http://arxiv.org/abs/2303.09055), an architecture building on the pioneer work of [ActionFormer](https://doi.org/10.1007/978-3-031-19772-7_29), only replacing the central Transformer block with a simple Max Pooling block, leveraging the representation of the feature extractor (a CNN). Moreover, it uses a feature pyramid, meaning that features are computed from data at multiple sample rates. Here, we use only two different rates: the original one and half of it (two times more time between samples). The main difference with the original implementation concerns the input dimension, as it was originally designed for videos. Moreover, the paper indicates using a frozen CNN, pretrained. However, they did not describe the pretraining process.

![1796149003665](image/README/1796149003665.png)

For the self-supervising part, we use the [LIMU-BERT](https://dl.acm.org/doi/10.1145/3485730.3485937) architecture proposed for the features extraction of IMU data specifically. It was originally used for downstream classification tasks. It copies the principles underlying the BERT large language model, but adapt it to IMU data characteristics for light computation. We freeze its parameters during fine-tuning.

![1796148757287](image/README/1796148757287.png)

### 3. Data

We use data from a previous experiment, [KickCap](https://osf.io/pqnw5/overview). In particular, we take only a subset corresponding to 5 IMU recordings (5 different subjects) in the same experimental situation. Only one recording is fully labelled with the boundaries of the actions performed. Another is partially labelled and serves as the test set. The three others are used for pretraining only. 

The data consist in the linear acceleration and orientations of 15 IMU placed all over the body. The idea is to locate actions with good confidence with a deep learning approach, to avoid doing it by hand, which is very cumbersome.

We use the recordings of situation 2: techniques on the kicking pads. We manually labelled what we mentioned earlier (not available in the public repository). A bit of preprocessing is also needed, and done with an R code located in the 'data' folder.

## Workflow

The experiments are run from the notebooks at the repository root. Start with the supervised TemporalMaxer baseline, then run the LIMU-BERT + TemporalMaxer experiments. Run every cell in order; the second notebook uses artifacts produced by the baseline.

### 1. Prepare the data

The notebooks expect this layout:

```text
data/
  subject_01/
    imu_recording.csv
    annotations.csv
  subject_02/
    imu_recording.csv
    annotations.csv
  subject_03/
    imu_recording.csv
  subject_04/
    imu_recording.csv
  subject_05/
    imu_recording.csv
```

The provided recordings are already in `data/`. Each `imu_recording.csv` should contain a `frame` column and 105 IMU measurements: 15 sensors with `x`, `y`, `z`, and quaternion `q0`–`q3` values. The annotation files use `start_frame`, `end_frame`, `class`, and `repetition`; frame numbers must refer to the corresponding recording. Subjects 1 and 2 need annotations; Subjects 3–5 are used as unlabeled recordings in the multi-subject pretraining experiment.

If you replace or recreate the recordings from raw sensor exports, synchronize measurements by frame, retain the expected sensor/channel order, and save them in the layout above before running a notebook. `data/data_wrangling.Rmd` shows an example of combining accelerometer and quaternion exports; update its input paths and sensor selection for your source files.

### 2. Set up Python

Use Python with Jupyter and the packages imported by the notebooks: PyTorch, NumPy, pandas, Matplotlib, seaborn, scikit-learn, and tqdm. Install a PyTorch build suitable for your Python version and hardware (the CPU build works, but training will take longer). From PowerShell, for example:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install jupyter numpy pandas matplotlib seaborn scikit-learn tqdm
```

Then install PyTorch using the command recommended by the [official PyTorch installation selector](https://pytorch.org/get-started/locally/), and launch Jupyter:

```powershell
python -m jupyter lab
```

Select the `.venv` environment as the notebook kernel. Open notebooks from the repository root so their relative data and output paths resolve correctly.

### 3. Run the supervised baseline

Open [`temporalmaxer_imu.ipynb`](./temporalmaxer_imu.ipynb) and run all cells from top to bottom. It preprocesses the IMU quaternion channels, creates the Subject 1 training/validation split, trains the supervised TemporalMaxer model, and evaluates its predictions.

The baseline writes its checkpoint to `checkpoints/best_temporalmaxer_imu.pth`, predictions to `outputs/predictions/`, and metrics and plots to `outputs/metrics/` and `outputs/figures/`.

### 4. Run LIMU-BERT pretraining and localization

After the baseline completes, open [`limu_bert_temporalmaxer_imu.ipynb`](./limu_bert_temporalmaxer_imu.ipynb) and run all cells in order. It prepares the recordings and normalization, pretrains two LIMU-BERT variants (Subject 1 only, and Subjects 1 plus 3–5), fine-tunes each encoder with a TemporalMaxer localization head, then saves predictions and evaluates them.

The notebook expects the baseline checkpoint, prediction, normalization, and metrics artifacts from the previous step. It saves the pretrained and fine-tuned checkpoints under `checkpoints/limu_bert_s1/` and `checkpoints/limu_bert_s1_s3_s4_s5/`. Its final comparison is in `outputs/metrics/model_comparison.csv`; per-experiment metrics, predictions, and figures are also saved under `outputs/metrics/`, `outputs/predictions/`, and `outputs/figures/`. The final notebook cell prints a summary and checks that expected artifacts were produced.

### 5. Find the results

- Overall and per-class evaluation: `outputs/metrics/`
- Saved predictions: `outputs/predictions/`
- Training curves, timelines, and comparison plots: `outputs/figures/`
- Model checkpoints and training histories: `checkpoints/`

Re-running the notebooks updates these generated files. Training can take a long time, especially on CPU; keep the notebook kernel running until it finishes.
