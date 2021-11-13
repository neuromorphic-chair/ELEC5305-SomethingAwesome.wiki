## Data preparation
For this project a new dataset was created. It contains 62 black metal songs and 229 death metal songs. The music is classified by a simple criteria:
* **Black Metal---**Songs produced by archetypal 2nd wave black metal bands in the 90s. Includes two bands: Mayhem and Emperor.
* **Death Metal---**Songs produced by archetypal Floridian death metal bands in the 80s. Includes bands: Death, Morbid Angel, Possessed, Pestilence, Obituary.
Overall, live recordings were avoided, however demos and splits (with like-sounding bands) were included.

## Classical machine learning (Python)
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

A principle component analysis for the audio features was performed with the results below. This data shows some segmentation of the two classes and hence a method of learning to distinguish them. Pursuing machine learning based on these audio features is valid.

<img src="https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/blob/d5a8a7f446ed86bb07fed1be66ef774be607065d/Reports/PCA.PNG" alt="Your image title" width="300"/>

The results of a variety of classical machine learning methods for my dataset are shown here.

<img src="https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/blob/6e1a6dc5538aad6e3497954701c718e41b4b9ee5/Reports/ClassicalResults.png" alt="Your image title" width="500"/>

And the confusion matrix for the Support Vector Machine is shown here.

<img src="https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/blob/f721030b3631c3dfd417ce5bdb653e3e7e8ad60c/Reports/ClassicalMatrix.PNG" alt="Your image title" width="200"/>

The confusion matrix reveals a blatant issue with the training so far, and that is that the dataset is unbalanced (has too many more examples of one class than the other). Therefore, I should source more data for the smaller class and re-evaluate the results. A discussion over why balancing by culling the dataset is actually overall less beneficial than keeping an unbalanced dataset can be found [here](https://stats.stackexchange.com/questions/227088/when-should-i-balance-classes-in-a-training-data-set).