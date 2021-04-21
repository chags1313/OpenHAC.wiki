# Welcome to the D-BAMLT wiki!


### Getting started
* [Extract digital biomarkers](https://github.com/chags1313/D-BAMLT/wiki/Extract-digital-biomarkers)
* [Train and save classifier](https://github.com/chags1313/D-BAMLT/wiki/Train-and-save-classifier)

<h1 align="Left">About</h1>
D-BAMLT is built on existing software packages used to quantify behavioral characteristics and build machine learning classifiers. Our goal is to decrease the barrier of entry in digital phenotyping to researchers, scholars, and citizen scientists trying to understand the relationship between clinical disorders and their behavioral manifestations. 

Through D-BAMLT, a user can objectively and sensitively measure behavioral characteristics such as facial activity, oculomotion, patterns of movement, body key points, and heart rate. From those behavioral characteristics, they can measure clinically meaningful symptomatology such as emotional expressivity, pain expressivity, and more. 

D-BAMLT also makes it possible to create, analyze, and extract new digital biomarker features with it’s machine learning classification tools. Combining behavioral characteristics with manual classifications, a user can create effective classifiers for behavioral manifestations such as pain, drowsiness, activity level, and atypical movement––among many others.



<h1 align="Left">Installation</h1>

The goal moving forward is to fully package D-BAMLT so anyone can use it. At present, you must do the following to use the program:
1. Clone this repository to your local device
2. Open python terminal
3. pip install -r requirements
4. python dbamlt.py

<h1 align="left">Features</h1>

<h1 align="left"><b>Digital biomarker extraction</b></h1>
 
 - Facial behavior
      - Facial landmarks
      - Facial landmark displacement
      - Action units
         - AU1: Inner brow raiser
         - AU2: Outer brow raiser
         - AU4: Brow lowerer
         - AU5: Upper lid raiser
         - AU7 Lid tightener
         - AU9: Nose wrinkler
         - AU12: Lip corner puller
         - AU15: Lip corner depressor
         - AU16: Lower lip depressor
         - AU20: Lip stretcher
         - AU23: Lip tightener
         - AU26: Jaw drop
         - AU45: Eyes closed
      - Emotional expressivity
         - Happiness
         - Sadness
         - Suprise
         - Fear
         - Anger
         - Disgust
         - Contempt
      - Overall expressivity
      - Pain expressivity
      - Facial asymmetry
   - Head movement
      - Euclidean head movement
      - Head pitch angle
      - Head yaw angle
      - Head roll angle
      - Angular head movement
   - Eye blink behavior
      - Eye aspect ratio
      - Eye blink times
      - Duration between blinks
   - Eye gaze directionality 
      - Eye coordinates
   - Facial tremor
   - Human body pose 
      - Body key points
         - Nose
         - Left eye
         - Right eye
         - Left ear
         - Right ear
         - Neck
         - Left shoulder
         - Right shoulder
         - Left elbow
         - Right elbow
         - Left wrist
         - Right wrist
         - Left hip
         - Right hip
         - Left knee
         - Right knee
         - Left ankle
         - Right ankle
   - Heart rate 

<h1 align="left"> <b>Classifier creation and deployment</b></h1>
  
  - Data preprocessing
   - Automated model comparisons
   - Model selection and assessment
      - Linear regression
      - K neighbors classifier
      - Naive bayes
      - Decision tree classifier
      - Support vector machine - linear kernal
      - Support vector machine - radial kernal
      - Gaussian process classifier
      - Multi layer perceptron classifier
      - Extra trees classifier
      - Extreme gradient boosting 
      - CatBoost classifier
      - Quadratic discriminant analysis
      - Random forest classifier
      - Stacked model (top 3 models)
      - Blended model (top 3 models)
   - Compare model metrics using loaded data
   - Analyze and plot model data
   - Save, load, and deploy









