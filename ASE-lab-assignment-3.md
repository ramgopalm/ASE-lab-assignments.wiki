1. Create Login to your application using Social login by using any of the OAuth 2.0
Service from Social Networking Service Providers like (Facebook, Google, LinkedIn,
Yahoo, Twitter, Instagram, etc.)
2. Create a Mashup application using at least Two Web Services (refer to the web services
from the following link). One of them should be from the list of knowledge services.
3. Application should have good UI/UX. Design a good UI using a wireframe tool.
4. Code validation using JSLint

I have used oauth authorisations of facebook and google. For mashups, I have used Clarifai knowledge service and Google text-to-speech API.Following steps describe the flow of the assignment tasks.

This the index page for the assignment.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Login_Page.png)

Javascript code included to give the login validation errors. Both the username and password should be given for user login. If any of the field is missing then alert will popup.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Login_Validation_error.png)

Login with user credentials.(Username:Ramgopal, password:Ramgopal)

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Login_with_user_credentials.png)

Following is the home page after logging.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Redirected_to_home_page_after_user_login.png)

This site is also integrated with both facebook and google logins.By clicking on facebook login, user can be logged to website through oauth authorization of facebook.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Web_Login_with_facebook.png)

User has to enter facebook password.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Web_Login_with_facebook_password.png)

After logging through web login, user will be redirected to home page.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Redirected_to_home_page_after_Web_login.png)

Below is the home page. User should enter the url and press get tags button. As clarifai api is already integrated, tags related to the image will be retrieved.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Enter_image_url_and_press_get_tags_button.png)

For example, this is the input image

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Input_image.png)

Below screenshot describes the mashup of 2 web services clarifai and text to speech api. Clarifai returns tags for the image and google text to voice api uses the retrieved tags and converts to speech

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Result_of_2_mashups.png)

Following is the link for video that shows the exact output of mashup of 2 web services. Since audio can't be captured through screenshot, I have included video to demonstrate the mashup.

Link for the video demonstration of mashup --> https://www.dropbox.com/home/ASE_lab3?preview=Mashup+demonstration+video.mp4

Below is one more example of the mashup.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Result_of_input_scarlett%20johansson.png)

By clicking on sign out, user will be redirected to index page.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Clicking_on_Signout_redirect_to_home.png)

Below is the index page after clicking on singnout.

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/Signout_redirection_to_home_page.png)

Following are the wireframes of the site

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/wireframe_for_index_page.vsdx)

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/wireframe_for_home_page.vsdx)

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/wireframe_for_results_page.vsdx)

Validated the javascript code through JSLint

![](https://github.com/ramgopalm/ASE-lab-assignments/blob/master/Lab3/Documentation/JSLint_code_validation.png)