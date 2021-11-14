# Machine Learning for Music Subgenre Classification

This wiki accompanies a project for the fulfillment of ELEC5305 Acoustics, Speech and Signal Processing 2021 Semester 2 _Something Awesome_ project. In this project, I explore classical machine learning and deep learning methods for classifying sub-genres of metal.

## Rationale
Music genre classification has traditionally been performed by inputting handcrafted audio features (e.g. Mel Frequency Cepstral Coefficients) into machine learning classifiers (e.g. support vector machines or k-nearest neighbours) to make classifications into broad genres. However, subgenres are harder to classify as audio features are less distinguishable within genre groups (see Figure 1). I propose the use of newer deep learning techniques that use a 2D representation of an audio signal (Mel spectrograms) as input to discover the features for best distinguishing between two extreme metal subgenres: black metal and death metal. This will allow the model to discover features that have not been specifically handcrafted which could aid in distinguishing sub-genres within a genre.

[<img src="https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/blob/701dca63198298cac8c29c599467901aab09bb3c/Reports/Spectral-roll-off2.png" alt="Your image title" width="400"/>](http://google.com.au/)

_Figure 1. Spectral roll-off (the frequency at which 90% of the signal energy is below) for various 20 second segments of black metal songs, death metal songs, and a control song._

You can read my full project proposal [here](https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/blob/2ae51cfacbac4b04b7b85de36b18b35da1c3e449/Reports/ELEC5305_Something_Awesome_Proposal.pdf).

## Prior Work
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

## Classical Machine Learning
Go to [Classical Machine Learning chapter](https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/wiki/Classical-Machine-Learning).

## Deep Learning
Go to [Deep Learning chapter](https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/wiki/Deep-learning).