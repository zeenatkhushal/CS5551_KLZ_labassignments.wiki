# CS5551 - Lab Assignment # 6 - Due Date: 04/11/2018
# Deployment to Heroku
## @Authors: Tariq, Zeenat && Shah, Sayed Khushal
URL: [Source Code](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/tree/master/Lab%206/Source)
### Objectives <br />
 The main objectives for Lab 6 are: <br>
1. To deploy the part or whole project to any cloud platform available. <br>
2. Write a wiki on the deployment and project<br>
3. Attach pictures of running application<br>
4. Report unit testing for the project
### Features <br>
NodeJS, Heroku, Git, HerokuCLI, HTML, PHP<br>
### Steps <br />
1. The deployment is related to Clarifai and Speech API changing the color of the webpage back ground.<br>
2. The application was developed and deployed to the Heroku as the cloud platform. The deployment was successfully done without any errors. The below screen shot shows the application which was deployed to heroku platform after a link was created on the name zeenatkhushal1 <br><br>
![Heroku Deployment](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%206/Documentation/deploy_success.jpg)
<br><br>
3. After deployment the website has first page of php which directed to the home page of the main website where we get option of going to the image recognition part or Change Color part of the website. <br>
4. When selected for Clarifai it goes to the Clarifai part. The Image recognition is done through the clarifai API. We can do Image recognition through providing the link to an image or uploading the local image. After proving the image through any of the option above the Image recognition is performed and all related features are extracted an shown in the web site. The web page is also capable of uploading the specified image to Clarifai admin where the image is trained and used can be used for furture use. The screenshot below show the code of the clarifai and the web page displaying all features extracted from the image. <br><br>
![Code](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%206/Documentation/clarifai_code.jpg)
<br><br>
![Web](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%206/Documentation/clarifai_furniture.jpg)
<br><br>
5. The second part of the website is to change the color of the web page using voice command. For this purpose a simple web page was designed where we have inherited the feature of google voice detection. To make it work successfully we have to click on web page any where and say the name of the color and it changes the color successfully. The screenshot below shows the code and the web page interface for choosing red color for the web page. <br><br>
![Code](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%206/Documentation/colorchange_code.jpg)
<br><br>
![Web Page](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%206/Documentation/colorchange_display.jpg)
<br><br> 
### Unit Testing <br>
1. For the above website the unit testing was also performed in both the instances. The clarifai part has the restriction to get JPG images only, if the image that is intended to be gone thrugh image recognition is not JPG it will raise a validation error. The screen shot below shows how the error message has been displayed while an image will tff format was uploaded. <br><br>
![Upload image fail](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%206/Documentation/test_fail_image.png)
 <br><br>
2. The speech recognition changing color of the web page background was also tested. The color which we did not put in the colors dictionary was tested such as sky blue. Sky blue color is not in dictioonary so when this color is been spoken out to the web page the color will not change and will remain the same color where the web page was. The screenshot below shows the color change command was taken but color was not changed. <br><br>
![Color Change Fail](https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/blob/master/Lab%206/Documentation/skyblue_test_fail.jpg)
<br><br> 
### Configuration<br>
Heroku Login was created, Specific command related to deployment were performed, Webstorm was configured for Git to use heroku <br>
### Reference
www.heroku.com/documentation <br>
www.clarifai.com/documentation <br>
www.google.com/speechAPI <br>
