# awesome-deep-reinforcement-learning with stars

* [awesome-deep-reinforcement-learning](#awesome-deep-reinforcement-learning)
  * [General Machine Learning (ML)](#general-machine-learning-ml)
    * [General ML Software Frameworks](#general-ml-software-frameworks)
    * [General ML Books](#general-ml-books)
  * [Neural Networks (NN) and Deep Neural Networks (DNN)](#neural-networks-nn-and-deep-neural-networks-dnn)
    * [NN/DNN Software Frameworks](#nndnn-software-frameworks)
    * [NN/DNN Models](#nndnn-models)
      * [Image Object Segmentation, Localization, Detection Models](#image-object-segmentation-localization-detection-models)
      * [Image Segmentation Models](#image-segmentation-models)
      * [Image Detection Models](#image-detection-models)
      * [Image Classification Models](#image-classification-models)
      * [Graph/Manifold/Network Convolutional Models](#graphmanifoldnetwork-convolutional-models)
      * [Generative Models](#generative-models)
      * [Recurrent Models](#recurrent-models)
      * [Word Embedding Models](#word-embedding-models)
      * [More Models](#more-models)
    * [NN/DNN Datasets](#nndnn-datasets)
      * [Image Classification](#image-classification)
      * [Image Detection](#image-detection)
      * [Image Segmentation](#image-segmentation)
      * [Motion](#motion)
      * [Text](#text)
      * [Signal Separation](#signal-separation)
      * [Swiping (mobile text entry gesture typing)](#swiping-mobile-text-entry-gesture-typing)
    * [NN/DNN Benchmarks](#nndnn-benchmarks)
    * [NN/DNN Pretrained Models](#nndnn-pretrained-models)
    * [NN/DNN Techniques Misc](#nndnn-techniques-misc)
    * [NN/DNN Visualization and Explanation](#nndnn-visualization-and-explanation)
  * [Reinforcement Learning (RL) and Deep Reinforcement Learning (DRL)](#reinforcement-learning-rl-and-deep-reinforcement-learning-drl)
    * [RL/DRL Algorithms](#rldrl-algorithms)
      * [RL/DRL algorithm classification adapted from Reinforcement Learning Specialization](#rldrl-algorithm-classification-adapted-from-reinforcement-learning-specialization)
      * [DRL algorithm classification adapted from CS285 at UC Berkeley](#drl-algorithm-classification-adapted-from-cs285-at-uc-berkeley)
      * [RL/DRL algorithm classification from OpenAI Spinning Up](#rldrl-algorithm-classification-from-openai-spinning-up)
      * [Just a random misc RL/DRL algorithms and techniques](#just-a-random-misc-rldrl-algorithms-and-techniques)
      * [Cool image](#cool-image)
    * [RL/DRL Algorithm Implementations and Software Frameworks](#rldrl-algorithm-implementations-and-software-frameworks)
    * [RL/DRL Environments](#rldrl-environments)
    * [RL/DRL Benchmarking](#rldrl-benchmarking)
    * [RL/DRL Books](#rldrl-books)
  * [Evolutionary Algorithms (EA)](#evolutionary-algorithms-ea)
  * [Misc Tools](#misc-tools)
  * [Similar pages](#similar-pages)

Curated list for Deep Reinforcement Learning (DRL): software frameworks, models, datasets, gyms, baselines...

To accomplish this, includes general Machine Learning (ML), Neural Networks (NN) and Deep Neural Networks (DNN) with many vision examples, and Reinforcement Learning (RL) with videogames/robotics examples. Some alternative Evolutionary Algorithms (EA) with similar objectives included too.

## General Machine Learning (ML)

### General ML Software Frameworks

* [scikit-learn](http://scikit-learn.org) (API: Python)
* [scikit-image](http://scikit-image.org) (API: Python)
* [microsoft/DirectML](https://github.com/microsoft/DirectML) ⭐ 2,591 | 🐛 18 | 🌐 C++ | 📅 2026-04-27 (API: C++, Python)

### General ML Books

* Jake VanderPlas, "Python Data Science Handbook", 2017. [safari](http://proquest.safaribooksonline.com/book/programming/python/9781491912126)

## Neural Networks (NN) and Deep Neural Networks (DNN)

### NN/DNN Software Frameworks

* Docker images with several pre-installed software frameworks: [1](https://github.com/ufoym/deepo) ⭐ 6,281 | 🐛 0 | 🌐 Python | 📅 2026-03-25, [2](https://github.com/floydhub/dl-docker) ⭐ 3,851 | 🐛 68 | 🌐 Python | 📅 2019-08-21, [3](https://github.com/bethgelab/docker-deeplearning) ⭐ 9 | 🐛 4 | 🌐 Python | 📅 2019-05-07.
* Projects to port trained models from one software framework to another: [1](https://github.com/ysh329/deep-learning-model-convertor) ⭐ 3,235 | 🐛 2 | 📅 2023-06-26
* Overview: [presentation](https://project.inria.fr/deeplearning/files/2016/05/DLFrameworks.pdf) ([permalink](https://github.com/jgvictores/awesome-deep-reinforcement-learning/blob/143a885cc10b4331b9b3fa3e1a9436d5325676af/doc/inria2017DLFrameworks.pdf)).

Attempling to order software frameworks by popularity (in practice should look at more aspects such as last updates, forks, etc):

* [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) ⭐ 201,860 | 🐛 3,439 | 🌐 C++ | 📅 2026-11-30 [TensorFlow](https://www.tensorflow.org) (low-level) (API: Python most stable, JavaScript, C++, Java...) (support: Google). [![GitHub stars](https://img.shields.io/github/stars/tensorflow/tensorflow)](https://github.com/tensorflow/tensorflow/stargazers) ⭐ 201,860 | 🐛 3,439 | 🌐 C++ | 📅 2026-11-30 ![GitHub last commit](https://img.shields.io/github/last-commit/tensorflow/tensorflow?label=last%20update)
  * Tutorials: [1](https://medium.com/@tifa2up/image-classification-using-deep-neural-networks-a-beginner-friendly-approach-using-tensorflow-94b0a090ccd4)
* [pytorch/pytorch](https://github.com/pytorch/pytorch) ⭐ 105,771 | 🐛 18,761 | 🌐 Python | 📅 2026-11-30 [PyTorch](https://pytorch.org/) (API: Python) (support: Facebook AI Research). [![GitHub stars](https://img.shields.io/github/stars/pytorch/pytorch)](https://github.com/pytorch/pytorch/stargazers) ⭐ 105,771 | 🐛 18,761 | 🌐 Python | 📅 2026-11-30 ![GitHub last commit](https://img.shields.io/github/last-commit/pytorch/pytorch?label=last%20update)
* [keras-team/keras](https://github.com/keras-team/keras) ⭐ 64,458 | 🐛 321 | 🌐 Python | 📅 2026-11-26 [Keras](https://keras.io) (layer over: TensorFlow, theano...) (API: Python) (support: Google). [wikipedia](https://en.wikipedia.org/wiki/Keras) [![GitHub stars](https://img.shields.io/github/stars/keras-team/keras)](https://github.com/keras-team/keras/stargazers) ⭐ 64,458 | 🐛 321 | 🌐 Python | 📅 2026-11-26 ![GitHub last commit](https://img.shields.io/github/last-commit/keras-team/keras?label=last%20update)
  * Examples/tutorials: [keras](https://github.com/keras-team/keras/blob/master/examples) ⭐ 64,458 | 🐛 321 | 🌐 Python | 📅 2026-11-26, [1](https://www.datacamp.com/community/tutorials/deep-learning-python), [2](https://elitedatascience.com/keras-tutorial-deep-learning-in-python)
  * Book: Antonio Gulli and Sujit Pal, "Deep Learning with Keras", 2017. [safari](https://proquest.safaribooksonline.com/book/programming/machine-learning/9781787128422)
  * Book: Mike Bernico, "Deep Learning Quick Reference", 2018. [safari](https://proquest.safaribooksonline.com/book/programming/machine-learning/9781788837996)
  * Used internally by <http://www.fast.ai>
* [PaddlePaddle](https://github.com/PaddlePaddle/Paddle) ⭐ 24,152 | 🐛 1,489 | 🌐 C++ | 📅 2026-11-27: PArallel Distributed Deep LEarning
* [Sonnet](https://deepmind.com/blog/open-sourcing-sonnet/) ([GitHub](https://github.com/deepmind/sonnet) ⭐ 9,978 | 🐛 45 | 🌐 Python | 📅 2026-11-03) (layer over: TensorFlow) (API: Python) (support: DeepMind)
* Tensorpack ([GitHub](https://github.com/ppwwyyxx/tensorpack) ⭐ 6,279 | 🐛 14 | 🌐 Python | 📅 2023-08-06) (a tensorflow wrapper)
* tiny-dnn ([GitHub](https://github.com/tiny-dnn/tiny-dnn) ⭐ 6,025 | 🐛 297 | 🌐 C++ | 📅 2022-04-17) (API: C++ (C++14))
* [Chainer](http://www.chainer.org) ([GitHub](https://github.com/chainer/chainer) ⭐ 5,918 | 🐛 16 | 🌐 Python | 📅 2023-08-28) (API: Python) (support: Preferred Networks)
  * In addition to chainerrl below, there is also a chainercv: [1](https://github.com/chainer/chainercv) ⚠️ Archived
  * Define-by-Run rather than Define-and-Run.
* [DALI](https://docs.nvidia.com/deeplearning/dali/user-guide/docs/index.html) ([NVIDIA/DALI](https://github.com/NVIDIA/DALI) ⭐ 5,808 | 🐛 219 | 🌐 C++ | 📅 2026-11-30): A GPU-accelerated library containing highly optimized building blocks and an execution engine for data processing to accelerate deep learning training and inference applications.
* [flashlight/flashlight](https://github.com/flashlight/flashlight) ⭐ 5,479 | 🐛 126 | 🌐 C++ | 📅 2026-10-27 [![GitHub stars](https://img.shields.io/github/stars/flashlight/flashlight)](https://github.com/flashlight/flashlight/stargazers) ⭐ 5,479 | 🐛 126 | 🌐 C++ | 📅 2026-10-27 ![GitHub last commit](https://img.shields.io/github/last-commit/flashlight/flashlight?label=last%20update)
* Ignite ([GitHub](https://github.com/pytorch/ignite) ⭐ 4,807 | 🐛 228 | 🌐 Python | 📅 2026-11-30) (a pytorch wrapper)
* <https://github.com/janhuenermann/neurojs> ⭐ 4,363 | 🐛 6 | 🌐 JavaScript | 📅 2023-10-10 [![GitHub stars](https://img.shields.io/github/stars/janhuenermann/neurojs)](https://github.com/janhuenermann/neurojs/stargazers) ⭐ 4,363 | 🐛 6 | 🌐 JavaScript | 📅 2023-10-10 ![GitHub last commit](https://img.shields.io/github/last-commit/janhuenermann/neurojs?label=last%20update)
* [oneapi-src/oneDNN](https://github.com/oneapi-src/oneDNN) ⭐ 4,099 | 🐛 191 | 🌐 C++ | 📅 2026-11-30 (API: C++)
* [jittor](https://github.com/Jittor/jittor) ⭐ 3,241 | 🐛 316 | 🌐 Python | 📅 2026-11-30 (API: Python)
* [sony/nnabla](https://github.com/sony/nnabla) ⚠️ Archived (API: C++)
* TransmogrifAI ([GitHub](https://github.com/salesforce/TransmogrifAI) ⭐ 2,280 | 🐛 46 | 🌐 Scala | 📅 2026-06-02) (API: Scala)
* [ONNX](https://onnx.ai)
* [OpenCV](https://www.opencv.org) has DNN: <https://docs.opencv.org/3.3.0/d2/d58/tutorial_table_of_content_dnn.html>
* [MXNet](https://mxnet.apache.org/) (API: Python, C++, Clojure, Julia, Perl, R, Scala) (support: Apache)
  * Tutorial: [1](https://github.com/llSourcell/MXNet) ⭐ 23 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2018-02-28
* [Darknet](https://pjreddie.com/darknet) (API: C)
* [ml5](https://ml5js.org/) (API: JavaScript) (a tensorflow\.js wrapper)
* [DL4J](https://deeplearning4j.org/) (API: Java)
* [Torch](http://torch.ch/) (API: Lua) (support: Facebook AI Research).
  * Multi-layer Recurrent Neural Networks (LSTM, GRU, RNN) for character-level language models: [1](https://github.com/karpathy/char-rnn) ⭐ 12,148 | 🐛 112 | 🌐 Lua | 📅 2023-10-24
* [CoreML](https://developer.apple.com/documentation/coreml) (API: Objective-C) (support: Apple)
* [OpenNN](http://www.opennn.net) (API: C++)
* [PyBrain](http://www.pybrain.org) (API: Python)
* [Caffe](http://caffe.berkeleyvision.org/) (very used, but down here because [caffe2 merged into pytorch](https://caffe2.ai/blog/2018/05/02/Caffe2_PyTorch_1_0.html))
* theano (very used, but down here because [MILA stopped developing](https://groups.google.com/forum/#!msg/theano-users/7Poq8BZutbY/rNCIfvAEAwAJ))
  * Still many tutorials: <https://github.com/lisa-lab/DeepLearningTutorials> ⭐ 4,150 | 🐛 22 | 🌐 Python | 📅 2020-09-30

### NN/DNN Models

#### Image Object Segmentation, Localization, Detection Models

Overviews: [1](https://towardsdatascience.com/r-cnn-fast-r-cnn-faster-r-cnn-yolo-object-detection-algorithms-36d53571365e). Taxonomy: [1](http://cs231n.stanford.edu/slides/2017/cs231n_2017_lecture11.pdf).

#### Image Segmentation Models

* Detectron (2018). Ross Girshick et Al; FAIR. [facebookresearch/Detectron](https://github.com/facebookresearch/Detectron/) ⚠️ Archived and [facebookresearch/detectron2](https://github.com/facebookresearch/detectron2) ⭐ 35,016 | 🐛 599 | 🌐 Python | 📅 2026-10-27
* FCIS (2017). "Fully Convolutional Instance-aware Semantic Segmentation". [arxiv](https://arxiv.org/abs/1611.07709). Coded in caffe but released in [mxnet](https://github.com/msracver/FCIS) ⭐ 1,561 | 🐛 92 | 🌐 Cuda | 📅 2021-09-27, port: [chainer](https://github.com/knorth55/chainer-fcis) ⭐ 42 | 🐛 3 | 🌐 Python | 📅 2020-05-08.
* U-Net (2015); Olaf Ronneberger et Al; "Convolutional Networks for Biomedical Image Segmentation"; [arxiv](https://arxiv.org/abs/1505.04597). [caffe](https://lmb.informatik.uni-freiburg.de/people/ronneber/u-net/).

#### Image Detection Models

* YOLO (2015). Joseph Redmond et Al; U Washington, Allen AI, FAIR; "You Only Look Once: Unified, Real-Time Object Detection"; [arxiv](https://arxiv.org/abs/1506.02640). Variants: YOLO9000, YOLO v3... [Darknet](https://pjreddie.com/darknet/yolo), ports: [tensorflow](https://github.com/thtrieu/darkflow) ⭐ 6,138 | 🐛 641 | 🌐 Python | 📅 2023-10-23.
* SSD (2015). Wei Liu et Al; UNC, Zoox, Google, et Al; "SSD: Single Shot MultiBox Detector"; [arxiv](https://arxiv.org/abs/1512.02325). [caffe](https://github.com/intel/caffe/wiki/SSD:-Single-Shot-MultiBox-Detector) ⚠️ Archived
* OverFeat (2015). Pierre Sermanet, David Eigen, Xiang Zhang, Michael Mathieu, Rob Fergus, and Yann LeCun; NYU; "OverFeat: Integrated Recognition, Localization and Detection using Convolutional Networks"; [arxiv](https://arxiv.org/abs/1312.6229).
* R-CNN (2013). Ross Girshick et Al; Berkeley; "Rich feature hierarchies for accurate object detection and semantic segmentation"; [arxiv](https://arxiv.org/abs/1311.2524). Variants ([summary](https://blog.athelas.com/a-brief-history-of-cnns-in-image-segmentation-from-r-cnn-to-mask-r-cnn-34ea83205de4)): Fast R-CNN, Faster R-CNN, Mask R-CNN.

#### Image Classification Models

Overviews: [1](https://adeshpande3.github.io/The-9-Deep-Learning-Papers-You-Need-To-Know-About.html), [2](http://cv-tricks.com/cnn/understand-resnet-alexnet-vgg-inception/), [3](https://medium.com/@sidereal/cnns-architectures-lenet-alexnet-vgg-googlenet-resnet-and-more-666091488df5)

* DenseNets (2017). Gao Huang et Al; "Densely Connected Convolutional Networks"; [arxiv](https://arxiv.org/abs/1608.06993v1). [torch](https://github.com/liuzhuang13/DenseNet) ⭐ 4,874 | 🐛 30 | 🌐 Lua | 📅 2024-01-09 includes links to ports.
* EfficientNets (2019). Mingxing Tan and Quoc V. Le; Google; "EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks"; [arxiv](https://arxiv.org/abs/1905.11946).
* MobileNets (2017). Andrew Howard et Al; Google; "MobileNets: Efficient Convolutional Neural Networks for Mobile Vision Applications"; [arxiv](https://arxiv.org/abs/1704.04861).
* ResNet (2015). Kaiming He et Al; Microsoft Research; "Deep Residual Learning for Image Recognition"; [arxiv](https://arxiv.org/abs/1512.03385). Introduces "Residual Blocks" via "Skip Connections" (some cite similarities with GRUs), and additionally uses heavy batch normalization. Variants: ResNet50, ResNet101, ResNet152 (correspond to number of layers). 25.5 million parameters.
* VGGNet (Sept 2014). Karen Simonyan, Andrew Zisserman; Visual Geometry Group (Oxford); "Very Deep Convolutional Networks for Large-Scale Image Recognition"; [arxiv](https://arxiv.org/abs/1409.1556). Input: 224x224x3. Conv/pool and fully connected. Variants: VGG11, VGG13, VGG16, VGG19 (correspond to number of layers); with batch normalization. 138 million parameters; trained on 4 Titan Black GPUs for 2-3 weeks.
* GoogLeNet/InceptionV1 (Sept 2014). Christian Szegedy et Al; Google, UNC; "Going Deeper with Convolutions"; [arxiv](https://arxiv.org/abs/1409.4842). 22 layer deep CNN. Only 4-7 million parameters, via smaller convs. A more aggressive cropping approach than that of Krizhevsky. Batch normalization, image distortions, RMSprop. Uses 9 novel "Inception modules" (at each layer of a traditional ConvNet, you have to make a choice of whether to have a pooling operation or a conv operation as well as the choice of filter size; an Inception module performa all these operations in parallel), and no fully connected. Trained on CPU (estimated as weeks via GPU) implemented in DistBelief (closed-source predecessor of TensorFlow). Variants ([summary](https://towardsdatascience.com/a-simple-guide-to-the-versions-of-the-inception-network-7fc52b863202)): v1, v2, v4, resnet v1, resnet v2; v9 ([slides](http://lsun.cs.princeton.edu/slides/Christian.pdf)). Also see [Xception (2017)](https://arxiv.org/pdf/1610.02357.pdf) paper.
* NIN (2013). Min Lin et Al; NUSingapore; "Network In Network"; [arxiv](http://arxiv.org/abs/1312.4400). Provides inspiration for GoogLeNet.
* ZFNet (2013). Matthew D Zeiler and Rob Fergus; NYU; "Visualizing and Understanding Convolutional Networks"; [doi](https://doi.org/10.1007/978-3-319-10590-1_53), [arxiv](https://arxiv.org/abs/1311.2901). Similar to AlexNet, with well-justified finer tuning and visualization (namely Deconvolutional Network).
* AlexNet (2012). Alex Krizhevsky, Ilya Sutskever, Geoffrey E. Hinton; SuperVision (UToronto); "ImageNet Classification with Deep Convolutional Neural Networks"; [doi](https://doi.org/10.1145/3065386). In 224x224 (227x227?) color patches (and their horizontal reflections) from 256x256 color images; 5 conv, maxpool, 3 full; ReLU; SVD with momentum; dropout and data augmentation. 60-61 million parameters, split into 2 pipelines to enable 5-6 day GTX 580 GPU training (while CPU data augmentation).
* LeNet-5 (1998). Yann LeCun et Al; ATT now at Facebook AI Research; "Gradient-based learning applied to document recognition"; [doi](https://doi.org/10.1109/5.726791). In 32x32 grayscale; 7 layer (conv, pool, full...). 60 thousand parameters.

#### Graph/Manifold/Network Convolutional Models

* [thunlp/GNNPapers](https://github.com/thunlp/GNNPapers) ⭐ 16,847 | 🐛 15 | 📅 2023-12-20
* [DLG](http://dgl.ai/): [dmlc/dgl](https://github.com/dmlc/dgl) ⭐ 14,303 | 🐛 611 | 🌐 Python | 📅 2025-07-31
* [chihming/awesome-network-embedding](https://github.com/chihming/awesome-network-embedding) ⭐ 2,630 | 🐛 4 | 📅 2020-12-08
* [tensorflow/gnn](https://github.com/tensorflow/gnn) ⭐ 1,552 | 🐛 45 | 🌐 Python | 📅 2026-11-27
* "Signed Graph Convolutional Network" (ICDM 2018); [pytorch](https://github.com/benedekrozemberczki/SGCN) ⭐ 278 | 🐛 1 | 🌐 Python | 📅 2023-03-18
* [Geometric deep learning](http://geometricdeeplearning.com)

#### Generative Models

Tutorial: [pytorch](https://github.com/leongatys/GenerativeImageModellingWithDNNs) ⭐ 26 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2017-08-20

* Deep Dream. [caffe](https://github.com/google/deepdream) ⚠️ Archived
* Auto-Regressive Generative Models: PixelRNN, PixelCNN++... [ref](https://towardsdatascience.com/auto-regressive-generative-models-pixelrnn-pixelcnn-32d192911173)
* Style Transfer:
  * Deep Photo Style Transfer (2017). Fujun Luan et Al, "Deep Photo Style Transfer"; [arxiv](https://arxiv.org/abs/1703.07511). [torch+matlab](https://github.com/luanfujun/deep-photo-styletransfer) ⭐ 9,977 | 🐛 34 | 🌐 Matlab | 📅 2021-08-02
  * Fujun Luan et Al (2018), "Deep Painterly Harmonization"; [arxiv](https://arxiv.org/abs/1804.03189). [torch+matlab](https://github.com/luanfujun/deep-painterly-harmonization) ⭐ 6,034 | 🐛 34 | 🌐 Cuda | 📅 2021-08-02
  * Neuralart (2015). Leon A. Gatys et Al; "A Neural Algorithm of Artistic Style"; [arxiv](https://arxiv.org/abs/1508.06576). Uses base+style+target as inputs and optimizes for target via BFGS. [tensorflow](https://github.com/ckmarkoh/neuralart_tensorflow) ⭐ 493 | 🐛 5 | 🌐 Python | 📅 2022-11-27, [torch](https://github.com/jcjohnson/neural-style) ⭐ 18,267 | 🐛 318 | 🌐 Lua | 📅 2018-02-23, keras [1](https://github.com/keras-team/keras/blob/master/examples/neural_style_transfer.py) ⭐ 64,458 | 🐛 321 | 🌐 Python | 📅 2026-11-26 [2](https://github.com/titu1994/Neural-Style-Transfer) ⭐ 2,285 | 🐛 17 | 🌐 Jupyter Notebook | 📅 2023-02-13 [3](https://github.com/handong1587/handong1587.github.io/blob/master/_posts/deep_learning/2015-10-09-fun-with-deep-learning.md) ⭐ 3,132 | 🐛 3 | 🌐 CSS | 📅 2023-11-22 [4](https://medium.com/mlreview/making-ai-art-with-style-transfer-using-keras-8bb5fa44b216)
  * Tutorial: [tensorflow](http://www.subsubroutine.com/sub-subroutine/2016/11/12/painting-like-van-gogh-with-convolutional-neural-networks)
* GANs:
  * [hindupuravinash/the-gan-zoo](https://github.com/hindupuravinash/the-gan-zoo) ⭐ 14,692 | 🐛 40 | 🌐 Python | 📅 2023-10-06
  * [CycleGAN](https://junyanz.github.io/CycleGAN/) (2017). Jun-Yan Zhu et Al; Berkeley; "Unpaired Image-to-Image Translation using Cycle-Consistent Adversarial Networks". [torch](https://github.com/junyanz/CycleGAN) ⭐ 12,881 | 🐛 59 | 🌐 Lua | 📅 2023-09-12 and migrated to [pytorch](https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix) ⭐ 25,285 | 🐛 589 | 🌐 Python | 📅 2025-08-06.
  * Terro Karas et Al (2018); NVIDIA; "Progressive Growing of GANs for Improved Quality, Stability, and Variation"; [arxiv](https://arxiv.org/abs/1710.10196). [tensorflow](https://github.com/tkarras/progressive_growing_of_gans) ⭐ 6,174 | 🐛 11 | 🌐 Python | 📅 2022-02-17
  * BigGAN (2018); "Large Scale GAN Training for High Fidelity Natural Image Synthesis"; [arxiv](https://arxiv.org/abs/1809.11096). [pytorch](https://github.com/AaronLeong/BigGAN-pytorch) ⭐ 503 | 🐛 22 | 🌐 Python | 📅 2019-02-23
  * CANs (2017). Ahmed Elgammal et Al; Berkeley; "CAN: Creative Adversarial Networks, Generating "Art" by Learning About Styles and Deviating from Style Norms"; [arxiv](https://arxiv.org/abs/1706.07068). [tensorflow](https://github.com/mlberkeley/Creative-Adversarial-Networks) ⭐ 220 | 🐛 18 | 🌐 Python | 📅 2019-10-20
  * DCGAN (2015). Alec Radford, Luke Metz, Soumith Chintala; Indico Research, Facebook AI Research; "Unsupervised Representation Learning with Deep Convolutional Generative Adversarial Networks"; [arxiv](https://arxiv.org/abs/1511.06434).
  * GAN (2014). Ian J. Goodfellow et Al; Université de Montréal; "Generative Adversarial Nets"; [arxiv](https://arxiv.org/abs/1406.2661).
* Audio synthesis
  * [FTTNet](https://gfx.cs.princeton.edu/pubs/Jin_2018_FAR/) (2018). Zeyu Jin et Al; "FFTNet: a Real-Time Speaker-Dependent Neural Vocoder". [pytorch](https://github.com/mozilla/FFTNet) ⭐ 81 | 🐛 1 | 🌐 Jupyter Notebook | 📅 2018-09-28
  * [WaveNet](https://deepmind.com/blog/wavenet-generative-model-raw-audio) (2016). Aäron van den Oord et Al; DeepMind; "WaveNet: A Generative Model for Raw Audio"; [arxiv](https://arxiv.org/pdf/609.03499.pdf). [wikipedia](https://en.wikipedia.org/wiki/WaveNet).

#### Recurrent Models

Can be trained via Back Propagation Through Time (BPTT). Also see Connectionist Temporal Classification (CTC). Cells include: SimpleRNN (commonly has TanH activation as second derivative decays slowly to 0), Gated Recurrent Units (GRU), Long short-term memory (LSTM), ConvLSTM2D, LSTM with peephole connection; [keras](https://keras.io/layers/recurrent/).

* Recurrent Neural Networks (RNN).
* Bidirectional RNN.
* Stateful RNN.

#### Word Embedding Models

* BERT
* ELMo
* GloVe (2014). Jeffrey Pennington et Al; Stanford; "GloVe: Global Vectors for Word Representation".
* [word2vec](https://code.google.com/archive/p/word2vec/) (2013). Tomas Mikolov et Al; Google; "Distributed Representations of Words and Phrases and their Compositionality".

#### More Models

* Regression Networks (essentialy same, remove last activation and use some loss such as MSE rather than binary/categorical cross-entropy).
* Autoencoders (AE), Variational Autoencoders (VAE), Denoising Autoencoders.
  * Tutorials: [keras](https://blog.keras.io/building-autoencoders-in-keras.html), [keras](https://github.com/Puayny/Autoencoder-image-similarity) ⭐ 14 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2017-11-12
  * Yunchen Pu et Al; "Variational Autoencoder for Deep Learning of Images, Labels and Captions"; [arxiv](https://arxiv.org/abs/1609.08976).
* Memory Networks. Use "Memory Units".
* Capsule Networks. Use "Capsules". [wikipedia](https://en.wikipedia.org/wiki/Capsule_neural_network)
* Echo-state networks.
* Restricted Boltzmann Machine (RBM).
* AutoML.

### NN/DNN Datasets

Lists of lists before citing the classics:

* [awesomedata/awesome-public-datasets](https://github.com/awesomedata/awesome-public-datasets) ⭐ 80,572 | 🐛 172 | 📅 2026-11-29
* Wikipedia: <https://en.wikipedia.org/wiki/List_of_datasets_for_machine_learning_research>
* Google: <https://ai.google/tools/datasets>
* Kaggle: <https://www.kaggle.com/datasets>
* MIT: [MIT Places](http://places.csail.mit.edu/), [MIT Moments](http://moments.csail.mit.edu/)...
* UCI: <https://archive.ics.uci.edu/ml/datasets.html>
* Zillow: <https://www.zillow.com/research/data>
* Open Graph Benchmark: <https://ogb.stanford.edu>
* <https://data.world>
* <https://mbejda.github.io/>

#### Image Classification

* [MNIST](http://yann.lecun.com/exdb/mnist/): Handwritten digits, set of 70000 28x28 images, is a subset of a larger set available from NIST (and centered from its 32x32). Also see 2018's [Kuzushiji-MNIST](https://github.com/rois-codh/kmnist) ⭐ 763 | 🐛 16 | 🌐 Python | 📅 2024-05-31.
* [ImageNet](http://www.image-net.org/): Project organized according to the WordNet hierarchy (22000 categories). Includes SIFT features, bounding boxes, attributes. Currently over 14 million images, 21841 cognitive synonyms (synsets) indexed, goal of +1000 images per synset.
  * ImageNet Large Visual Recognition Challenge (ILSVRC): Goal of 1000 categories using +100000 test images. E.g. LS-LOC
* [PASCAL VOC](http://host.robots.ox.ac.uk/pascal/VOC/) (Visual Object Classes)
* [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html): 60000 32x32 colour images (selected from MIT TinyImages) in 10 classes, with 6000 images per class
* [CIFAR-100](https://www.cs.toronto.edu/~kriz/cifar.html): 60000 32x32 colour images (selected from MIT TinyImages) in 100 classes containing 600 images per class, grouped into 20 superclasses
* [MIT MM Stimuli](http://cvcl.mit.edu/MM/stimuli.html): Massive Memory (MM) Stimuli contains Unique Objects, State Pairs, State x Color Pairs...

#### Image Detection

* [SVHN](http://ufldl.stanford.edu/housenumbers/) (Street View House Numbers)
* [HICO](http://www-personal.umich.edu/~ywchao/hico/) (Humans Interacting with Common Objects)
* [Visual Genome](http://visualgenome.org/): Includes structured image concepts to language

#### Image Segmentation

* [COCO](http://cocodataset.org) (Common Objects in Context): 2014, 2015, 2017. Includes classes and annotations.

#### Motion

* Sketches: [Quick Draw (Google)](https://github.com/googlecreativelab/quickdraw-dataset) ⚠️ Archived
* Robotics: [iCubWorld](https://robotology.github.io/iCubWorld/#datasets); where iCWT: 200 domestic objects in 20 categories (11 categories also in ILSVRC, rest in ImageNet). Also [muratkrty/iCub-camera-dataset](https://github.com/muratkrty/iCub-camera-dataset) ⭐ 1 | 🐛 0 | 🌐 TeX | 📅 2018-02-23.
* KIT Motion-Language: <https://motion-annotation.humanoids.kit.edu/dataset>
* Driving: <https://robotcar-dataset.robots.ox.ac.uk/datasets/>
* [Kinetics (DeepMind)](https://deepmind.com/research/open-source/kinetics)
* [HowTo100M](https://www.di.ens.fr/willow/research/howto100m/)

#### Text

* [text8](http://mattmahoney.net/dc/textdata.html): [text8.zip](http://mattmahoney.net/dc/text8.zip). more at [word2vec](https://code.google.com/archive/p/word2vec/).
* Sentiment Classification: [UMICH SI650](https://www.kaggle.com/c/si650winter11)
* Treebanks (text with part-of-speech (POS) tags): [wikipedia](https://en.wikipedia.org/wiki/Treebank), [Penn Treebank](https://web.archive.org/web/19970614160127/http://www.cis.upenn.edu/~treebank/)
* Facebook bAbI tasks: <https://research.fb.com/downloads/babi>

#### Signal Separation

* SigSep: <https://sigsep.github.io/datasets/>

#### Swiping (mobile text entry gesture typing)

* How-We-Swipe Shape-writing Dataset: <https://osf.io/sj67f/>, [DOI: 10.1145/3447526.3472059](https://www.doi.org/10.1145/3447526.3472059)

### NN/DNN Benchmarks

* [brain-research/realistic-ssl-evaluation](https://github.com/brain-research/realistic-ssl-evaluation) ⚠️ Archived
* <https://benchmarks.ai>
* <http://rodrigob.github.io/are_we_there_yet/build/classification_datasets_results.html>
* <https://martin-thoma.com/sota/#computer-vision>
* <https://robust.vision/benchmark>

### NN/DNN Pretrained Models

* Several pre-trained models: [keras web](https://keras.io/applications), [keras 1](https://github.com/keras-team/keras/tree/master/keras/applications) ⭐ 64,458 | 🐛 321 | 🌐 Python | 📅 2026-11-26, [keras 2](https://github.com/keras-team/keras-applications) ⚠️ Archived, [pytorch](https://pytorch.org/docs/stable/torchvision/models.html), [caffe](https://github.com/BVLC/caffe/wiki/Model-Zoo) ⭐ 34,548 | 🐛 1,176 | 🌐 C++ | 📅 2024-07-31, [ONNX](https://github.com/onnx/models) ⭐ 9,865 | 🐛 215 | 🌐 Jupyter Notebook | 📅 2026-11-01 (pytorch/caffe2).
* CIFAR-10 and CIFAR-100:
  * VGG16 trained on CIFAR-10 and CIFAR-100: [keras](https://github.com/geifmany/cifar-vgg) ⭐ 226 | 🐛 1 | 🌐 Python | 📅 2021-10-14 / [keras CIFAR-10 weights](https://drive.google.com/open?id=0B4odNGNGJ56qVW9JdkthbzBsX28) / [keras CIFAR-100 weights](https://drive.google.com/open?id=0B4odNGNGJ56qTEdnT1RjTU44Zms)
  * CNN trained on CIFAR-100 tutorial: [keras](https://andrewkruger.github.io/projects/2017-08-05-keras-convolutional-neural-network-for-cifar-100)
* ImageNet and ILSVRC:
  * VGG16, VGG19, ResNet50, InceptionV3, InceptionResNetV2, Xception trained on ImageNet: [keras by keras](https://github.com/keras-team/keras/tree/master/keras/applications) ⭐ 64,458 | 🐛 321 | 🌐 Python | 📅 2026-11-26 ([permalink](https://github.com/keras-team/keras/tree/e15533e6c725dca8c37a861aacb13ef149789433/keras/applications) ⭐ 64,458 | 🐛 321 | 🌐 Python | 📅 2026-11-26) / [keras by kaggle](https://www.kaggle.com/keras) / [pytorch by kaggle](https://www.kaggle.com/pytorch)
  * VGG16 trained on ImageNet (tutorial): [keras](https://www.pyimagesearch.com/2016/08/10/imagenet-classification-with-python-and-keras/)
  * VGGNet, ResNet, Inception, and Xception trained on ImageNet (tutorial): [keras](https://www.pyimagesearch.com/2017/03/20/imagenet-vggnet-resnet-inception-xception-keras/)
  * VGG16 trained on ILSVRC: [caffe by original VGG author](https://gist.github.com/ksimonyan/211839e770f7b538e2d8) / ported (tutorials): [tensorflow](https://www.cs.toronto.edu/~frossard/post/vgg16/) / [keras](https://gist.github.com/baraldilorenzo/07d7802847aaad0a35d3) / [keras ImageNet weights](https://drive.google.com/file/d/0Bz7KyqmuGsilT0J5dmRCM0ROVHc)
* word2vec: [gensim](https://drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM/edit?usp=sharing)
* glove: <http://nlp.stanford.edu/data/glove.6B.zip>

### NN/DNN Techniques Misc

* Transfer learning. [tensorflow](https://github.com/mluogh/transfer-learning) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2017-03-14, [keras](https://www.learnopencv.com/keras-tutorial-fine-tuning-using-pre-trained-models/)
* Layers: Dense (aka Fully Connected), Convolutional (1D/2D/3D... [keras](https://keras.io/layers/convolutional), advanced: upsampling (e.g. in GANs), dilated causal (aka atrous)(e.g. in WaveNet)), Pooling (aka SubSampling)(1D/2D/3D)(Max, Average, Global Max, Global Average, Average with learnable weights per feature map... [keras](https://keras.io/layers/pooling)), Normalisation. Note: Keras implements activation functions, dropout, etc as layers.
* Weight initialization: pretrained (see [above section](#nndnn-pretrained)), zeros, ones, constant, normal random, uniform random, truncated normal, variance scaling, orthogonal, identity, normal/uniform as done by Yann LeCun, normal/uniform as done by Xavier Glorot, normal/uniform as done by Kaiming He. [keras](https://keras.io/initializers), [StackExchange](https://datascience.stackexchange.com/questions/13061/when-to-use-he-or-glorot-normal-initialization-over-uniform-init-and-what-are)
* Activation functions: Linear, Sigmoid, Hard Sigmoid, Logit, Hyperbolic tangent (TanH), SoftSign, Rectified Linear Unit (ReLU), Leaky ReLU (LeakyReLU or LReLU), Parametrized or Parametric ReLU (PReLU), Thresholded ReLU (Thresholded ReLU), Exponential Linear Unit (ELU), Scaled ELU (SELU), SoftPlus, SoftMax, Swish. [wikipedia](https://en.wikipedia.org/wiki/Activation_function), [keras](https://keras.io/activations/), [keras (advanced)](https://keras.io/layers/advanced-activations/), [ref](https://towardsdatascience.com/deep-study-of-a-not-very-deep-neural-network-part-2-activation-functions-fd9bd8d406fc).
* Regularization techniques (reduce overfitting and/or control the complexity of model; may be applied to kernel (weight matrix), to bias vector, or to activity (activation of the layer output)): L1(lasso)/L2(ridge)/ElasticNet(L1/L2)/Maxnorm regularization ([keras](https://keras.io/regularizers/)), dropout, batch and weight normalization, Local Response Normalisation (LRN), data augmentation (image distortions, scale jittering...), early stopping, gradient checking.
* Optimizers: [keras](https://keras.io/optimizers/), [ref](https://arxiv.org/pdf/1609.04747.pdf)
  * Gradient-free: [facebookresearch/nevergrad](https://github.com/facebookresearch/nevergrad) ⭐ 4,236 | 🐛 150 | 🌐 Python | 📅 2026-11-26
  * Gradient descent variants: Batch gradient descent, Stochastic gradient descent (SGD), Mini-batch gradient descent.
  * Gradient descent optimization algorithms: Momentum, Nesterov accelerated gradient, Adagrad, Adadelta, RMSprop, Adam, AdaMax, Nadam, AMSGrad, Eve.
  * Parallelizing and distributing SGD: Hogwild!, Downpour SGD, Delay-tolerant Algorithms for SGD, TensorFlow, Elastic Averaging SGD.
  * Additional strategies for optimizing SGD: Shuffling and Curriculum Learning, Batch normalization, Early Stopping, Gradient noise.
  * Broyden-Fletcher-Goldfarb-Shanno (BFGS)
* Error/loss functions: [keras](https://keras.io/losses)
  * Accuracy used for classification problems: binary accuracy (mean accuracy rate across all predictions for binary classification problems), categorical accuracy (mean accuracy rate across all predictions for multiclass classification problems), sparse categorical accuracy (useful for sparse targets), top k categorical accuracy (success when the target class is within the top k predictions provided).
  * Error loss (measures the difference between the values predicted and the values actually observed, can be used for regression): mean square error (MSE), root square error (RMSE), mean absolute error (MAE), mean absolute percentage error (MAPE), mean squared logarithmic error (MSLE).
  * Hinge: hinge loss, squared hinge loss, categorical hinge.
  * Class loss, used to calculate the cross-entropy for classification problems: binary cross-entropy (binary classification), categorical cross-entropy (multi-class classification), sparse categorical cross-entropy. [wikipedia](https://en.wikipedia.org/wiki/Cross_entropy)
  * Logarithm of the hyperbolic cosine of the prediction error (logcosh), kullback leibler divergence, poisson, cosine proximity.
* Metric functions: usually same type as error/loss functions, but used for evaluationg rather than training. [keras](https://keras.io/metrics)
* Cross-validation: hold-out, stratified k-fold. [wikipedia](https://en.wikipedia.org/wiki/Cross-validation_\(statistics\)#Common_types_of_cross-validation).

### NN/DNN Visualization and Explanation

* SHAP (SHapley Additive exPlanations): [slundberg/shap](https://github.com/slundberg/shap) ⭐ 25,901 | 🐛 1,039 | 🌐 Jupyter Notebook | 📅 2026-11-29
* [tensorboardX](https://github.com/lanpa/tensorboardX) ⭐ 8,000 | 🐛 94 | 🌐 Python | 📅 2026-07-14: tensorboard for pytorch, chainer, mxnet, numpy...
* Pytorch: [loss-landscape](https://github.com/tomgoldstein/loss-landscape) ⭐ 3,213 | 🐛 30 | 🌐 Python | 📅 2022-04-05, [gandissect](https://github.com/CSAILVision/gandissect) ⭐ 1,763 | 🐛 16 | 🌐 Python | 📅 2021-05-23
* Keras: [keras](https://keras.io/visualization/), [1](https://machinelearningmastery.com/visualize-deep-learning-neural-network-model-keras/), [2](https://github.com/keplr-io/quiver) ⭐ 1,780 | 🐛 32 | 🌐 JavaScript | 📅 2020-09-04, [3](https://raghakot.github.io/keras-vis/), [4](https://www.kaggle.com/amarjeet007/visualize-cnn-with-keras)
* XAI (An eXplainability toolbox for machine learning): [EthicalML/xai](https://github.com/EthicalML/xai) ⭐ 1,270 | 🐛 1 | 🌐 Python | 📅 2025-11-29
* Caffe: [netscope](http://ethereon.github.io/netscope) / [cnnvisualizer](https://github.com/metalbubble/cnnvisualizer) ⭐ 295 | 🐛 3 | 🌐 C | 📅 2022-11-22
* [tensorboard](https://www.tensorflow.org/tensorboard)
* Tensorflow: [tensorflow online demo](http://playground.tensorflow.org)

## Reinforcement Learning (RL) and Deep Reinforcement Learning (DRL)

### RL/DRL Algorithms

#### RL/DRL algorithm classification adapted from Reinforcement Learning Specialization

Classification of RL algorithms adapted from [Reinforcement Learning Specialization](https://www.coursera.org/specializations/reinforcement-learning) (Martha & Adam White, from University of Alberta and Alberta Machine Intelligence Institute, on Coursera, 2019-20). Note that another major separation is off/on policy RL algorithms. DRL methods would fit into function approximators.

```text
+-- Tablular Methods
|   +-- Average Reward (e.g. for Continuing Tasks a.k.a. Infinite Horizon Case)
|   |   +-- Continuous Action Space
|   |   |   +-- Gaussian Actor-Critic
|   |   +-- Discrete Action Space
|   |       +-- Softmax Actor-Critic
|   |       +-- Differential Semi-Gradient SARSA
|   +-- Not using Average Reward (e.g. for Episodic Tasks a.k.a. Finite Horizon Case)
|       +-- Learn at each time step
|       |   +-- Control Problem
|       |   |   +-- Expected SARSA
|       |   |   +-- Q-Learning
|       |   |   +-- SARSA
|       |   +-- Not a Control Problem
|       |       +-- Semi-Gradient TD
|       +-- Not learn at each time step
|           +-- Gradient Monte Carlo
+-- Function Approximator Methods
    +-- Access to a model (model-based, part 1/2)
    |   +-- Control Problem
    |   |   +-- Value Iteration
    |   |   +-- Policy Iteration
    |   +-- Not a Control Problem
    |   |   +-- Iterative Policy Evaluation
    +-- No access to a model
        +-- Will learn a model (model-based, part 2/2)
        |   +-- Q-Planning
        |   +-- Dyna-Q+
        |   +-- Dyna-Q
        +-- Model-free
            +-- Learn at each time step
            |   +-- Control Problem
            |   |   +-- Q-Learning
            |   |   +-- Expected SARSA
            |   |   +-- SARSA
            |   +-- Not a Control Problem
            |       +-- TD
            +-- Not learn at each time step
                +-- Control Problem
                |   +-- eplsilon-soft Monte Carlo
                |   +-- Exploring starts Monte Carlo
                +-- Not a Control Problem
                    +-- Off-Policy Monte Carlo
                    +-- Monte Carlo Prediction
```

#### DRL algorithm classification adapted from CS285 at UC Berkeley

DRL algorithm classification adapted from [Deep Reinforcement Learning CS 285 at UC Berkeley](http://rail.eecs.berkeley.edu/deeprlcourse), Sergey Levine, [Fall 2020](http://rail.eecs.berkeley.edu/deeprlcourse-fa20/), Lecture 4.

1. Policy Gradients
2. Value-based
3. Actor-critic
4. Model-based RL

#### RL/DRL algorithm classification from OpenAI Spinning Up

* [Part 2: Kinds of RL Algorithms](https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html) <- Rendered from <https://github.com/openai/spinningup/blob/038665d62d569055401d91856abb287263096178/docs/spinningup/rl_intro2.rst> ⭐ 12,052 | 🐛 256 | 🌐 Python | 📅 2024-08-05

#### Just a random misc RL/DRL algorithms and techniques

REINFORCE (on-policy policy gradient; Williams, 1992), Deep Q-Network (DQN), Expected-SARSA, True Online Temporal-Difference (TD), Double DQN, Truncated Natural Policy Gradient (TNPG), Trust Region Policy Optimization (TRPO), Reward-Weighted Regression, Relative Entropy Policy Search (REPS), Cross Entropy Method (CEM), Advantage-Actor-Critic (A2C), Asynchronous Advantage Actor-Critic (A3C), Actor-critic with Experience Replay (ACER), Actor Critic using Kronecker-Factored Trust Region (ACKTR), Generative Adversarial Imitation Learning (GAIL), Hindsight Experience Replay (HER), Proximal Policy Optimization (PPO, PPO1, PPO2), Ape-X Distributed Prioritized Experience Replay, Continuous DQN (CDQN or NAF), Dueling network DQN (Dueling DQN), Deep SARSA, Multi-Agent Deep Deterministic Policy Gradient (MADDPG), Deep Deterministic Policy Gradient (DDPG), Truncated Quantile Critics (TQC), Quantile Regression DQN (QR-DQN).

#### Cool image

![](https://github.com/hijkzzz/deep-reinforcement-learning-notes/blob/603d5d9ba0975df9f164b929627593701404e48f/.gitbook/assets/all-1.png?raw=true)

### RL/DRL Algorithm Implementations and Software Frameworks

Attempting to order by popularity (in practice should look at more aspects such as last updates, forks, etc):

* RLlib (part of Ray): [ray-project/ray](https://github.com/ray-project/ray) ⭐ 44,415 | 🐛 3,925 | 🌐 Python | 📅 2026-11-30 ([readthedocs (rllib)](http://ray.readthedocs.io/en/latest/rllib.html)) [![GitHub stars](https://img.shields.io/github/stars/ray-project/ray)](https://github.com/ray-project/ray/stargazers) ⭐ 44,415 | 🐛 3,925 | 🌐 Python | 📅 2026-11-30 ![GitHub last commit](https://img.shields.io/github/last-commit/ray-project/ray?label=last%20update) (Ray total) (also covers multiagent)
* [Unity-Technologies/ml-agents](https://github.com/Unity-Technologies/ml-agents) ⭐ 19,919 | 🐛 26 | 🌐 C# | 📅 2026-11-25 (Environments, Algorithms) (includes design of environments) [![GitHub stars](https://img.shields.io/github/stars/Unity-Technologies/ml-agents)](https://github.com/Unity-Technologies/ml-agents/stargazers) ⭐ 19,919 | 🐛 26 | 🌐 C# | 📅 2026-11-25 ![GitHub last commit](https://img.shields.io/github/last-commit/Unity-Technologies/ml-agents?label=last%20update)
* [DLR-RM/stable-baselines3](https://github.com/DLR-RM/stable-baselines3) ⭐ 14,081 | 🐛 92 | 🌐 Python | 📅 2026-11-28 (advanced from [hill-a/stable-baselines](https://github.com/hill-a/stable-baselines) ⭐ 4,327 | 🐛 138 | 🌐 Python | 📅 2022-09-04 fork of [openai/baselines](https://github.com/openai/baselines) ⭐ 16,783 | 🐛 502 | 🌐 Python | 📅 2024-08-01) [![GitHub stars](https://img.shields.io/github/stars/DLR-RM/stable-baselines3)](https://github.com/DLR-RM/stable-baselines3/stargazers) ⭐ 14,081 | 🐛 92 | 🌐 Python | 📅 2026-11-28 ![GitHub last commit](https://img.shields.io/github/last-commit/DLR-RM/stable-baselines3?label=last%20update)
* [thu-ml/tianshou](https://github.com/thu-ml/tianshou) ⭐ 11,062 | 🐛 128 | 🌐 Python | 📅 2026-11-29 (<https://tianshou.readthedocs.io>) [![GitHub stars](https://img.shields.io/github/stars/thu-ml/tianshou)](https://github.com/thu-ml/tianshou/stargazers) ⭐ 11,062 | 🐛 128 | 🌐 Python | 📅 2026-11-29 ![GitHub last commit](https://img.shields.io/github/last-commit/thu-ml/tianshou?label=last%20update)
* [google/dopamine](https://github.com/google/dopamine) ⭐ 10,936 | 🐛 113 | 🌐 Jupyter Notebook | 📅 2026-11-12 (uses jax, tensorflow, keras) [![GitHub stars](https://img.shields.io/github/stars/google/dopamine)](https://github.com/google/dopamine/stargazers) ⭐ 10,936 | 🐛 113 | 🌐 Jupyter Notebook | 📅 2026-11-12 ![GitHub last commit](https://img.shields.io/github/last-commit/google/dopamine?label=last%20update)
* [vwxyzjn/cleanrl](https://github.com/vwxyzjn/cleanrl) ⭐ 10,744 | 🐛 109 | 🌐 Python | 📅 2026-04-20 [![GitHub stars](https://img.shields.io/github/stars/vwxyzjn/cleanrl)](https://github.com/vwxyzjn/cleanrl/stargazers) ⭐ 10,744 | 🐛 109 | 🌐 Python | 📅 2026-04-20 ![GitHub last commit](https://img.shields.io/github/last-commit/vwxyzjn/cleanrl?label=last%20update)
* [deepmind/open\_spiel](https://github.com/deepmind/open_spiel) ⭐ 5,627 | 🐛 107 | 🌐 Python | 📅 2026-11-14 (uses some tensorflow) [![GitHub stars](https://img.shields.io/github/stars/deepmind/open_spiel)](https://github.com/deepmind/open_spiel/stargazers) ⭐ 5,627 | 🐛 107 | 🌐 Python | 📅 2026-11-14 ![GitHub last commit](https://img.shields.io/github/last-commit/deepmind/open_spiel?label=last%20update)
* [keras-rl/keras-rl](https://github.com/keras-rl/keras-rl) ⭐ 5,545 | 🐛 47 | 🌐 Python | 📅 2023-09-17 (uses keras) [![GitHub stars](https://img.shields.io/github/stars/keras-rl/keras-rl)](https://github.com/keras-rl/keras-rl/stargazers) ⭐ 5,545 | 🐛 47 | 🌐 Python | 📅 2023-09-17 ![GitHub last commit](https://img.shields.io/github/last-commit/keras-rl/keras-rl?label=last%20update)
  * [SoyGema/Startcraft\_pysc2\_minigames](https://github.com/SoyGema/Startcraft_pysc2_minigames) ⭐ 134 | 🐛 0 | 🌐 Python | 📅 2026-05-24
* <https://github.com/janhuenermann/neurojs> ⭐ 4,363 | 🐛 6 | 🌐 JavaScript | 📅 2023-10-10 [![GitHub stars](https://img.shields.io/github/stars/janhuenermann/neurojs)](https://github.com/janhuenermann/neurojs/stargazers) ⭐ 4,363 | 🐛 6 | 🌐 JavaScript | 📅 2023-10-10 ![GitHub last commit](https://img.shields.io/github/last-commit/janhuenermann/neurojs?label=last%20update)
* [deepmind/acme](https://github.com/deepmind/acme) ⭐ 4,093 | 🐛 113 | 🌐 Python | 📅 2026-11-12 [![GitHub stars](https://img.shields.io/github/stars/deepmind/acme)](https://github.com/deepmind/acme/stargazers) ⭐ 4,093 | 🐛 113 | 🌐 Python | 📅 2026-11-12 ![GitHub last commit](https://img.shields.io/github/last-commit/deepmind/acme?label=last%20update)
* [facebookresearch/rl](https://github.com/facebookresearch/rl) ⭐ 3,641 | 🐛 377 | 🌐 Python | 📅 2026-11-30 (uses pytorch) [![GitHub stars](https://img.shields.io/github/stars/facebookresearch/rl)](https://github.com/facebookresearch/rl/stargazers) ⭐ 3,641 | 🐛 377 | 🌐 Python | 📅 2026-11-30 ![GitHub last commit](https://img.shields.io/github/last-commit/facebookresearch/rl?label=last%20update)
* [catalyst-team/catalyst](https://github.com/catalyst-team/catalyst) ⭐ 3,389 | 🐛 6 | 🌐 Python | 📅 2026-07-08 [![GitHub stars](https://img.shields.io/github/stars/catalyst-team/catalyst)](https://github.com/catalyst-team/catalyst/stargazers) ⭐ 3,389 | 🐛 6 | 🌐 Python | 📅 2026-07-08 ![GitHub last commit](https://img.shields.io/github/last-commit/catalyst-team/catalyst?label=last%20update)
* [reinforceio/tensorforce](https://github.com/reinforceio/tensorforce) ⭐ 3,301 | 🐛 45 | 🌐 Python | 📅 2026-09-02 (uses tensorflow) [![GitHub stars](https://img.shields.io/github/stars/reinforceio/tensorforce)](https://github.com/reinforceio/tensorforce/stargazers) ⭐ 3,301 | 🐛 45 | 🌐 Python | 📅 2026-09-02 ![GitHub last commit](https://img.shields.io/github/last-commit/reinforceio/tensorforce?label=last%20update)
* [leggedrobotics/rsl\_rl](https://github.com/leggedrobotics/rsl_rl) ⭐ 3,172 | 🐛 50 | 🌐 Python | 📅 2026-11-25: [![GitHub stars](https://img.shields.io/github/stars/leggedrobotics/rsl_rl)](https://github.com/leggedrobotics/rsl_rl/stargazers) ⭐ 3,172 | 🐛 50 | 🌐 Python | 📅 2026-11-25 ![GitHub last commit](https://img.shields.io/github/last-commit/leggedrobotics/rsl_rl?label=last%20update)
* [deepmind/trfl](https://github.com/deepmind/trfl) ⭐ 3,129 | 🐛 7 | 🌐 Python | 📅 2022-12-08 (uses tensorflow) [![GitHub stars](https://img.shields.io/github/stars/deepmind/trfl)](https://github.com/deepmind/trfl/stargazers) ⭐ 3,129 | 🐛 7 | 🌐 Python | 📅 2022-12-08 ![GitHub last commit](https://img.shields.io/github/last-commit/deepmind/trfl?label=last%20update)
* [rll/rllab](https://github.com/rll/rllab) ⭐ 3,081 | 🐛 117 | 🌐 Python | 📅 2023-06-10 ([readthedocs](http://rllab.readthedocs.io)) (officialy uses theano; in practice has some keras, tensorflow, torch, chainer...) [![GitHub stars](https://img.shields.io/github/stars/rll/rllab)](https://github.com/rll/rllab/stargazers) ⭐ 3,081 | 🐛 117 | 🌐 Python | 📅 2023-06-10 ![GitHub last commit](https://img.shields.io/github/last-commit/rll/rllab?label=last%20update)
* TF-Agents: [tensorflow/agents](https://github.com/tensorflow/agents) ⭐ 3,032 | 🐛 212 | 🌐 Python | 📅 2026-01-16 (uses tensorflow) [![GitHub stars](https://img.shields.io/github/stars/tensorflow/agents)](https://github.com/tensorflow/agents/stargazers) ⭐ 3,032 | 🐛 212 | 🌐 Python | 📅 2026-01-16 ![GitHub last commit](https://img.shields.io/github/last-commit/tensorflow/agents?label=last%20update)
* [rail-berkeley/rlkit](https://github.com/rail-berkeley/rlkit) ⭐ 2,954 | 🐛 40 | 🌐 Python | 📅 2024-06-17 [![GitHub stars](https://img.shields.io/github/stars/rail-berkeley/rlkit)](https://github.com/rail-berkeley/rlkit/stargazers) ⭐ 2,954 | 🐛 40 | 🌐 Python | 📅 2024-06-17 ![GitHub last commit](https://img.shields.io/github/last-commit/rail-berkeley/rlkit?label=last%20update)
* [astooke/rlpyt](https://github.com/astooke/rlpyt) ⭐ 2,278 | 🐛 63 | 🌐 Python | 📅 2021-01-04 (uses pytorch) [![GitHub stars](https://img.shields.io/github/stars/astooke/rlpyt)](https://github.com/astooke/rlpyt/stargazers) ⭐ 2,278 | 🐛 63 | 🌐 Python | 📅 2021-01-04 ![GitHub last commit](https://img.shields.io/github/last-commit/astooke/rlpyt?label=last%20update)
* [oxwhirl/pymarl](https://github.com/oxwhirl/pymarl) ⭐ 2,230 | 🐛 62 | 🌐 Python | 📅 2022-12-08 (support: <http://whirl.cs.ox.ac.uk>): deep multi-agent reinforcement learning [![GitHub stars](https://img.shields.io/github/stars/oxwhirl/pymarl)](https://github.com/oxwhirl/pymarl/stargazers) ⭐ 2,230 | 🐛 62 | 🌐 Python | 📅 2022-12-08 ![GitHub last commit](https://img.shields.io/github/last-commit/oxwhirl/pymarl?label=last%20update)
* [deepmind/bsuite](https://github.com/deepmind/bsuite) ⭐ 1,567 | 🐛 25 | 🌐 Python | 📅 2026-11-11 (Environments, Algorithm Implementations, Benchmarking) [![GitHub stars](https://img.shields.io/github/stars/deepmind/bsuite)](https://github.com/deepmind/bsuite/stargazers) ⭐ 1,567 | 🐛 25 | 🌐 Python | 📅 2026-11-11 ![GitHub last commit](https://img.shields.io/github/last-commit/deepmind/bsuite?label=last%20update)
* [tinkoff-ai/CORL](https://github.com/tinkoff-ai/CORL) ⚠️ Archived "High-quality single-file implementations of SOTA Offline RL algorithms: AWAC, BC, CQL, DT, EDAC, IQL, SAC-N, TD3+BC" [![GitHub stars](https://img.shields.io/github/stars/tinkoff-ai/CORL)](https://github.com/tinkoff-ai/CORL/stargazers) ⚠️ Archived ![GitHub last commit](https://img.shields.io/github/last-commit/tinkoff-ai/CORL?label=last%20update)
* [chainer/chainerrl](https://github.com/chainer/chainerrl) ⭐ 1,201 | 🐛 65 | 🌐 Python | 📅 2021-08-10 (API: Python) [![GitHub stars](https://img.shields.io/github/stars/chainer/chainerrl)](https://github.com/chainer/chainerrl/stargazers) ⭐ 1,201 | 🐛 65 | 🌐 Python | 📅 2021-08-10 ![GitHub last commit](https://img.shields.io/github/last-commit/chainer/chainerrl?label=last%20update)
* [MushroomRL/mushroom-rl](https://github.com/MushroomRL/mushroom-rl) ⭐ 948 | 🐛 2 | 🌐 Python | 📅 2026-11-28 [![GitHub stars](https://img.shields.io/github/stars/MushroomRL/mushroom-rl)](https://github.com/MushroomRL/mushroom-rl/stargazers) ⭐ 948 | 🐛 2 | 🌐 Python | 📅 2026-11-28 ![GitHub last commit](https://img.shields.io/github/last-commit/MushroomRL/mushroom-rl?label=last%20update)
* [trackmania-rl/tmrl](https://github.com/trackmania-rl/tmrl) ⭐ 753 | 🐛 4 | 🌐 Python | 📅 2026-10-24 [![GitHub stars](https://img.shields.io/github/stars/trackmania-rl/tmrl)](https://github.com/trackmania-rl/tmrl/stargazers) ⭐ 753 | 🐛 4 | 🌐 Python | 📅 2026-10-24 ![GitHub last commit](https://img.shields.io/github/last-commit/trackmania-rl/tmrl?label=last%20update)
* [muellerberndt/cadence](https://github.com/muellerberndt/cadence) ⭐ 645 | 🐛 46 | 🌐 Python | 📅 2026-11-28 (API: Python) (brain-inspired agents that learn online from reward with local plasticity instead of backpropagation) [![GitHub stars](https://img.shields.io/github/stars/muellerberndt/cadence)](https://github.com/muellerberndt/cadence/stargazers) ⭐ 645 | 🐛 46 | 🌐 Python | 📅 2026-11-28 ![GitHub last commit](https://img.shields.io/github/last-commit/muellerberndt/cadence?label=last%20update)
* [medipixel/rl\_algorithms](https://github.com/medipixel/rl_algorithms) ⭐ 517 | 🐛 15 | 🌐 Python | 📅 2023-04-08 [![GitHub stars](https://img.shields.io/github/stars/medipixel/rl_algorithms)](https://github.com/medipixel/rl_algorithms/stargazers) ⭐ 517 | 🐛 15 | 🌐 Python | 📅 2023-04-08 ![GitHub last commit](https://img.shields.io/github/last-commit/medipixel/rl_algorithms?label=last%20update)
* [SurrealAI/surreal](https://github.com/SurrealAI/surreal) ⭐ 493 | 🐛 7 | 🌐 Python | 📅 2020-05-05 (API: Python) (support: Stanford Vision and Learning Lab). [![GitHub stars](https://img.shields.io/github/stars/SurrealAI/surreal)](https://github.com/SurrealAI/surreal/stargazers) ⭐ 493 | 🐛 7 | 🌐 Python | 📅 2020-05-05 ![GitHub last commit](https://img.shields.io/github/last-commit/SurrealAI/surreal?label=last%20update)
* [learnables/cherry](https://github.com/learnables/cherry) ⭐ 197 | 🐛 3 | 🌐 Python | 📅 2025-06-22 (API: Python) (layer over pytorch) [![GitHub stars](https://img.shields.io/github/stars/learnables/cherry)](https://github.com/learnables/cherry/stargazers) ⭐ 197 | 🐛 3 | 🌐 Python | 📅 2025-06-22 ![GitHub last commit](https://img.shields.io/github/last-commit/learnables/cherry?label=last%20update)
* [ethanluoyc/magi](https://github.com/ethanluoyc/magi) ⭐ 101 | 🐛 0 | 🌐 Python | 📅 2023-10-22 (uses JAX) [![GitHub stars](https://img.shields.io/github/stars/ethanluoyc/magi)](https://github.com/ethanluoyc/magi/stargazers) ⭐ 101 | 🐛 0 | 🌐 Python | 📅 2023-10-22 ![GitHub last commit](https://img.shields.io/github/last-commit/ethanluoyc/magi?label=last%20update)
* [ikostrikov/jaxrl2](https://github.com/ikostrikov/jaxrl2) ⭐ 59 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-01-20 [![GitHub stars](https://img.shields.io/github/stars/ikostrikov/jaxrl2)](https://github.com/ikostrikov/jaxrl2/stargazers) ⭐ 59 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2023-01-20 ![GitHub last commit](https://img.shields.io/github/last-commit/ikostrikov/jaxrl2?label=last%20update)
  * [ikostrikov/jaxrl](https://github.com/ikostrikov/jaxrl) ⭐ 759 | 🐛 3 | 🌐 Jupyter Notebook | 📅 2022-10-26 (uses JAX) [![GitHub stars](https://img.shields.io/github/stars/ikostrikov/jaxrl)](https://github.com/ikostrikov/jaxrl/stargazers) ⭐ 759 | 🐛 3 | 🌐 Jupyter Notebook | 📅 2022-10-26 ![GitHub last commit](https://img.shields.io/github/last-commit/ikostrikov/jaxrl?label=last%20update)
* [DrobyshevDev/decisionrl](https://github.com/DrobyshevDev/decisionrl) ⭐ 10 | 🐛 10 | 🌐 Python | 📅 2026-11-30 (applied RL for operational decisions — pricing, inventory, queues; every environment ships an operations-research baseline) [![GitHub stars](https://img.shields.io/github/stars/DrobyshevDev/decisionrl)](https://github.com/DrobyshevDev/decisionrl/stargazers) ⭐ 10 | 🐛 10 | 🌐 Python | 📅 2026-11-30 ![GitHub last commit](https://img.shields.io/github/last-commit/DrobyshevDev/decisionrl?label=last%20update)
* [RL-Glue](https://sites.google.com/a/rl-community.org/rl-glue/Home/rl-glue) ([Google Code Archive](https://code.google.com/archive/p/rl-glue-ext/wikis/RLGlueCore.wiki)) (API: C/C++, Java, Matlab, Python, Lisp) (support: Alberta)
* <http://burlap.cs.brown.edu/> (API: Java)

Lower level:

* [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) ⭐ 201,860 | 🐛 3,439 | 🌐 C++ | 📅 2026-11-30 [![GitHub stars](https://img.shields.io/github/stars/tensorflow/tensorflow)](https://github.com/tensorflow/tensorflow/stargazers) ⭐ 201,860 | 🐛 3,439 | 🌐 C++ | 📅 2026-11-30 ![GitHub last commit](https://img.shields.io/github/last-commit/tensorflow/tensorflow?label=last%20update)
* [pytorch/pytorch](https://github.com/pytorch/pytorch) ⭐ 105,771 | 🐛 18,761 | 🌐 Python | 📅 2026-11-30 <https://pytorch.org> [![GitHub stars](https://img.shields.io/github/stars/pytorch/pytorch)](https://github.com/pytorch/pytorch/stargazers) ⭐ 105,771 | 🐛 18,761 | 🌐 Python | 📅 2026-11-30 ![GitHub last commit](https://img.shields.io/github/last-commit/pytorch/pytorch?label=last%20update)
  * <https://pytorch.org/tutorials/intermediate/reinforcement_q_learning.html>
* [keras-team/keras](https://github.com/keras-team/keras) ⭐ 64,458 | 🐛 321 | 🌐 Python | 📅 2026-11-26 <https://keras.io/> [![GitHub stars](https://img.shields.io/github/stars/keras-team/keras)](https://github.com/keras-team/keras/stargazers) ⭐ 64,458 | 🐛 321 | 🌐 Python | 📅 2026-11-26 ![GitHub last commit](https://img.shields.io/github/last-commit/keras-team/keras?label=last%20update)
* [google/jax](https://github.com/google/jax) ⭐ 36,699 | 🐛 2,693 | 🌐 Python | 📅 2026-11-30: Composable transformations of Python+NumPy programs: differentiate, vectorize, JIT to GPU/TPU, and more. [![GitHub stars](https://img.shields.io/github/stars/google/jax)](https://github.com/google/jax/stargazers) ⭐ 36,699 | 🐛 2,693 | 🌐 Python | 📅 2026-11-30 ![GitHub last commit](https://img.shields.io/github/last-commit/google/jax?label=last%20update)

Specific to Model-based:

* [facebookresearch/mbrl-lib](https://github.com/facebookresearch/mbrl-lib) ⚠️ Archived: Library for Model Based RL. [![GitHub stars](https://img.shields.io/github/stars/facebookresearch/mbrl-lib)](https://github.com/facebookresearch/mbrl-lib/stargazers) ⚠️ Archived ![GitHub last commit](https://img.shields.io/github/last-commit/facebookresearch/mbrl-lib?label=last%20update)

For specific algorithms (e.g. original paper implementations):

* [ikostrikov/pytorch-a2c-ppo-acktr](https://github.com/ikostrikov/pytorch-a2c-ppo-acktr) ⭐ 3,908 | 🐛 93 | 🌐 Python | 📅 2022-05-29
* [haarnoja/sac](https://github.com/haarnoja/sac) ⭐ 1,310 | 🐛 10 | 🌐 Python | 📅 2023-11-29
* [Asap7772/PTR](https://github.com/Asap7772/PTR) ⭐ 32 | 🐛 1 | 🌐 Python | 📅 2022-10-26 Pre-Training for Robots: Leveraging Diverse Multitask Data via Offline Reinforcement Learning

Tutorials/education (typically from lower level):

* [openai/spinningup](https://github.com/openai/spinningup) ⭐ 12,052 | 🐛 256 | 🌐 Python | 📅 2024-08-05 (<https://spinningup.openai.com>, educational, uses pytorch updated from tensorflow) [![GitHub stars](https://img.shields.io/github/stars/openai/spinningup)](https://github.com/openai/spinningup/stargazers) ⭐ 12,052 | 🐛 256 | 🌐 Python | 📅 2024-08-05 ![GitHub last commit](https://img.shields.io/github/last-commit/openai/spinningup?label=last%20update)
* [qfettes/DeepRL-Tutorials](https://github.com/qfettes/DeepRL-Tutorials) ⭐ 1,082 | 🐛 2 | 🌐 Jupyter Notebook | 📅 2021-05-19 (uses pytorch) [![GitHub stars](https://img.shields.io/github/stars/qfettes/DeepRL-Tutorials)](https://github.com/qfettes/DeepRL-Tutorials/stargazers) ⭐ 1,082 | 🐛 2 | 🌐 Jupyter Notebook | 📅 2021-05-19 ![GitHub last commit](https://img.shields.io/github/last-commit/qfettes/DeepRL-Tutorials?label=last%20update)
* <https://becominghuman.ai/lets-build-an-atari-ai-part-0-intro-to-rl-9b2c5336e0ec> (uses keras)
* <https://medium.com/@jonathan_hui/rl-reinforcement-learning-algorithms-quick-overview-6bf69736694d>

Comparison:

* <https://winder.ai/a-comparison-of-reinforcement-learning-frameworks-dopamine-rllib-keras-rl-coach-trfl-tensorforce-coach-and-more/>

### RL/DRL Environments

* [Farama-Foundation/Gymnasium](https://github.com/Farama-Foundation/Gymnasium) ⭐ 12,871 | 🐛 125 | 🌐 Python | 📅 2026-11-29 (<https://gymnasium.farama.org>) [![GitHub stars](https://img.shields.io/github/stars/Farama-Foundation/Gymnasium)](https://github.com/Farama-Foundation/Gymnasium/stargazers) ⭐ 12,871 | 🐛 125 | 🌐 Python | 📅 2026-11-29 ![GitHub last commit](https://img.shields.io/github/last-commit/Farama-Foundation/Gymnasium?label=last%20update). ~~DEPRECATED: [openai/gym](https://github.com/openai/gym) ⚠️ Archived, <https://gym.openai.com>, <https://gym.openai.com/docs/>~~
  * [Unity-Technologies/ml-agents](https://github.com/Unity-Technologies/ml-agents) ⭐ 19,919 | 🐛 26 | 🌐 C# | 📅 2026-11-25 (Environments, Algorithms) (includes design of environments)
  * <https://github.com/Farama-Foundation/Gymnasium/network/dependents> ⭐ 12,871 | 🐛 125 | 🌐 Python | 📅 2026-11-29
  * [deepmind/pysc2](https://github.com/deepmind/pysc2) ⭐ 8,341 | 🐛 65 | 🌐 Python | 📅 2024-07-23 (by DeepMind) (Blizzard StarCraft II Learning Environment (SC2LE) component)
  * [Microsoft/malmo](https://github.com/Microsoft/malmo) ⚠️ Archived
  * [openai/retro](https://github.com/openai/retro) ⚠️ Archived
  * [eleurent/highway-env](https://github.com/eleurent/highway-env) ⭐ 3,344 | 🐛 52 | 🌐 Python | 📅 2026-11-23
  * [leggedrobotics/legged\_gym](https://github.com/leggedrobotics/legged_gym) ⭐ 3,205 | 🐛 59 | 🌐 Python | 📅 2025-05-29
  * [NVIDIA-Omniverse/IsaacGymEnvs](https://github.com/NVIDIA-Omniverse/IsaacGymEnvs) ⚠️ Archived
  * [Farama-Foundation/Minigrid](https://github.com/Farama-Foundation/Minigrid) ⭐ 2,547 | 🐛 29 | 🌐 Python | 📅 2026-11-30
  * ~~DEPRECATED: [openai/roboschool](https://github.com/openai/roboschool) ⚠️ Archived~~
  * [Farama-Foundation/ViZDoom](https://github.com/Farama-Foundation/ViZDoom) ⭐ 2,115 | 🐛 39 | 🌐 C++ | 📅 2026-11-26 (was [mwydmuch/ViZDoom](https://github.com/mwydmuch/ViZDoom) ⭐ 2,115 | 🐛 39 | 🌐 C++ | 📅 2026-11-26)
  * [Farama-Foundation/Gymnasium-Robotics](https://github.com/Farama-Foundation/Gymnasium-Robotics) ⭐ 1,933 | 🐛 37 | 🌐 Python | 📅 2026-11-30
  * [deepmind/bsuite](https://github.com/deepmind/bsuite) ⭐ 1,567 | 🐛 25 | 🌐 Python | 📅 2026-11-11 (Environments, Algorithms, Benchmarking)
  * [Improbable-AI/walk-these-ways](https://github.com/Improbable-AI/walk-these-ways) ⭐ 1,475 | 🐛 9 | 🌐 Python | 📅 2024-06-16
  * [LucasAlegre/sumo-rl](https://github.com/LucasAlegre/sumo-rl) ⭐ 1,103 | 🐛 12 | 🌐 Python | 📅 2026-03-08
  * [minerllabs/minerl](https://github.com/minerllabs/minerl) ⭐ 981 | 🐛 241 | 🌐 Java | 📅 2025-01-22
  * [utiasDSL/safe-control-gym](https://github.com/utiasDSL/safe-control-gym) ⭐ 938 | 🐛 6 | 🌐 Python | 📅 2026-04-29
  * [benelot/pybullet-gym](https://github.com/benelot/pybullet-gym) ⭐ 884 | 🐛 33 | 🌐 Python | 📅 2021-10-16
  * [erlerobot/gym-gazebo](https://github.com/erlerobot/gym-gazebo) ⚠️ Archived
  * [Farama-Foundation/MiniWorld](https://github.com/Farama-Foundation/MiniWorld) ⭐ 784 | 🐛 12 | 🌐 Python | 📅 2026-03-02
  * [qgallouedec/panda-gym](https://github.com/qgallouedec/panda-gym) ⭐ 772 | 🐛 9 | 🌐 Python | 📅 2024-07-23
  * [koulanurag/ma-gym](https://github.com/koulanurag/ma-gym) ⭐ 637 | 🐛 0 | 🌐 Python | 📅 2024-07-07 (multiagent)
  * [openai/safety-gym](https://github.com/openai/safety-gym) ⚠️ Archived
  * [thedimlebowski/Trading-Gym](https://github.com/thedimlebowski/Trading-Gym) ⭐ 568 | 🐛 17 | 🌐 Python | 📅 2021-01-02
  * [Unity-Technologies/obstacle-tower-env](https://github.com/Unity-Technologies/obstacle-tower-env) ⭐ 545 | 🐛 31 | 🌐 Python | 📅 2020-07-29
  * [facebookresearch/minihack](https://github.com/facebookresearch/minihack) ⚠️ Archived
  * [eugenevinitsky/sequential\_social\_dilemma\_games](https://github.com/eugenevinitsky/sequential_social_dilemma_games) ⭐ 417 | 🐛 37 | 🌐 Python | 📅 2025-03-06
  * [Healthcare-Robotics/assistive-gym](https://github.com/Healthcare-Robotics/assistive-gym) ⭐ 414 | 🐛 10 | 🌐 Python | 📅 2024-01-26
  * [arex18/rocket-lander](https://github.com/arex18/rocket-lander) ⭐ 339 | 🐛 1 | 🌐 Python | 📅 2023-05-02
  * [osudrl/cassie-mujoco-sim](https://github.com/osudrl/cassie-mujoco-sim) ⭐ 308 | 🐛 6 | 🌐 C | 📅 2023-04-13
  * [openai/gym-soccer](https://github.com/openai/gym-soccer) ⚠️ Archived
  * [robotology/gym-ignition](https://github.com/robotology/gym-ignition) ⭐ 252 | 🐛 14 | 🌐 C++ | 📅 2024-01-04
  * [twitter/torch-twrl](https://github.com/twitter/torch-twrl) ⚠️ Archived
  * [denisyarats/dmc2gym](https://github.com/denisyarats/dmc2gym) ⭐ 228 | 🐛 11 | 🌐 Python | 📅 2024-05-19
  * [nadavbh12/Retro-Learning-Environment](https://github.com/nadavbh12/Retro-Learning-Environment) ⭐ 186 | 🐛 5 | 🌐 C++ | 📅 2018-06-06
  * [ppaquette/gym-doom](https://github.com/ppaquette/gym-doom) ⭐ 104 | 🐛 21 | 🌐 Python | 📅 2017-03-17
  * [duckietown/gym-duckietown](https://github.com/duckietown/gym-duckietown) ⭐ 91 | 🐛 48 | 🌐 Python | 📅 2024-11-12
  * [ucuapps/modelicagym](https://github.com/ucuapps/modelicagym) ⭐ 89 | 🐛 2 | 🌐 Python | 📅 2022-05-12
  * [argonrobotics-ai/alloy](https://github.com/argonrobotics-ai/alloy) ⭐ 86 | 🐛 0 | 🌐 Python | 📅 2026-11-27 (multi-material physics engine with Gymnasium vector environments)
  * [huggingface/gym-xarm](https://github.com/huggingface/gym-xarm) ⚠️ Archived
  * [kngwyu/mujoco-maze](https://github.com/kngwyu/mujoco-maze) ⭐ 62 | 🐛 8 | 🌐 Python | 📅 2023-12-27
  * [dartsim/gym-dart](https://github.com/dartsim/gym-dart) ⭐ 26 | 🐛 1 | 🌐 Python | 📅 2023-02-27
  * Another awesome list: [Phylliade/awesome-openai-gym-environments](https://github.com/Phylliade/awesome-openai-gym-environments) ⭐ 12 | 🐛 0 | 📅 2019-08-06
  * [Roboy/gym-roboy](https://github.com/Roboy/gym-roboy) ⭐ 2 | 🐛 1 | 🌐 Python | 📅 2019-03-20
  * <https://gymnasium.farama.org/environments/third_party_environments>
  * OpenSim
    * [stanfordnmbl/osim-rl](https://github.com/stanfordnmbl/osim-rl) ⭐ 947 | 🐛 37 | 🌐 Python | 📅 2022-01-24
    * [UtkarshMishra04/bioimitation-gym](https://github.com/UtkarshMishra04/bioimitation-gym) ⭐ 32 | 🐛 2 | 🌐 Python | 📅 2021-11-18
  * Electric Engineering
    * [intelligent-environments-lab/CityLearn](https://github.com/intelligent-environments-lab/CityLearn) ⭐ 663 | 🐛 16 | 🌐 Python | 📅 2026-11-30 (multiagent)
    * [upb-lea/gym-electric-motor](https://github.com/upb-lea/gym-electric-motor) ⭐ 439 | 🐛 35 | 🌐 Python | 📅 2025-12-19
    * [upb-lea/openmodelica-microgrid-gym](https://github.com/upb-lea/openmodelica-microgrid-gym) ⭐ 234 | 🐛 14 | 🌐 Modelica | 📅 2022-06-13
    * [tobirohrer/building-energy-storage-simulation](https://github.com/tobirohrer/building-energy-storage-simulation) ⭐ 66 | 🐛 6 | 🌐 Python | 📅 2024-01-15
  * Multi-armed Bandits:
    * [JKCooper2/gym-bandits](https://github.com/JKCooper2/gym-bandits) ⚠️ Archived
    * [ThomasLecat/gym-bandit-environments](https://github.com/ThomasLecat/gym-bandit-environments) ⭐ 10 | 🐛 1 | 🌐 Python | 📅 2018-05-27
    * [diegoalejogm/openai-k-armed-bandits](https://github.com/diegoalejogm/openai-k-armed-bandits) ⭐ 8 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2017-12-08
    * [magni84/gym\_bandits](https://github.com/magni84/gym_bandits) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2023-02-24

* Unity ML-Agents
  * [Unity-Technologies/marathon-envs](https://github.com/Unity-Technologies/marathon-envs) ⭐ 313 | 🐛 3 | 🌐 C# | 📅 2020-08-19

Multi-agent:

* [Farama-Foundation/PettingZoo](https://github.com/Farama-Foundation/PettingZoo) ⭐ 3,561 | 🐛 86 | 🌐 Python | 📅 2026-11-30 (<https://pettingzoo.farama.org>) [![GitHub stars](https://img.shields.io/github/stars/Farama-Foundation/PettingZoo)](https://github.com/Farama-Foundation/PettingZoo/stargazers) ⭐ 3,561 | 🐛 86 | 🌐 Python | 📅 2026-11-30 ![GitHub last commit](https://img.shields.io/github/last-commit/Farama-Foundation/PettingZoo?label=last%20update)
  * [Unity-Technologies/ml-agents](https://github.com/Unity-Technologies/ml-agents) ⭐ 19,919 | 🐛 26 | 🌐 C# | 📅 2026-11-25 (Environments, Algorithms) (includes design of environments)
  * [LucasAlegre/sumo-rl](https://github.com/LucasAlegre/sumo-rl) ⭐ 1,103 | 🐛 12 | 🌐 Python | 📅 2026-03-08
  * [Farama-Foundation/MAgent2](https://github.com/Farama-Foundation/MAgent2) ⭐ 938 | 🐛 17 | 🌐 Python | 📅 2026-11-30

### RL/DRL Benchmarking

With datasets for offline reinforcement learning:

* [Farama-Foundation/Minari](https://github.com/Farama-Foundation/Minari) ⭐ 1,727 | 🐛 27 | 🌐 Python | 📅 2026-11-24 (was [Farama-Foundation/Kabuki](https://github.com/Farama-Foundation/Kabuki) ⭐ 1,727 | 🐛 27 | 🌐 Python | 📅 2026-11-24) [![GitHub stars](https://img.shields.io/github/stars/Farama-Foundation/Minari)](https://github.com/Farama-Foundation/Minari/stargazers) ⭐ 1,727 | 🐛 27 | 🌐 Python | 📅 2026-11-24 ![GitHub last commit](https://img.shields.io/github/last-commit/Farama-Foundation/Minari?label=last%20update)
* [Farama-Foundation/D4RL](https://github.com/Farama-Foundation/D4RL) ⭐ 1,712 | 🐛 107 | 🌐 Python | 📅 2024-11-18 (was [rail-berkeley/d4rl](https://github.com/rail-berkeley/d4rl) ⭐ 1,712 | 🐛 107 | 🌐 Python | 📅 2024-11-18) [![GitHub stars](https://img.shields.io/github/stars/Farama-Foundation/D4RL)](https://github.com/Farama-Foundation/D4RL/stargazers) ⭐ 1,712 | 🐛 107 | 🌐 Python | 📅 2024-11-18 ![GitHub last commit](https://img.shields.io/github/last-commit/Farama-Foundation/D4RL?label=last%20update)
* [google-research/rlds](https://github.com/google-research/rlds) ⚠️ Archived [![GitHub stars](https://img.shields.io/github/stars/google-research/rlds)](https://github.com/google-research/rlds/stargazers) ⚠️ Archived ![GitHub last commit](https://img.shields.io/github/last-commit/google-research/rlds?label=last%20update)

With low-cost robots:

* [google-research/robel](https://github.com/google-research/robel) ⚠️ Archived (<https://sites.google.com/view/roboticsbenchmarks>) [![GitHub stars](https://img.shields.io/github/stars/google-research/robel)](https://github.com/google-research/robel/stargazers) ⚠️ Archived ![GitHub last commit](https://img.shields.io/github/last-commit/google-research/robel?label=last%20update)

Reproducible:

* [rlworkgroup/garage](https://github.com/rlworkgroup/garage) ⭐ 2,130 | 🐛 234 | 🌐 Python | 📅 2023-05-04 "A toolkit for reproducible reinforcement learning research." [![GitHub stars](https://img.shields.io/github/stars/rlworkgroup/garage)](https://github.com/rlworkgroup/garage/stargazers) ⭐ 2,130 | 🐛 234 | 🌐 Python | 📅 2023-05-04 ![GitHub last commit](https://img.shields.io/github/last-commit/rlworkgroup/garage?label=last%20update)

Metrics/benchmarks:

* [stepjam/RLBench](https://github.com/stepjam/RLBench) ⭐ 1,838 | 🐛 96 | 🌐 Python | 📅 2025-01-25 (<https://sites.google.com/view/rlbench>) "A large-scale benchmark and learning environment." [![GitHub stars](https://img.shields.io/github/stars/stepjam/RLBench)](https://github.com/stepjam/RLBench/stargazers) ⭐ 1,838 | 🐛 96 | 🌐 Python | 📅 2025-01-25 ![GitHub last commit](https://img.shields.io/github/last-commit/stepjam/RLBench?label=last%20update)
* [google-research/rliable](https://github.com/google-research/rliable) ⚠️ Archived (<https://agarwl.github.io/rliable>) "reliable evaluation on RL and ML benchmarks, even with only a handful of seeds" [![GitHub stars](https://img.shields.io/github/stars/google-research/rliable)](https://github.com/google-research/rliable/stargazers) ⚠️ Archived ![GitHub last commit](https://img.shields.io/github/last-commit/google-research/rliable?label=last%20update)
* [google-research/rl-reliability-metrics](https://github.com/google-research/rl-reliability-metrics) ⚠️ Archived "provides a set of metrics for measuring the reliability of reinforcement learning (RL) algorithm" [![GitHub stars](https://img.shields.io/github/stars/google-research/rl-reliability-metrics)](https://github.com/google-research/rl-reliability-metrics/stargazers) ⚠️ Archived ![GitHub last commit](https://img.shields.io/github/last-commit/google-research/rl-reliability-metrics?label=last%20update)
* [HYDesmondLiu/B2RL](https://github.com/HYDesmondLiu/B2RL) ⭐ 9 | 🐛 0 | 📅 2023-05-10 "Building Batch Reinforcement Learning Dataset" [![GitHub stars](https://img.shields.io/github/stars/HYDesmondLiu/B2RL)](https://github.com/HYDesmondLiu/B2RL/stargazers) ⭐ 9 | 🐛 0 | 📅 2023-05-10 ![GitHub last commit](https://img.shields.io/github/last-commit/HYDesmondLiu/B2RL?label=last%20update)
* [jzh001/GraphAllocBench](https://github.com/jzh001/GraphAllocBench) ⭐ 5 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2026-07-26 (<https://arxiv.org/abs/2601.20753>) "A Flexible Benchmark for Preference-Conditioned Multi-Objective Policy Learning" [![GitHub stars](https://img.shields.io/github/stars/jzh001/GraphAllocBench)](https://github.com/jzh001/GraphAllocBench/stargazers) ⭐ 5 | 🐛 0 | 🌐 Jupyter Notebook | 📅 2026-07-26 ![GitHub last commit](https://img.shields.io/github/last-commit/jzh001/GraphAllocBench?label=last%20update)
* <https://martin-thoma.com/sota/#reinforcment-learning>

Other:

* [deepmind/bsuite](https://github.com/deepmind/bsuite) ⭐ 1,567 | 🐛 25 | 🌐 Python | 📅 2026-11-11 "collection of carefully-designed experiments that investigate core capabilities of a reinforcement learning (RL) agent" [![GitHub stars](https://img.shields.io/github/stars/deepmind/bsuite)](https://github.com/deepmind/bsuite/stargazers) ⭐ 1,567 | 🐛 25 | 🌐 Python | 📅 2026-11-11 ![GitHub last commit](https://img.shields.io/github/last-commit/deepmind/bsuite?label=last%20update)

### RL/DRL Books

RL

* Reinforcement Learning: An Introduction: <http://incompleteideas.net/book/RLbook2020.pdf> (Richard S. Sutton is father of RL)
* Andrew Ng thesis: <[www.cs.ubc.ca/\~nando/550-2006/handouts/andrew-ng.pdf](http://www.cs.ubc.ca/~nando/550-2006/handouts/andrew-ng.pdf)>
* <https://www.oreilly.com/learning/introduction-to-reinforcement-learning-and-openai-gym>

## Evolutionary Algorithms (EA)

Only accounting those with same objective as RL.

* <https://blog.openai.com/evolution-strategies>
* <https://eng.uber.com/deep-neuroevolution>
* Covariance Matrix Adaptation Evolution Strategy (CMA-ES)
  * [CMA-ES/pycma](https://github.com/CMA-ES/pycma) ⭐ 1,369 | 🐛 100 | 🌐 Jupyter Notebook | 📅 2026-11-26
  * [hardmaru/estool](https://github.com/hardmaru/estool) ⭐ 958 | 🐛 8 | 🌐 Jupyter Notebook | 📅 2022-12-08
  * [CyberAgent/cmaes](https://github.com/CyberAgent/cmaes) ⭐ 517 | 🐛 12 | 🌐 Python | 📅 2026-11-24

## Misc Tools

* DLPaper2Code: Auto-generation of Code from Deep Learning Research Papers: <https://arxiv.org/abs/1711.03543>
* Tip: you can download the raw source of any arxiv paper. Click on the "Other formats" link, then click "Download source"
* <http://www.arxiv-sanity.com>

## Similar pages

* [terryum/awesome-deep-learning-papers#new-papers](https://github.com/terryum/awesome-deep-learning-papers#new-papers) ⭐ 26,207 | 🐛 37 | 🌐 TeX | 📅 2024-01-18
* [tigerneil/awesome-deep-rl](https://github.com/tigerneil/awesome-deep-rl) ⭐ 1,522 | 🐛 4 | 🌐 JavaScript | 📅 2026-11-30
* [hanjuku-kaso/awesome-offline-rl](https://github.com/hanjuku-kaso/awesome-offline-rl) ⭐ 1,083 | 🐛 1 | 📅 2024-05-23
* [kengz/awesome-deep-rl](https://github.com/kengz/awesome-deep-rl) ⭐ 901 | 🐛 6 | 📅 2025-07-13
* [wwxFromTju/awesome-reinforcement-learning-lib](https://github.com/wwxFromTju/awesome-reinforcement-learning-lib) ⭐ 385 | 🐛 0 | 📅 2023-03-21
* [williamd4112/awesome-deep-reinforcement-learning](https://github.com/williamd4112/awesome-deep-reinforcement-learning) ⭐ 26 | 🐛 0 | 📅 2017-02-24

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-11-30._
