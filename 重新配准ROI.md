## 1.获取空间模板，重新选择ROI（先前ROI配准到被试空间，产生偏移）
### 1）pip install templateflow（使用 Python 下载，安装 templateflow）
### 2）运行/home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/standard.py

```
from templateflow import api as tfapi

template_path = tfapi.get(
    'MNI152NLin2009cAsym',
    desc=None,
    resolution=2,
    suffix='T1w'
)

print(template_path)
```

### 3）将模板文件复制到自己的文件路径

```
cp ~/.cache/templateflow/tpl-MNI152NLin2009cAsym/tpl-MNI152NLin2009cAsym_res-02_T1w.nii.gz \
   /home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/standard/
cp ~/.cache/templateflow/tpl-MNI152NLin2009cAsym/tpl-MNI152NLin2009cAsym_res-02_desc-brain_T1w.nii.gz \
   /home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/standard/
```

### 4）将掩膜mask重采样到被试使用的标准空间，并保持二值化
visual mask：

```
flirt -in /home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/data/mask/other/visual_cortex_mask.nii.gz \
-ref /home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/standard/tpl-MNI152NLin2009cAsym_res-02_desc-brain_T1w.nii.gz \
-out /home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/data/mask/other/visual_cortex_mask_aligned.nii.gz \
-applyxfm -usesqform -interp nearestneighbour
```

hpc：

```
flirt -in /home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/data/mask/hippocampus_mask.nii.gz \
-ref /home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/standard/tpl-MNI152NLin2009cAsym_res-02_desc-brain_T1w.nii.gz \
-out /home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/data/mask/hippocampus_mask_aligned.nii.gz \
-applyxfm -usesqform -interp nearestneighbour
```

phpc：

```
flirt -in /home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/data/mask/parahippocampal_mask.nii.gz \
-ref /home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/standard/tpl-MNI152NLin2009cAsym_res-02_desc-brain_T1w.nii.gz \
-out /home/yangmingxia/Desktop/n3/yangmingxia/episode_memory_fmri/data/mask/parahippocampal_mask_aligned.nii.gz \
-applyxfm -usesqform -interp nearestneighbour
```