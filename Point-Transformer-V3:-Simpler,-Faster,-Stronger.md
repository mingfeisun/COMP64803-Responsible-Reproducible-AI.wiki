## Paper & Code
* [Paper](https://arxiv.org/abs/2312.10035)
* [Code](https://github.com/Pointcept/PointTransformerV3)

## Initial Analysis and Criticisms
PointTransformerV3 is the latest iteration of the PointTransformer series of models tackling classification and segmentation of 3D point clouds. Specifically V3 improves upon the efficiency and scalability of the already SOA model, allowing for large models to be trained and further improving performance.

The paper is well structured making it a pleasure to read and it's effective use of subsections and bold text makes finding specific topics on re-reads easy. Diagrams are well chosen making understanding concepts and comparisons easy. Experiment tables cover a large amount of popular and previous SOA models for point clouds, this makes it easy to place the work in context to that of the last 8 years as well as comparing to more recent comparative models. One issue with the tables is their order is slightly inconsistent, largely performance is in ascending order but some parts are out of order, such as for LargeKernel3D and PointMetaBase in Table 19. The tables also lack comparison to other 3D model classification/segmentation models and datasets, such as those that work with Meshes or Multiviews. While not always interchangeable it is often possible to change data formats in a pre processing step which allows for a greater range of models to be selected, because of this the omission is sorely felt and should be rectified to allow for better comparisons.

The code is spread across 2 git repositories. The high level one contains general information about Point Transformer V3 while the sub repo contains the code for the model on a specific commit. This makes their continuous development easier but does make accessing and running the model code troublesome as fixes are made continuously from v1, to v2, to v3 to the upcoming Sonata model. This means older models have persistent bugs which will never be addressed making reproducing experiments on specific versions slightly difficult.
Of the code itself, it is somewhat confusing. There are insufficient comments and no type hints. Additionally because of the rolling design of the repo, there are a significant amount of unused files which makes it harder to find the files you need to trace through functions of the system. It is designed in a way that if you run their specific commands on their specific datasets it will work fine but if you wish to pull apart the system to adapt it to your own needs it is difficult. Additional documentation would be extremely welcomed.

## Experiments To Reproduce
* [ScanNet](https://github.com/ScanNet/ScanNet)
* ScanNet200
* [S3DIS](https://redivis.com/datasets/9q3m-9w5pa1a2h)

## Experiments To Add
* [modelnet40](https://modelnet.cs.princeton.edu/)
* [human_seg](https://www.dropbox.com/scl/fi/r04ahap6vhuwzkjj9mpwk/?rlkey=dyjwx6ehxmarvtrzl6atvs9mz&e=1)

## Milestones
- [X] Get access to ScanNet
- [X] Get access to S3DIS
- [ ] Setup model environment
- [ ] Reproduce ScanNet experiment
- [ ] Reproduce ScanNet200 experiment
- [ ] Reproduce S3DIS experiment
- [ ] Make modelnet40 compatible
- [ ] Run modelnet40 experiment
- [ ] Make human_seg compatible
- [ ] Run human_seg experiment
- [ ] Write Report