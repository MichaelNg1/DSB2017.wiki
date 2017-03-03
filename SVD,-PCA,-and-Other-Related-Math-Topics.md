# Singular Value Decomposition (SVD)
> WARNING: This page is a "side-project" to clearly explain certain concepts in layman's terms; however, with the absence of a good equation editor, this page might not be completed here. See the reference for a good introduction.

### Overview
The SVD is one the most commonly used mathematical techniques seen in machine learning, signal processing, and other applied math fields. To fully understand what the purpose of SVD is (and subsequently why Principal Component Analysis is useful), we need to understand how the SVD of a matrix is derived. The goal of this tutorial, however, is not to be a rigorous proof on all aspects of PCA and SVD, but to give better intuition as to what purpose these operations serve. Basic understanding of Linear Algebra will be assumed.

### Introduction
The SVD, as the name implies, is a decomposition of a matrix into several components. As an example, consider any arbitrary matrix **_A_** whose dimension is _n_ x _d_. We want to ultimately show that the SVD of **_A_** is:

![](http://mathurl.com/hxos675.png)

where **_U_**, **_V_**, and **_S_** are the left-hand singular vectors, right-hand singular vectors, and singular values, respectively. Many details are omitted here, but by the end of this tutorial, the meaning of each term will be (hopefully) clearer.

To begin our journey, recall from Linear Algebra class one of the definitions of eigenvalues and eigenvectors. Given the same matrix **_A_**

INTRODUCTION TBD

### Summary
PROOF SUMMARY TBD

By keeping the largest singular vectors and the respective left/right-hand singular vectors, we can actually reconstruct the original matrix **_A_** with little error.

### References
If you want a more detailed (and rigorous) account on SVD and PCA, here are detailed notes by [Daniel Hsu](http://www.cs.columbia.edu/~djhsu/coms4772-f16/lectures/notes-pca.pdf) (Columbia University)