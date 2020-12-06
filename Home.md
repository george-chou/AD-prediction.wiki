1.	Aims and Background
1.1 Aims

This project is for AD prediction: using knowledge of brain image processing and medical image classification to classify AD patients and normal controls from brain images.

There are 40 subjects that may be AD or normal controls in the training set and 10 subjects in the testing set. What we need to do is to pre-process these 50 subjects into a format friendly to medical image classification. Then we need to use the 40 subjects processed from the training set to train a classifier, and test the performance of the classifier by the 10 subjects  processed from the testing set.


1.2 Background

AD stands for Alzheimer's disease. It is an irreversible, progressive brain disorder that slowly destroys memory and thinking skills and, eventually, the ability to carry out the simplest tasks. Compared with a normal brain, the AD brain has many characteristics in shape, such as extreme shrinkage of the cerebral cortex, severely enlarged ventricles and extreme shrinkage of the hippocampus. [1] These features can be embodied on brain images, so we can achieve classifications of AD patients and normal controls from them by machine learning.

 
Figure 1-1 Comparison between normal brain and brain affected by AD

Brain image processing performs some operations on a brain image to get an enhanced image or to extract some useful information from it. Most common operations in brain image processing are brain extraction, brain image alignment, brain parcellation and brain tissue segmentation. In this project, brain image processing plays a role of pre-processing for the forward image classification.


2.	Contributions of team member

Table 2-1 Contributions of team member
Member	Experiment step（%）	Report chapter（%）
	1	2	3	4	5	1	2	3	4	5
Jiaming Su	50	50	50	50	50	-	-	-	100	100
Monan Zhou	50	50	50	50	50	100	100	100	-	-



3.	Methodology

3.1 FSL
FSL stands for FMRIB Software Library, which is a comprehensive library of analysis tools for FMRI, MRI and DTI brain imaging data. Most of the tools in FSL can be run both from the command line and as GUIs. For example, the FSLeyes, we can browse and process brain images by UI operations on FSLeyes rather than typing command lines. This function is good because we are likely to type wrong commands into a terminal when we want to do some operations, and it helps us avoid boring typing behaviours. In this project, we are using this library to conduct brain image pre-processing, because all the wanted functions among the steps to achieve our goal are integrated into this library. With the combination of Unix Shell commands, we can process brain images in batches.


3.2 Shell & Python

3.2.1 Shell Script
A Shell provides you with an interface to the Unix system. It gathers input from you and executes programs based on that input. When a program finishes executing, it displays that program's output.

The basic concept of a shell script is a list of commands, which are listed in the order of execution. In this project, the shell script plays an essential role in brain image pre-processing. The batch commands of brain extraction, tissue segmentation, registration and measurement all rely on the shell script.

Shell Script can also define variables, this function not only decreases error rate of programming but also turns code more brief and clear. In this project, using variables to replace many prolix file paths is a good option. 

3.2.2 Python

Python is a cross-platform computer programming language. It is a high-level scripting language that combines interpretation, compilation, interactivity and object-oriented. It was originally designed to write shells. With the continuous update of the version and the addition of new language features, the more it is used for the development of independent and large-scale projects.

Table 3-2 Experiment environment
Item	Interpreter	IDE	Virtual Environment
Option	Python 3.7	Jupyter	Anaconda


In this project, the classification step of the task is based on the framework in Python. The IDE we were using is Jupyter. IDE stands for Integrated Development Environment, its Notebook is a powerful web-based application for interactive computing. It can be applied to the whole process of calculation: development, document writing, running code and displaying results. So this IDE is suitable for solving problems in our project. 

Besides, Python’s package management, which is a collection of modules, can provide us functions written by others. For example, the API of the SVM training module is provided by the third-party group called “sklearn” and its installation depends on “pip”, which is a syntax from the package management.



3.3 SVM
	
SVM stands for Support Vector Machine,  it is a generalized linear classifier that performs binary classification of data according to supervised learning, and its decision boundary is the maximum margin for solving the maximum-margin hyperplane. SVMs are supervised learning machine learning models widely used for classification and regression tasks. 
 
Figure 3-1 Schematic diagram of SVM

In medical research, SVMs can be used to predict the health status of a patient for a target disease. In this project, we use a linear SVM as the classifier to achieve medical image classification.


3.4 Steps to achieve the goal


	3.4.1 Skull Stripping
	This step aims to extract the brain from raw MRI images, because AD features embody in brain shapes. We can use the “bet” command in the FSL environment to achieve brain extraction and browse the result using FSLeyes. The argument “-c” leads the location parameters, if the location is not ideal for view, we will use that argument to refine brain extraction results.
In this project, we need to insert related command lines into the assigned position of the Unix Shell, because the data contains a large number of subjects, which requires batch addressing.


	3.4.2 Tissue Segmentation
	This step aims to segment the brain into grey matters. We can use the “fast” command in the FSL environment to achieve tissue segmentation. Here we just need to generate the mask excluding csf mask and white mask. The related batch commands are also inserted into Shell Script. The segmentation step will generate many mid products, so using the “rm” command to clean temp files is necessary. The most time cost of one single segmentation operation mainly comes from “fast” command.



	3.4.3 Registration
	This step aims to register the standard space to native space, so it is usually called brain image alignment. This procedure can align different brain image slices and find locations of slices with most similar orientation to each other. It contains two sorts of registration: affine registration and deformable registration. Affine registration is linear transform, while deformable registration is non-linear transform. Here shows the difference between the two types of registration:

Table 3-1 Comparison between affine and deformable registration
Registration type	FSL command	Trandform type	Time cost for single(min)	Generate coeff
Affine	reg_aladin	Linear	15	no
Deformable	reg_f3d	Non-Linear	22	yes

Then transform atlas with the coeff file generated by deformable registration, to achieve that, we should use the “reg_resample” command in FSL. This procedure also takes a relatively long time.

	3.4.4 Measurement
This step aims to measure the volumes of ROIs with the generated masks (transformed atlas). At this time, the command “fslstats” is needed, the inputs of this command are image and mask, respectively. The image awaits to calculate overlay volumes of transformed altas for ROI volumes, these volumes carry shape and position information of the brain, which can reflect the physical status of tested brain image. Then the volume data formed as a “.csv” file  will be used for training the classifier, which is the preparation for AD prediction. From now on, all the shell script works would have been done.

3.4.5 Classification
This step is to train the SVM classifier and use the trained SVM to make AD predictions, which is done in Python. The gray matter of AD patients has lesions at the designated location. Its classification condition is to learn a large number of AD lesion features at the lesions, and then give a new MRI image to determine whether there are AD lesions at multiple locations of lesions. The whole process is like regression of a mathematical model, which embodies the essence of machine learning. To test the performance of a trained classifier, the computation of accuracy is required.


4.	Results
4.1 Skull Stripping
In this step, we use the “bet” function to extract the brain image from the whole head. The added code is shown in Figure 4-1.
 
Figure 4-1: The main code of skull stripping
After this extraction process, we can receive the brain image. However, some results are not satisfied, which is shown in Figure 4-2.
 
Figure 4-2: Initial extracted brain and head
It is clear that this extraction result is not satisfied enough, this is because of the incorrect setting of the centre position of the brain. Therefore, we need to figure this issue out and we tried two different strategies:
1.	Set the central position manually. We can use Fsleyes to acquire the central position of the brain and regenerate the cases that are incorrect.
2.	Use another shell file to align the raw MRI images to its standard space.
We tried these two methods together and made the skull stripping results more accurate, which is shown in Figure 4-3.
 
Figure 4-3: Contrast of initial result (green) and improved result (red)
In addition, we run the similar code to finish the skull stripping process of testing data. Then we use the shell file that I have mentioned to improve the stripping results. 
Overall, we finish the first step of skull stripping.

4.2 Tissue Segmentation
In this step, we use the “fast” function to generate the segmentation area of greymatter. Then we use the “mv” function to rename the greymatter segmentation results and use the “rm” function to delete the useless file. The whole changed code is shown in Figure 4-4.
 
Figure 4-4: Code of tissue segmentation
Then we use Fsleyes to see the segmentation result, which is shown in Figure 4-5.
 
Figure 4-5: Segmented greymatter (yellow)
In addition, we run similar code to finish the greymatter segmentation process of testing data.
Overall, we finished the second step of greymatter segmentation.

4.3 Registration
In this part, we separated the process of code into four steps, which is shown in Figure 4-6.
 
Figure 4-6: Code of registration
It is clear that we finished fourth TODO in this part:
1.	We use reg_aladin function to conduct affine registration to match MNI template. 
2.	Then we use the affine transformation matrix to conduct deformable registration to refine the alignment, which is finished by the reg_f3d function
3.	Then we bring the AAL atlas to the native space, by applying the transformation warpcoeff.nii.gz obtained through the above registration process, which is finished by the “reg_resample” function.
4.	Finally we delete the useless intermediate files.
After these four steps we can receive the transformed AAL atlas overlaid on each case. Here is one example of the transformed AAL atlas in the first case, which is shown in Figure 4-7.
 
Figure 4-7: Transformed AAL atlas example
In addition, we do the quite similar operation to the test dataset.
Overall, we received 50 transformed AAL atlas during this step.

4.4 Measurement
In this step, we used the “fslstats” function to calculate the volume of the coincident area of the greymatter space and each transformed AAL mask. Then we use the “echo -n Value >> filename”  function to save the calculated results (Value) to one csv file in one row. In addition, we use the “echo -e Value >> filename” to save the value to the next row. The main code is shown in Figure 4-8.
 
Figure 4-8: Code of measurement
After this code, we can receive one csv file. In this csv file, each of 40 training datasets has one name value, 90 voxel value and 1 label value. Meanwhile, each of 10 testing datasets has one name value, 90 voxel value without  label value. There are some parts of the csv file shown in Figure 4-9.
 
Figure 4-9: Example of csv file
The detailed name, voxel and label information is shown in the appendix csv file. It concludes the information of both training and testing datasets.
Overall, we generated the required csv file in this section, which is used to finish the final SVM section.

4.5 SVM
In this section, we use python to finish the whole task through Anaconda. We divided the whole process into several steps.
1.	We import some necessary packages. Then we create one “norm” function to finish the voxel normalization process. The code of this step is shown in Figure  4-10.
 
Figure 4-10: Import packages and create normalization function
2.	Then we separate the 40 training datasets to 30 training datasets and 10 validation datasets. This is because this validation process can let us know the performance of SVM. Then we load training datasets, validation datasets and testing datasets one by one, which is shown in Figure 4-11.
 
Figure 4-11-1: Code of loading training datasets
 
Figure 4-11-2: Code of loading validation datasets
 
Figure 4-11-3: Code of loading testing datasets
3.	After loading datasets, we use linear SVM to train it through training datasets first.  Then we use the “predict” function to predict the test results (1 means  the AD patient). Finally, we use the “score” function to test the predictability of SVM. The code is shown in Figure 4-12.
 
Figure 4-12: Code of linear SVM
From these results we can find that the 43th, 45th, 47th, 48th, 49th and 50th people affect AD. In addition, the score of our training SVM is 1.0, which is quite good.

5.	Discussion and Conclusion
5.1 Discussion
There are some different choices that we faced during this Project and we can discuss these several problems.
5.1.1 How to improve the results of skull stripping
In the skull stripping step, we have found that the initial results of skull stripping are not satisfied. Then we tried two different strategies to deal with this issue. Firstly, we tried to set the central position manually. Then, we used one shell command to finish this process. The advantage of manual operation is the high accuracy. However, it will cost more time to finish this part. The shell command can finish this improvement more quickly with satisfied results.
5.1.2 Greymatter or greymatter mask
In the measurement step, we use the greymatter mask to calculate the area with the different AAL mask. However, in our first lab, we use the brain area calculated with two AAL masks. Then we think about this issue and try both greymatters and greymatter masks. Finally, we find the volume result is the same. Therefore, we can use greymatter masks directly to calculate with different AAL masks. 
However, the greymatter is not equal to the greymatter mask, this is because the mask only has position information.
5.1.3 Volume or voxel
In the measurement step, we need to save the area information of different cases and AAL altes. Here we face a choice of collecting volume values or voxel values. We choose voxel values because different patients may have different brain sizes, which may lead to the large difference of different brain areas. When we use voxel, we mainly focus on the image size, which can receive accurate results.

5.2 Future improvement
During the registration process, we find that the calculation speed is quite slow, maybe in the future we can use GPU to help the calculation process FSL to increase the speed.

5.3 Conclusion
In conclusion, we finish this project through mainly 5 steps: skull stripping, tissue segmentation, registration, measurement and SVM. After this project, we review the knowledge and programming skills that we learned from Lab1 and Lab2. In addition, we learn how to use shell commands in the Unix system, which may help us a lot in the future. This is because we probably face shell operations when we work in the company in the future, which means this project1 really helps us a lot not only in the knowledge stage, but also some practical skills.  
