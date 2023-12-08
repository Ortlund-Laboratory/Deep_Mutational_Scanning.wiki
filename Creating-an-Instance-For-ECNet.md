## Spinning Up The Instance

So here I'll document what I did to get things running. Note, that due to the issues with quotas, experimenting with the P vs G instances, and vacation, this took a while to put together. This is not the only way to do it but this is reasonable for purposes of basic reproducibility and timing. 

So I picked the g3.8xlarge and a Community AMI for Deep Learning. Note that some of the older and cheaper G instances use a Tesla GPU which requires an AMI with that driver. The Amazon Linux 2 AMI with NVIDIA TESLA GPU Driver provides this and it is free. Unfortunately, the experiment did not do well because of the RAM limitations of lesser equipped G instances. 

## Accessing The Instance 

This is straightforward using standard **ssh** commands in conjunction with a Terminal Window on Linux or OSX. Since I'm using Ubuntu the main user is **ubuntu** which provides you access (via sudo) to do the necessary updates although I didn't really have to install any additional packages (that I can remember). I used **sftp** to transfer up the example data from Alasdair though something like CyberDuck could be used also. Pick whatever you want. 

## Installing Conda

Installing conda is easy and I chose to use the installer from the website although I could have installed it with apt-get. Do whatever you want. The general MiniConda site is [here](https://docs.conda.io/projects/miniconda/en/latest/). Here is how to install conda:

```
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm -rf ~/miniconda3/miniconda.sh
```

This sets things up but you then need to add some info to your .bashrc to make your shell aware of your newly installed conda software". Execute the following and then log back in so your PATH is update. You could also do a "~./.bashrc" (minus the quotes).

```
~/miniconda3/bin/conda init bash
```



