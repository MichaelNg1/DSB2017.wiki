# Singular Value Decomposition (SVD)
The SVD is one the most commonly used mathematical techniques seen in machine learning, signal processing, and other applied math fields. To fully understand what the purpose of SVD is (and subsequently why Principal Component Analysis is useful), we need to understand how the SVD of a matrix is derived. The goal of this tutorial, however, is not to be a rigorous proof on all aspects of PCA and SVD, but to give better intuition as to what purpose these operations serve. Basic understanding of Linear Algebra will be assumed.

The SVD, as the name implies, is a decomposition of a matrix into several components. As an example, consider any arbitrary matrix **_A_** whose dimension is _n_ x _d_. The SVD of **_A_** is:

**_A_** = **_U_** **_S_** **_V_**^T

If you want a more detailed (and rigorous) account on SVD and PCA, here are detailed notes by [Daniel Hsu](http://www.cs.columbia.edu/~djhsu/coms4772-f16/lectures/notes-pca.pdf) (Columbia University)