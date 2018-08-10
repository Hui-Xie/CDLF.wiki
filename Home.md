This is pure C++ Deep Learning FrameWork.

It supports real 3D/4D convolution, and DAG network.

A example Network Architecture like below:

* Layer_1: InputLayer: OutputSize = {28*28};
* Layer_2: Conv1: OutputSize = {5*26*26}; FilterSize = {3*3}; NumOfFilter = 5;
* Layer_3: ReLU1: OutputSize = {5*26*26};
* Layer_4: Norm1: OutputSize = {5*26*26};
* Layer_5: Conv2: OutputSize = {5*24*24}; FilterSize = {5*3*3}; NumOfFilter = 5;
* Layer_6: ReLU2: OutputSize = {5*24*24};
* Layer_7: Norm2: OutputSize = {5*24*24};
* Layer_8: Conv3: OutputSize = {7*3*22*22}; FilterSize = {3*3*3}; NumOfFilter = 7;
* Layer_9: ReLU3: OutputSize = {7*3*22*22};
* Layer_10: Norm3: OutputSize = {7*3*22*22};
* Layer_11: Conv4: OutputSize = {20*20}; FilterSize = {7*3*3*3}; NumOfFilter = 1;
* Layer_12: ReLU4: OutputSize = {20*20};
* Layer_13: Norm4: OutputSize = {20*20};
* Layer_14: Vector1: OutputSize = {400*1};
* Layer_15: FC1: OutputSize = {100*1};
* Layer_16: ReLU5: OutputSize = {100*1};
* Layer_17: FC2: OutputSize = {10*1};
* Layer_18: ReLU6: OutputSize = {10*1};
* Layer_19: Softmax1: OutputSize = {10*1};
* Layer_20: CrossEntropy: OutputSize = {};
* =========== End of Network Architecture ==============


