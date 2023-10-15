# SDK Installation and Set-Up

TODO: Condense and refine, currently multiple venv set-ups

## OG Venv Set-Up for Flask and OCR 

Prerequisites:
- If on windows, follow [this link](https://codetoprosper.com/tesseract-ocr-for-windows/) on how to install tesseract-ocr.
- If on windows, run WSL
- Have python 3.8 downloaded

Firstly, begin by creating the venv:

    virtualenv -p /usr/bin/python3.8 venv

Next, activate the virtual environment  
    
windows users:  

    venv\Scripts\activate

linux / mac:  

    source venv/bin/activate
   
Once you are in the newly created virtual environment, install the dependencies as follows:

   sudo apt install tesseract-ocr
   pip install -r requirements.txt  
   pip install flask

To run the flask app use:

    flask run --debug --cert=cert.pem --key=key.pem

And finally to deactivate use:

    deactivate

### Common Errors and Solutions

[wsl terminal error: ](qt.qpa.xcb: could not connect to display)
download and install Xserver - https://sourceforge.net/projects/vcxsrv/ 
- After downloading, get a running instance of it by double clicking its executable.
- Click 'next' 3 times, to reach a section with "disable access contol" tick that box
- After that click 'next' until finish. 
- When prompted with the permissions for using this executable, tick the choice for using in private network as well when prompted for the security.
then run:

```
export DISPLAY=$(echo $(grep nameserver /etc/resolv.conf | sed 's/nameserver //'):0.0)
```

# Test Flutter App Installation and Set-Up 

1. Follow [these steps](https://docs.flutter.dev/get-started/install) to download the FlutterSDK and set up your environment.

2. The [Test drive](https://docs.flutter.dev/get-started/test-drive) section of the flutter guide will teach you how to create and run a flutter app. As we have already created a flutter app for testing purposes, you can skip the part about creating a new one.