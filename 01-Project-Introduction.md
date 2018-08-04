**This project is a pure C++ deep learning framework. C++ has very good pointers and classes structure to represent layers in a deep learning network. The rich expressional capability and hardware-level running efficiency of C++ make it a very good candidate for a deep learning framework implementation, especially in high-end medical image applications, and some time-critical applications.**

## Current Progress:

1  Supported Layers:
   
* Input Layer
* Fully-connected Layer
* ReLU Layer
* Sigmoid Layer
* Loss Layer
* Normalization Layer
* 2D/3D/4D Convolution Layer
* Bias Layer
* Identity Layer (Residual Edge)
* Sum Layer: implement Y = \sum X_i
* Branch Layer: implement  Y_i = X. SumLayer and BranchLayer can support DAG network topo.

2  Supported features:
*  Support Gaussian and Xavier hidden parameter Initialization;
*  Support batchsize training;

3  Support any user-defined high-dimensional Loss function. User only needs to change its forward loss function and backward gradient function in the Loss layer for user's specific function.

## A Simple test

For a [4,5,5,6,10,20,30,100,1000] 9-layer fully-connected network(FC-ReLU-Norm), this network will get the correct solution in 5 min for a 1000-dimensional convex function Loss(X) = \sum_{i=0}^{999} (x_i - i)^2

## Example program:

Please refer the  RL_NonConvex.cpp
