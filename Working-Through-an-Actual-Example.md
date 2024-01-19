## Actual Data

Alasdair provided some example data which I uploaded to the instance. Use the command line or a client such as Cyberduck. I chose to upload it using **scp**. Note that you will have to use an appropriate key file. This is just an example command line and will not work in a general case.

```
scp -i <yourkey>.pem -r ~/Downloads/ECNet/run_ECNet_Input userid@ecX-XX-XXX-XXX-14.compute-1.amazonaws.com:~/.
```

One of the first things I noticed with the first example was that using 50 EPOCHS instead of 100 EPOCHS did not significantly change the correlation or loss for training and/or test. The default for ECNet is 100 but that can be changed at any time. 

For purposes of running Alasadair's example I stuck with the defaults and used the given command line. It took about 987 seconds or about 16 minutes. During training, the memory use was quite modest and well under the 244GB of RAM:

```
   PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  30176 ubuntu    20   0  266.0g   5.6g 520360 R  99.7   2.3   2:14.83 python
```

##  Timing

I put everything into a timer script called create_model.bash. Note that by using the CUDA_VISIBLE_DEVICES variable that the job will bind to one and only one GPU. If we don't specify it then the job will use all available GPUs. The timings can be different for each scenario. The following presents a timing for when the variable is explicitly set.

```
#!/bin/bash

# Record the start time
start_time=$(date +%s)

export PYTHONPATH=$PWD:$PYTHONPATH:/home/ubuntu/ECNet
# Your Python command
CUDA_VISIBLE_DEVICES=0 python scripts/run_example.py \
    --train data/ECNet_ML_formatted_mutation_score_FcgR2b_Titration_single.tsv \
    --fasta data/Fc_prot.fasta \
    --split_ratio 0.8 0.1 0.1 \
    --local_feature data/example.braw \
    --output_dir ./output/my_params_singles_training \
    --save_checkpoint \
    --save_prediction \
    --n_ensembles 2 \
    --epochs 100

# Record the end time
end_time=$(date +%s)

# Calculate and print the execution time
execution_time=$((end_time - start_time))
echo "Execution time: $execution_time seconds"
```

Here is the output from **nvidia-smi** after launching the above job

```
(myenv) ubuntu@ip-172-31-50-200:~/run_ECNet_Input$ nvidia-smi
Fri Dec  8 21:16:13 2023
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 525.85.12    Driver Version: 525.85.12    CUDA Version: 12.0     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  Tesla M60           On   | 00000000:00:1D.0 Off |                  352 |
| N/A   51C    P0   125W / 150W |   3660MiB /  7680MiB |    100%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
|   1  Tesla M60           On   | 00000000:00:1E.0 Off |            725378496 |
| N/A   22C    P8    16W / 150W |      0MiB /  7680MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
|    0   N/A  N/A     29938      C   python                           3657MiB |
+-----------------------------------------------------------------------------+
```


```
Epoch: 100/100	Train loss: 0.2964 Val loss: 0.0226 Val corr: 0.1766 Best corr: 0.1766		
Testing Model 1: Loss: 0.0253	Test corr: 0.253815

Model: 2/2	Epoch: 100/100	Train loss: 0.3963 Val loss: 0.0418 Val corr: 0.1462 Best corr: 0.1971	
Testing Model 2: Loss: 0.0361	Test corr: 0.132685

Testing Ensemble Model: Loss: 0.0307	Test corr: 0.191005

Execution time: 992 seconds (905 seconds for multiple GPUs)
```

On the Enterprise1 server this job takes 2087 seconds / 34 minutes

## Making Predictions

This is where the trouble was happening due likely to the large .tsv file with close to 9 million records. To offset this I put the first 50,000 lines into a file to see what the performance was. 

```
head -50000 ECNet_ML_formatted_mutation_score_FcgR2b_Titration_double_for_prediction.tsv > ECNET_prediction.tsv
```

The performance was not bad at least in terms of execution time:

```
#!/bin/bash

# Record the start time
start_time=$(date +%s)

# Your Python command
CUDA_VISIBLE_DEVICES=0 python scripts/run_example.py \
    --test data/ECNET_prediction.tsv \
    --fasta data/Fc_prot.fasta \
    --local_feature data/example.braw \
    --n_ensembles 2 \
    --output_dir ./output/my_params_singles_training_predict_all_doubles \
    --save_prediction \
    --saved_model_dir ./output/my_params_singles_training

# Record the end time
end_time=$(date +%s)

# Calculate and print the execution time
execution_time=$((end_time - start_time))
echo "Execution time: $execution_time seconds"
```

Here is what we get back:

```
2023-12-08 22:25:47	Testing Ensemble Model: Loss: 0.1937	Test corr: -0.006705

Execution time: 1300 seconds
```

From what I can see, there is room to run a number of these in parallel, in effect batching them. I had originally though that the predictions were taking such a long time because the model was not loading but the model actually loads quickly. It's the encoding step that takes such as long time. 

## Multiple GPUs

It is possible to omit CUDA_VISIBLE_GPUS and ECNet will use as many as are available which does provide a speed up although at times some of the GPUs won't be heavily used. In the case of the predictions the multiple GPUs make a big difference. So rather than 1300 seconds it's appro 783 seconds = 13 minutes.