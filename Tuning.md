## ECNet Tuning and Training

All the above was basically an attempt at bounding the problem and getting a handle on the various aspects of using ECNet with local data. The defaults for training were pretty basic as were the resulting correlations which hovered somewhere around .20 if that. My goal was to use more epochs and and additional models in the ensemble. This turned to get better results with a highest-to-date correlation of 0.45 using Alasdair's data. Note that this does not mean that the it's going to perform as well with the predictions overall but it is encouraging.  So for example, I trained using 500 epochs and a three model ensemble. The command line looked like:

```
#!/bin/bash
time python scripts/run_example.py \
    --train run_ECNet_Input/data/ECNet_ML_formatted_mutation_score_FcgR2b_Titration_single.tsv \
    --fasta run_ECNet_Input/data/Fc_prot.fasta \
    --split_ratio 0.8 0.1 0.1 \
    --local_feature run_ECNet_Input/data/example.braw \
    --output_dir ./output/my_params_singles_training \
    --save_checkpoint \
    --save_prediction \
    --n_ensembles 3 \
    --epochs 500 
```

Check out the performance. note ta

```

2024-03-05 00:00:02     Model: 1/3      Epoch: 100/500  Train loss: 0.2835	Val loss: 0.0223	Val corr: 0.1357	Best corr: 0.1569		2.3 s/epoch
2024-03-05 00:19:03     Model: 1/3      Epoch: 200/500  Train loss: 0.2227	Val loss: 0.0234	Val corr: 0.1438	Best corr: 0.1569		2.1 s/epoch
2024-03-05 00:36:46     Model: 1/3      Epoch: 300/500  Train loss: 0.1504	Val loss: 0.0216	Val corr: 0.2462	Best corr: 0.2462		2.0 s/epoch
2024-03-05 00:55:07     Model: 1/3      Epoch: 400/500  Train loss: 0.0965	Val loss: 0.0309	Val corr: 0.2435	Best corr: 0.2462		2.2 s/epoch
2024-03-05 01:12:30     Model: 1/3      Epoch: 500/500  Train loss: 0.0575	Val loss: 0.0246	Val corr: 0.3102	Best corr: 0.3102		2.2 s/epoch
2024-03-05 01:14:21     Testing Model 1: Loss: 0.0244	Test corr: 0.392051
2024-03-05 02:29:17     Model: 2/3      Epoch: 100/500  Train loss: 0.3591	Val loss: 0.0379	Val corr: 0.0821	Best corr: 0.0821		2.2 s/epoch
2024-03-05 02:33:18     Model: 2/3      Epoch: 200/500  Train loss: 0.2892	Val loss: 0.0260	Val corr: 0.1450	Best corr: 0.1450		2.1 s/epoch
2024-03-05 03:07:52     Model: 2/3      Epoch: 300/500  Train loss: 0.1783	Val loss: 0.0226	Val corr: 0.1901	Best corr: 0.2039		2.1 s/epoch
2024-03-05 03:25:26     Model: 2/3      Epoch: 400/500  Train loss: 0.1008	Val loss: 0.0213	Val corr: 0.2309	Best corr: 0.2309		2.2 s/epoch
2024-03-05 03:34:08     Model: 2/3      Epoch: 500/500  Train loss: 0.0511	Val loss: 0.0207	Val corr: 0.2370	Best corr: 0.2451		2.1 s/epoch
2024-03-05 03:34:09     Testing Model 2: Loss: 0.0209	Test corr: 0.406639
2024-03-05 05:07:59     Model: 3/3      Epoch: 100/500  Train loss: 0.2925	Val loss: 0.0395	Val corr: 0.0871	Best corr: 0.1113		2.0 s/epoch
2024-03-05 05:29:15     Model: 3/3      Epoch: 200/500  Train loss: 0.2159	Val loss: 0.0204	Val corr: 0.1532	Best corr: 0.1532		2.0 s/epoch
2024-03-05 06:04:02     Model: 3/3      Epoch: 300/500  Train loss: 0.1351	Val loss: 0.0206	Val corr: 0.2039	Best corr: 0.2039		2.0 s/epoch
2024-03-05 06:23:36     Model: 3/3      Epoch: 400/500  Train loss: 0.0842	Val loss: 0.0250	Val corr: 0.2378	Best corr: 0.2436		2.0 s/epoch
2024-03-05 06:42:42     Model: 3/3      Epoch: 500/500  Train loss: 0.0465	Val loss: 0.0175	Val corr: 0.2454	Best corr: 0.2454		2.0 s/epoch
2024-03-05 06:42:43     Testing Model 3: Loss: 0.0206	Test corr: 0.379067
2024-03-05 06:42:43     Testing Ensemble Model: Loss: 0.0220	Test corr: 0.452367
```