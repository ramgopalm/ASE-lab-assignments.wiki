### Name: Sri Sai Narayana Ram Gopal Mangena

### UMKC ID: 16230843

### Class ID: 29

**Lab Assignment 8**

### Question 1:

Implement a web server proxy (related to your own project) to integrate data from at least two Rest services.

--> Implemented the following REST services.

1)Conversion of USD to INR 

2)Conversion of USD to EUR 

3)Conversion of USD to KWD

Application takes the currency in USD and by clicking on convert button, given usd will be converted to INR,EUR and KWD.

* Following is the main page of the application.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/Home_page.png)

* We need to enable the chrome plugin "Access-Control-Expose-Headers" for this application to run.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/Enabling.png)

* Given USD input for conversion is 100.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/Home_page_Witn_input.png)

* After clicking on the convert button, usd amount will be converted to INR,EUR and KWD.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/Homw_page_With_results.png)

* Below screenshots is the result of extracted json data through java servlets.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/Extracted_json_data.png)

* Code to convert the given USD amount to EUR.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/usdtoeur_code.PNG)

* Code to convert the given USD amount to INR.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/usdtoinr_code.PNG)

* Code to convert the given USD amount to KWD.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/usdtokwd_code.PNG)

* Code for creating the JSON file through java code.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/JSON_extracting_code.PNG)

### Question 2:

Write at least two suitable Junit Test cases for the classes created.

* Failed Junit test case for USD to EUR conversion.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/failed_testcase_for_usdtoeur.png)

* Passed Junit test case for USD to EUR conversion.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/Passed_testcase_for_usdtoeur.png)

* Passed Junit test case for USD to INR conversion.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/passed_testcase_for_usdtoinr.png)

* Passed Junit test case for USD to KWD conversion.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab8/Documentation/passed_testcase_for_usdtokwd.png)