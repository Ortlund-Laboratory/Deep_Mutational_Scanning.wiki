## Welcome to the Deep Mutational Scanning Wiki 

This Wiki details information associated with experiments with [ECNet](https://www.nature.com/articles/s41467-021-25976-8) which is "An evolutionary context-integrated deep learning framework for protein engineering". The github for ECNet can be found [here](https://github.com/luoyunan/ECNet). This is a collaborative resource for the Ortlund lab. At this point it is a public resource though we may make it private depending on how the project progresses. This is a regular Wiki in that participating members can edit the pages using Markdown which is the supporting language for Wikis. We may convert the Wiki to another format in the future but this is the simplest way to get started.

## Computational Environment

The examples in the ECNet present as reference architecture for their examples as being the following:

```
Python 3.7 
CUDA 10.1
Ubuntu 18.04
Nvidia GeForce TITAN X GPU (12GB RAM)
Intel Xeon E5-2650 v3 CPU (2.30 GHz, 512G RAM)
```
One notes that there is a considerable amount of RAM but in my experiments, at least with the example data, this was more than enough. In running the more realistic examples I did run out of RAM but that was likley due to a large test file (close to a million rows). In reality the transfer of work over to the GPU works pretty well. 

I didn't have ready access to a GPU-enabled system so I elected to use AWS for some experimentation