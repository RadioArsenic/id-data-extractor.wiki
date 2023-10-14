# SDK Installation and Set-Up

TODO: Condense and refine, currently multiple venv set-ups

## OG Venv Set-Up for Flask and OCR 

If on windows, follow [this link](https://codetoprosper.com/tesseract-ocr-for-windows/) on how to install tesseract-ocr.

Due to the dependencies used, ensure that the python version is 3.8 before proceeding.
First, begin by creating the venv and install the dependencies:

    python3 -m venv venv
    pip install -r requirements.txt 

Next, activate the virtual environment  
    
windows users:  

    venv\Scripts\activate

linux / mac:  

    source venv/bin/activate
   
Once you are in the newly created virtual environment, install flask as follows:
    
    pip install flask

To run the flask app use:

    flask run --debug --cert=cert.pem --key=key.pem

And finally to deactivate use:

    deactivate

## Venv Set-up for LexNLP
If on windows, run WSL
Have python 3.8 downloaded
Create and run the venv:

    virtualenv -p /usr/bin/python3.8 venv		
    source venv/bin/activate

### Install lexNLP and test if it worked:

    pip install lexnlp
    python3.8

The following should return [datetime.date(2020, 3, 15)]

    import lexnlp.extract.en.dates as dates
    text = "This agreement shall terminate on the 15th day of March, 2020."
    print(list(dates.get_dates(text)))

### Common Errors and Solutions

Resource punkt not found. 
Run:

    import nltk
    nltk.download('punkt')
    nltk.download('averaged_perceptron_tagger')

Trying to unpickle estimator SelectKBest from version 0.23.1 when using version 0.24.0
Run:

    pip install --user -U scikit-learn==0.23.1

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

### Install requirements

    sudo apt install tesseract-ocr
    pip install -r requirements.txt

# Test Flutter App Installation and Set-Up 

1. Follow [these steps](https://docs.flutter.dev/get-started/install) to download the FlutterSDK and set up your environment

2. run android studio, go to sdk manager under tools. (check that you have one of more recent versions android used)
next under sdk tools make sure the :
Android SDK Command-line tools
Android Emulator is ticked
(if on an AMD platform make sure the option for hypervisor Driver for AMD...  is ticked.)
turning on the intel emulator accelerator will increase the speed of processing - for intel computers (have to turn on virtualization : shld be on by default in the bios system)

3. create an android emulator : open device manager ,
click on create device , and select a phone.
after clicking next choose the latest api (in the case where these apis dont work for you, try the apis under "other images")

android studio is only just for the emulator (would be working the development on vs code, but you can work with android studio)

4. on vs code get the flutter extension (made by dart code)
install the dart extension as well (probably downloaded automatically with flutter)

5. run flutter new project after ctrl shift P
name it what you desire to call it and it would create a default application for you. (in which i have already created so skip this one)

6. at the bottom right, click on a device (choose the device emulator created previously)
once we have an android emulator running (nice!) we can finally run our flutter app in the emulator

7. press lightning sign (hotreload) for a live changes