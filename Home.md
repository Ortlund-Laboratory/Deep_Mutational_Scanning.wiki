## Welcome to the Deep Mutational Scanning Wiki 

This Wiki details information associated with experiments with [ECNet](https://www.nature.com/articles/s41467-021-25976-8) which is "An evolutionary context-integrated deep learning framework for protein engineering". The github for ECNet can be found [here](https://github.com/luoyunan/ECNet). 

This wiki is a collaborative resource for the Ortlund lab. At this point it is a public resource though we may make it private depending on how the project progresses. This is a regular Wiki in that participating members can edit the pages using Markdown which is the supporting language for Wikis. We may convert the Wiki to another format in the future but this is the simplest way to get started.

Use the Navigation Bar to the right for specific sections.

## Motivations

What follows is a detailed look at most of the processes I implemented to identify the right environment in which to do the work with ECNet. A
lot of the work was driven by finding the most economic AWS instance type for the training of the neural net and the subsequent prediction runs. This itself involved experimentation with most of the GPU enabled instances. I also wanted to evaluate the local lab machine which was purchased from Exxact systems. 

## Deep Learning Considerations

There is a lot to say on this but it's important to note the following. GPUs are helpful, if not required, for accelerating the most computationally demanding tasks during neural network training, such as matrix multiplications involved in the forward and backward passes. 

CPUs play a supporting role, managing data loading, preprocessing, and the overall training loop, as well as handling less "parallelizable" tasks like weight updates. Efficient communication between the CPU and GPU is essential for optimal training performance.

This is also means that having enough memory to manage the data is important. In the ECNet work it became important to have at least 256GB of RAM to perform predictions although it was possible to chop down the size of any test or holdout data to make it fit into RAM. Training the model required less RAM because the training data wasn't that large. Obviously, this is something that can be managed but experimenting with files sizes and/or batch sizes but for realistic ECNet experiments I needed 256GB.

I point all this out because it's too often assumed that GPUs handle the majority of work but it's better to consider neural net training as a collaboration between all system components. To this end I summarized some of the "duties" of the CPU and GPU in various phases of the NN process. Note I used chatpGPT to better organize this for readability and to create a markdown table:

1. **Data Loading:**
   - **CPU Role:** Responsible for reading and loading training data from storage into the system's memory.
   - **GPU Role:** High memory bandwidth aids in quick data transfer to GPU memory.

2. **Data Preprocessing:**
   - **CPU Role:** Executes data preprocessing tasks before feeding data into the neural network.
   - **GPU Role:** Limited involvement; certain preprocessing steps can be parallelized on the GPU.

3. **Model Computation (Forward Pass):**
   - **CPU Role:** Initiates the forward pass involving matrix multiplications and non-linear activations.
   - **GPU Role:** Handles bulk of matrix operations, accelerating computation.

4. **Backpropagation (Backward Pass):**
   - **CPU Role:** Manages backpropagation algorithm, calculates gradients, and updates model weights.
   - **GPU Role:** Accelerates matrix operations for gradient calculation during backward pass.

5. **Weight Updates:**
   - **CPU Role:** Orchestrates weight update process based on calculated gradients.
   - **GPU Role:** Limited involvement; updated weights transferred back to GPU.

6. **Training Loop:**
   - **CPU Role:** Manages overall training loop, coordinating data loading, preprocessing, and weight updates.
   - **GPU Role:** Handles intensive computations during forward and backward passes, improving training speed.

As mentioned above I wanted to find the most economic AWS instance type for the training of the neural net and the subsequent prediction runs. This itself involved experimentation with most of the GPU enabled instances. I also wanted to evaluate the local lab machine which was purchased from Exxact systems. 

### Training Vs Inference and Multi GPU Training

So training models, especially those with large data sources, can easily be done on say the P class machines with inference / predictions being implemented on G class machines. In our case I experimented with the example data from Alasdair which trains pretty quickly. I was also able to do inference on the G class machines. But once we ramp up, I'll make more appropriate decisions. Consider also that the G instances don't use NVLink which is on some of the P instances which can greatly speed up model training. 

Here are some of the considerations I made

### Amazon Instances

If you look at the GPU-enabled AWS Instances it can at first be overwhelming because there seem to be a lot of them. But consider that some of them are now considered to be "older" and are recommended for GPU training for at scale purposes although for basic prototyping, they can be fine. As of the date of this document (01/23/24) there are 40 instances with at least 1 GPU. Let's look at a plot I made that shows how many instances there are within each family that have at least 1 GPU. It's a bit overwhelming:

<p align="center">
 <a href="url"><img src="https://github.com/steviep42/Deep_Mutational_Scanning/raw/main/images/instances_plot.png" align="center"></a>
</p>


Let's get some idea of the median cost for family types having at least one GPU. This definitely influences our decision when experimenting. Note that some of the Instance families have only one instance type with at least 1 GPU. For example the p5 is once such case and it clocks in at a whopping $98.00 per hour for Linux use.

<p align="center">
 <a href="url"><img src="https://github.com/steviep42/Deep_Mutational_Scanning/raw/main/images/median_cost_all.png" align="center"></a>
</p>

If we throw out the P5 then we can get a more clear picture of how the other instance families stack up in terms of median price.

<p align="center">
 <a href="url"><img src="https://github.com/steviep42/Deep_Mutational_Scanning/raw/main/images/median_cost_nop5.png" align="center"></a>
</p>


The g5 family has 8 different instances that have at least 1 GPU so how would you then select the appropriate one?  Well you can make it easier when looking at some AWS presentations such as [this one](https://www.youtube.com/watch?v=4bVrIbgGWEA) which encourages you to use the P instances for training and the G instances for inference. That said I used some of the cheaper instances such as the g3.8xlarge to do the prototyping on the ECNet stuff.


### AWS Instance Types - P family

| Instance Type  | GPU Type                | Number of GPUs |
| --------------  | ----------------------- | -------------- |
| `p4d.24xlarge`  | NVIDIA A100 Tensor Core | 8              |
| `p3.2xlarge`    | NVIDIA V100 Tensor Core  | 1              |
| `p3.8xlarge`    | NVIDIA V100 Tensor Core  | 4              |
| `p3.16xlarge`   | NVIDIA V100 Tensor Core  | 8              |


### AWS Instance Types - G family

So technically, the "g" instance types in Amazon EC2 are not specifically designed for GPU workloads. The "g" instances are generally used for graphics-intensive applications and are equipped with NVIDIA GRID GPUs, which are intended for graphics rendering rather than general-purpose GPU compute tasks. On the other hand my testing revealed that the g3.8xlarge instance in particular was quite good for the ECNet runs. I focused on the g instances with the Tesla GPUS

| Instance Type  | GPU Type                   | Graphics Memory | Number of vCPUs | Memory (GiB) |
| --------------  | -------------------------- | ---------------  | --------------- | ------------ |
| `g3.4xlarge`    | NVIDIA Tesla M60            | 8 GiB GDDR5      | 16              | 122          |
| `g3.8xlarge`    | NVIDIA Tesla M60            | 16 GiB GDDR5     | 32              | 244          |
| `g3.16xlarge`   | NVIDIA Tesla M60            | 32 GiB GDDR5     | 64              | 488          |


## Selected Computational Environment

The examples in the ECNet paper present the following reference architecture for their testing examples:

```
Python 3.7 
CUDA 10.1
Ubuntu 18.04
Nvidia GeForce TITAN X GPU (12GB RAM)
Intel Xeon E5-2650 v3 CPU (2.30 GHz, 512G RAM)
```

One notes that the above is a considerable amount of RAM. In running the more realistic examples I did run out of RAM on the smaller (in terms of RAM) instances but that was due to a large test file which I needed to chop up into files of 50K each. 

I didn't have ready access to a GPU-enabled system until later in testing so I elected to use AWS for some experimentation. The more relevant GPU instances on Amazon are the G and P instances with the latter having more recent GPUs than the former. 

Correspondingly, the G instances are on average cheaper than the P instances and it turns out that after some experimentation I'm able to experience relative success using the g3.8xlarge instance as it offers a solid combination of GPUs, RAM and vCPUs. 

```
NAME       vCPUS  RAM PRICE
g3.8xlarge   32	  244 2.28 USD per Hour	
```

## AWS Quotas

Note that I initially had some problems as AWS now sets quotas limiting vCPUs which is something they did not do previously. So I had to request a quota adjustment for this and it was not smooth. The case managers viewed the request as somehow exceptional which is odd since I was only asking for 32 vCPUS just so I could run the aforementioned g3.8xlarge instance. That took about 10 days to get sorted out. Again, that was odd and I hope it does not represent the new norm as it relates to quotas.

Next Up - [Creating An Instance](https://github.com/steviep42/Deep_Mutational_Scanning/wiki/Creating-an-Instance-For-ECNet) 