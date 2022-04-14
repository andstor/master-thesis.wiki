# Training

All code for training is available at [andstor/smart-contract-code-generation](https://github.com/andstor/smart-contract-code-generation).

## Hardware
For training the model, IDUN, a HPC cluster at NTNU is used.  
10 x NVIDIA A100 Tensor Core GPUs are used for training. 

## Scaling
Due to the share size of the model, several scaling solutions needs to be used.

### DeepSpeeed

DeepSpeed is used for distributed training.

## Logging & Experiment tracking

For logging the training, Weights & Biases is used.
