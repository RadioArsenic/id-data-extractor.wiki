# Set-Up and Use Guide

## Initial Set-Up 

Emulating how their app could be:
Using the flutter app we created: 
Download flutter sdk and set up flutter.
Transfer flutter_application folder to desired folder location. Run the main.dart file in android emulator.     

Python SDK: (on linux / wsl)
After downloading our files, we can start the flask server setup. This requires you to have python version 3.8 installed.
Open up a terminal in the desired folder, and run python3 -m venv venv
This creates a virtual environment for our setup, enter into the virtual environment with:

    source venv/bin/activate 

once in the virtual environment, download the dependencies from the requirements.txt

    pip install -r requirements.txt

Setting up https:
we emulated the use of https by using self-signed certificates, in moving towards production, obtaining a CA certified ssl certificate will ensure the security of the client's transfer of sensitive data. (please ensure not to use self-signed certificates during production as they were used just toe emulate real certificates)
Now we should be able to run the flask server

   flask run --cert=cert.pem --key=key.pem

To close, run ctrl + c. 
To exit the virtual environment, run 

    deactivate



## Further Tutorials
- any other specific tutorials (how to use certain functions/features)

more information on using a real ssl certificate https://blog.miguelgrinberg.com/post/running-your-flask-application-over-https

in the case where this error message is reached from wsl:

qt.qpa.xcb: could not connect to display 
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "/mnt/c/GitHub/id-validation/venv/lib/python3.8/site-packages/cv2/qt/plugins" even though it was found.
This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.

try https://sourceforge.net/projects/vcxsrv/ , this is a terminal for wsl to use through ssh. This is because the error is due to the inability to display an image from wsl.
- After downloading, get a running instance of it by double clicking its executable.
- Click 'next' 3 times, to reach a section with "disable access contol" tick that box
- After that click 'next' until finish. 
- When prompted with the permissions for using this executable, tick the choice for using in private network as well when prompted for the security.
Finally run :
```
export DISPLAY=$(echo $(grep nameserver /etc/resolv.conf | sed 's/nameserver //'):0.0)
```
The error message should not be gone.



## Use Case Examples
- unsure if necessary. examples of real-world use of project. 