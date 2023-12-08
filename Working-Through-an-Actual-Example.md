## Actual Data

Alasdair provided some example data which I uploaded to the instance. One of the first things I noticed with the first example was that using 50 EPOCHS instead of 100 EPOCHS did not significantly change the correlation or loss for training and/or test. The default for ECNet is 100 but that can be changed at any time. 

```
Using all defaults (100 epochs, batch size of 128) the run_ECNet_my_parameters_singles_training_part1_model_generation.sh
took about 11.2 minutes

Model: 1/2 Train loss: 0.2899 Val loss: 0.0229 Val corr: 0.1150 Best corr: 0.1150 6.0 s/epoch
Testing Model 1: Loss: 0.0221 Test corr: 0.221725

Model: 2/2 Train loss: 0.2897 Val loss: 0.0252 Val corr: 0.1237 Best corr: 0.1237 6.1 s/epoch
Testing Model 2: Loss: 0.0272 Test corr: 0.232920

Testing Ensemble Model: Loss: 0.0247 Test corr: 0.272415
```
