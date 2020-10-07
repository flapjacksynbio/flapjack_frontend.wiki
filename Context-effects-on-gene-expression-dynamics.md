In this tutorial we will show how to obtain figures 6A and 6B from the paper (REF) using the View page.
This figure aims to compare the expression rate profiles of two plasmids for which 2 transcriptional units (TUs) have been flipped, named pAAA and pAAAF.
The TUs' architectures are, respectively:

## Figure 6
#### Plasmids

<p align="center">
<kbd>
<img width="300" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure6/Figure6_pAAA.png">
</kbd>
<kbd>
<img width="300" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure6/Figure6_pAAAF.png">
</kbd>
</p> 

#### Expression rate profiles
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure6/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "Context effects".
* _Assays_: Leave the default (all studies).
* _Vector_: "pAAA", "pAAAF".
* _Strain_: "MG1655z1".
* _Media_: "M9-glucosa".
* _Signal_: "OD", "RFP", "YFP", "CFP".

In the **Analysis** tab select:
* _Analysis_: Expression rate (direct)
* _Reporter Degradation_: 0
* _Insignificant Value_: 1e-6
* _Std. Devs: 2
* _Min. Biomass_: 0.05
* _Biomass Signal_: "OD"

Now for **Plot Options** tab select:
* _Normalize_: "Mean/std".
* _Subplots_: "Vector".
* _Lines/Markers_: "Signal".
* _Plot_: "Mean".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure6/Figure6_AB.png">
</kbd>
</p>
