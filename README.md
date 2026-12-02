# MNI152

## Dataset

| Dataset | File in this repo | Link | License |
|---------|-------------------|------|---------|
| Linear ICBM Average Brain (ICBM152) T1 | `icbm_avg_152_t1_tal_lin.nii` | [NIFTI 41MB](https://nist.mni.mcgill.ca/icbm-152lin/) | Collins, 1993–2009 |
| Linear ICBM Average Brain (ICBM152) T2 | `icbm_avg_152_t2_tal_lin.nii` | [NIFTI 41MB](https://nist.mni.mcgill.ca/icbm-152lin/) | Collins, 1993–2009 |
| Linear ICBM Average Brain (ICBM152) PD | `icbm_avg_152_pd_tal_lin.nii` | [NIFTI 41MB](https://nist.mni.mcgill.ca/icbm-152lin/) | Collins, 1993–2009 |
| MNI152 (NiiVue) T1 | `mni152.nii` | [NIFTI 4.1MB](https://niivue.github.io/niivue-demo-images/mni152.nii.gz) | Collins, 1993–2004, and BSD-2-Clause |
| ICBM 2009c Nonlinear Asymmetric T1 | `mni_icbm152_t1_tal_nlin_asym_09c.nii` | [NIFTI 57MB](https://www.bic.mni.mcgill.ca/~vfonov/icbm/2009/mni_icbm152_nlin_asym_09c_nifti.zip) | Collins, 1993–2004 |
| ICBM 2009c Nonlinear Asymmetric T2 | `mni_icbm152_t2_tal_nlin_asym_09c.nii` | [NIFTI 57MB](https://www.bic.mni.mcgill.ca/~vfonov/icbm/2009/mni_icbm152_nlin_asym_09c_nifti.zip) | Collins, 1993–2004 |
| ICBM 2009c Nonlinear Asymmetric PD | `mni_icbm152_pd_tal_nlin_asym_09c.nii` | [NIFTI 57MB](https://www.bic.mni.mcgill.ca/~vfonov/icbm/2009/mni_icbm152_nlin_asym_09c_nifti.zip) | Collins, 1993–2004 |
| ICBM 2009b Nonlinear Asymmetric T1 | `mni_icbm152_t1_tal_nlin_asym_09b_hires.nii`** | [NIFTI 358MB](https://www.bic.mni.mcgill.ca/~vfonov/icbm/2009/mni_icbm152_nlin_asym_09b_nifti.zip) | Collins, 1993–2004 |
| ICBM 2009b Nonlinear Asymmetric T2 | `mni_icbm152_t2_tal_nlin_asym_09b_hires.nii`** | [NIFTI 358MB](https://www.bic.mni.mcgill.ca/~vfonov/icbm/2009/mni_icbm152_nlin_asym_09b_nifti.zip) | Collins, 1993–2004 |
| ICBM 2009b Nonlinear Asymmetric PD | `mni_icbm152_pd_tal_nlin_asym_09b_hires.nii`** | [NIFTI 358MB](https://www.bic.mni.mcgill.ca/~vfonov/icbm/2009/mni_icbm152_nlin_asym_09b_nifti.zip) | Collins, 1993–2004 |

**Not committed due to filesize.

Each T2 and proton density volume is the same grid as its T1, so a slice index is the same place in all three. NiiVue distributes only the T1 `mni152.nii`. The 0.5 mm 2009b T2 is `mni_icbm152_t2_tal_nlin_asym_09b_hires.nii` and the proton density is `mni_icbm152_pd_tal_nlin_asym_09b_hires.nii`, both inside the 358MB archive.

`minimal.nii` and `avg152T1_RL_nifti.nii` are not included. The [NIfTI-1 test data](https://nifti.nimh.nih.gov/nifti-1/data) page states no license for them.

License text is in [LICENSE](LICENSE).

## mni152.py

View brain slices of the MNI152 dataset with visualization of brain slice planes.

```
python mni152.py [-h] [nii]
```

- `[nii]` — optional `.nii` or `.nii.gz` path. Defaults to the uncommented `PATH` in `mni152.py`.
- `[-h]` — show the usage and exit.

![](mni152.nii.png)