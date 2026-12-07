# Reproducing Instruction

## 1. Install Dependencies

Create and activate a virtual environment (python 3.13 recommended), then install the required packages:

```bash
pip install -r requirements.txt
```

## 2. Navigate to the Reproduction Directory
```bash
cd reproduce
```

## 3. Run notebooks files
Run  .ipynb files in order:
1_xplo.ipynb; 2_train_model.ipynb; 3_adv_train.ipynb; 4_draw_plots.ipynb

Run cellss from top to bottom. The cleaned dataset, trained models, metrics will be save to recent path.

## 4. About repo
A game success-tier classifier. folder final_results/ include pre-run notebooks and results. reproduce/ includes clear notebooks, ready to run and reproduce the experiment. docs/ includes slides and report.