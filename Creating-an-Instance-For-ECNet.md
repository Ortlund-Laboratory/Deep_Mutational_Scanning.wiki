## Spinning Up The Instance

So here I'll document what I did to get things running. Note, that due to the issues with quotas, experimenting with the P vs G instances, and vacation, this took a while to put together. This is not the only way to do it but this is reasonable for purposes of basic reproducibility and timing. 

So I picked the g3.8xlarge and a Community AMI for Deep Learning. Note that some of the older and cheaper G instances use a Tesla GPU which requires an AMI specific to that driver. In that case, the Amazon Linux 2 AMI with NVIDIA TESLA GPU Driver provides this and it is free. Unfortunately, the DMS experiment did not do well because of the RAM limitations of lesser equipped G instances. 

But on the g3.8xlarge instance I used the Deep Learning AMI GPU TensorFlow 2.12.0 (Ubuntu 20.04). Its specific id is [ami-02b9e30e585f05b11](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#ImageDetails:imageId=ami-02b9e30e585f05b11). It has explicit support for both G and P instances.

<p align="center">
 <a href="url"><img src="https://github.com/steviep42/Deep_Mutational_Scanning/raw/main/images/gpu_ami.png" align="center" height="400" width="400" ></a>
</p>

### Rolling your Own

So it is possible to install, for example, Ubuntu 22.04 LTS and then use upstream NVIDIA drivers as per the [Amazon doc](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/install-nvidia-driver.html) to identify and install the correct public NVIDIA driver. [This video](https://www.youtube.com/watch?v=gEdrvJTWHG4) shows how to do that. This is fine to do but it's also possible to use a DLAMI as I have. It might be overkill but in many cases there are specific AMIs for a specific instance type which ensures you get all possible supporting packages. The bottom line is that you want to be able to run **nvidia-smi** and get something back. Also consider that with ECNet you will be installing your own conda environment so you might not need the system level Cuda and Torch stuff.


## Accessing The Instance 

This is straightforward using standard **ssh** commands in conjunction with a Terminal Window on Linux or OSX. Since I'm using Ubuntu the main user is **ubuntu** which provides you access (via sudo) to do the necessary updates although I didn't really have to install any additional packages (that I can remember). I used **sftp** to transfer up the example data from Alasdair though something like CyberDuck could be used also. Pick whatever you want. 

## Verify NVIDIA Driver Is Installed

You will need to verify that the driver for NVIDIA GPUs is installed and intact. You should NOT have to worry about this as if you pick the right AMI, this is taken care of for you. To make sure things are working well, login and issue the **nvidia-smi** command as follows:

```
$ nvidia-smi

+-----------------------------------------------------------------------------+
| NVIDIA-SMI 525.85.12    Driver Version: 525.85.12    CUDA Version: 12.0     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  Tesla M60           On   | 00000000:00:1D.0 Off |                  352 |
| N/A   61C    P0   120W / 150W |   1722MiB /  7680MiB |    100%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
|   1  Tesla M60           On   | 00000000:00:1E.0 Off |            725378496 |
| N/A   23C    P8    15W / 150W |      0MiB /  7680MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+

```

If you do not see this or, worse, see a message to the effect of "nvidia driver or device not found" then you did something incorrectly.

## Installing Conda

Installing conda is easy and I chose to use the installer from the website although I could have installed it with apt-get. Do whatever you want. The general MiniConda site is [here](https://docs.conda.io/projects/miniconda/en/latest/). Here is how to install miniconda:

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

## Installing Python and ECNet

The ECNet paper requires the use of Python 3.7 though I would imagine 3.9 would be fine also. Whatever the case, it's just as easy to use what they used to verify that things are working. So I did:

```
conda create -n "py37" python=3.7
conda activate py37
```

Next up, it's easy to get ECNet installed. Make sure to do the export as given else your Python execution path won't be able
to find the ecnet module.

```
git clone https://github.com/luoyunan/ECNet.git
cd ECNet
export PYTHONPATH=$PWD:$PYTHONPATH
```

## Installing PyTorch and Associated Modules

So it's little surprise that ECNet might require PyTorch which requires supporting modules. The instructions are straightforward:

```
conda install pytorch==1.4.0 cudatoolkit=10.1 -c pytorch
pip install -r requirements.txt
```

It's important that both these commands complete without error messages. For whatever reason I pasted the commands in from the website and it didn't realize there was not a newline after the first line so it ignored the second. So when I went to run the example, it bombed.

Next Up - [Verifying the ECNet Install](https://github.com/steviep42/Deep_Mutational_Scanning/wiki/Verifying-The-ECNet-Install)
