# Create Page
![image](https://github.com/RIT-Crowd-Comic/app-content/assets/70039522/1ca9c2f1-8932-4111-a409-bee57f3a9cb5)
The page currently utilizes 3 ```ImagePreview``` components to allow users to submit 3, premade panels

## The ImagePreview Component
![image](https://github.com/RIT-Crowd-Comic/app-content/assets/70039522/232d0dbc-75bf-42d6-aff2-0c7a17febf6c)

### Props 
ImagePreview components take in 1 property: ```panelNum```.  This acts as an ID for saving to localStorage
- Ex: Sending in a prop value of 1 will save the image to localStorage as 'image-1'
![image](https://github.com/RIT-Crowd-Comic/app-content/assets/70039522/be4b45b0-a363-4187-b874-42e61f3bd6c9)

### HTML Elements
- ```#imagePreview```: previews the image uploaded by the user to the image dropbox.  If no input as been received, it displays a default image
- ```#imageDropbox```: an input element for the user to upload their image.  It is restricted to only accept input of image types

### Functionality
- ```#imageDropbox.onChange()```: read in the user uploaded file.  If it is a valid file, read in the data, save it to localStorage, and change ```#imagePreview``` to display the new image.  If not, set ```#imagePreview``` to display the default image


