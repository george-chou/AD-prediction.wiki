## Skull Stripping

In this step, we use the “bet” function to extract the brain image from the whole head. The added code is as follow:

```
data_root=$root_path'/Data/'
package_DIR=$root_path'/Packages/'

output_path=$root_path'/Output/'
train_output_path=$root_path'/Output/train/'
test_output_path=$root_path'/Output/test/'

cd $data_root'train/'
subIDs=`ls`

for subID in $subIDs 
do
	echo "Processing training image "$subID
	fileext='.nii.gz'
	file=$subID
	basename $file $fileext #does not remove suffix, behave like print
	filename="${file%%.*}" #suffix removed
	#skull stripping
	#TODO
	bet $filename $(dirname "$PWD")"/train_brain/"$filename"_brain"$fileext
done

#---- processing test images
cd $data_root'test/'
subIDs=`ls`

for subID in $subIDs 
do
	echo "Processing test image "$subID
 	fileext='.nii.gz'
     	file=$subID
     	basename $file $fileext
     	filename="${file%%.*}"
	#skull stripping
	#TODO
	bet $filename $(dirname "$PWD")"/test_brain/"$filename"_brain"$fileext
done
```

After this extraction process, we can receive the brain image. However, some results are not satisfying, which shows as below:

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233103048-c6858ffb-caf5-46ac-b8e5-7868ee0d3c1b.png"/><br>
<b>Figure 3: Initial extracted brain and head</b>
</div>

This extraction result is not satisfied enough; this is because of the incorrect setting of the centre position of the brain. Therefore, we need to figure this issue out, and we tried two different strategies: 

1. Set the central position manually. We can use Fsleyes to acquire the central position of the brain and regenerate the incorrect cases;
2. Use another shell file to align the raw MRI images to its common space.

We tried these two methods together and made the skull stripping results more accurate, which shows as follow:

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233103164-74f08d68-e67b-4087-b29e-c0ff2ce3e27d.png"/><br>
<b>Figure 4: Contrast of initial result (green) and improved result (red)</b>
</div>

Besides, we run a similar code to finish the skull stripping process of testing data. Then we use the shell file mentioned improving the stripping results. Overall, we finish the first step of skull stripping.

## Tissue Segmentation

In this step, we use the “fast” function to generate the segmentation area of grey matter. Then we use the “mv” function to rename the grey matter segmentation results and use the “rm” function to delete the useless file. The whole changed code shows as below:

```
data_root=$root_path'/Data/'
package_DIR=$root_path'/Packages/'

output_path=$root_path'/Output/'
train_output_path=$root_path'/Output/train/'
test_output_path=$root_path'/Output/test/'

cd $data_root'train_brain'
subIDs=`ls`

for subID in $subIDs 
do
	echo "Processing training image "$subID
     	fileext='.nii.gz'
     	file=$subID
    	basename $file $fileext
     	filename="${file%%.*}"

     	#tissue segmentation
     	base=$train_output_path$filename
     	#TODO
     	fast -S 1 -n 3 -t 1 -g -v -o $filename $filename$fileext
	mv $filename"_seg_1"$fileext ${filename%%%%%%/*}"_greymatter_mask"$fileext
	rm $filename"_pve*"
	fslmaths $filename$fileext -mul ${filename%%%%%%/*}"_greymatter_mask"$fileext $filename"_greymatter"$fileext
     	done


#---- processing test images
cd $data_root'test_brain'
subIDs=`ls`

for subID in $subIDs 
do
echo "Processing test image "$subID

     	fileext='.nii.gz'
     	file=$subID
     	basename $file $fileext
     	filename=$file
     	filename="${file%%.*}"

     	#tissue segmentation
     	base=$test_output_path$filename
     	#TODO
     	fast -S 1 -n 3 -t 1 -g -v -o $filename $filename$fileext
	mv $filename"_seg_1"$fileext ${filename%%%%%%/*}"_greymatter_mask"$fileext
	rm $filename"_pve*"
	fslmaths $filename$fileext -mul ${filename%%%%%%/*}"_greymatter_mask"$fileext $filename"_greymatter"$fileext
done
```

Then we use Fsleyes to see the segmentation result, which shows as follow:

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233103286-f633a43d-69c8-4ecc-b1db-d4f8e134bb01.png"/><br>
<b>Figure 5: Segmented Grey matter (yellow)</b>
</div>

Also, we run a similar code to finish the grey matter segmentation process of testing data. Overall, we finished the second step of the grey matter segmentation.

## Registration

In this part, we separated the process of code into four steps, which shows as below:

```
data_root=$root_path'/Data/'
package_DIR=$root_path'/Packages/'

output_path=$root_path'/Output/'
train_output_path=$root_path'/Output/train_brain/'
test_output_path=$root_path'/Output/test_brain/'
floImg=$package_DIR'MNI152_T1_1mm_brain.nii.gz'
aalImg=$package_DIR'aal.nii.gz'

cd $data_root'Test_brain/'
subIDs=`ls`

for subID in $subIDs 
do
	echo "Processing test image "$subID
     	refImg=$subID
     	fileext='.nii.gz'
	file=$subID
	basename $file $fileext
	filename="${file%%.*}"
		
	mniAff=$test_output_path$filename"MNI152_T1_native_affine"$fileext
	affTxt=$test_output_path$filename"_MNI2Native_affine.txt"
	mniWarp=$test_output_path$filename"_MNI152_T1_native_warp"$fileext
	warpCoe=$test_output_path$filename"_warpcoeff"$fileext
	trans_aal=$test_output_path$filename"_transformed_aal"$fileext
	
	#affine registration
     	echo "Register MNI template using affine transform"
	#TODO
	reg_aladin -ref $file -flo $floImg -res $mniAff -aff $affTxt
	
	#deformable registration
     	echo "Register MNI template using deformable transform"
	#TODO
	reg_f3d -ref $file -flo $floImg -aff $affTxt -res $mniWarp -cpp $warpCoe

	#transform AAL atlas
    	#TODO
    	reg_resample -ref $file -flo $aalImg -res $trans_aal -trans $warpCoe -inter 0

	#remove files no longer needed
	#TODO
done

#---- process training images
cd $data_root'Train_brain/'
subIDs=`ls`

for subID in $subIDs 
do
	echo "Processing train image "$subID
     	refImg=$subID
     	fileext='.nii.gz'
	file=$subID
	basename $file $fileext
	filename="${file%%.*}"
	
	mniAff=$train_output_path$filename"MNI152_T1_native_affine"$fileext
	affTxt=$train_output_path$filename"_MNI2Native_affine.txt"
	mniWarp=$train_output_path$filename"_MNI152_T1_native_warp"$fileext
	warpCoe=$train_output_path$filename"_warpcoeff"$fileext
	trans_aal=$train_output_path$filename"_transformed_aal"$fileext
	
	#affine registration
     	echo "Register MNI template using affine transform"
	#TODO
	reg_aladin -ref $file -flo $floImg -res $mniAff -aff $affTxt
	
	#deformable registration
     	echo "Register MNI template using deformable transform"
	#TODO
	reg_f3d -ref $file -flo $floImg -aff $affTxt -res $mniWarp -cpp $warpCoe

	#transform AAL atlas
    	#TODO
    	reg_resample -ref $file -flo $aalImg -res $trans_aal -trans $warpCoe -inter 0

	#remove files no longer needed
	#TODO
done
```

We finished the following tasks:

1. We use reg_aladin function to conduct affine registration to match the MNI template;
2. Then we use the affine transformation matrix to conduct deformable registration to refine the alignment, which is finished by the reg_f3d function;
3. Then we bring the AAL atlas to the native space, by applying the transformation warpcoeff.nii.gz obtained through the above registration process, which is finished by the “reg_resample” function;
4. Finally, we delete the useless intermediate files.

After these four steps, we can receive the transformed AAL atlas overlaid on each case. Here is one example of the transformed AAL atlas in the first case, which shows as follow:

<div align=center>
<img width="605" src="https://user-images.githubusercontent.com/20459298/233103361-a0b26b11-79d3-475c-ac7a-64765a5508ab.png"/><br>
<b>Figure 6: Transformed AAL atlas example</b>
</div>

Besides, we do a quite similar operation to the test dataset. Overall, we received 50 transformed AAL atlas during this step.

## Measurement

In this step, we used the “fslstats” function to calculate the volume of the coincident area of the grey matter space and each transformed AAL mask. Then we use the “echo -n Value >> filename” function to save the calculated results (Value) to one CSV file in one row. Also, we use the “echo -e Value >> filename” to save the value to the next row. The main code shows as below:

```
data_root=$root_path'/Data/'
package_DIR=$root_path'/Packages/'

output_path=$root_path'/Output/'
train_output_path=$output_path'/train_means/'
test_output_path=$output_path'/test_means/'
train_grey_output_path=$output_path'/train_grey/'
test_grey_output_path=$output_path'/test_grey/'
floImg=$package_DIR'MNI152_T1_1mm_brain.nii.gz'
aalImg=$package_DIR'aal.nii.gz'

cd $data_root'train_brain/'
subIDs=`ls`

for subID in $subIDs 
do
	echo "Processing training image "$subID
     	fileext='.nii.gz'
     	file=$subID
     	basename $file $fileext
     	filename="${file%%.*}"
 
	aal=$filename"_transformed_aal"$fileext
	atlasIMG_DIR=$output_path'train_aal/' 
     	subGMMask=$train_grey_output_path$filename'_greymatter_mask'$fileext

     	echo " >>>> Create measurements for "$filename"  <<<<<<"
     	source ${root_path}/code/CreateSeedMask $atlasIMG_DIR $aal
	echo "i am done!"
     	seedMask_path=$atlasIMG_DIR'seedMasks/'
 	cd $seedMask_path
	mask_IMGs=`ls | wc -l`	
            
     	echo -n $filename >> ${train_output_path}"AAL_statistics_volumn_train.csv"
	for i in $(eval echo {1..$mask_IMGs});
	do
		#echo "i: "${i}
          	#Calculate volume and save it into csv file
          	#TODO
		arr=($(fslstats $subGMMask -k ${i}$fileext -V))
		echo "i: "${arr[0]}
 		echo -n ","${arr[0]} >> ${train_output_path}"AAL_statistics_volumn_train.csv"
     	done	
	#TODO
	echo -e "" >> ${train_output_path}"AAL_statistics_volumn_train.csv"

    	rm '-rf' $seedMask_path   
     	cd $data_root'train_brain/'
done

#----- processing testing images
cd $data_root'test_brain/'
subIDs=`ls`

for subID in $subIDs 
do
	echo "Processing testing image "$subID
     	fileext='.nii.gz'
     	file=$subID
     	basename $file $fileext
     	filename="${file%%.*}"
 
	aal=$filename"_transformed_aal"$fileext
	atlasIMG_DIR=$output_path'test_aal/' 
     	subGMMask=$test_grey_output_path$filename'_greymatter_mask'$fileext

     	echo " >>>> Create measurements for "$filename"  <<<<<<"
     	source ${root_path}/code/CreateSeedMask $atlasIMG_DIR $aal
	echo "i am done!"
     	seedMask_path=$atlasIMG_DIR'seedMasks/'
 	cd $seedMask_path
	mask_IMGs=`ls | wc -l`	
            
     	echo -n $filename >> ${test_output_path}"AAL_statistics_volumn_test.csv"
	for i in $(eval echo {1..$mask_IMGs});
	do
		#echo "i: "${i}
          	#Calculate volume and save it into csv file
          	#TODO
		arr=($(fslstats $subGMMask -k ${i}$fileext -V))
		echo "i: "${arr[0]}
 		echo -n ","${arr[0]} >> ${test_output_path}"AAL_statistics_volumn_test.csv"
     	done	
	#TODO
	echo -e "" >> ${test_output_path}"AAL_statistics_volumn_test.csv"

    	rm '-rf' $seedMask_path   
     	cd $data_root'test_brain/'
done
```

After this code, we can receive one CSV file. In this CSV file, each of 40 training datasets has one name value, 90 voxel value and one label value. Meanwhile, each of 10 testing datasets has one name value, 90 voxel value without label value. There are some parts of the CSV file shown as follow:

<div align=center>
<img width="80%" src="https://user-images.githubusercontent.com/20459298/233103429-3c7c976a-6e7c-42f6-af2b-2c676b5d7875.png"/><br>
<b>Figure 7: The output CSV file</b>
</div>

The exact name, voxel and label information shows in the appendix CSV file. It concludes the information of both training and testing datasets. Overall, we generated the required CSV file in this section, which is to finish the final SVM section.

## SVM

In this section, we use python to finish the whole task by dividing the whole process into several steps.

1. We import some necessary packages. Then we create one “norm” function to finish the voxel normalization process. The code of this step shows as below:

```
import os
from csv import reader
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn import svm
from sklearn.svm import LinearSVC

def norm(arr):
    x_max = max(arr)
    x_min = min(arr)
    for i in range(len(arr)):
        arr[i] = (arr[i] - x_min) / (x_max - x_min)
    return arr
```

2. Then we separate the 40 training datasets to 30 training datasets and 10 validation datasets because this validation process can let us know the performance of SVM. Then we load training datasets, validation datasets and test datasets one by one, which shows as follow:

```
# Load training data
with open("data/AAL_statistics_volumn_train.csv") as f:
    csv_data = reader(f, delimiter=',')
    raw_data = np.array(list(csv_data))

# Preprocess training data
x_train = []
y_train = []
data_count = len(raw_data)
tuple_len = len(raw_data[0])

for i in raw_data:
    temp = norm([int(j) for j in i[1:tuple_len - 2]])
    x_train.append(temp)
    if i[tuple_len - 1] == "yes":
        y_train.append(1)
    else:
        y_train.append(0)

# Load validation data
with open("data/AAL_statistics_volumn_val.csv") as f:
    csv_data = reader(f, delimiter=',')
    raw_data = np.array(list(csv_data))

# Preprocess validation data
x_validation = []
y_validation = []
data_count = len(raw_data)
tuple_len = len(raw_data[0])

for i in raw_data:
    temp = norm([int(j) for j in i[1:tuple_len - 2]])
    x_validation.append(temp)
    if i[tuple_len - 1] == "yes":
        y_validation.append(1)
    else:
        y_validation.append(0)

# Load test data
with open("data/AAL_statistics_volumn_test.csv") as f:
    csv_data = reader(f, delimiter=',')
    raw_data = np.array(list(csv_data))

# Preprocess test data
x_test = []
y_test = []
data_count = len(raw_data)
tuple_len = len(raw_data[0])

for i in raw_data:
    temp = norm([int(j) for j in i[1:tuple_len - 1]])
    x_test.append(temp)
```

3. After loading datasets, we use linear SVM to train it through training datasets first.  
Then we use the “predict” function to predict the test results (1 means the AD patient). Finally, we use the “score” function to test the predictability of SVM. The code shows as below:

```
clf = LinearSVC(loss="hinge", random_state=42).fit(x_train, y_train)
y_test = clf.predict(x_test)
print(y_test)

xt_train, xt_test, yt_train, yt_test = train_test_split(x_train, y_train, test_size=0.33, random_state=73)

#accuracy
clf = LinearSVC(loss="hinge", random_state=42).fit(xt_train, yt_train)
print(clf.score(xt_test, yt_test))
```
```
[0 0 1 0 1 0 1 1 1 1]
1.0
```

From these results, we can find that the 43rd, 45th, 47th, 48th, 49th and 50th people affect AD. Also, the score of our training SVM is 1.0, which is quite good.