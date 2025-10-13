## 

分析before和after下RT的差异：

使用代码：/home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/data/localizer_analysis/correlation_condition_RT.py

结果输出位置：/home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/data/decoding/result_analysis/condition_RT

<img alt="condition_RT_boxplot" src="https://github.com/user-attachments/assets/0edf918a-ea29-4403-b828-7e7264475cff" />


## 比较cue前面位置和后面位置的图片激活差异

使用代码：/home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/data/localizer_analysis/relative_sequence.py

结果输出位置：/home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/data/decoding/result_analysis/partial_sequence_analysis_sub

### 使用5TR的激活进行平均：（slope在5TR处有最大值）

![activation_sequence_after_5TR](https://github.com/user-attachments/assets/c1d00b7a-6c2f-48c2-9605-5950841cb40c)

![activation_sequence_before_5TR](https://github.com/user-attachments/assets/fcd1ca88-53e6-4618-b6bd-d4028386f309)

=== 5TR 前驱 vs 后继显著性检验结果 ===
====================================================================================================
条件          检验方法         t值        p值         效应量(d)      前驱均值     后继均值    95%置信区间
----------------------------------------------------------------------------------------------------
before      Paired t-test    -2.642      0.0138*     -2.642         0.0680       0.0826     [-0.0254, -0.0038]
after       Paired t-test    -2.398      0.0240*     -2.398         0.0675       0.0809     [-0.0243, -0.0024]
====================================================================================================
注: *p<0.05, **p<0.01,   ***p<0.001

### 使用2-8TR的激活进行平均：（slope在2-8 TR处有起伏）

![activation_sequence_after_2-8TR](https://github.com/user-attachments/assets/d7f5e95c-41ad-4b0e-b3d2-23d208ea8072)

![activation_sequence_before_2-8TR](https://github.com/user-attachments/assets/b075c88f-48f5-4e88-9633-e25bf29af86e)

=== 2-8TR 前驱 vs 后继显著性检验结果   ===
====================================================================================================
条件          检验方法         t值      p值        效应量(d)    前驱均值    后继均值    95%置信区间
----------------------------------------------------------------------------------------------------
before      Paired t-test    -2.081    0.0474*    -2.081       0.0716      0.0787     [-0.0136, -0.0004]
after       Paired t-test    -1.381    0.1791     -1.381       0.0757      0.0808     [-0.0123, 0.0021]
====================================================================================================
注: *p<0.05, **p<0.01,   ***p<0.001


