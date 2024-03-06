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

## Model Tuning 

Check out the performance. 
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

So here are the results for 750 epochs with a 3-model ensemble

```
torchenv) wsp@steves-mbp ECNet % tail -40 training_750_epochs_3_models
  warnings.warn("`data_source` argument is not used and will be removed in 2.2.0."
2024-03-05 14:58:39     Model: 1/3      Epoch: 100/750  Train loss: 0.2789	Val loss: 0.0244	Val corr: 0.1433	Best corr: 0.1586		2.1 s/epoch
2024-03-05 15:11:36     Model: 1/3      Epoch: 200/750  Train loss: 0.2273	Val loss: 0.0254	Val corr: 0.1790	Best corr: 0.1790		2.1 s/epoch
2024-03-05 15:25:45     Model: 1/3      Epoch: 300/750  Train loss: 0.1617	Val loss: 0.0215	Val corr: 0.1747	Best corr: 0.1790		2.1 s/epoch
2024-03-05 15:36:10     Model: 1/3      Epoch: 400/750  Train loss: 0.1007	Val loss: 0.0233	Val corr: 0.2692	Best corr: 0.2692		495.5 s/epoch
2024-03-05 15:38:25     Model: 1/3      Epoch: 500/750  Train loss: 0.0554	Val loss: 0.0197	Val corr: 0.3041	Best corr: 0.3041		2.1 s/epoch
2024-03-05 15:40:36     Model: 1/3      Epoch: 600/750  Train loss: 0.0324	Val loss: 0.0267	Val corr: 0.3212	Best corr: 0.3212		2.1 s/epoch
2024-03-05 15:42:47     Model: 1/3      Epoch: 700/750  Train loss: 0.0218	Val loss: 0.0302	Val corr: 0.3078	Best corr: 0.3233		2.1 s/epoch
encode:   0%|          | 0/4 [00:00<?, ?it/s]/Users/wsp/miniconda3/envs/torchenv/lib/python3.11/site-packages/torch/utils/data/sampler.py:64: UserWarning: `data_source` argument is not used and will be removed in 2.2.0.You may still have custom implementation that utilizes it.
  warnings.warn("`data_source` argument is not used and will be removed in 2.2.0."
2024-03-05 15:53:52     Testing Model 1: Loss: 0.0291	Test corr: 0.379684

encode:   0%|          | 0/28 [00:00<?, ?it/s]/Users/wsp/miniconda3/envs/torchenv/lib/python3.11/site-packages/torch/utils/data/sampler.py:64: UserWarning: `data_source` argument is not used and will be removed in 2.2.0.You may still have custom implementation that utilizes it.
  warnings.warn("`data_source` argument is not used and will be removed in 2.2.0."
2024-03-05 16:27:41     Model: 2/3      Epoch: 100/750  Train loss: 0.3544	Val loss: 0.0487	Val corr: 0.1001	Best corr: 0.1052		2.0 s/epoch
2024-03-05 16:35:04     Model: 2/3      Epoch: 200/750  Train loss: 0.2625	Val loss: 0.0269	Val corr: 0.2044	Best corr: 0.2468		2.0 s/epoch
2024-03-05 16:37:18     Model: 2/3      Epoch: 300/750  Train loss: 0.1805	Val loss: 0.0200	Val corr: 0.2648	Best corr: 0.2648		2.1 s/epoch
2024-03-05 16:39:31     Model: 2/3      Epoch: 400/750  Train loss: 0.1001	Val loss: 0.0222	Val corr: 0.2612	Best corr: 0.2861		2.0 s/epoch
2024-03-05 16:43:09     Model: 2/3      Epoch: 500/750  Train loss: 0.0540	Val loss: 0.0203	Val corr: 0.2921	Best corr: 0.2921		2.0 s/epoch
2024-03-05 17:07:25     Model: 2/3      Epoch: 600/750  Train loss: 0.0295	Val loss: 0.0184	Val corr: 0.3406	Best corr: 0.3406		2.0 s/epoch
2024-03-05 17:10:12     Model: 2/3      Epoch: 700/750  Train loss: 0.0188	Val loss: 0.0190	Val corr: 0.3978	Best corr: 0.3978		2.0 s/epoch
2024-03-05 17:11:17     Testing Model 2: Loss: 0.0216   Test corr: 0.396069

encode:   0%|          | 0/28 [00:00<?, ?it/s]/Users/wsp/miniconda3/envs/torchenv/lib/python3.11/site-packages/torch/utils/data/sampler.py:64: UserWarning: `data_source` argument is not used and will be removed in 2.2.0.You may still have custom implementation that utilizes it.
  warnings.warn("`data_source` argument is not used and will be removed in 2.2.0."
2024-03-05 17:28:00     Model: 3/3      Epoch: 100/750  Train loss: 0.3069	Val loss: 0.0281	Val corr: 0.1082	Best corr: 0.1154		2.0 s/epoch
2024-03-05 17:30:23     Model: 3/3      Epoch: 200/750  Train loss: 0.2129	Val loss: 0.0189	Val corr: 0.2056	Best corr: 0.2056		2.2 s/epoch
2024-03-05 17:32:44     Model: 3/3      Epoch: 300/750  Train loss: 0.1359	Val loss: 0.0223	Val corr: 0.2002	Best corr: 0.2056		2.3 s/epoch
2024-03-05 17:35:08     Model: 3/3      Epoch: 400/750  Train loss: 0.0837	Val loss: 0.0232	Val corr: 0.2627	Best corr: 0.2627		2.2 s/epoch
2024-03-05 17:37:19     Model: 3/3      Epoch: 500/750  Train loss: 0.0431	Val loss: 0.0178	Val corr: 0.2841	Best corr: 0.2841		2.1 s/epoch
2024-03-05 17:39:29     Model: 3/3      Epoch: 600/750  Train loss: 0.0237	Val loss: 0.0179	Val corr: 0.2727	Best corr: 0.2841		2.0 s/epoch
2024-03-05 17:41:36     Model: 3/3      Epoch: 700/750  Train loss: 0.0161	Val loss: 0.0227	Val corr: 0.2637	Best corr: 0.2841		2.0 s/epoch
2024-03-05 17:42:40     Testing Model 3: Loss: 0.0192   Test corr: 0.406435

2024-03-05 17:42:40     Testing Ensemble Model: Loss: 0.0233	Test corr: 0.449102
```

## Predictions

This is where things are disappointing I think because of the lack of training data. 

```
2024-03-05 18:19:39	Load pretrained model from output/my_params_singles_training/model_1.pt
2024-03-05 18:19:39	Load pretrained model from output/my_params_singles_training/model_2.pt
2024-03-05 18:19:39	Load pretrained model from output/my_params_singles_training/model_3.pt
encode:   0%|          | 0/40 [00:00<?, ?it/s]/Users/wsp/miniconda3/envs/torchenv/lib/python3.11/site-packages/torch/utils/data/sampler.py:64: UserWarning: `data_source` argument is not used and will be removed in 2.2.0.You may still have custom implementation that utilizes it.
  warnings.warn("`data_source` argument is not used and will be removed in 2.2.0."
2024-03-05 18:34:29     Testing Ensemble Model: Loss: 0.2308	Test corr: 0.024935
```