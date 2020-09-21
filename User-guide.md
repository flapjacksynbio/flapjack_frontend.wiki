## Getting started

Either in the flapjack [public site](https://www.flapjack.org) or in your local instance, you will land on the home page:

<p align="center">
<kbd>
<img src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Home/Home.png">
</kbd>
</p>

In order to user Flapjack's features and capabilities you'd need to either register or login using your existing account:

### Register
<p align="center">
<kbd>
<img src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Home/Register.png">
</kbd>
</p>

### Login
<p align="center">
<kbd>
<img src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Home/Login.png">
</kbd>
</p>

## Home page
Once you are logged in, inside the home page you will find three buttons, each one with its description:
* _Upload_: Store your kinetic data from microplate reader and other sources.
* _Browse_: Browse published studies, assays, and available DNA.
* _Search and analyse_: Query public and private data to visualize, analyze and model.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Home/Home_logged.png">
</kbd>
</p>

## Browse page
Here you can see all the studies that are available for your review, either because you are the owner, they are publicly available, or they have been shared to your account.
At the top you can see different tabs: Studies, Assays, and Vectors.
In both the Studies and Assays sections you can search using the Search box. To remove the search, simply select the <img width="15" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Clean_search.png"> button.

Depending on how many studies are displayed these can be paged, and you can dive between result pages using the numbering on the bottom.

### Studies
The first tab corresponds to Studies where you can access the list of studies. In this tab we have the following parameters: Name, Description and DOI, which allow us to identify the different studies.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Studies.png">
</kbd>
</p>

#### Actions
Next to these parameters we find the section _Actions_, which allows us to see the different actions we can perform on the study. The available Actions will change depending on whether you are the owner of the Study or not, in the image bellow we see that an owner can manage the data. For instance, the owner can access the _Manage_ button, which displays three options: _Share_, _Make public_, or _Delete_.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Actions.png">
</kbd>
</p>

#### Share
If you select the _Share_ button the window below will open, here you enter the username of the person you want to share the study with.  

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Share.png">
</kbd>
</p>

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Share_users.png">
</kbd>
</p>

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Share_click.png">
</kbd>
</p>

Once you have pressed the Share button you will get the following message on the top of your screen:

<p align="center">
<kbd>
<img width="200" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Share_success.png">
</kbd>
</p>

This window also shows a list of all the people who were given access to this study. If at any point you change your mind and no longer want to share the study with someone, simply select the trash can icon <img width="15" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Delete_share_icon.png"> next to the username to remove access.

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Delete_share.png">
</kbd>
</p>

Once you have pressed the trash can icon <img width="15" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Delete_share_icon.png"> you will get the following message on screen:

<p align="center">
<kbd>
<img width="200" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Share_unshared.png">
</kbd>
</p>

#### Make public
By selecting this button, you can make the study public, so that anyone can browse its content without having to share the study with each person individually.
This function is independent of the Share function, so if you had a list of people to whom you shared the study before making it public, and then you want to make the study private again, the people previously indicated will maintain access to the study.

#### Delete
If you no longer want to have your study in our database, you can delete it using the _Delete_ button from _Actions_. Beware, this action is irreversible and does not ask for confirmation (for now).

### Assays
After having the samples, these are measured in an Assay, which corresponds to a pooling of samples with a common parameter, for example, a kinetic plate reader experiment.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Assays.png">
</kbd>
</p>

### Vectors
Once in the Vectors tab we can see the vectors, which involve the total amount of collected DNA that is put into the cell.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/Vectors.png">
</kbd>
</p>

Each DNA part has a SynBioHub link, so you can quickly access said page to get more details about that plasmid.
Below you can see our SynBioHub instance where SBOL files are stored for each of the plasmids, in this example we are reviewing the CCaT plasmid.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Browse/SynbiohubUC.png">
</kbd>
</p>

## View page
In View, you can add as many tabs as you want to start using out Plot and Analysis capabilities.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/View/View_addtab.png">
</kbd>
</p>

Also, to view a specific Study, Assay or Vector you can simply select the Data Viewer button under the Actions tab in Browse, this will send you to the Analysis page. In this example we opened the _K1 rep1 Top10_ assay. When the View Page is opened, a new tab is generated, named _Analysis #_, where # is the number of the tab according to when it was generated.

By pressing the pencil icon <img width="15" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/View/Pencil_icon.png"> you can rename the tab to any name you like.
Each tab is associated to a different search.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/View/Analysis_tab.png">
</kbd>
</p>

Within the View page there are three options: Query, Analysis, and Plot options.

### View page filters and options
#### Query
The Query section is subdivided into 6 filters, which are:

* _Studies_: This option allows us to select the study or studies on which we want to work.
* _Assays_: Once the study to work on has been chosen, this field automatically selects the relevant parameters for that study.
* _Vector_: The vectors used in this study.
* _Strain_: Detail of the strains.
* _Media_: Media used.
* _Signal_: The signals being analyzed.

In this example we are going to select _Reporter behavior_ in the Study filter.

<p align="center">
<kbd>
<img width="782" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/View/Analysis_reporter.png">
</kbd>
</p>

By selecting this Study, all related Assays (and its components, such as Vector, Strain, Media, and Signal) will be automatically selected. You can check each field to remove filters as you like.

#### Analysis
Based on the query you have made, you can now select the type of analysis you want to perform to the data:
* Max expression
* Mean expression
* Mean velocity
* Max Velocity
* Velocity
* Expression rate (indirect)
* Expression rate (direct)
* Rho
* Alpha
* Induction curve
* Heatmap
* Kymograph

<p align="center">
<kbd>
<img width="400" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/View/Analysis_options.png">
</kbd>
</p>

Each of the analysis options come with its own parameters to be filled. Expression rate (indirect) options for example are:

<p align="center">
<kbd>
<img width="400" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/View/Expression_rate_options.png">
</kbd>
</p>

#### Plot options
* _Normalize_: The default option is no normalization (None), but you also have options for Temporal Mean, Mean/std, and Min/Max.
* _Subplots_: When making a plot you can select different subplots according to what best suits your needs. The default option is Signal, but you also have Study, Assay, Vector, Media, Strain, and Supplement.
* _Lines/Markers_: This refers to the curves you want to be shown in each of the plots. It can also be Signal, Study, Assay, Vector, Media, Strain, and Supplement.
* _Plot_: It corresponds to the detail you want to have in each of the curves. The default option is Mean +/- std, but you also have Mean and All data points.
Each filter or option has a Clear button, to clear the settings that have been selected.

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