Work done in Week One. 
As start up for the first week, we highlight the challenges we have learnt about applying neural network on point cloud for classification and segmentation. We also explore the available data-sets that we are going to work on. 

# Point Clouds Learning:

Point clouds, or scattered collections of points in 2D or 3D, are the simplest shape representation; they comprise the output of 3D sensing technology including [LiDAR](https://en.wikipedia.org/wiki/Lidar) scanners and stereo reconstruction. Application that use point clouds include [indoor navigation](https://arxiv.org/pdf/1609.05143.pdf), [self-driving vehicles](https://arxiv.org/pdf/1711.08488.pdf), [robotics](https://www.sciencedirect.com/science/article/pii/S0921889008001140), and [shape synthesis and modeling](http://www.cs.princeton.edu/~funk/iccv09.pdf).

Traditional methods for solving point cloud classification and segmentation reply on handcrafted features to capture geometric properties of the point cloud. The task of designing deep neural network suitable for 3D data is non-trivial. For example, most information in RGB images is encoded as pixels and pixels intensity distribution for each color channel. However, information of 3D models resides on the surface, unlike 2D pixels images. Therefore, feature useful for 2D image classification might not necessarily be sufficient for 3D model’s classification. CAD models are often colorless and therefore the models must be able to pick up on other features. Standard deep neural network models take as input data with regular structures while point clouds are fundamentally irregular; point positions are continuously distributed in the space and any permutation of their ordering does not change the spatial distribution. 

3D deep learning methods on point clouds can be split into two classes. View-based and volumetric representations exemplify techniques that try to place geometric data onto a grid and apply existing deep learning algorithms on the adapted structure. 

**View-based methods** View-based techniques represent a 3D object as a collection of 2D views, to which standard CNNs used in image analysis can be applied. Typically, a CNN is applied to each view and then resulting features are aggregated by a view pooling procedure. View-based approaches are also good match for applications where the input comes from a 3D sensor and represented as a range image in which case a single view can be used. 

**Voumetric Methods** Voxelization is a straightforward way to convert unstructured geometric data to a regulra 3D grid over which standard CNN operations can be applied. These volumetric representations are often wasteful, since voxelization produces a sparsely-occupied 3D grid. Time and space complexity considerations limit the resolution of the volumetric grids, yielding quantization artifacts. Space partition methods like [kd-tree](https://en.wikipedia.org/wiki/K-d_tree) or [octrees](https://en.wikipedia.org/wiki/Octree) remedy some resolution issues but still reply on subdivision of a bounding volume rather than local geometric structure. 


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
