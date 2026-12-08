# Crop Doctor

Tomato leaf disease detection with Telugu voice output.

A user uploads a photo of a tomato leaf. The model predicts the disease (or healthy), shows its confidence, and speaks the result in Telugu.

## Results

Test accuracy: **98%** on 244 held-out PlantVillage images (10 classes).

| Disease | Recall |
|---|---|
| Early blight | 93% |
| Bacterial spot | 97% |
| Late blight | 100% |
| Healthy | 100% |

Full table: see `results.txt`.

## Method

- Model: MobileNetV2 (transfer learning), then fine-tuned
- Data: PlantVillage tomato images from Kaggle, split into train/val/test
- Extra training images were added only to the training set, and exact copies of validation/test images were skipped
- Near-copy check: 0 of 244 test images had a close copy in training
- Class weights used to help weaker classes
- App: Gradio, with Telugu voice from gTTS

## Files

- `Crop_Doctor.ipynb`: training and app code
- `crop_doctor_v2.keras`: trained model
- `classes.json`: class names
- `results.txt`: test results table

## How to run

1. Open the notebook in Google Colab.
2. Put `crop_doctor_v2.keras` and `classes.json` in your Google Drive (My Drive).
3. Run the app cell, allow Drive access, upload a leaf photo.

## Limitations

- PlantVillage photos have plain backgrounds. Accuracy on real field photos is likely lower and has not been tested yet.
- The model only knows these 10 tomato classes. Other plants or objects may get a wrong disease name.
- Telugu disease names should be checked by an agriculture expert.
- Not a replacement for advice from an agriculture officer.

## Dataset

PlantVillage dataset from Kaggle (not included in this repository).
