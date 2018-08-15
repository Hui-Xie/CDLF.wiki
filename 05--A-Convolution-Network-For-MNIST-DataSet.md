We tailor a {0,1} subset from MNIST dataset for a quick functional test.

MNIST tain sub-dataset has total 12665 images for {0, 1}; and MNIST test sub-dataset has total 2115 images for {0,1}.

We run the below 23-layer convolutional network.  After just one epoch in 1 hour running time, we get a test accuracy of 0.999527 from 2115 test examples. Namely, only one of 2115 test images has a prediction error. This network supports real 3D/4D convolutions. The whole program used memory of 13MB, and 10% CPU. 

Certainly, we used a 23-layers network to solve a {0,1} binary classification, which is just try our hand at this small binary classification problem. The real goal is to show that our CDLF framework is workable and correct.

=============== Network Architecture ================

Layer_1 (InputLayer) : InputLayer: OutputSize = {28\*28};

Layer_2 (ConvolutionLayer) : Conv1: OutputSize = {5\*26\*26}; FilterSize = {3\*3}; NumOfFilter = 5;

Layer_3 (ReLU) : ReLU1: OutputSize = {5\*26\*26};

Layer_4 (NormalizationLayer) : Norm1: OutputSize = {5\*26\*26};

Layer_5 (ConvolutionLayer) : Conv2: OutputSize = {5\*24\*24}; FilterSize = {5\*3\*3}; NumOfFilter = 5;

Layer_6 (ReLU) : ReLU2: OutputSize = {5\*24\*24};

Layer_7 (NormalizationLayer) : Norm2: OutputSize = {5\*24\*24};

Layer_8 (ConvolutionLayer) : Conv3: OutputSize = {7\*3\*22\*22}; FilterSize = {3\*3\*3}; NumOfFilter = 7;

Layer_9 (ReLU) : ReLU3: OutputSize = {7\*3\*22\*22};

Layer_10 (NormalizationLayer) : Norm3: OutputSize = {7\*3\*22\*22};

Layer_11 (ConvolutionLayer) : Conv4: OutputSize = {20\*20}; FilterSize = {7\*3\*3\*3}; NumOfFilter = 1;

Layer_12 (ReLU) : ReLU4: OutputSize = {20\*20};

Layer_13 (NormalizationLayer) : Norm4: OutputSize = {20\*20};

Layer_14 (VectorizationLayer) : Vector1: OutputSize = {400\*1};

Layer_15 (FullyConnected) : FC1: OutputSize = {100\*1};

Layer_16 (ReLU) : ReLU5: OutputSize = {100\*1};

Layer_17 (NormalizationLayer) : Norm5: OutputSize = {100\*1};

Layer_18 (FullyConnected) : FC2: OutputSize = {10\*1};

Layer_19 (ReLU) : ReLU6: OutputSize = {10\*1};

Layer_20 (NormalizationLayer) : Norm6: OutputSize = {10\*1};

Layer_21 (FullyConnected) : FC3: OutputSize = {2\*1};

Layer_22 (SoftMaxLayer) : Softmax1: OutputSize = {2\*1};

Layer_23 (CrossEntropyLoss) : CrossEntropy: OutputSize = {};

=========== End of Network Architecture ==============

Epoch_0:  accuracy = 0.999527


