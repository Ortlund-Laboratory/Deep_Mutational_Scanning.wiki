## Welcome to the Deep Mutational Scanning Wiki 

This Wiki details information associated with experiments with [ECNet](https://www.nature.com/articles/s41467-021-25976-8) which is "An evolutionary context-integrated deep learning framework for protein engineering". The github for ECNet can be found [here](https://github.com/luoyunan/ECNet). 

This wiki is a collaborative resource for the Ortlund lab. At this point it is a public resource though we may make it private depending on how the project progresses. This is a regular Wiki in that participating members can edit the pages using Markdown which is the supporting language for Wikis. We may convert the Wiki to another format in the future but this is the simplest way to get started.

Use the Navigation Bar to the right for specific sections.

## Motivations

What follows is a detailed look at most of the processes I implemented to identify the right environment in which to do the work with ECNet. A
lot of the work was driven by finding the most economic AWS instance type for the training of the neural net and the subsequent prediction runs. This itself involved experimentation with most of the GPU enabled instances. I also wanted to evaluate the local lab machine which was purchased from Exxact systems. 

### AWS Instance Types - P family

| Instance Type  | GPU Type                | Number of GPUs |
| --------------  | ----------------------- | -------------- |
| `p4d.24xlarge`  | NVIDIA A100 Tensor Core | 8              |
| `p3.2xlarge`    | NVIDIA V100 Tensor Core  | 1              |
| `p3.8xlarge`    | NVIDIA V100 Tensor Core  | 4              |
| `p3.16xlarge`   | NVIDIA V100 Tensor Core  | 8              |


### AWS Instance Types - G family

So technically, the "g" instance types in Amazon EC2 are not specifically designed for GPU workloads. The "g" instances are generally used for graphics-intensive applications and are equipped with NVIDIA GRID GPUs, which are intended for graphics rendering rather than general-purpose GPU compute tasks. On the other hand my testing revealed that the g3.8xlarge instance in particular was quite good for the ECNet runs.

| Instance Type  | GPU Type         | Graphics Memory | Number of vCPUs | Memory (GiB) |
| --------------  | ---------------- | ---------------  | --------------- | ------------ |
| `g4ad.4xlarge`  | AMD Radeon Pro V520 | 8 GiB GDDR6      | 16              | 64           |
| `g4ad.8xlarge`  | AMD Radeon Pro V520 | 16 GiB GDDR6     | 32              | 128          |
| `g4ad.16xlarge` | AMD Radeon Pro V520 | 32 GiB GDDR6     | 64              | 256          |

| Instance Type  | GPU Type                   | Graphics Memory | Number of vCPUs | Memory (GiB) |
| --------------  | -------------------------- | ---------------  | --------------- | ------------ |
| `g3.4xlarge`    | NVIDIA Tesla M60            | 8 GiB GDDR5      | 16              | 122          |
| `g3.8xlarge`    | NVIDIA Tesla M60            | 16 GiB GDDR5     | 32              | 244          |
| `g3.16xlarge`   | NVIDIA Tesla M60            | 32 GiB GDDR5     | 64              | 488          |
| `g4ad.4xlarge`  | AMD Radeon Pro V520         | 8 GiB GDDR6      | 16              | 64           |
| `g4ad.8xlarge`  | AMD Radeon Pro V520         | 16 GiB GDDR6     | 32              | 128          |
| `g4ad.16xlarge` | AMD Radeon Pro V520         | 32 GiB GDDR6     | 64              | 256          |



## Computational Environment

The examples in the ECNet present as reference architecture for their examples as being the following:

```
Python 3.7 
CUDA 10.1
Ubuntu 18.04
Nvidia GeForce TITAN X GPU (12GB RAM)
Intel Xeon E5-2650 v3 CPU (2.30 GHz, 512G RAM)
```
One notes that there is a considerable amount of RAM but in my experiments, at least with the example data, this was more than enough. In running the more realistic examples I did run out of RAM but that was likley due to a large test file (close to 9 million rows). In reality the transfer of work over to the GPU works pretty well. 

I didn't have ready access to a GPU-enabled system so I elected to use AWS for some experimentation. I've done this work under my own userid pending a decision from Amazon about a research grant application. The more relevant GPU instances on Amazon are the G and P instances with the latter having more recent GPUs than the former. 

Correspondingly, the G instances are on average cheaper than the P instances and it turns out that after some experimentation I'm able to experience relative success using the g3.8xlarge instance as it offers a solid combination of GPUs, RAM and vCPUs. 

```
NAME       vCPUS  RAM PRICE
g3.8xlarge   32	  244 2.28 USD per Hour	
```

## AWS Quotas

Note that I initially had some problems as AWS now sets quotas limiting vCPUs which is something they did not do previously. So I had to request a quota adjustment for this and it was not smooth. The case managers viewed the request as somehow exceptional which is odd since I was only asking for 32 vCPUS just so I could run the aforementioned g3.8xlarge instance. That took about 10 days to get sorted out. Again, that was odd and I hope it does not represent the new norm as it relates to quotas.

Next Up - [Creating An Instance](https://github.com/steviep42/Deep_Mutational_Scanning/wiki/Creating-an-Instance-For-ECNet) 