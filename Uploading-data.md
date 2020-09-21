## Uploading data
### Preparing the BTX Synergy machine's file
FlapJack allows you to upload data obtained directly from a plate reader, after little adjustment.
First, once the Excel file is obtained from the plate reader, we will get something like the image below, it is necessary to add to this file some sheets with relevant information about the Assay.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/File/Raw.png">
</kbd>
</p>

The first sheet with our data must be renamed to “Data”, because that way FlapJack can identify the data that it contains. This step is crucial, otherwise the file will not be recognized by FlapJack and you will not be able to continue with the upload.
The first sheet to be added is the “Media”, which will indicate the media used in each well of the plate. As the plate reader follows an arrangement of rows from A to H, and columns from 1 to 12, we will follow this arrangement, reserving the first cell A1 as the title of the sheet. Thus, in cells A2 to A9 we will have the axis of the rows, while from B1 to M1 we will have the axis of the columns, leaving something like the image below:

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/File/Media_sheet1.png">
</kbd>
</p>

Now we will fill each cell with the media that was incorporated. In the event that no media has been incorporated, we write "None" in the cell. In this case the same media was incorporated in all the wells and therefore we repeat the value in all the cells.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/File/Media_sheet2.png">
</kbd>
</p>

Now we continue with the next sheet, which we will call “Strains”. Here, following the previous arrangement, we place the strain used in each well, and again, if no strain has been used in a certain well, we will fill this cell with the value “None”. In this case, our last row contains the value “None”.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/File/Strains_sheet.png">
</kbd>
</p>

Next, we generate the DNA sheet, in it we place -again following the previous arrangement- the plasmids we have used. If we have used more than one plasmid, we generate a new table below, leaving an empty row. In our example we have used two plasmids, which we have called “DNA 1” and “DNA 2”, as shown in the image below.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/File/Dna_sheet.png">
</kbd>
</p>

Finally, we created the sheet “Chemicals”, where we will add the chemicals that were used, following the same arrangement as always, as you can see in the image. Be careful, the concentrations must be in molar, take that into consideration when entering the values.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/File/Chemicals_sheet.png">
</kbd>
</p>

At the end we should have the following sheets:

<p align="center">
<kbd>
<img width="300" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/File/Sheets.png">
</kbd>
</p>

### Uploading the data to Flapjack
We are now ready to upload the file to FlapJack.
Once logged in (see sections Creating an account and Logging in to your existing account) place the cursor over your username, where the “Upload” option will be displayed.

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Upload_button.png">
</kbd>
</p>

When you click on the button, the following page will appear:

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Upload_file.png">
</kbd>
</p>

Here we must complete the requested fields:

#### Study
Select one of the studies available from the drop-down menu. Only studies that you own or that have been shared with you will appear here. In the event that the study does not previously exist, select the "Create new study" button. In our example we will create a new one and name it “Example”.

#### Creating a new Study
When creating a new study, you will be asked for the following fields: Name, Description, and DOI. Only the first two are required, but if you have a DOI it is a good practice to provide it.
Below we are asked if we want the study to be public or not.

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Create_study.png">
</kbd>
</p>

After entering the details, select “Create Study”.

#### Machine
Indicate on which machine the experiment was conducted. This is important because each machine delivers different files and FlapJack treats them accordingly. In our example it is an HTX Synergy machine.

#### Data File
Select the file concerned. Once the file is selected, you will see the image below. In case you want to remove the file, just select the trash can icon <img width="15" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Delete_file_icon.png">.

<p align="center">
<kbd>
<img width="300" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/File.png">
</kbd>
</p>

Then select “Next”.
Now we will be asked for the details of the Assay, we must fill in the fields: Name, Description, and the temperature in degrees Celsius at which the experiment was conducted. All of them are mandatory.
Remember that we can have several Assays per Study, so we must place a name accordingly. In our example we will call it “Assay 1”, but feel free to provide a more detailed name. Once this is done, press Submit.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Assay.png">
</kbd>
</p>

After the file has been uploaded to the platform, the following window will appear with data to be completed according to our particular file.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/dna.png">
</kbd>
</p>

Here you must match the data that is present on the server and to which you also have access permissions. You can select from a drop-down menu or write directly to use the search function. In case the value is not found you can add it with the button “Create new plasmid” where plasmid stands for the name entered in the Excel file for that plasmid.
When you are creating a plasmid value, the following pop-up windows will appear. Here you must enter the name you want to assign to it (required) and a SBOL Uri (optional), then press “Create DNA”.

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Create_dna.png">
</kbd>
</p>

Then we must enter the details of the chemicals used, following the same steps as above.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Chemical.png">
</kbd>
</p>

In case the chemical is not found, select the “Create new chemical” button, where a pop-up window will appear with fields to be filled in: Name, PubChem ID, and Description, the first and last ones are mandatory.

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Create_chemical.png">
</kbd>
</p>

Once this is completed, press “Next” to go to the next section.
Finally, we filled in the fields for signal in the same way we have been doing it.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Signal.png">
</kbd>
</p>

Again, we have the option to create a new signal if not found, to do this select the button “Create new signal”, where signal is equivalent to the value. Here we must complete the fields: Name, Description, and Color. All are required.

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Create_signal.png">
</kbd>
</p>

Once you are sure that the data entered is correct, select “Submit Metadata”.

<p align="center">
<kbd>
<img width="200" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Submit_metadata.png">
</kbd>
</p>

A loading bar will appear indicating the progress of the upload:

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Progress_bar.png">
</kbd>
</p>

Once the data has been successfully uploaded to FlapJack, you will be redirected to the Browse page to explore your data:

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Upload/Front/Upload_browse.png">
</kbd>
</p>