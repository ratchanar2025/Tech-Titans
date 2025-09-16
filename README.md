README - Run Evaluation on Google Colab
=======================================

This guide explains how to run evaluate.py inside Google Colab
using a dataset and trained model stored on GitHub or Google Drive.

------------------------------------------------------------
1. OPEN GOOGLE COLAB
------------------------------------------------------------
- Go to https://colab.research.google.com/
- Create a new Python notebook.

------------------------------------------------------------
2. CONNECT TO GITHUB (OPTION A)
------------------------------------------------------------
If your dataset and scripts are on GitHub:

# Clone your repo
!git clone https://github.com/USERNAME/REPOSITORY.git
%cd REPOSITORY/

------------------------------------------------------------
3. CONNECT TO GOOGLE DRIVE (OPTION B)
------------------------------------------------------------
If your dataset or model is on Google Drive:

from google.colab import drive
drive.mount('/content/drive')

# Navigate to your files
%cd /content/drive/MyDrive/path/to/project/

------------------------------------------------------------
4. INSTALL DEPENDENCIES
------------------------------------------------------------
Run this cell to install required packages:

!pip install tensorflow scikit-learn pandas matplotlib pillow jinja2 psutil

------------------------------------------------------------
5. VERIFY FILES
------------------------------------------------------------
You should now have:
- evaluate.py
- model.h5   (your trained model)
- dataset/   (your evaluation dataset, organized by class folders)

------------------------------------------------------------
6. RUN THE EVALUATION
------------------------------------------------------------
Use the following command:

!python evaluate.py --dataset ./dataset --model model.h5 --out report.html --team "Tech-Titans"

Arguments:
--dataset   Path to dataset directory
--model     Path to trained model (.h5)
--out       Path to output HTML report
--team      Optional team name for report

------------------------------------------------------------
7. DOWNLOAD OR VIEW REPORT
------------------------------------------------------------
- The output file will be: report.html
- To download from Colab:

from google.colab import files
files.download("report.html")

- Or, if using Google Drive, save report there and open in your browser.

------------------------------------------------------------
NOTES
------------------------------------------------------------
- Replace USERNAME and REPOSITORY with your GitHub repo details if cloning.
- Make sure model.h5 and dataset/ are accessible in Colab.
- Do not share your GitHub personal access token or Drive links publicly.
