# Lab Assignment-6

Name: Sri Sai Narayana Ram Gopal Mangena

Student ID: 16230843

Class ID: 29

### Assignment: 
Create a signup page with Basic details like First name, Last name, Image, Address etc.
Image should be populated by using Camera or Gallery.
Address should be populated using Location Manager.
After Signup, show an Activity named “Home” which has a Map with Custom Marker (Use
the image from Signup form) at current location.

### Objective : 
The main objective of this assignment is to create an android application. This application contains login page,registration page and google maps page. Login page with regular login and by clicking on "SignUp" button, application will be redirected to registration page. Registration will accept an image from gallery and image from camera. It also populates the address of the user based on location.After registering account, application will be redirected to google maps where the user's location will be displayed along with the selected image in registration page.

Following screenshots will explain the flow of the application.

* Following is the login page of the application.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Login_Page.png)

* Login page throws an error, if both the username and password fields are empty.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Error_without_credentials.png)

* Login page throws an error if either of username or password are wrong. 

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Error_with_credentials.png)

* Username = "Ramgopal" and password = "Ramgopal". By entering the given credentials and clicking on login button, application will be redirected to  maps page.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/login_page_with_credentials.png)

* By clicking on the "sign up" button then the application will be redirected to registration page. Following is the registration page of the application. 

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Registration_Page.png)

* Registration with user details. 

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Registration_Page_with_details.png)

* By clicking on image icon on top right corner, user can select an image from gallery or can click a picture using camera.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Reg_page_onclick_image.png)

* By clicking on gallery, application will prompt for options.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Reg_page_onclick_image_2.png)

*  Selection of image from gallery.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Image_from_gallery.png)

* Registration page with selected image from gallery.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Reg_populated_image.png)

* By clicking on "Get My Address" button, application will automatically fill the address field on registration page.By using the geolocation of the user, application will extract city,state, country and postal code of the user. 

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Registration_page_with_populated.png)

*  By clicking on "Create Account" button, application will be redirected to google maps page. On the location of the user, selected image will be displayed.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Map_page_With_image.png)

* Following images displays the map by zooming in.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Map_page_with_image_zoomin.png)

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab6/Documentation/Map_page_with_image_further_zoomin.png)

### References: 

https://developers.google.com/maps/

https://github.com/googlesamples/android-play-location/tree/master/LocationAddress

http://stackoverflow.com/

http://www.tutorialspoint.com/android/android_camera.htm

Class tutorial on Gooogle Maps Application