# Counterfeit Banknote Classification, Explainability, and Alarm of forged text by OCR
Code is integrated into moneyDetectionFlassfier.ipynb to guide users go through the whole experiments, since this is not a large engineering project.

## Run the notebook

From the repository root, run the following commands in a Python virtual environment. Section 11 uses Apple Vision for OCR and requires macOS.

```bash
python -m pip install jupyterlab torch torchvision numpy pandas matplotlib -r requirements.txt
python -m jupyterlab moneyDetectionFlassfier.ipynb
```

In JupyterLab, select the same Python environment and choose **Run → Run All Cells**. The notebook reads the saved training runs by default. To retrain all four models, set `TRAIN_AGAIN = True` in the first code cell before running it.
