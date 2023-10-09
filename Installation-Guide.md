# Set-Up and Use Guide

## Initial Set-Up 
- how to install and use the sdk with their app
- Emulating how their app could be:
flutter app: 
Download flutter sdk and set up flutter.
Transfer flutter_application folder to desired folder location. Run the main.dart file in android emulator.     (toberemoved : i probably have to test this as well, but im just imagining the whole flutter_application)

Python SDK: (on linux / wsl)
After downloading our files, we can start the flask server setup. This requires you to have python installed.
Open up a terminal in the desired folder, and run python3 -m venv venv
This creates a virtual environment for our setup, enter into the virtual environment with:
 - source venv/bin/activate 
once in the virtual environment, download the dependencies from the requirements.txt
 - pip install -r requirements.txt
Now we should be able to run the flask server
 - flask run
To close, run ctrl + c. To exit the virtual environment, run deactivate.

## Further Tutorials
- any other specific tutorials (how to use certain functions/features)

## Use Case Examples
- unsure if necessary. examples of real-world use of project. 