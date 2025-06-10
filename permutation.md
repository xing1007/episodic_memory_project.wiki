1.应用分类器得到每个TR的分类概率，重构trial————将后5TR与下一个trial的前7个TR结合成新的trial

2.进行顺序建模，每次permutation都shuffle各condition和serial position对应的顺序（随机分配顺序）

```
sequence = 

[trial_data['state1'], trial_data['state2'], trial_data['state3'], trial_data['state4']]

[trial_data['state2'], trial_data['state3'], trial_data['state4']]  

[trial_data['state3'], trial_data['state4']] 

[trial_data['state1'], trial_data['state2']

[trial_data['state1'], trial_data['state2'], trial_data['state3']

[trial_data['state1'], trial_data['state2'], trial_data['state3'], trial_data['state4']]

[trial_data['state1'], trial_data['state2'], trial_data['state3'], trial_data['state4']]

```

3.计算每个TR的slope

4.拼接每个trial（7TR）+间隔5TR 计算频谱（对于分condition计算的情况，要拼接全局trial，但只放相应条件的slope，其余留空）

```

    for i, trial in enumerate(unique_trials):
        df_trial = df_slopes[df_slopes['unique_trial'] == trial].sort_values(by='seq_tr')
        df_trial = df_trial[df_trial['seq_tr'] <= 7]
        
        for j, row in enumerate(df_trial.itertuples()):
            slope_series.append(row.slope)
            time_array.append(i * TRIAL_SPACING + j * TR_DURATION)

    frequency = np.linspace(MIN_FREQ, MAX_FREQ, N_FREQ)
    power = LombScargle(np.array(time_array), np.array(slope_series)).power(frequency)

```

5.流程：
每个被试1000次permutation：shuffle sequence，计算slope，计算频谱

6.计算95百分位数