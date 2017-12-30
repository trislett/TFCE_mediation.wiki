# Using tm_multimodal mmr to analyze multimodal neuroimaging data with TFCE enhancement

### 1) Creation of the [TMI file](https://github.com/trislett/TFCE_mediation/wiki/TMI-Neuroimaging-File-Format) with multiple surface (of either voxel or vertex images)

Say that your study includes five different types data (4 freesurfer surface projected, 1 voxel-based):

Note: all data MUST have the same subject of subjects.

In your current directory, an example of data files from multiple modalities would be:

**Vertex-based:**
* Surface area (?h.all.area.03B.mgh)
* Cortical thickness (?h.all.thickness.03B.mgh)
* Grey Matter Neurite Density (?h.all.ICVF.03B.mgh)
* N-Back 2v0 contrast (?h.all.nbackS8.03B.mgh)

**Voxel-based:**
* TBSS FA skeleton (all_FA_skeletonised.nii.gz; mean_FA_skeletonised_mask.nii.gz)

The TMI file will have to be created in multiple steps.

(1) Add the surface data, surface objects, adjacency sets:

```
tm_multimodal create-tmi -o all.multimodal.tmi \
-i ?h.all.area.03B.mgh ?h.all.thickness.03B.mgh ?h.all.ICVF.03B.mgh ?h.all.nbackS8.03B.mgh \
-i_fs $TFCE_mediation/tfce_mediation/adjacency_sets/?h.midthickness $TFCE_mediation/tfce_mediation/adjacency_sets/?h.midthickness $TFCE_mediation/tfce_mediation/adjacency_sets/?h.midthickness $TFCE_mediation/tfce_mediation/adjacency_sets/?h.midthickness \ 
-i_adj $TFCE_mediation/tfce_mediation/adjacency_sets/?h_adjacency_dist_3.0_mm.npy
```

Explanation: In total eight surfaces have been included in the file (left and right hemisphere for each modality). For each surface, a corresponding surface objects must be added. In this case, the midthickness project fsaverage that is packaged with TFCE_mediation. Last, one set of adjacency objects is added for the left and right hemispheres. Again in this case, the adjacency set is the one packaged with TFCE_mediation and it is the adjacency geodesic distance based on the midthickness surface object.

(2) Add the TBSS data and mask:

```
tm_multimodal create-tmi -a all.multimodal.tmi \
-i all_FA_skeletonised.nii.gz \ 
-i_masks mean_FA_skeletonised_mask.nii.gz
```
Explanation: The all.multimodal.tmi file is appended to included the all_FA_skeletonised.nii.gz after the data mask has been applied (-i_masks mean_FA_skeletonised_mask.nii.gz). The file isn't ready for analysis until an adjacency set is created for the voxel mask. 

(3) Add the adjacency set for the voxel mask:
```
tm_multimodal multimodal-adjacency -a all.multimodal.tmi \
-t voxel \
-va 26 \
-i mean_FA_skeletonised_mask.nii.gz
```
Explanation: The all.multimodal.tmi file is appended to included adjacency set for the mean_FA_skeletonised_mask.nii.gz. The voxel adjacency is set to 26 directions (-va 26), see this is a skeleton mask (i.e., adjacency in all directions). For fMRI or VBM, 6 directions should be used. Now the TMI is ready for analysis

(Optional 4) Check the TMI file:
 
```
tm_multimodal read-tmi-header -i all.multimodal.tmi 
```

_Did you make a mistake with appending the TMI file? No problem! TMI files have a history function. Just 'roll-back' the file to an earlier version using_ `tm_multimodal edit-tmi --revert {time-point}`


### 2) Statistical analysis using _tm_multimodal mmr_ OR _tm_multimodal mmr-lr_

The mmr (multimodal, multisurface regression) and mmr-lr (mmr low ram) scripts perform the regression, randomisation, and correct images for multiple comparison among **all** surfaces (vertex or voxel-based). The main difference between mmr and mmr-lr is that mmr performs TFCE across the entire dataset which can be RAM intensive. Conversely, mmr-lr creates memory-mapped files for each surface/adjacency set/etc. and runs them separately. This allows more parallel process for randomisation; therefore, mmr-lr is theoretically faster (and recommended).

Two steps are necessary: analysis/randomisation, FWER correction

(1) Statistical analysis using mmr-lr

```
tm_multimodal mmr-lr -i_tmi all.multimodal.tmi -i predictor_resids.csv -c covars_std_dm.csv -sa 0 1 0 1 0 1 0 1 2 --tfce 2 .67 2 1 -st 0 0 0 0 0 0 0 0 1 -os -n 10000 -p 12
```
