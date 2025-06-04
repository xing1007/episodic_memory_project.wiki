1.shuffle每个TR的分类概率
![1748488206675](https://github.com/user-attachments/assets/71590185-c89d-49f8-929b-4b81382519d7)

2.进行顺序建模
'''
        if condition == "after":
            if serial_pos == 4:
                continue
            elif serial_pos == 1:
                sequence = [trial_data['state1'], trial_data['state2'], trial_data['state3'], trial_data['state4']]
            elif serial_pos == 2:
                sequence = [trial_data['state2'], trial_data['state3'], trial_data['state4']]  
            elif serial_pos == 3:
                sequence = [trial_data['state3'], trial_data['state4']] 
                
        elif condition == "before":
            if serial_pos == 2:
                sequence = [trial_data['state2'], trial_data['state1']]
            elif serial_pos == 3:
                sequence = [trial_data['state3'], trial_data['state2'], trial_data['state1']]
            elif serial_pos == 4:
                sequence = [trial_data['state4'], trial_data['state3'], trial_data['state2'], trial_data['state1']]
            elif serial_pos == 5:
                sequence = [trial_data['state4'], trial_data['state3'], trial_data['state2'], trial_data['state1']]
'''

3.计算每个TR的slope

4.拼接每个trial（7TR）+间隔5TR 计算频谱
'''
    for i, trial in enumerate(unique_trials):
        df_trial = df_slopes[df_slopes['unique_trial'] == trial].sort_values(by='seq_tr')
        df_trial = df_trial[df_trial['seq_tr'] <= 7]
        
        for j, row in enumerate(df_trial.itertuples()):
            slope_series.append(row.slope)
            time_array.append(i * TRIAL_SPACING + j * TR_DURATION)

    frequency = np.linspace(MIN_FREQ, MAX_FREQ, N_FREQ)
    power = LombScargle(np.array(time_array), np.array(slope_series)).power(frequency)
'''

5.流程：
每个被试1000次permutation：shuffle，建sequence，计算slope，计算频谱
得到：