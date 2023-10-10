Details on how to run the SDK and all of the functions within the projects, including descriptions and input/output examples.

### imageToText(image_path)
Input: filepath to photo of ID
Output: extracted text
imageToText() uses cv2 to manipulate the image the image and make it more readable. Then it uses pytesseract to extract the text from the image. Then it cleans up the text by removing any random characters that aren't found in ID documents. 


### parseToJSON(text)
Input: extracted text
Output: json file
parseToJSON() takes in the text extracted from the ID document and interprets it, creating first a python dictionary containing the data and then converting that into a JSON file. It uses regex to extract the date of birth, expiry date, and address, and it uses [TBD] to extract the person's name. The JSON file is formatted as follows:
```
{
  "firstName":"John", 
  "middleName":"William",
  "lastName":"Doe",
  "dateOfBirth":"26/04/1989",
  "Address":"77 Sample Parade Perth WA 6000",
}
```