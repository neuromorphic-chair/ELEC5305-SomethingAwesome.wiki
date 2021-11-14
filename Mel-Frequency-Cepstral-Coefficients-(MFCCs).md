Notes taken from a Valerio Valardo [video](https://youtu.be/4_SH2nfbQZ8).

* The Cepstrum (wordplay on spectrum) was developed in the 60s by MIT for seismic signals.
* Cepstrum audio feature is particularly good for speech recognition and identification, and now music information retrieval.
* Process: time-signal -> spectrum -> log-amplitude spectrum -> cepstrum (this last step is achieved by either DFT or iDFT according to this [forum](https://dsp.stackexchange.com/questions/5940/mfcc-process-confusion)). In practicality, a discrete cosine transform is used as it results in a real signal with coefficients that are decorrelated and less coefficients are required (reduced dimensionality).
* Periodicity in a spectrum implies harmonics in the time-signal. If a FT is taken of a spectrum this periodicity can be characterised.
* Cepstrum has x-axis of Quefrency with units of milliseconds.
* The largest peak in a cepstrum is the 1st rhamonic (equiv. of harmonic). It is associated with fundamental frequency of original waveform. This can be used for pitch detection. Peak reflects a strong harmonic in the original signal.
* In the log-spectrum of a time-signal, if the spectral envelope is taken, the peaks are known as formants and these carry the identity of a sound (timbre).
* Speech is the convolution of a vocal tract frequency response with the glottal pulse.
* Log amplitude spectrum allows us to subtract out the glottal pulse signal which has no speaker-specific information.
* MFCC order is lowest quefrency to highest. First 12-13 are most relevant which have information about formants and spectral envelope. Higher coefficients have information about the glottal pulse.