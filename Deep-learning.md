## 10-genre classification

To test the CNN network, the original network was run on the original 10 music genres. However, since the projected trainining time would take 8 hours on a CPU, the installation of NVIDIAs CUDA and CUDNN was used to allow a local GTX 1080 to be used for training. This introduced its own problems. Version control between CUDA, CUDNN, Python and the Torchvision was very problematic and required thorough investigation. Ultimately a conda environment with Python 3.7 and the latest versions of CUDA and CUDNN proved most compatible.

After ~ 3 hours the CNN was trained to a final accuracy of 0.8227 and validation accuracy of 0.736. This required reducing the batch size to 8 as the default batch size of 128 ran into memory issues with my video card.

Results of CNN on full test dataset:
![](https://github.com/neuromorphic-chair/ELEC5305-SomethingAwesome/blob/f23e18c17c41072e259dba611beda60f820e3d98/Reports/2songCNN-batch32-accuracy.png)
Likely overfitting which means the model is probably too complex for the problem. A simpler CNN would be a much better choice to ensure a lower generalisation accuracy.