Notes taken from a Valerio Valardo [video](https://youtu.be/4_SH2nfbQZ8).

* The Cepstrum (wordplay on spectrum) was developed in the 60s by MIT for seismic signals.
* Cepstrum audio feature is particularly good for speech recognition and identification, and now music information retrieval.
* Process: time-signal -> spectrum -> log-amplitude spectrum -> cepstrum (this last step is achieved by either DFT or iDFT according to this [forum](https://dsp.stackexchange.com/questions/5940/mfcc-process-confusion)). In practicality, a discrete cosine transform is used as it results in a real signal with coefficients that are decorrelated.
