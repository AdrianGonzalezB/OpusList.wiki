# Functionality: Test Cases 
` Puntuación 6-10. `
| Test Case #1| Clone and Build|
|-------------|-----------------|
| Description | Build the project. Clone the github repository to a local folder. Open the project in NetBeans. Clean and Build.|
| Expected output| BUILD SUCCESSFUL |
| Actual output| BUILD SUCCESSFUL |
| Pass | **Yes** |

|Test Case #2| Read |
|-------------|-----------------|
| Description |Load the data from obres.json and show them in the UI. The JList is a JList<Obra>|
| Expected output | The data of every obra is shown in a line of the JList.|
| Actual output| Exception el path del json no es el especificado por el cliente C:\Users\xxx\AppData\Local\OpusList\data\obres.json| 
| Pass | **NO**| 

| Test Case #3 | Insert with image.| 
|-------------|-----------------|
| Description |Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. Include an image for the user profile loaded from your local drive. Save the data to the obras.json.|
| Expected output| A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.| 
| Actual output | A new record is added to obras.json. The new image file is not created in the AppData\Local\OpusList\images folder.| 
| Pass | **NO **| 

| Test Case #4 | Insert without image.| 
|-------------|-----------------|
| Description| Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. DO NOT Include an image for the user profile loaded from your local drive: Use the default image. Save the data to the obras.json.| 
| Expected output | A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.| 
| Actual output | A new record is added to the obras.json, but the new image file is not created in the AppData\Local\OpusList\images folder. The image is chosen from the scr\images folder and is not included in the AppData\Local\OpusList\images folder | 
| Pass | **NO **| 

| Test Case #5| Launch Update dialog with double click.| 
|-------------|-------------|
| Description | In the main view, double click an item.| 
| Expected output | The Update dialog will show the data of the corresponding obra. It will permit editing everything.| 
| Actual output | The Update dialog will show the data of the corresponding obra. It will permit editing everything.| 
| Pass | **Yes**| 


| Test Case #6 | Launch Update dialog from the menu and search for an item.| 
|-------------|-------------|
| Description | Launch Update dialog. Insert a valid register number in the search TextField.| 
| Expected output | The Update dialog will show the data of the corresponding obra. It will permit editing everything.| 
| Actual output | The Update dialog will show the data of the corresponding obra. It will permit editing everything.| 
| Pass | **Yes **| 

| Test Case #7 | Launch Update dialog from the menu and search for an item.| 
|-------------|-------------|
| Description | Launch Update dialog. Insert an invalid or non-existing register number in the search TextField.| 
| Expected output | An info message appears.| 
| Actual output | An info message appears.| 
| Pass | **Yes**| 

| Test Case #8 | Test Update.| 
|-------------|-------------|
| Description | From the Update dialog with valid data, modify any info. Click Update. Click Save.| 
| Expected output | The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.| 
| Actual output | The new entry is not saved in the file, because the specified path is not AppData \ Local \ OpusList \ images. If you change the save path, save the file. | 
| Pass| **NO **| 

| Test Case #9 | Test Delete.| 
|-------------|-------------|
| Description | Open the delete dialog. Select an Obra from the ComboBox. | 
| Expected output | A ComboBox<Obra> shows all the obras. | 
| Actual output | A ComboBox<Obra> shows all the obras.| 
| Pass | **Yes**| 

| Test Case #10 | Test Delete button.| 
|-------------|-------------|
| Description | With a selected Obra, press Delete. Press Save.| 
| Expected output | When Delete is pressed, the comboBox deletes the entry. The JList in the main view is updated and the deleted work is not displayed. The Work is not present in the works.json once saved. If the work has an associated profile image, the .jpg file is removed.| 
| Actual output | When Delete is pressed, the comboBox deletes the entry. The JList in the main view is updated and the deleted work is not displayed. The Work is not present in the works.json once saved. If the work has an associated profile image, the .jpg file is removed.|
| Pass | **Yes**| 


# Naming

`Puntuación 9-10.`

* Variables
  * `Puntuación 9 `
* Classes
   * `Puntuación 9`
* Methods 
   * `Puntuación 9` 

# Don’t Repeat Yourself (DRY)

` Puntuación 6-10.`

* El metodo resizImageIcon podria solo usarse 1 vez y llamarlo cuando se necesite.

