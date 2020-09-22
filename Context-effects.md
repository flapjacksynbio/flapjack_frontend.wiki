In this tutorial we will show how to obtain figures 5B and 5E from the paper (REF) using the View page. Figures 5C and 5D can be obtained using the [notebook](https://github.com/SynBioUC/flapjack/blob/master/notebooks/Figure%203%20-%20phase%20space.ipynb) from the [Flapjack's Python package](https://github.com/SynBioUC/flapjack).

### Figure 5B
#### Raw data
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "Context effects".
* _Assays_: Leave the default (all studies).
* _Vector_: "pAAA".
* _Strain_: "MG1655z1".
* _Media_: "M9-glucosa".
* _Signal_: "OD", "RFP", "YFP", "CFP".

Now for **Plot Options** tab select:
* _Normalize_: "Min/Max".
* _Subplots_: "Vector".
* _Lines/Markers_: "Signal".
* _Plot_: "Mean".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Figure5B_1.png">
</kbd>
</p>

#### Expression rate
Next, keeping the same options for **Query** and **Plot Options**, we want to obtain the Expression rate for the pAAA plasmid (go to Supp Material LINK for more information about the plasmids). In the **Analysis** tab select:

* _Analysis_: Expression rate (indirect)
* _Initial Smoothing_: 11
* _Final Smoothing_: 11
* _Std. Devs: 2
* _Min. Biomass_: 0.05
* _Biomass Signal_: "OD"

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Figure5B_2.png">
</kbd>
</p>

