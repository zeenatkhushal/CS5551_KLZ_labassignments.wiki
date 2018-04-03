# CS5551 - Assignment # 4 - Due Date: 04/02/2018
## Login Page, Data should be saved to MongoDb,  Home Page Should Have CURD, Donate Using Paypal and Good User Interface
## @Authors: Tariq, Zeenat && Shah, Sayed Khushal
URL:[Source Code](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/tree/master/Lab%205/Source)
### Objectives <br />
 The main objectives for Lab Assignment 4 are: <br>
1. To create login page for existing user. <br>
2. Create MongoDb collections to store user / web service details using CRUD operations. <br>
3. Home Page should have REST services using CRUD operations for Creation, Updation, deletion and reading <br>
4. Usage of a node module such as Donate using Paypal <br>
5. The application should have a good user Interface <br>
### Features <br>
Paypal, NodeJs, HTML, Youtube API <br>
### Steps <br />
1. This is a nodejs project so in the first step we have to start node server, because some of the web services will not work if the node server is not started. The below image show the screenshot for the node server to start successfully <br><br>
![Node Server Start](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%205/Documentation/1.%20Start_NodeServer.jpg) <br><br>

2. After starting nodejs server the very first page named "login.html" consists of the login details which upon validation login and redirects to Home.html page. The below image is the screenshot for Login page, Home page and their codes. <br><br>
![Login Page](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%205/Documentation/2.%20Login_Page.jpg) <br><br>
![Login Page Code](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%205/Documentation/2.1%20Login_code.jpg) <br><br>


3. The home page consists of a web service know as YouTube search API a product of Google. Due to this API the web page is able to search for a video listed on youtube and videos are listed for at least 10 videos per page. The web page is also able to save the youtube videos listed to MongoDb database collection, we are also able delete that video from MongoDb collections. The below image is the screenshot for home page which displays youtube searching and the code, how the images are added to MongoDb, how they deleted. <br><br>
![Home Page](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%205/Documentation/3.%20Youtube_Search.jpg) <br><br>
![Home Page Code](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%205/Documentation/3.1%20Home_Code.jpg)<br><br>
![Save Video](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%205/Documentation/3.3%20Save_video_collection.jpg) <br><br>
![Saved Video to MongoDb](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%205/Documentation/3.5%20Saved_collection.jpg) <br><br>
![Delete Video](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%205/Documentation/3.3.3%20Delete_video_collection.jpg) <br><br>
![Deleted Video from MongoDb](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%205/Documentation/3.4%20Deleted_Video_from_collection.jpg)<br><br>
4. Node Module for Paypal is added to the webpage in which the web page is able to have a button named as "Donate" at the right corner of the web page and by pressing we are redirected to Paypal official page from where the users are able to donate for a the amount of their own choice to the company. <br><br>
![Paypal Donation](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%205/Documentation/3.2%20donate_option.jpg) <br><br>
5. We designed a good user interface for the website users, so it should be easy for them to navigate through the website to watch youtube videos, add those videos to their profile and delete them also they are able to donate some money to us if they want. <br><br>
### Unit Testing <br>
The unit testing was also performed for the website. The case only fails in one case if NodeJS server is not started and youtube search is performed. In that case Youtube API returns results but the users are unable to store and delete the videos from MongoDB database. <br><br>
### Configuration<br>
MongoDb collections & user was created. Paypal Intergration was performed, Google Youtube API was configured. <br><br>
### Limitation
NodeJs, Java Script, HTML, Paypal Module Code. <br>
### Reference
http://paypal.com <br>
http://mlab.com
