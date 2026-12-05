# CFLPA-Net
CFLPA-Net: Scene Text Detection with Cross-Feature Fusion and Location-Perceptive Attention

Scene text varies in size, orientation, and shape, making accurate detection difficult against cluttered backgrounds. We propose CFLPA-Net, a segmentation-based detector that combines cross-level feature fusion with directional attention. Its cross-feature fusion module links shallow spatial features with deep semantic features through element-wise multiplication and residual connections. The location-perceptive attention module pools feature along the horizontal and vertical axes separately, retaining the corresponding row and column positions. We also use deformable convolution in the ResNet50 backbone to adapt sampling locations to text geometry. Adding the fusion and attention modules improves baseline F-measures by 6.2% and 2.8% on MSRA-TD500 and ICDAR2015, respectively. CFLPA-Net achieves F-measures of 87.1%, 87.3%, 91.1%, 78.8%, and 77.1% on ICDAR2015, Total-Text, MSRA-TD500, ICDAR2017-MLT, and MTWI, respectively. These scores rank first among the compared state-of-the-art methods on four benchmarks. The results show that combining cross-level spatial and semantic information with directional attention improves the detection of scene text across benchmarks with different text geometries. 


-----------------------------------------December 5, 2026-----------------------------------------

This work has been submitted to Visual Intelligence. After the paper is accepted, we will release the experimental code.
