**# F. MEDICAL IMAGES AND SIGNAL(ING)**

**## "The Essentials" in Medical Images and Signal(ing)**
1. Wolfram Schultz, Peter Dayan, P. Read Montague. A Neural Substrate of Prediction and Reward. Science. 1997 Mar 14;275(5306):1593-9. https://www.ncbi.nlm.nih.gov/pubmed/9054347.

   >The beginning of ‘adaptive optimizing control’

   >The capacity to predict future events permits a creature to detect, model, and manipulate the causal structure of its interactions with its environment. Behavioral experiments suggest that learning is driven by changes in the expectations about future salient events such as rewards and punishments. Physiological work has recently complemented these studies by identifying dopaminergic neurons in the primate whose fluctuating output apparently signals changes or errors in the predictions of future salient and rewarding events. Taken together, these findings can be understood through quantitative theories of adaptive optimizing control.

   1. [Extended Reading] Chapter III Adaptation and Learning in Peter Dayan and L.F. Abbott Theoretical Neuroscience Computational and Mathematical Modeling of Neural Systems. The MIT Press. ISBN-13: 978-0-262-04199-7 (hc. : alk. paper)—978-0-262-54185-5 (pbk. : alk. paper). http://www.gatsby.ucl.ac.uk/~lmate/biblio/dayanabbott.pdf.

      >Activity-dependent synaptic plasticity is widely believed to be the basic phenomenon underlying learning and memory, and it is also thought to play a crucial role in the development of neural circuits. To understand the functional and behavioral significance of synaptic plasticity, we must study how experience and training modify synapses, and how these modifications change patterns of neuronal firing to affect behavior. Experimental work has revealed ways in which neuronal activity can affect synaptic strength, and experimentally inspired synaptic plasticity rules have been applied to a wide variety of tasks including auto- and heteroassociative memory, pattern recognition, storage and recall of temporal sequences, and function approximation.

   1. [Extended Reading] Understanding vision: theory, models, and data. http://gr.xjtu.edu.cn/c/document_library/get_file?folderId=1540809&name=DLFE-31954.pdf.

      >Vision is the most intensively studied aspect of the brain, physiologically, anatomically, and behaviorally. The saying that our eyes are the windows to our brain is not unreasonable since, at least in primates, brain areas devoted to visual functions occupy a large portion, about 50% in monkeys, of the cerebral cortex. Understanding visual functions can hopefully reveal much about how the brain works. Vision researchers come from many specialist fields, including physiology, psychology, anatomy, medicine, engineering, mathematics and physics, each with its distinct approach and value, but a common language is essential for effective communication and collaboration between visual scientists. One way to achieve this is to frame and define everything clearly before communicating the details, and this is what this book is trying to accomplish, with a clear definition of the problems and terms used whenever the need arises. These definitions also includes scoping, or division of problems or domains into sub-problems or sub-domains in order to better
study them. Many of these divisions and scopings are likely to appear sub-optimal, and can be improved, after more knowledge are obtained through research progresses; however, not dividing or scoping the problems and domains
now for fear of imperfections in the process often makes the research progress slower.

   1. [Extended Reading] to find: one deep learning error change paper to show shared characteristics in learning.

**## "The Popular" in Medical Images and Signal(ing)**
1. Medical imagenet http://langlotzlab.stanford.edu/imaging-datasets/

   >[not so important, was suggested to remove]

   >The Langlotzlab is currently working with imaging datasets from within and outside of Stanford Medicine: 1000 ICU chest radiographs, 831 bone tumor radiographs annotated by an expert radiologist with 18 features and the pathologic diagnosis, 4000 digital mammograms annotated with 13 quality attributes, 4000 pediatric hand radiographs with radiologist bone age, and soon, 4.4 million Stanford exams, each with a narrative report. There are of course many public datasets and challenges, especially with regard to sharing data. This site hopes to increase open access to some of these datasets by way of novel infrastructure and sharing methodology.

1. Kermany DS, Goldbaum M, Cai W. et al. Identifying Medical Diagnoses and Treatable Diseases by Image-Based Deep Learning. Cell. 2018 Feb 22;172(5):1122-1131.e9. doi: 10.1016/j.cell.2018.02.010. https://www.ncbi.nlm.nih.gov/pubmed/29474911.

   >How this paper got into cell is a mystery, because there is nothing to do with ‘Cell’.  But the collection of an important dataset might be the reason behind it.

   >The implementation of clinical-decision support algorithms for medical imaging faces challenges with reliability and interpretability. Here, we establish a diagnostic tool based on a deep-learning framework for the screening of patients with common treatable blinding retinal diseases. Our framework utilizes transfer learning, which trains a neural network with a fraction of the data of conventional approaches. Applying this approach to a dataset of optical coherence tomography images, we demonstrate performance comparable to that of human experts in classifying age-related macular degeneration and diabetic macular edema. We also provide a more transparent and interpretable diagnosis by highlighting the regions recognized by the neural network. We further demonstrate the general applicability of our AI system for diagnosis of pediatric pneumonia using chest X-ray images. This tool may ultimately aid in expediting the diagnosis and referral of these treatable conditions, thereby facilitating earlier treatment, resulting in improved clinical outcomes.

   1. [Extended Reading] Karen Simonyan, Andrew Zisserman. VERY DEEP CONVOLUTIONAL NETWORKS FOR LARGE-SCALE IMAGE RECOGNITION https://arxiv.org/pdf/1409.1556.pdf

      >VGG network

      >In this work we investigate the effect of the convolutional network depth on its accuracy in the large-scale image recognition setting. Our main contribution is a thorough evaluation of networks of increasing depth using an architecture with very small (3×3) convolution filters, which shows that a significant improvement on the prior-art configurations can be achieved by pushing the depth to 16–19 weight layers. These findings were the basis of our ImageNet Challenge 2014 submission, where our team secured the first and the second places in the localisation and classification tracks respectively. We also show that our representations generalise well to other datasets, where they achieve state-of-the-art results. We have made our two best-performing ConvNet models publicly available to facilitate further research on the use of deep visual representations in computer vision.

   1. [Extended Reading] See Ben Graham paper below solving the same problem. https://drive.google.com/file/d/1NSHBVwYFs2ts_fDiGEHEzamq_rR0spNd/view?usp=sharing

      >The KaggleDiabetic Retinopathy Detection competition ran from February to July 2015. The author competed under the team name Min-Pooling, and achieved a final Kappa score of 0.84958. The author preprocessed the images using Python and OpenCV to compensate for different lighting conditions. The author then classfied the images using SparseConvNet1 convolutional neural networks (CNNs) running on an NVIDIA GPU. Finally, the author used Python/Scikit-Learn to train a random forest to combine predictions from the two eyes into a single prediction, and output the final submission file.

   1. [Extended Reading] Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun. Deep Residual Learning for Image Recognition. https://arxiv.org/pdf/1512.03385.pdf

      >ResNet. 

      >Deeper neural networks are more difficult to train. We present a residual learning framework to ease the training
of networks that are substantially deeper than those used previously. We explicitly reformulate the layers as learning
residual functions with reference to the layer inputs, instead of learning unreferenced functions, and we provide comprehensive empirical evidence showing that these residual networks are easier to optimize, and can gain accuracy from
considerably increased depth. The depth of representations is of central importance for many visual recognition tasks. Solely due to our extremely deep representations, we obtain a 28% relative improvement on the COCO object detection dataset. 

1. Zhou X, Franklin RA, Adler M, Jacox JB, Bailis W, Shyer JA, Flavell RA, Mayo A, Alon U, Medzhitov R.  Circuit Design Features of a Stable Two-Cell System. Cell. 2018 Feb 8;172(4):744-757.e17. doi: 10.1016/j.cell.2018.01.015. Epub 2018 Feb 1. https://www.cell.com/cell/abstract/S0092-8674(18)30052-7.

   >Cell communication within tissues is mediated by multiple paracrine signals including growth factors, which control cell survival and proliferation. Cells and the growth factors they produce and receive constitute a circuit with specific properties that ensure homeostasis. Here, we used computational and experimental approaches to characterize the features of cell circuits based on growth factor exchange between macrophages and fibroblasts, two cell types found in most mammalian tissues. We found that the macrophage-fibroblast cell circuit is stable and robust to perturbations. and analytical screening of all possible two-cell circuit topologies revealed the circuit features sufficient for stability, including environmental constraint and negative-feedback regulation. Moreover, we found that cell-cell contact is essential for the stability of the macrophage-fibroblast circuit. These findings illustrate principles of cell circuit design and provide a quantitative perspective on cell interactions.

**# "The Best" in Medical Images and Signal(ing)**
1. Ben Graham. 2015.  Kaggle Diabetic Retinopathy Detection competition report. https://drive.google.com/file/d/1NSHBVwYFs2ts_fDiGEHEzamq_rR0spNd/view?usp=sharing

1. Aäron van den Oord, Iryna Korshunova, Jeroen Burms, Jonas Degrave, Lionel Pigou, Pieter Buteneers, Sander Dieleman.  National Data Science Bowl model documentation https://drive.google.com/file/d/16YvWULaKJ-C_Zn0YJ2BTfEcbjXRQipwr/view?usp=sharing

   >2015 First Data Science Bowl Winning Solution, sea small animal classification, end-to-end classification model

1. Tencia Lee, Qi Liu, 2016 Automatic Left ventricle volume calculation in cardiac MRI using Convolutional Neural Network https://drive.google.com/file/d/1IBlso7GIA_vg8hsnpDQCVuTYhP3rKTpL/view?usp=sharing

   >2016 Second Data Science Bowl Winning Solution, heart ventricle segmentation, segmentation model

      1. [Extended Reading] Olaf Ronneberger, Philipp Fischer, and Thomas Brox. 2015. U-Net: Convolutional Networks for Biomedical Image Segmentation. https://arxiv.org/pdf/1505.04597.pdf

      1. [Extended Reading] Ultrasound nerve writeup.

1. Fangzhou Liao, Ming Liang, Zhe Li, Xiaolin Hu,  Sen Song.  Evaluate the Malignancy of Pulmonary Nodules Using the 3D Deep Leaky Noisy-or Network https://arxiv.org/pdf/1711.08324.pdf

   >2017 Third Data Science Bowl Winning Solution, lung cancer, 3D RCNN

1. 2018 Data Science Bowl Top Solution Collection Put together by Yuanfang Guan (Gold Medal rank #9/3634 teams) from Kaggle Discussion Threads https://docs.google.com/document/d/1esAd0DbigZkDhjZ7omjtNC3sWTidqoUQnvozeJdBcg0/edit?usp=sharing

1. Candidates: 1. Brain mri. Tadpole TeamAlgosForGood8 AD (can combine with iseg-2017 MRI http://iseg2017.web.unc.edu/rules/results/ , WMH, as one reading)

1. [one spot reserved for result paper for menaloma segmentation/classification  -wait for results, or combine with tencia’s paper if no new method]

1. [one spot reserved for a signal competition papers]

1. [one spot for physionet winner, expected on Sep 1 to meet fall semester timeline. [https://www.physionet.org/challenge/2018/](https://www.physionet.org/challenge/2018/)]

