# CS5551 - Assignment # 3 - Due Date : 02/28/2018
## Login Activity, Home Activity, Storage, Features and User Interface
## @Authors: Tariq, Zeenat && Shah, Sayed Khushal
URL: [Source Code](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/tree/master/Lab%203/Source)
### Objectives <br />
 The main objectives for Lab Assignment 3 are: <br>
1. To create sign up and login activities to application. Successful login must take the user to the application main activity. <br>
2. Use any Machine Learning API of your choice in application. <br>
3. For storage, use any of Firebase cloud services like Real-time storage etc. <br>
4. Use any of the smart phone hardware features like Sensors/Camera/Media/Connectivity/Maps etc. <br>
5. Design UI with good UI practices and transitions from one activity to other. <br>
### Features <br>
Facebook API, Twitter API, Google API, Tensor flow, Firebase Cloud storage, Google Maps, Nexus 7 <br>
### Steps <br />
1. To create sign up and login activities to applications, social media authenticated API keys and secret keys were generated and used in the android app to sign up and log in. The below image shows the Home screen of our app in which we have different options to login to the application<br><br>
![Home Screen](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%203/Documentation/Home%20page.png)
 <br><br>
The Login details were enabled with Facebook 0Auth 2.0 and google. The below image shows the login page with facebook and google. The success login activity takes us to Google Map. <br><br>
![Facebook Login](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%203/Documentation/Facebook%20login.png)<br><br>
![Google Sign in](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%203/Documentation/Google%20Sign%20in.png)<br><br><br>

2. A machine learning tensor flow method is used in which we created a simple model and saved it to computational graph as a serialized GraphDef file and the values generated were saved in a file which were then analyzed in the android application to show the x and y coordinates in the graph. <br><br>
The below image shows the output values generated from tensor flow.<br><br>
![Tensor flow 1](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%203/Documentation/Tensor%20Flow%20Mob.png)<br><br>
![Tensor Flow 2](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%203/Documentation/Tensor%20flow%202.png)<br><br>
3. For storage, fire base google API was used in which we can upload images from android device to fire base cloud storage service. The below images shows the storage in firebase. <br><br>
![Cloud Storage](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%203/Documentation/Upload%20image%20to%20firebase.png)<br><br>

![Image Uploaded Successfully](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%203/Documentation/Image_upload_Success.png) <br><br>
![Code Snippet Image Upload](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%203/Documentation/Cloud_Storage_Image_Upload.png)
<br><br>

4. Google Maps pointing to current location was used as Smart phone hardware feature. Below is the image for Google Map <br><br>
![Maps](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%203/Documentation/Google_Maps.png)
 br><br>
5. For each activity mentioned above, UI design was made for transitions from one activity to another. 
### Configuration<br>
A new API key was generated for facebook, google and twitter. Android Studio was used for deploying and Nexus 7 for testing application. 
### Limitation
An API key is required to execute successfully. <br>
### Reference
https://umkc.app.box.com/s/hx1pzrdl54ze0u19b6og6vjefjoxh6oz