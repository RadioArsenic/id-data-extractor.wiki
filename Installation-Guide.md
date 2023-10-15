# Installation and Set-Up

## Flutter App
We have provided a flutter app that you can use for testing purposes if you wish, however you are welcome to use your own. If you are unfamiliar with flutter then:

1. Follow [these steps](https://docs.flutter.dev/get-started/install) to download the FlutterSDK and set up your environment.

2. The [Test drive](https://docs.flutter.dev/get-started/test-drive) section of the flutter guide will teach you how to create and run a flutter app. As we have already created a flutter app for testing purposes, you can skip the part about creating a new one.
   
## Venv Set-Up for Flask and OCR 
### Prerequisites:
- If on windows, follow [this link](https://codetoprosper.com/tesseract-ocr-for-windows/) on how to install tesseract-ocr.
- If on windows, run WSL
- Have python 3.8 downloaded

### Steps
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

And finally to deactivate:

    deactivate

### Common Errors and Solutions

#### WSL Terminal Error: qt.qpa.xcb: could not connect to display

- Download and install [Xserver](https://sourceforge.net/projects/vcxsrv/)
- After downloading, get a running instance of it by double clicking its executable.
- Click 'next' 3 times, to reach a section with "disable access control" then tick that box
- After that click 'next' until finished. 
- When prompted with the permissions for using this executable, tick the choice for using in private network as well when prompted for the security.
then run:

```
export DISPLAY=$(echo $(grep nameserver /etc/resolv.conf | sed 's/nameserver //'):0.0)
```

## Set-Up for https:
Please note that we emulated the use of https by using self-signed certificates but in moving towards production you should obtain a CA certified ssl certificate to ensure the security of the user's data. Please do not use self-signed certificates during production as they were only used to emulate real certificates.

To run the flask server:

    flask run --cert=cert.pem --key=key.pem

To close:

    ctrl + c 

To exit the virtual environment:

    deactivate

For more information on using a real ssl certificate, [click here](https://blog.miguelgrinberg.com/post/running-your-flask-application-over-https)