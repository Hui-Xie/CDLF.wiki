**This project implements a fully-connected deep learning network to solve high-dimensional non-convex cost function. All code is written in C++, and it does not use any popular deep learning framework in order to for our future expansion and special customization.**

## Current Progress:

1  Supported Layer:
   
* Input Layer
* Fully-connected Layer
* ReLU Layer
* Loss Layer
* Normalization Layer
   
2  Support Gaussian and Xavier Initialization;

3  Support any width, any number of above supported layers;

4  Support any user-defined high-dimensional Loss function. User only needs to change its forward loss function and backward gradient function in the Loss layer for user's specific function.

## A Simple test

For a [4,5,5,6,10,20,30,100,1000] 9-layer fully-connected network(FC-ReLU-Norm), this network will get the correct solution in 5 min for a 1000-dimensional convex function Loss(X) = \sum_{i=0}^{999} (x_i - i)^2

## Example program:

Please refer the  RL_NonConvex.cpp
