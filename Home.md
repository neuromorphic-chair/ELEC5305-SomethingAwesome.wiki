# Classifying metal genres using CNNs on time-frequency representations

TODO: Project description

[<img src="https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/blob/701dca63198298cac8c29c599467901aab09bb3c/Reports/Spectral-roll-off2.png" alt="Your image title" width="500"/>](http://google.com.au/)

## Data exploration (MATLAB)


## Exploring prior work (Python)
To see music classification scripts in action, I decided to test [Hguimaraes](https://github.com/Hguimaraes/gtzan.keras)'s script which allows a sample song to be classified into one of 10 genres. I created a new conda environment for this using python 3.10 and installed librosa and tensorflow. Hguimaraes had two models available, a CNN and an SVM.

Testing the CNN with a [death metal song](https://youtu.be/2gDNvMzfUtU):
```
python app.py -t dl -m ../models/custom_cnn_2d.h5 -s ../data/samples/Vader.Into.Oblivion.mp3
```

Results:
```
../data/samples/Vader.Into.Oblivion.mp3 is a metal song most likely genres are:
[('metal', 0.77), ('rock', 0.18), ('classical', 0.02)]
```
Hguimaraes's scripts are re-purposed for the challenge of metal sub-genre classification in a later section.

## Data preparation
For this project a new dataset was created. It contains 62 black metal songs and 229 death metal songs. 

## Re-purposing existing work
### Classical machine learning (Python)
Since code was already available to analyse music genres by their audio features (e.g. centroid, roll-off, flux, etc.) using classical machine learning, such a model was trained for this new dataset. In total, 134 audio features were extracted, which included summary statistics for:
* Spectral centroid
* Spectral roll-off
* Spectral flux (onset strength)
* Spectral contrast
* Spectral bandwidth
* Spectral flatness
* Zero crossing rate (ZCR)
* Root-mean square (RMS) ~ energy
* Sample Silence
* 13 x MFCCs
* Tempo (beats per minute)

The results of a variety of classical machine learning methods for my dataset are shown here.
[<img src="https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/blob/6e1a6dc5538aad6e3497954701c718e41b4b9ee5/Reports/ClassicalResults.png" alt="Your image title" width="500"/>]

And the confusion matrix for the Support Vector Machine is shown here.

![](https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/blob/f721030b3631c3dfd417ce5bdb653e3e7e8ad60c/Reports/ClassicalMatrix.PNG)

## Selecting a CNN

## Tuning the hyper-parameters
