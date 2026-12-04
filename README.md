# MPHY0058 Week 7 lab: MRI images in Python

## What is in this folder

| File | What it is for |
|---|---|
| `SETUP_GUIDE.md` | Check your `MPHY0058_environment`, connect it to VS Code, set up Git; troubleshooting |
| `00_check_environment.ipynb` | Checks your setup and ends with **Environment OK** when everything works |
| `01_nifti_codealong.ipynb` | The lab notebook: fill in the `____` blanks as we code along |
| `NUMPY_NIBABEL_NOTES.md` | **Look-up notes** for the NumPy and NiBabel functions used in the labs, with examples and common error messages |
| `mri_helpers.py` | Helper functions for displaying images and checking grids. Keep it next to the notebooks |
| `data/` | The MRI scan, masks and extra images used in the lab. Keep this folder next to the notebooks |
| `MPHY0058_environment.yml` | A copy of the module environment file from the earlier install session, in case you need to rebuild |

## Before the lab

You installed Miniforge and `MPHY0058_environment` in an earlier lab session.

1. Follow `SETUP_GUIDE.md`, steps 1–7, to check the environment and connect it to VS Code.
2. Open `00_check_environment.ipynb` in VS Code, select the **MPHY0058_environment** kernel and choose **Run All**.
3. If it prints **Environment OK**, you are ready, and you can start the lab notebook as soon as you arrive.
4. If it doesn't, come to the first 45 minutes of the lab, which is a setup clinic. Bring your laptop and charger, and note the error message.

**The Week 7 lab clinic is the only supported setup session for these weeks.** After it, use `SETUP_GUIDE.md` (including its troubleshooting section) to fix any further problems yourself.

## In the lab

Open `01_nifti_codealong.ipynb`. Run the cells in order with **Shift + Enter**, replacing each `____` with the missing code. If you're new to NumPy or NiBabel, keep `NUMPY_NIBABEL_NOTES.md` open beside the notebook (in VS Code, **Ctrl/Cmd + Shift + V** shows it formatted). Most cells end with a check that prints **✓ Correct** or a hint. The optional additional tasks at the end are for anyone who finishes early. A solutions notebook is released after the lab.

## The data

The MRI scan is `data/example4d.nii.gz`, an unchanged copy of the example image from NiBabel's *Getting Started* tutorial (NiBabel and its examples are MIT-licensed; see `data/NIBABEL_LICENSE.txt`). The other files in `data/` were made from it for this lab:

- `brain_mask.nii.gz`: the brain region (the core lab mask)
- `brain_mask_shifted.nii.gz`: the same region stored on a shifted grid (additional task A1)
- `example_thick_slices.nii.gz` and `brain_mask_thick.nii.gz`: a version with every second slice (additional task A2)

## Good habits from day one

- Keep each notebook in the same folder as `mri_helpers.py` and `data/`.
- Before you finish, use **Restart** then **Run All** to check that your notebook runs from top to bottom. Your coursework notebook must do this too.
- Use `MPHY0058_environment` for all labs and the coursework. It also contains packages used elsewhere in the module, but the ML coursework allows only numpy, matplotlib, nibabel and scikit-learn.
