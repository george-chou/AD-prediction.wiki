## Aims

This project is for AD prediction: using knowledge of brain image processing and medical image classification to classify AD patients and normal controls from brain images. 
 
There are 40 subjects (AD or normal controls) in the training set and ten issues in the testing set. What we need to do is to pre-process these 50 subjects into a format friendly to medical image classification. Then we need to use the 40 issues processed from the training set to train a classifier and test the performance of the classifier by the ten subjects processed from the testing set.

## Background

AD stands for Alzheimer's disease. It is a progressive, irreversible brain disorder that slowly destroys memory and thinking skills, and eventually the capability to perform the simplest tasks. Compared with a normal brain, the AD brain has many characteristics in shape, such as extreme shrinkage of the cerebral cortex, severely enlarged ventricles and severe shrinkage of the hippocampus. These features can be embodied in brain images so that we can achieve classifications of AD patients and normal controls from them by machine learning.

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233102345-9b89a2bb-e91f-42cc-9164-ef4de7383b2d.png"/><br>
<b>Figure 1: Comparison between normal brain and brain affected by AD</b>
</div>

Brain image processing performs some operations on a brain image to get an enhanced image or to extract some useful information from it. Most common operations in brain image processing are brain extraction, brain image alignment, brain parcellation and brain tissue segmentation. In this project, brain image processing plays a role of pre-processing for the forward image classification.