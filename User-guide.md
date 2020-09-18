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

#### Make public
By selecting this button, you can make the study public, so that anyone can browse its content without having to share the study with each person individually.
This function is independent of the Share function, so if you had a list of people to whom you shared the study before making it public, and then you want to make the study private again, the people previously indicated will maintain access to the study.

#### Delete
If you no longer want to have your study in our database, you can delete it using the _delete_ button from _Actions_. Beware, this action is irreversible and does not ask for confirmation (for now).

### Assays
After having the samples, these are measured in an Assay, which corresponds to a pooling of samples with a common parameter, for example, a kinetic plate-reader experiment.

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

#### Go to view from a selected study and assay

### View data

#### Query

#### Plot options

#### Analysis

### Upload

#### Setting BTX Synergy machine's file