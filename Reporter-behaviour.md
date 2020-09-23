In this tutorial we will show how to obtain figures 9B, 9C and 9D from the paper (REF) using the View page.

## Figure 9B
#### Raw data
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "Reporter behaviour".
* _Assays_: Leave the default (all studies).
* _Vector_: "psfGFP", "pmBeRFP", "pCyOFP".
* _Strain_: "Top10".
* _Media_: "LB".
* _Signal_: "Area", "R", "G", "B".

Now for **Plot Options** tab select:
* _Normalize_: "None".
* _Subplots_: "Signal".
* _Lines/Markers_: "Vector".
* _Plot_: "Mean".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure9/Figure9B.png">
</kbd>
</p>

## Figure 9C
#### Growth rate
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "Reporter behaviour".
* _Assays_: Leave the default (all studies).
* _Vector_: "psfGFP", "pmBeRFP", "pCyOFP".
* _Strain_: "Top10".
* _Media_: "LB".
* _Signal_: "Area".

In the **Analysis** tab select:
* _Analysis_: Expression rate (indirect)
* _Initial Smoothing_: 13
* _Final Smoothing_: 13
* _Std. Devs: 2
* _Min. Biomass_: 10
* _Biomass Signal_: "Area"

Now for **Plot Options** tab select:
* _Normalize_: "Mean/std".
* _Subplots_: "Signal".
* _Lines/Markers_: "Vector".
* _Plot_: "Mean".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure9/Figure9C.png">
</kbd>
</p>

## Figure 9D (ADJUST SMOOTHING VALUES)
#### pCyOFP Expression rate
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "Reporter behaviour".
* _Assays_: Leave the default (all studies).
* _Vector_: "pCyOFP".
* _Strain_: "Top10".
* _Media_: "LB".
* _Signal_: "R", "G", "B".

In the **Analysis** tab select:
* _Analysis_: Expression rate (indirect)
* _Initial Smoothing_: 3
* _Final Smoothing_: 21
* _Std. Devs: 2
* _Min. Biomass_: 10
* _Biomass Signal_: "Area".

Now for **Plot Options** tab select:
* _Normalize_: "None".
* _Subplots_: "Vector".
* _Lines/Markers_: "Signal".
* _Plot_: "Mean".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure9/Figure9D_pCyOFP.png">
</kbd>
</p>

#### pmBeRFP Expression rate
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "Reporter behaviour".
* _Assays_: Leave the default (all studies).
* _Vector_: "pmBeRFP".
* _Strain_: "Top10".
* _Media_: "LB".
* _Signal_: "R", "G", "B".

In the **Analysis** tab select:
* _Analysis_: Expression rate (indirect)
* _Initial Smoothing_: 3
* _Final Smoothing_: 21
* _Std. Devs: 2
* _Min. Biomass_: 10
* _Biomass Signal_: "Area".

Now for **Plot Options** tab select:
* _Normalize_: "None".
* _Subplots_: "Vector".
* _Lines/Markers_: "Signal".
* _Plot_: "Mean".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure9/Figure9D_pmBeRFP.png">
</kbd>
</p>


#### psfGFP Expression rate
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "Reporter behaviour".
* _Assays_: Leave the default (all studies).
* _Vector_: "psfGFP".
* _Strain_: "Top10".
* _Media_: "LB".
* _Signal_: "R", "G", "B".

In the **Analysis** tab select:
* _Analysis_: Expression rate (indirect)
* _Initial Smoothing_: 3
* _Final Smoothing_: 21
* _Std. Devs: 2
* _Min. Biomass_: 10
* _Biomass Signal_: "Area"

Now for **Plot Options** tab select:
* _Normalize_: "None".
* _Subplots_: "Vector".
* _Lines/Markers_: "Signal".
* _Plot_: "Mean".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure9/Figure9D_psfGFP.png">
</kbd>
</p>