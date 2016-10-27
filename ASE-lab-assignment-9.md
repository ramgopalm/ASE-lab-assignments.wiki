<body>
<h3 align="center"><b>ASE Lab Assignment 9</b></h3>
<hr\>
<b>Class Id:</b> 29 <br>
<b>Student Id:</b> 16230843 <br>
<b>Student Name:</b> Sri Sai Narayana Ram Gopal Mangena<br>

<hr\>

<h3><b>Objective:</b></h3>
<p>Main aim of this application is to create a private REST service that is Mashup of two public REST services using node.js express framework.<br>
The API's used in this application are <b>Clarifai API</b> and <b>Text to Speech API</b></p>

<h3><b>API's used:</b></h3>
<p><b>Clarifai API:</b> It takes an image or video as an input and it returns the tags related to the respective image or video</p>
<p><b>Test to Speech API:</b> It takes text as input and it returns voice form of that text.</p>

<h3><b>Tools and languages used:</b></h3>
<p>* HTML,CSS,Javascript, Angular JS, Node JS.</p>
<p>* WebStorm</p>

<h3><b>Application:</b></h3>
<p>This application takes an image url as an input and it returns tags related to that image and those tags will be converted to speech.Following screenshots explains the flow of the application.</p>

<p>* In the server.js, server is created using http.createserver and it will wait for requests.</p>

<p align="center"><b>Server connection started using server.js</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/Running_Server.png)

<p>* By using client.js, home.html will be called.</p>

<p align="center"><b>home.html started using client.js</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/home.html%20on%20server.png)

<p>* Home page of the application will run on <a href="http://127.0.0.1:8081/home.html">http://127.0.0.1:8081/home.html</a></p>
<p align="center"><b>Home page</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/home%20page.png)

<p align="center"><b>Input 1: Barack Obama image as input for application</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/input1_obama.png)

<p align="center"><b>Providing input image url in the text field.</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/passing%20input1.png)

<p>* After giving the image url, press 'get tags' button.Then the application will return the tags related to the given input image.</p>
<p align="center"><b>Tags related to the image.</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/Results%20displayed%20on%20home%20page.png)

<p>* Below screenshot refers to the code for the conversion of Text to Speech.</p>
<p align="center"><b>Code for the conversion of Text to Speech</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/Text_to_speech_code.png)
<p>* This application also converts the generated tags to speech by using text to speech api. Since speech can't be displayed through screenshots, i have included the following video that demonstrates the flow of the application by taking Barack obama image as input.</p>
Link for the video: [Video of the application with Barack obama image as input](https://www.dropbox.com/home/ASE_lab9?preview=Image+Tags+and+Text+to+Speech+-+Google+Chrome+-+input1.mp4)

<p>* We can extract the json data separately by giving a specific image as input.</p>
<p align="center"><b>Input for JSON data extraction</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/input_image.jpg)
<p align="center"><b>JSON data extracted by running server</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/Retrieved_tags_on_browser.png)
<p align="center"><b>JSON data extracted by running server</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/Tags_retrieved.png)

<p align="center"><b>Input 2:Sachin Tendulkar image as input for application</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/Input%202%20sachin.png)

<p align="center"><b>Providing input image url in the text field.</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/passing%20input2%20to%20home%20page%20for%20input%201.png)

<p>* After giving the image url, press 'get tags' button.Then the application will return the tags related to the given input image.</p>
<p align="center"><b>Tags related to the image.</b></p>
![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab9/Documentation/Results%20displayed%20on%20home%20page%20for%20input%202.png)

<p>* Video that demonstrates the flow of the application by taking Sachin Tendulkar image as input.</p>
Link for the video: [Video of the application with Sachin Tendulkar image as input](https://www.dropbox.com/home/ASE_lab9?preview=Image+Tags+and+Text+to+Speech+-+Google+Chrome-input2.mp4)

</body>