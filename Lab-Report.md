Write a spark program for the following Machine Learning Tasks.  
Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using Decision Tree Algorithm. Report the accuracy and confusion matrix obtained.
In the Wiki Page, include a brief description of your dataset and purpose behind image classification problem

For the lab tutorial sample, the accuracy I got is 0.16. The confusion matrix and the accuracy are shown in the below picture.
![](https://github.com/nancyynx88/lab4/blob/master/lab4a.JPG)

Description of Dataset:
Another dataset was applied to the program. The category of the new dataset are: "accordion", "airplanes", "anchor", "ant", "barrel", "bass", "beaver", "binocular", "bonsai".

Below is the source code of my program:

https://github.com/nancyynx88/lab4/blob/master/IPApp.scala

Analysis of the result:
Each category has 30-33 pictures for training purposes. And 33 for testing.
Since the training numbers are too little and so close to the testing image. The accuracy is not very high, it's only 0.196. The confusion matrix and the accuracy are shown in the below picture:
![](https://github.com/nancyynx88/lab4/blob/master/lab4d.JPG)

The purpose of the image classification:
In my opinion, it's for convenient of human being. In machine language, when you input a picture, you don't always need to put a label with it. Also, when you are processing a lot of images, it's hard for people to label them all. The computer can do the labeling work automatically and faster.
