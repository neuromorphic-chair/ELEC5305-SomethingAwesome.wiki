## Data preparation
For this project a new dataset was created. It contains 62 black metal songs and 229 death metal songs. The music is classified by a simple criteria:
* **Black Metal—** songs produced by archetypal 2nd wave black metal bands in the 90s. Includes two bands: Mayhem and Emperor.
* **Death Metal—** songs produced by archetypal Floridian death metal bands in the 80s. Includes bands: Death, Morbid Angel, Possessed, Pestilence, Obituary.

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

## What features are being learned?
After finishing this epoch of ML training, I wondered what features were actually the most influential for the ML models. What distinguished the two classes the most? To start with, I re-explored the PCA to see what features influenced its new dimensions. This correlation is shown below

<img src="https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/blob/ccaba809e00a5bb3f05219b666223cc88d08a05a/Reports/PCcorrelation.PNG" alt="Your image title" width="500"/>

And the histogram for the features which influenced each new axis (of 35 axes) the most is shown below

<img src="https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/blob/ccaba809e00a5bb3f05219b666223cc88d08a05a/Reports/PChist.PNG" alt="Your image title" width="500"/>

This analysis revealed that features 95 and 132 were the most influential on the new axes. These features correspond to mfcc_6_skew and tempo.
* **Skewness** is a measure of the asymmetry of a probability distribution of a real-valued random variable about its mean.
* **Mel frequency cepstral coefficients** are used to describe the spectral envelope of a signal, sometimes equated to timbre. The Mel scale is preferred as it emphasises auditorily relevant frequencies. Ceps = spec backwards. MFCC extraction involves windowing a signal, applying DFT, taking the log magnitude, warping the frequencies to a Mel scale, and then applying an inverse discrete cosine transform (DCT). My notes for MFCCs can be found [here](https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/wiki/Mel-Frequency-Cepstral-Coefficients-(MFCCs)).

Converting back to frequency from MFCC_6 would allow me to hone in on the culprit signal of interest.

Min values were also explored for anti-correlation but they were more sparse (about 11 features shared the most negative correlation).