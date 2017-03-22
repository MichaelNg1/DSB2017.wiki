Welcome to the DSB2017 wiki!

This wiki is designed to compile all concepts/algorithms used to analyze the Data Science Bowl (DSB) 2017 data set. 

## References

### Sparse Representation via Linear Dictionary Models
These articles look at linear models to robustly classify images by exploiting the sparse structure of the data. This method is quite impractical outside the laboratory setting, however, because it requires pixel-perfect alignment among the same class of images (except in [2] where they attempt to rectify this issue). To understand the motivation for using Convolutional Dictionary learning and subsequently Convolutional Neural Networks, these articles are a good introduction to some structural analysis of the data. The general idea is that the CT images are inherently low rank and so the "average healthy" cross-section could be represented by some dictionary where anomalies (e.g. calcified objects, lesions, etc.) would be detected as "errors." More details regarding this idea will be provided in the future.

1. [Robust Face Recognition via Sparse Representation (2009)](http://www.columbia.edu/~jw2966/papers/WYGSM09-PAMI.pdf)
2. [Towards a Practical Face Recognition System: Robust Alignment and Illumination by Sparse Representation (2012)](http://www.columbia.edu/~jw2966/papers/WWGZMM12-PAMI.pdf)
3. [Sparsity and Robustness in Face Recognition: A tutorial on how to apply the models and tools correctly (2011)](https://arxiv.org/pdf/1111.1014.pdf)

### Convolutional Dictionary Learning
Warning: the Yan LeCunn paper doesn't produce nice reproducible results.

1. [Learning Convolutional Feature Hierarchies for Visual Recognition (2010)](http://papers.nips.cc/paper/4133-learning-convolutional-feature-hierarchies-for-visual-recognition.pdf)

### Convolutional Neural Networks

1. [U-Net: Convolutional Networks for Biomedical Image Segmentation (2015)](https://arxiv.org/pdf/1505.04597.pdf)