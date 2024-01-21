## Results and Conclusions

### AMI selection

Make sure that you select the correct Linux instance for the instance type. For the most part I used Ubuntu 20 along with the CUDA stuff installed. If you go to the Amazon Instance search page you can type in Deep Learning and it will present you with options most of which are either Amazon Linux or Ubuntu. You can pick from the Community AMIs which is fine for the most part. 

Remember that you will be running ECNet inside of conda and that ECNet has its own verified versions of cuda and pytorch. It's important to pick AMIs that specifically mention support for your desired instance type which for me was the g3.8xlarge instance. Once you get it up and running make sure to run **nvidia-smi** to get verification that the system can see the GPU.

All this said, you can install the NVIDIA drivers yourself if you so desire. Whatever you want.

### Memory and CUD

I mentioned this earlier but it's best to have a machine around 256GB or greater depending on input sizes and testing data sizes. The ECNet test machine had 512GB of RAM. In my case, this was also important because I wanted to test two scenarios with the first being to run prediction jobs that would bind to a specific GPU. This was accomplished by setting the **CUDA_VISIBLE_DEVICES** variable to a specific GPU id. If you choose not to set this variable then ECNet will use all available GPUs. This is the second scenario.

So using the **g3.8xlarge** with scenario one took 16 minutes to train and 21 minutes to do predictions on a 50,000 row test data set

Using the **g3.8xlarge** with scenario two took 16 minutes to train by only 13 minutes to do predictions

Using the **p3.8xlarge** with scenario two took 11 minutes to train and 4.7 minutes to do predictions
```

One would think that the natural choice would be to use a sequence of scenario 2 based jobs but given you can easily batch up, for example, 2 scenario 1 jobs to run 2 jobs (one for each GPU on the g3.8xlarge instance) at the same time which would then allow you to execute 6 per hour. 
Actually the scenario 1 approach is more time efficient than scenario 2.

