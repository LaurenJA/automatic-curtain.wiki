## Overview 
The user interface is a web page. The code is in django.

## Function 

The design of the interface includes three web pages basically. The homepage, the page of the automode and the page of the manual mode. 

The graph below shows the home page of the interface:

![home_page](https://github.com/LaurenJA/automatic-curtain/blob/develop/image/homepage.jpg?raw=true)

The image below is the Auto mode:

![Automode](https://github.com/LaurenJA/automatic-curtain/blob/develop/image/Automode.jpg?raw=true)

Then the Manual mode is as shown below:

![Manualmode](https://github.com/LaurenJA/automatic-curtain/blob/develop/image/Manualmode.jpg?raw=true)


## Workflow
The homepage is shown at the first time that the user access this system, the two control mode (Auto and Manual) can be selected in this term. After that, the page will be transfered to the page of the currently mode, if the user access the home page again.

Each mode can be changed to each other by the link as it is shown in the picture above.

In Auto mode, the curtain is controlled automaticlly. 

In the Manual mode, the curtain can be controlled by the open button and close button, the stop button allows the user to stop the curtain in the middle of the open or close period.  The curtain can also be controlled by setting time, and it can be deleted by the delete button. The details of the Manual mode need to be reset every time the control mode changed.