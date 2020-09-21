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