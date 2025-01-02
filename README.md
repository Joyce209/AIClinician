# README #

### The *H. Pylori* AI Clinician ###

This repository contains Jupyter notebooks for the *H. Pylori* AI Clinician, a novel reinforcement learning method designed to assist in clinical decision-making for *H. pylori* infection treatment. The project demonstrates data preprocessing, model training, and validation, as well as simulations using artificial data to showcase the model's utility.

Version 1.0.0

#### Project Structure ####

1. **H. Pylori AI Clinician Simulation.ipynb**: Simulates the model's decision-making on artificial data, allowing users to visualize and test the method.
2. **H. Pylori AI Clinician Data Preparation.ipynb**: Prepares the input dataset for training and validation. Note: The dataset used in this project is not publicly accessible.
3. **H. Pylori AI Clinician Model.ipynb**: Implements the reinforcement learning algorithm, trains the model, and validates its performance.

Note: Notebooks 1 and 2 require the Hp-EuReg dataset which is currently not publicly available. To impement the AI Clinician methodology for other purposes and validation, we recommend cloning and running the third notebook which relies on simulated data generated within the notebook.

### Package Requirements ###

This project relies on Python version 3.8 or later. 

The notebooks rely on the following Python packages:

Standard libraries:</br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- math, random, collections, itertools, os</br>
Visualization:</br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- matplotlib, seaborn, dataframe_image</br>
Scientific Computing and Data Handling:</br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- numpy, pandas, scipy</br>
Machine Learning:</br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- sklearn (RandomForestClassifier, StratifiedKFold, etc.)</br>
Deep Learning:</br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- torch</br>
Miscellaneous:</br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- textwrap</br>

### Cloning Simulation Notebook ###

git clone https://bitbucket.org/iAnalytica/aiclinician/src/main/hpylori-ai-clinician.git</br>
cd hpylori-ai-clinician

pip install numpy pandas matplotlib seaborn torch dataframe_image scikit-learn


### Performance Note ###

The project is configured to run on CPU by default to optimize performance during frequent data transfer operations. For users interested in GPU acceleration, this can be modified in the notebooks by changing the device variable.

### License ###

This project is released under the MIT License. See the LICENSE file for details.

### Contact ###

**Name:** Kyle Higgins</br>
**Role:** Notebook Author</br>
**Affiliation:** Imperial College London</br>
**Email:** ksh22@ic.ac.uk</br>

**Name:** Dr. Kirill Veselkov</br>
**Role:** Corresponding Author, Manuscript</br>
**Affiliation:** Imperial College London</br>
**Email:** kirill.veselkov04@imperial.ac.uk</br>