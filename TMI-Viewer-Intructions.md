# tmi_viewer to view TMI files

The tmi_viewer package contains two programs:
### A) tmi_viewer

Displays multimodal neuroimaging data (surfaces and volumes) in the same space from a TMI file (although TMI files are not required).

Features:

- Multiple surfaces can be easily viewed with voxel images.
- Voxel images can be viewed as: (1) surfaces using a marching cube algorithm, (2) Voxel contour, (3) and voxel scalar field.

### B) tm_slices

Outputs a webpage with whole brain slices from voxel based neuroimages in native coordinates with optional overlaps.

These programs relies on Mayavi, and setting can changed using the Mayavi interactive session. If you use it please cite: Ramachandran, P. and Varoquaux, G., Mayavi. _3D Visualization of Scientific Data_ IEEE Computing in Science & Engineering, 13 (2), pp. 40-51 (2011).