# Deepfack

## Deepfake Detection using Deep Learning

This repository contains a Django application for estimating whether uploaded
images or videos contain real or synthetic media. Video predictions use a
ResNeXt50 + LSTM model; image analysis combines a full-image AI-source detector
with a human-face image classifier when a human face is detected.

Automated results are estimates, not forensic proof. Models can abstain or be
wrong on unfamiliar generators, media edits, animals, or other out-of-domain
content.

## Current features

- Upload common image and video formats through the Django web application.
- Sample video frames across the clip and show a frame dashboard with
  thumbnails, timestamps, detector estimates, counts, and Real/Fake/Inconclusive
  filters.
- Compare full-frame AI-source estimates with the video and human-face models.
- Fine-tune the image classifier using a labeled dataset and report held-out
  fake recall, including false-real counts.

The full-image detector analyzes animal-containing images and frames, but its
animal-specific accuracy has not been validated. The face-crop detector is for
human faces only; animal faces are not localized.

## Repository layout

| Path | Purpose |
| --- | --- |
| [`Django Application/`](./Django%20Application/) | Django application, templates, static assets, and model directories |
| [`Model Creation/`](./Model%20Creation/) | Video training notebooks and image-detector fine-tuning workflow |
| [`Documentation/`](./Documentation/) | Project documentation |

## Requirements

- Python 3.11 recommended for the pinned dependencies in
  [`requirements.txt`](./Django%20Application/requirements.txt).
- The checkpoints listed below. Model files are excluded from Git by the
  Django application's `.gitignore` and must be obtained separately.

### Model checkpoints

| Detector | Required location | Source |
| --- | --- | --- |
| Video ResNeXt50 + LSTM | `Django Application/models/model_*.pt` | [Project model downloads](https://drive.google.com/drive/folders/1UX8jXUXyEjhLLZ38tcgOwGsZ6XFSLDJ-?usp=sharing) |
| General AI-source image detector | `Django Application/models/general_image_detector/multi-provider-source-v12.npz` | [RAIW source classifier](https://huggingface.co/wiltodelta/raiw-source-classify) |
| Human-face image detector | `Django Application/models/image_detector/` | [Deepfake vs. real image detector](https://huggingface.co/dima806/deepfake_vs_real_image_detection) |

The app's video frame selector requires a matching `.pt` checkpoint for the
requested sequence length. The image detectors can be unavailable independently;
the results page reports which estimates were produced.

## Run locally (Windows PowerShell)

### 1. Get the code and enter the application folder

If you have not cloned the repository yet:

```powershell
git clone https://github.com/vetrivelce27-cse/Deepfack.git
Set-Location ".\Deepfack"
```

For an existing checkout, just navigate to its root folder. Then enter the
Django project:

```powershell
Set-Location ".\Django Application"
```

### 2. Create and activate a Python environment

Python 3.11 is recommended for the pinned dependencies:

```powershell
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks activation, allow scripts for this terminal only, then
activate the environment again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

### 3. Download and place the model checkpoints

The model files are ignored by Git, so a fresh clone needs the files copied
into these locations:

```text
Django Application/
  models/
    model_87_acc_20_frames_final_data.pt
    model_89_acc_40_frames_final_data.pt
    model_90_acc_60_frames_final_data.pt
    model_97_acc_80_frames_FF_data.pt
    model_93_acc_100_frames_celeb_FF_data.pt
    general_image_detector/
      multi-provider-source-v12.npz
    image_detector/
      config.json
      preprocessor_config.json
      model.safetensors
```

Get the video checkpoints from the [project model downloads](https://drive.google.com/drive/folders/1UX8jXUXyEjhLLZ38tcgOwGsZ6XFSLDJ-?usp=sharing).
Download the general image checkpoint from [RAIW source classifier](https://huggingface.co/wiltodelta/raiw-source-classify)
and the human-face checkpoint from [Deepfake vs. real image detector](https://huggingface.co/dima806/deepfake_vs_real_image_detection).
Use a video checkpoint whose frame count matches the sequence length selected
in the upload form. The detectors are checked independently; missing image
checkpoints limit which estimates the app can show.

### 4. Initialize the database and start Django

From `Django Application` with the virtual environment active:

```powershell
python manage.py migrate
python manage.py check
python manage.py runserver
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). Upload an image or video
and select **Start analysis**. For video, choose a sequence length supported by
the downloaded video checkpoint; the result page displays sampled-frame cards
with timestamps and detector labels. The upload limit is 1 GiB.

The app defaults to development mode and creates a temporary secret key for a
local run. For production, set `DJANGO_DEBUG=false`, provide a private
`DJANGO_SECRET_KEY`, configure allowed hosts and deployment settings, and use a
production WSGI server rather than `runserver`.

### 5. Optional: use a reviewed fine-tuned image checkpoint

After following the [image fine-tuning steps](./Model%20Creation/Readme.md) and
reviewing test metrics, set the model directory in the same PowerShell session
before starting Django:

```powershell
$env:DEEPFAKE_IMAGE_MODEL_DIR = (Resolve-Path ".\models\image_detector_retrained").Path
python manage.py runserver
```

The new checkpoint is kept separate from the default model. Restart Django
after changing the environment variable.

## Fine-tune the image detector

Training requires a labeled image dataset; none is included in this repository.
The current script requires `train`, `validation`, and `test` splits, each with
real images and both fake categories:

```text
dataset/
  train/
    real/
    fake/
      ai_generated/
      face_manipulated/
  validation/  # same class/category folders
  test/        # same class/category folders
```

Keep related images from the same person, source video, or generation run in
only one split. When possible, reserve entire generators or manipulation
sources for validation/test. From the repository root, run:

```powershell
& ".\Django Application\venv\Scripts\python.exe" ".\Model Creation\train_image_detector.py" --dataset-dir "D:\path\to\dataset"
```

The script selects checkpoints using validation fake-class F1, then fake recall
and accuracy. It reports test metrics by fake category/source, including
`false_real_count` for fake samples classified as real. This measures only the
provided test set; it does not guarantee performance on unseen generators or
animals. See [`Model Creation/Readme.md`](./Model%20Creation/Readme.md) for
dataset details and activation instructions.

Training saves a separate checkpoint under
`Django Application/models/image_detector_retrained`; it does not overwrite the
current model. To use it after reviewing the test results, set
`DEEPFAKE_IMAGE_MODEL_DIR` to that directory's absolute path and restart Django.

## Tests

```powershell
Set-Location ".\Django Application"
.\venv\Scripts\python.exe manage.py test ml_app
Set-Location ..
& ".\Django Application\venv\Scripts\python.exe" -m unittest discover -s "Model Creation" -p "test_train_image_detector.py" -v
```

## Ownership and acknowledgements

- **Current repository:** [`vetrivelce27-cse/Deepfack`](https://github.com/vetrivelce27-cse/Deepfack)
- **Original project owner and author:** [Abhijit Jadhav (@abhijitjadhav1998)](https://github.com/abhijitjadhav1998)
- **Original project maintainer contributor:** [Vishwesh Thonte (@vthonte)](https://github.com/vthonte)

The current repository is a fork of the original project. See the repository's
[`LICENSE`](./LICENSE) and the model-provider pages for their respective
licenses and terms.
