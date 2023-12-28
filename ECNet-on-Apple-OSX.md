## Considerations For Apple OSX

While this project will likely not use Apple M series chips for any production work, I experimented with ECNET on my Apple M1 setup. Some things to consider are that the M1 provides what is known as an "MPS" GPU which is short for Metal Performance Shader. The PyTorch home page talks about how to use the M series chips [here](https://pytorch.org/docs/master/notes/mps.html). My Mac has the following specs:


```
MacBook Pro (13-inch, M1, 2020)
Apple M1  Total Number of Cores: 8
Memory 8GB
macOS Monterey 12.7.1
```

Checkout this page hosted at Apple which talks about [how to install](https://developer.apple.com/metal/pytorch/) conda for ARM processors. That said, over the past couple of years there have been a wide variety of blogs, articles and stack overflow answers that provided early and sometimes conflicting guidance on how to get Torch and Keras (which uses Tensorflow under the hood) to work on M-Series Chips. Within the last year things have improved in this regard though there still appears to be more than one way to get it to work. 

In any case, the test ECNet example took about 6 minutes to complete which is much faster than the machine the ECNET authors used where it took 12 minutes. My Apple has the following specs which is much smaller in terms of capacity than their test machine. 

The following blog also provides an example on how to [use torch](https://www.fabriziomusacchio.com/blog/2022-11-18-apple_silicon_and_pytorch/
) on M1 chips. Now for my interests I used the following to install torch for M series chips. In the past couple of years there has been a lot of different info on how to do this but I had recent success using the "apple" channel when installing torch under conda.


```
conda install -c apple pytorch torchvision torchaudio
```

This seem to get everything working just fine as it relates to torch. So use something like the following to test it out:

```
import torch

device = torch.device("mps")
x = torch.ones(1, device=device)
print (x)

```

or just refer to the above blog for a more substantial test:

```
import torch
import math

dtype = torch.float
#device = torch.device("mps")

# alternative that checks the back end for MPS GPU
device = torch.device("mps") if torch.backends.mps.is_available() else torch.device("cpu")

# create some random input and output data:
x = torch.linspace(-math.pi, math.pi, 2000, device=device, dtype=dtype)
y = torch.sin(x)

# randomly initialize weights:
a = torch.randn((), device=device, dtype=dtype)
b = torch.randn((), device=device, dtype=dtype)
c = torch.randn((), device=device, dtype=dtype)
d = torch.randn((), device=device, dtype=dtype)

learning_rate = 1e-6
for t in range(2000):
    # Forward pass: compute predicted y
    y_pred = a + b * x + c * x ** 2 + d * x ** 3

    # Compute and print loss
    loss = (y_pred - y).pow(2).sum().item()
    if t % 100 == 99:
        print(t, loss)

# Backprop to compute gradients of a, b, c, d with respect to loss
    grad_y_pred = 2.0 * (y_pred - y)
    grad_a = grad_y_pred.sum()
    grad_b = (grad_y_pred * x).sum()
    grad_c = (grad_y_pred * x ** 2).sum()
    grad_d = (grad_y_pred * x ** 3).sum()

    # Update weights using gradient descent
    a -= learning_rate * grad_a
    b -= learning_rate * grad_b
    c -= learning_rate * grad_c
    d -= learning_rate * grad_d

print(f'Result: y = {a.item()} + {b.item()} x + {c.item()} x^2 + {d.item()} x^3')
```

## Running ECNET

So clone the ECNET repo 

```
git clone https://github.com/luoyunan/ECNet.git
cd ECNet
export PYTHONPATH=$PWD:$PYTHONPATH
```

Now some trickery which will be required since the Python in my conda env is 3.9 whereas the ECENT install was vetted on Python 3.7. We also do NOT need the cuda libraries since the M series chips do not provide a CUDA / NVIDIA GPU but rather a MPS GPU.

```
conda install pytorch==1.4.0 cudatoolkit=10.1 -c pytorch
pip install -r requirements.txt
```

So this becomes just the following BUT edit the **requirements.txt** file and comment out the requirement for pytorch==1.4.0
The following should then work:

```
pip install -r requirements.txt
```

## Running the Test Case

The installation repo of ECNET has a test case that shows you how to install test data but if you use OSX a lot you will know that the **wget** command isn't available so you need to replace it with **curl**

```
curl -L -o data.tar.gz https://www.dropbox.com/s/nkgubuwfwiyy0ze/data.tar.gz
tar xf data.tar.gz
```

### Fixing Some Problems in Advance

If you want you could check out my changes which I have in [the repository](https://github.com/steviep42/Deep_Mutational_Scanning/tree/main)  associated with this Wiki. Below, I describe what I did.

So what's next? Well you want to go into the **ecnet** folder and change all references to **cuda** devices to **mps** devices.
Just use the "grep" function to help find these references. There aren't many. You can just hard code to "mps" rather than trying to 
use the given logic in the ecnet distro that tries to figure out if you have a GPU available.

Note also that ecent uses an older version of **numpy** that uses a call like **np.int** which should simply be **int**. You will get a nasty message if you don't change this and the program will terminate. 

## Running the Test Case For Real

So now you should be good to go. The example given in the ECENT instructions calls for the following BUT you don't need to 
specify the **CUDA_VISIBLE_DEVICES** variable since we aren't using NVIDIA GPUs. If you made the above changes the code will
run using the Apple supplied GPU. Also, you can suppress warnings that might emerge from using a soon to be deprecated argument.

```
# Note, you DO NOT need to specify CUDA_VISIBLE_DEVICES so just leave it out
python -W "ignore" scripts/run_example.py \
    --train data/RRM_single.tsv \
    --fasta data/RRM.fasta \
    --local_feature data/RRM.braw \
    --output_dir ./output/RRM_CV \
    --save_prediction \
    --n_ensembles 2 \
    --epochs 100
```

If you don't choose to suppress warnings then you will see messages like the following but they are informational. Just let it run. In my case, it took about 6 minutes to complete which is much faster than the machine the ECNET authors used where it took 12 minutes.

```
UserWarning: `data_source` argument is not used and will be removed in 2.2.0.You may still have custom implementation that utilizes it.
  warnings.warn("`data_source` argument is not used and will be removed in 2.2.0."
```

For what it's worth you can see how the Apple GPU is responding to the job using the "Activity Monitor" builtin to OSX. Once you have that displayed then use the CMD-4 key sequence to see a popup like the following. Since the GPU is not an NVIDIA GPU then you will not have access to a utility such as **nvidia-smi** command line. The spikes you see are when the model is actively training and running through the 100 epochs. The **encoding** process consumes much less GPU resources.

[[https://github.com/steviep42/Deep_Mutational_Scanning/blob/main/images/apple_mps.png]]

