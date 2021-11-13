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

## Classical Machine Learning
Go to [Classical Machine Learning chapter](https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/wiki/Classical-Machine-Learning).

## Deep Learning
