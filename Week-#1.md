Work done in Week One. 

Issue [#1](/ahdhn/EEC289Q-S18/issues/1)

# Inputs:
## 3D Models:
### ModelNet: 
* http://modelnet.cs.princeton.edu/
* 127K 3D models, 622 categories.
* ModelNet10: 4899 models, 10 categories
* ModelNet40: 12311 models, 40 category (uniformly oriented) -> Used in PointNet 
###  ShapeNet (by-part annotation): 
* https://www.shapenet.org/
* 3Million+ models and 4K+ categories
* Used for segmentation in PointNet (pre-release https://cs.stanford.edu/~ericyi/project_page/part_annotation/)
* Can use Blensor Kinect Simulator to generate incomplete point clouds from random viewports. 
###	Stanford 2D-3D-Semantics Dataset 
*	http://buildingparser.stanford.edu/dataset.html
*	For semantics segmentation.
*	Split semantics by room, sample rooms into blocks with area 1m*1m
*	9 Parameters: (x,y,z) and (r, g, b) and normalized location as to room.


# Summary 
## PointNet:
###	Input: 
* Mainly: set of 3D points. Extra: color + normal, etc.
*	uniformly sample 1024 points on mesh surface according to face area, normalize to unit sphere. 
* Augment by randomly rotate along the up axis + jitter with noise. 
###	Output:
* K score for all K candidate classes +Segmentation:
*	Compute global point cloud feature, then add it as a local feature to every point.
###	T-net: 
* to predict transformation.
