Details on the files and functions within the src directory, including descriptions and input/output examples.

# Directories
- [/ocr](#ocr-directory)
- [/test_images](#test_images-directory)

# Files
- [app.py](#apppy)
- [ocr.py](#ocrpy)
- [detect_coordinate.py](#detect_coordinatepy)
- [test_ocr.py](#test_ocrpy)

# Functions
- [check_api_key()](#check_api_key)
- [formatted_state()](#formatted_state)
- [extract_data()](#extract_data)

- [crop_image_roi()](#crop_image_roi)
- [preprocessing()](#preprocessing)
- [display_image()](#display_image)
- [match_image()](#match_image)
- [extract_information()](#extract_information)
- [date_builder()](#date_builder)
- [month_conversion()](#month_conversion)
- [date_formatter()](#date_formatter)
- [validate_date()](#validate_date)
- [remove_file()](#remove_file)
- [clean_up_date()](#clean_up_date)


***

# `app.py`
Communicates with the flutter app through https requests, calling functions from `ocr.py` to extract and format the information.
 
### `allowed_file()`
The function `allowed_file()` checks whether the image being passed through the request is an image type that the ocr program can read.
#### Parameters:
`filename`: the name of the image file 
#### Returns:
1 if valid image type, or 0 if invalid image type

### `check_api_key()`:
The function `check_api_key()` looks at every request the flask server receives and checks whether an api key is present in the request. Authenticating each request for whether the api key is valid before the request gets processed.
#### Returns:
request is allowed if api key present, else returns JSON object with error message about api key.

### `formatted_state()`:
The function `formatted_state()` formats the state selected from the flutter app which the ocr program will then be able to intepret.
#### Returns:
String of state in formatted form.

### `/extractData`:
This api call makes a post request to the server, returns a JSON object with the extracted data of the image to the flutter app. In the headers of this request should contain the api key, a string for selected state as well as the content of the image in the body.

Possible error messages:
```
403: Missing or invalid API key
400: No File with appropriate key value for extraction
400: No image content in file of request
400: Improper image please retake
400: File type not allowed
```

Example of a successful return:
```
200
"success": "Information received successfully!",
"name": "John William Doe",
"address": "77 Sample Parade Perth WA 6000",
"expiry_date": "13-07-2026",
"date_of_birth": "26-04-1989"
```

***

# /ocr Directory

## `ocr.py`

### `crop_image_roi()`
The function `cropImageRoi` takes an image and a region of interest (ROI) as input, and returns the cropped image corresponding to the ROI.

#### Parameters:
`image`: The image parameter is the input image from which you want to crop a region of
interest (ROI)

`roi`: The "roi" parameter is a list or tuple containing the coordinates and dimensions of the region of interest (ROI) in the image.

#### Returns:
The cropped region of interest (ROI) from the input image.

### `preprocessing()`
The function takes an image as input and performs various preprocessing techniques on it to make it more readable by the OCR function.

#### Parameters:
`image`: The image that you want to preprocess

#### Returns:
The preprocessed image, which is stored in the variable "result".

### `display_image()`
The function `displayImage` takes an image as input and displays it in a window titled "Result Image".

#### Parameters:
`image`: The parameter "image" is the image that you want to display. It should be a valid image object that can be read by the OpenCV library

#### Returns:
void

### `match_image()`
The `matchImage` function takes in an image and a base image, performs feature matching using the ORB algorithm, selects the best matches, finds the homography matrix, and transforms the image to have the same structure as the base image.

#### Parameters:
`image`: The image parameter is the input image that you want to match with the baseImage. It should be a numpy array representing the image

`base_image`: The reference image that you want to match the input image with. It should be a numpy array representing an image

#### Returns:
The transformed image (img_final) which has been matched to the base image using feature matching and homography.

### `extract_information()`
The function `extract_information` takes an image path and location as input, loads the image, resizes it, matches it with a base image based on the location, extracts information from specific regions of interest (ROIs) in the image using OCR, and returns the extracted information as a dictionary.

#### Parameters:
`image_path`: The path to the image file that you want to extract information from. It should be a string representing the file path

`location`: A string that specifies the location or type of identification document.
    
#### Returns:
A dictionary containing extracted information from the image.

### `date_builder()`
The function `date_builder` is a helper function that formats a date into "dd-mm-yyyy".

#### Parameters:
`day`: The day parameter is the numerical representation of the day in the date. For example, if the date is January 15th, the day parameter would be 15

`month`: The month parameter is the numerical representation of the month in the date. For example, January would be represented by 1, February by 2, and so on

`year`: The year parameter is the numerical representation of the year. For example, if you want to format the date as "01-01-2022", the year parameter would be 2022

#### Returns:
A formatted date string in the format "dd-mm-yyyy".

### `month_conversion()`
The function `month_conversion` is a helper function that converts a month from letter format to number format.

#### Parameters:
`month`: The parameter "month" is a string representing a month in letter format

#### Returns:
The function `month_conversion` returns the corresponding number format of the given month abbreviation. If the given month is not found in the dictionary `month_dict`, it returns "00".

### `date_formatter()`
The `date_formatter` function takes a single date in various formats and transforms it into the dd-mm-yyyy format.

#### Parameters:
`text`: A string that represents a date in various formats

#### Returns:
The formatted date in the dd-mm-yyyy format.

### `validate_date()`
The function `validate_date` takes a date as input and checks if it is a valid date, returning the input date if valid or 0 if invalid.

#### Parameters:
`date`: A string representing a date in the format "dd-mm-yyyy"

#### Returns:
0 if the input date is invalid, or the input date itself if it is valid.

### `remove_file()`
The `remove_file` function removes a file with the given image path if it exists and is an image, otherwise it returns 0.

#### Parameters:
`image_path`: The path of the image file that you want to remove

#### Returns:
0 if the file does not exist or is not an image, otherwise it returns 1 if the file exists and is an image and is successfully deleted.

### `clean_up_data()`
The function `clean_up_data` takes in information extracted from a document, cleans and validates the data, and returns the cleaned information.

#### Parameters:
`information`: A dictionary in the format returned by extract_information()

#### Returns:
The cleaned up information dictionary, or 0 if an error occurred

## `detect_coordinate.py`
This is useful when adding new roi coordinates to the `ocr.py` file. To use it, change the file path on line 4 to that of the image you want to get coordinates from, then run the program. 

A window will pop up displaying the image, if you click on any part of the image the program will print the coordinates. 

The roi coordinates in `ocr.py` are in the format (x, y, w, h). Click on the top left of the area to get the coordinates for (x, y) then use the bottom right coordinates to calculate the width and height of the region.

## `test_ocr.py`
This file is used to test the ocr program against sample IDs. 

To test an ID, call `test_extract_information` with the 

To add more tests, 

***

## /test_images Directory
This contains the IDs we used to test the ocr program and identify the roi coordinates. You may add to this and modify the file paths as you wish but know that any changes to file paths will need to be updated in each of the other files.