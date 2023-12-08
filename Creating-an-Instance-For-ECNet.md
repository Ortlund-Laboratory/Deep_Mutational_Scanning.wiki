## Creating the AWS Instance

So here I'll document what I did to get things running. Note, that due to the issues with quotas, experimenting with the P vs G instances, and vacation, this took a while to put together. This is not the only way to do it but this is reasonable for purposes of basic reproducibility and timing. 

So I picked the g3.8xlarge and a Community AMI for Deep Learning. Note that some of the older and cheaper G instances use a Tesla GPU which requires an AMI with that driver. The Amazon Linux 2 AMI with NVIDIA TESLA GPU Driver provides this and it is free. Unfortunately, the experiment did not do well because of the RAM limitations of lesser equipped G instances. 


