# CS5551 - Assignment # 4 - Due Date: 03/14/2018
## Login and Registration Page, Home Page, Testing, Plugin, Performance, Deployment and User Interface
## @Authors: Tariq, Zeenat && Shah, Sayed Khushal
URL:[Source Code](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/tree/master/Lab%204/Source)
### Objectives <br />
 The main objectives for Lab Assignment 4 are: <br>
1. To create login page for existing user and registration page for new user. <br>
2. The page should be mashup of at least two web services. Deploy the application to your android device/ionic Lab <br>
3. Write at least 3 unit cases related to your application. <br>
4. Use at least one Cordova plugin related to your project. <br>
5. Use YSlow to analyze the performance of all your pages. <br>
6. Application should have good UI/UX. <br>
### Features <br>
Ionic, Firebase, Barcode Scanner, Cordova, YSlow <br>
### Steps <br />
1. To create login page and register pages using firebase authentication. The below image shows the Home screen of our app in which we have option to login to the application using email and password. For new user registration option is available with user name and password.<br><br>
![Login/Register](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/1-%20Login.png)<br><br>
The success login activity takes us to a landing page where we have two options to select between uploading an image to firebase storage and scanning the bar code of the product to get the information. UI/UX design was made for barcode Scanner, firebase login and firebase uploads as shown in the image below and the application was deployed to local machine and android device: <br><br>
![Select API](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/2-%20Select%20API.png)<br><br>
![Upload Image](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/3%20-%20Upload%20Image.png)<br><br>
![Scan bar code](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/4%20-%20Scan%20Bar%20Code.png)<br><br>
![Barcode Result](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/5%20-%20Barcode%20Result.png)<br><br>
![Barcode Opened](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/6%20-%20Barcode%20Opened.png)<br><br>
![BarCode Scanning](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/7%20-%20BarCode%20Scanning.png)<br><br>
The application was loaded in local server and was analyzed using YSlow google Chrome Plugin. The images below show the grade components and the status of the loaded application. <br> <br>
![Web browser app display](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/8%20-%20Lab%20API%20Display.jpg)<br><br>
![YSlowGrade](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/9%20-%20YTool_check_Grade.jpg)<br><br>
![YSlow Component](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/10%20-%20Ytool_Components.jpg)<br><br>
![YSlowstatistics](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/11%20-%20Ytool_Stats.jpg)<br><br>
#### Unit Testing <br>
Te below image shows the Unit testing for the project above. <br>
![Unit testing](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%204/Documentation/12%20-%203%20Unit%20Testing.jpg)<br><br>
### Configuration<br>
Ionic projected was created and configured. Firebase API was created for storage purpose. 
### Limitation
A Barcode Scanner API key is required to scan successfully and Firebase account is required for storage. <br>
### Reference
https://console.firebase.google.com