# 🤎 Ayan – AI-Powered Baby Care Assistant

**Live website:** [Open Ayan](https://norman-lobby-consists-blanket.trycloudflare.com/)

> This is a temporary demo link. It works only while the project is running in Google Colab.

## Purpose

Parents of young children often struggle to tell what is wrong. Ayan is a web app that brings everyday baby care tools together and adds two experimental AI checks:

- **Skin check:** suggests which of 5 rash conditions a photo looks most like.
- **Cry check:** suggests which of 5 cry types a recording sounds most like.

It was built by **Noor Zaid** as a General Assembly Data Science capstone project, for parents and as a demonstration of decision support.

> ⚠️ **Ayan is not a medical device and does not give a diagnosis.** If you are worried about your baby, contact a doctor.

## How to use the app

1. Open the website.
2. Choose **Continue as Guest**, or create an account. Use test details only.
3. Open **AI Studio** from the side menu.

**Skin check**

1. Select the **Skin image** tab.
2. Upload a clear close-up of the affected skin (PNG or JPG).
3. Click **Analyse skin image**.

**Cry check**

1. Select the **Baby cry** tab.
2. Upload a recording (WAV, MP3, M4A or OGG).
3. Click **Analyse cry**.

The app shows the three closest matches with a model score. The score is **not** the chance that the result is correct. The first analysis takes longer while the model loads.

**Other features:** pregnancy tracker, mother's health, baby profile, medical records, calendar and educational resources.

## Model performance

| Task | Selected model | Test Macro F1 | Test accuracy |
|---|---|---:|---:|
| Skin (500 images) | PanDerm-Large + classification head | 0.561 | 57.2% |
| Cry (50 clips) | Audio Spectrogram Transformer + SVM | 0.814 | 82.0% |

## Limitations

- The skin model is below the project target of 0.80 and often mistakes scabies for chickenpox.
- Cry labels follow Dunstan Baby Language, which is not scientifically validated.
- Cry scores may be optimistic, and a simple baseline scored higher on the test set (0.898).

## Project files

- `GA_Ayan_Child_Health_Project.ipynb`: model training, evaluation and app launch cells.
- `GA-CAPSTONE-PROJECT.pptx`: project presentation.

## Data

[DermoPed](https://zenodo.org/records/20829589) (skin images) and [InfantCry-DBL](https://data.mendeley.com/datasets/x493z8nmwc/2) (cry recordings).

**Contact:** [github.com/NoorZaid](https://github.com/NoorZaid)
