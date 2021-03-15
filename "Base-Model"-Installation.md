This page highlights the aspects of the code that will need to be modified for it to run on your computer. 
The code should be applicable to any IDE, however, it was written using SPYDER.

The code needed for"basic model" is spread across 3 Python files for organizational purposes. However, one must execute the script "heat_transfer_main" to execute the model.

Setup Instructions:

1. Download folder "Basic_Model", ensure that all the files remain contained within the same folder

2. Change the file locations listed on lines 75 and 84. They should locate the files "Transmission_Membrane_coldtube" and "Reflection_Membrane_coldtube.xlsx" contained in the project folder

3. Make sure the packages pandas, xlsxwriter, CoolProp, scipy, and numpy are installed on your computer

If no code has been changed, the final two lines of the output should read:
[24.0, 23.45, 26.2, 23.55, 24.54, 24.15, 23.45, 24.57, 25.05]
Temp Error:  0.21333

Please leave a comment if any other problems are encountered so I can address them in this document. 