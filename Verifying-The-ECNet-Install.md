## Vet The Installation

The ECNEt github has a basic test suite which is straightforward to execute. The data can be obtained as follows:

```
wget https://www.dropbox.com/s/nkgubuwfwiyy0ze/data.tar.gz
tar xf data.tar.gz
```

So they provide a command line string to run the first example. I decided to put this into a BASH script called ecnet_verify.bash for purposes of timing to see how long it would take. Here it is:
```
#!/bin/bash
# Start timing
start_time=$(date +%s)

# Your command
CUDA_VISIBLE_DEVICES=0 python scripts/run_example.py \
    --train data/RRM_single.tsv \
    --fasta data/RRM.fasta \
    --local_feature data/RRM.braw \
    --output_dir ./output/RRM_CV \
    --save_prediction \
    --n_ensembles 2 \
    --epochs 100

# End timing
end_time=$(date +%s)
duration=$((end_time - start_time))

# Print the duration
echo "Execution Time: $duration seconds"
```

To kick this off I do the following which will also make it immune to accidental disconnects from the instance:

```
cd ECNet # If you aren't there already
nohup ./ecnet_verify.bash > output.log 2>&1 &
```

This takes about 63 seconds on the instance which is significantly faster than on the reference machine in the paper. On the Github they mentioned "no more than 15 min". This could be the difference in Tesla M60s vs the older Tesla K series. During the execution you can observe the following in response to the **top** command and the **nvidia-smi** commands

```
top
```
<p align="center">
 <a href="url"><img src="https://github.com/steviep42/Deep_Mutational_Scanning/raw/main/images/gpu_top.png" align="center" height="100" width="500" ></a>
</p>

```
nvidia-smi
```

<p align="center">
 <a href="url"><img src="https://github.com/steviep42/Deep_Mutational_Scanning/raw/main/images/gpu_in_action.png" align="center" height="200" width="300" ></a>
</p>


## Train on dataset A and test on dataset B

This example is also from the Github. It trains on single-mutant fitness data of RRM ([source](https://rnajournal.cshlp.org/content/19/11/1537.long)), and then predicts for double-mutants. As before I put it into a timing script to see how long it takes. The script is called
ecnet_trainA_predictB.bash:

```
#!/bin/bash
# Start timing
start_time=$(date +%s)

# Your command
CUDA_VISIBLE_DEVICES=0 python scripts/run_example.py \
    --train data/RRM_single.tsv \
    --fasta data/RRM.fasta \
    --local_feature data/RRM.braw \
    --output_dir ./output/RRM_CV \
    --save_prediction \
    --n_ensembles 2 \
    --epochs 100

# End timing
end_time=$(date +%s)
duration=$((end_time - start_time))

# Print the duration
echo "Execution Time: $duration seconds"
```

This took 357 seconds.

Next Up - [Working Through an Actual Example](https://github.com/steviep42/Deep_Mutational_Scanning/wiki/Working-Through-an-Actual-Example)
