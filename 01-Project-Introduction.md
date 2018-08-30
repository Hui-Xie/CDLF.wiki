**This project is a pure C++ Deep Learning Framework (pure CDLF). C++ has very elegant pointers and classes structure to represent layers in a deep learning network. The rich expressional capability and hardware-level running efficiency of C++ make it a very good candidate for a deep learning framework implementation, especially in high-end medical image applications, and some time-critical applications.**

The whole network uses Layer as its basic and core unit to manage computation. Network constructs layers, and as container to manage layers. Network is responsible for train and test.  

## Current Progress:

1  Supported Layers:
   
* Input Layer
* Fully-connected Layer
* ReLU Layer
* MaxPooling Layer
* Sigmoid Layer
* Softmax Layer
* Loss Layer
* Normalization Layer
* 2D/3D/4D Convolution Layer
* Bias Layer
* Identity Layer (Residual Edge)
* MergerLayer: implement Y = \sum X_i
* Branch Layer: implement  Y_i = X. MergerLayer and BranchLayer can support DAG network topo.
* Vectorization Layer
* Cross Entropy Layer

2  Supported features:
*  Support Gaussian and Xavier hidden parameter Initialization;
*  Support batchsize training;
*  Support DAG(Directed Acyclic Graph) Network
*  Support real 3D/4D anisotropic convolution

3  Support external interfaces:
*  ITK image read/write interface
*  TIPL(Template Image Processing Library) image read/write interfaces

4  Support any user-defined high-dimensional Loss function. User only needs to change its forward loss function and backward gradient function in the Loss layer for user's specific function.
