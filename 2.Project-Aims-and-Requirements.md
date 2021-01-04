## Project Aims and Requirements

### TASK 1
1.1) Analysis of the most relevant works and state-of-art techniques related with the case study, possibly referring to the CBIS-DDSM dataset. Some inspiration to solve subsequent tasks may come from existing research works. 

### TASK 2: [**Scratch_CNN.ipynb**], one or more ipynb files
2.1) Development of a classification model for discriminating between **2 classes: masses and calcification**. Design and development of an ad-hoc CNN architecture (training from scratch). 

2.2) Development of a classification model for discriminating between **2 classes: benign and malignant** diagnosis. Design and development of an ad-hoc CNN architecture (training from scratch). 

### TASK 3: [**PreTrained_CNN.ipynb**], one or more ipynb files

3.1) Development of a classification model for discriminating between **2 classes: masses and calcification**. Usage of at least one pre-trained state-of-the-art architecture.

3.2) Development of a classification model for discriminating between **2 classes: benign and malignant**. Usage of at least one pre-trained state-of-the-art architecture. 

### TASK 4:  [**BaselineCNN.ipynb**] one or more ipynb files
4.1) Development of a classification model for discriminating the **abnormality type (mass v calcification)** or the **diagnosis (benign v malignant)**, using **pre-trained or from-scratch CNN**. The model must exploit the **baseline patches** (e.g. feeding model with both abnormality and baseline patches, siamese architecture, ...)

### TASK 5:  [**Ensemble.ipynb**]
5.1) Development of a composite classifier (Ensemble of Neural Networks) to boost classification performance.  The notebook will load *different* already trained models (or their prediction) and will compute the output of the composite classifier. 


## General Goals

**The general goals of the final project are the following**:
- Solve classification problems with pretrained and from-scratch CNNs.
- Discuss classification results for the different classification problems.
- Evaluate the influence of providing the model with the baseline patches, other than just the abnormality patches, for the classification of abnormality type or diagnosis.
- Evaluate the consequences of resorting to ensemble solutions, highlighting the accuracy gap between the base classifiers and the composite classifier. Report in a compact manner (and adequately discuss) the performance of the composite classifier w.r.t. those of its base classifiers.
- Demonstrate mastery of deep learning basic concepts (model selection, evaluation of underfitting / overfitting in this case study, application of regularization techniques)

Furthermore, it will be particularly appreciated:
  - Creativity
  - Usage of algorithms, techniques and architectures that were not presented during the course
  - Adoption of techniques (e.g. architectures, preprocessing techniques, procedures) inspired by the literature. The inspiring works must be properly referenced.
  - High performance models: do not fit your model (params or hyperparams) on the provided *public test set*: your notebook will be tested replacing the *public test set* with a *private test set*, (as often it happens in Kaggle competitions)

