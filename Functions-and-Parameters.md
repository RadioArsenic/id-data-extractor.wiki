**rough draft**
eg

### Function Title

- Description of use, what it is used for, why you would use it. 

- Example input, default input, description of the input
- Additional parameters
- Example of use case
- Example output/final result


### imageToText(image_path)
- input is the path to a license/passport photo
- draws any text from the image
- utilises cv2 to manipulate the image
- pytesseract to extract text from manipulated image
- returns extracted text

### parsetoJSON(text)
- input is the output text from imageToText()
- transforms to json file
- no output? only json file?

### detectWatermark(image_path, watermark_path)
- input is the image of the license, and the watermark for the given license
- detects the watermarks within the image
- returns the original image + squares around the found matches