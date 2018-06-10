**This project implements a fully-connected deep learning network to solve high-dimensional non-convex cost function. All code is written in C++, and it does not use any popular deep learning framework in order to for our future expansion and special customization.**

## Current Progress:

1  Supported Layer:
   
* Input Layer
* Fully-connected Layer
* ReLU Layer
* Loss Layer
   
2  Support Gaussian and Xavier Initialization;

3  Support any width, any number of above supported layers;

4  Support any user-defined high-dimensional Loss function. User only needs to change its forward loss function and backward gradient function in the Loss layer for user's specific function.

## Current Problems:

At output dimension is bigger than 30, there are diverge problem. I will add normalization layer to solve this problem next Saturday.
