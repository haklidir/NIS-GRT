# NIS-GRT

MATLAB code for estimating geothermal reservoir temperatures from hydrogeochemical measurements in Western Anatolia, Türkiye.

The study compares two ways of reporting reservoir temperature. Regression gives a numerical estimate in °C. Classification assigns a temperature band defined in the study as low (20–40 °C), medium (40–60 °C) or high (above 60 °C).

## Running the MATLAB scripts

Both scripts expect `dataTrainZ` and `dataTestZ` in the MATLAB workspace. Load the training and test data for the selected task before running the script. Check the variable names in the supplied MAT files with `whos -file filename.mat`. Set the corresponding directory as the MATLAB current folder so the script can find its helper functions and test data.

| Task | Entry point | Default model | Alternative |
| --- | --- | --- | --- |
| Regression | [ResTempReg.m](Regression/ResTempReg.m) | Linear regression | Linear support vector machine |
| Classification | [ResTempClass.m](Classification/ResTempClass.m) | Support vector machine | k-nearest neighbours |

To switch models, change both the training call and the corresponding prediction call in the script. The alternative lines are commented out.

The regression script reads `TempTest.txt` and plots predicted and measured temperatures. The classification script reads `TempTestClass.txt` and calls `plotConfMat` to display the confusion matrix. If that plotting helper is unavailable, inspect the matrix directly with `confusionmat(TempTestClass, TempTestPr)`.

The [Classification](Classification/) folder also contains the training and test preparation scripts for the recurrent neural network experiments.

## Authors

- Füsun S. Tut Haklıdır, Department of Energy Systems Engineering, Istanbul Bilgi University, Istanbul, Türkiye — fusun.tut@bilgi.edu.tr
- Mehmet Haklıdır, TÜBİTAK BİLGEM, Gebze, Kocaeli, Türkiye — mehmet.haklidir@tubitak.gov.tr
