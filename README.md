# Ayan – AI-Powered Baby Care Assistant

General Assembly Data Science Capstone Project by **Noor Zaid**

**Live demo:** https://norman-lobby-consists-blanket.trycloudflare.com/
*(Temporary link: it works only while the Colab session is running.)*

> **Disclaimer:** Ayan is an educational support tool. It is **not** a medical diagnosis. Please consult a doctor about any health concern.

## Overview

Parents often struggle to tell what is wrong with their baby. Ayan is a prototype web app with two experimental AI tools:

- **Skin check:** classifies a photo of a child's rash into one of 5 conditions.
- **Cry check:** classifies a baby's cry into one of 5 Dunstan Baby Language categories.

## Part 1: Skin disease classification

- **Dataset:** [DermoPed](https://zenodo.org/records/20829589), split by patient (11,336 train, 500 validation and 500 test images).
- **Classes:** Maculopapular / Morbilliform Exanthema, Polymorphous Exanthema, Urticaria, Scabies, Chickenpox.

| Model | Val Macro F1 | Test Macro F1 | Test accuracy |
|---|---:|---:|---:|
| ConvNeXtTiny (fine-tuned) | 0.470 | 0.389 | 41.6% |
| **PanDerm-Large + classification head** | **0.572** | **0.561** | **57.2%** |
| MedSigLIP + Keras head | 0.532 | 0.533 | 55.4% |

The target of 0.80 Macro F1 was **not** reached. The selected model often mistakes scabies for chickenpox.

## Part 2: Infant cry classification

- **Dataset:** [InfantCry-DBL](https://data.mendeley.com/datasets/x493z8nmwc/2), 1,551 clips (1,250 train, 251 validation and 50 test).
- **Classes:** hunger (`neh`), sleepy (`owh`), discomfort (`heh`), wind / cramps (`eairh`), needs burping (`eh`).

| Model | Val Macro F1 | Test Macro F1 | Test accuracy |
|---|---:|---:|---:|
| MFCC + logistic regression (baseline) | 0.864 | 0.898 | 90.0% |
| Log-mel CNN | 0.842 | 0.878 | 88.0% |
| **AST + SVM (selected)** | **0.900** | 0.814 | 82.0% |
| YAMNet + Keras head | 0.787 | 0.661 | 68.0% |

AST was selected on validation Macro F1. It is not clearly better than the simple baseline, which scored higher on the small test set.

## Limitations

- Some skin classes have very few patients.
- The cry dataset has no infant ID, so the same baby may appear in training and test.
- Dunstan Baby Language is not scientifically validated.

## Repository contents

- `GA_Ayan_Child_Health_Project.ipynb`: data preparation, training, evaluation and the cells that run the app.
- `GA-CAPSTONE-PROJECT.pptx`: project presentation.

## How to run

1. Open the notebook in Google Colab with a GPU runtime.
2. To retrain, run the notebook from the top. MedSigLIP needs a Hugging Face token.
3. To run the app, place the saved models in Google Drive and `Ayan_Streamlit_App.zip` in **My Drive**, then run the last two cells.

The trained models and the app code are not included in this repository.

## Tools

Python, TensorFlow / Keras, PyTorch, Hugging Face, scikit-learn, librosa, Streamlit.

## Credits

[PanDerm](https://github.com/SiyuanYan1/PanDerm) (CC BY-NC-ND 4.0, non-commercial academic use), [MedSigLIP](https://huggingface.co/google/medsiglip-448), [AST](https://huggingface.co/MIT/ast-finetuned-audioset-10-10-0.4593) and [YAMNet](https://tfhub.dev/google/yamnet/1).
