In this tutorial we will show how to obtain figures 5B and 5E from the paper (REF) using the View page. Figures 5C and 5D can be obtained using the [notebook](https://github.com/SynBioUC/flapjack/blob/master/notebooks/Figure%203%20-%20phase%20space.ipynb) from the [Flapjack's Python package](https://github.com/SynBioUC/flapjack).

## Figure 5B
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

* _Analysis_: Expression rate (direct)
* _Reporter Degradation: 0
* _Insignificant Value: 1e-7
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
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Figure5B_2.png">
</kbd>
</p>

## Figure 5E
The idea of this specific figure is to study the compositional effects in the expression rates for the different plasmids.
All through this figure we used the following filters in **Query**:
* _Studies_: "Context effects".
* _Assays_: Leave the default (all studies).
* _Strain_: "MG1655z1".
* _Media_: "M9-glucosa".

In order to observe the different effects, we varied _Vector_ and _Signal_, considering the figures self-explanatory for these 2 variables.

### RFP
#### Plasmids pBAA, pBCA, pBDA, pBFA
Select in **Query**
* _Vector_: "pBAA", "pBCA", "pBDA", "pBFA".
* _Signal_: "RFP".

Select in **Analysis** the same values as for Figure 5B:
* _Analysis_: Expression rate (indirect)
* _Initial Smoothing_: 11
* _Final Smoothing_: 11
* _Std. Devs: 2
* _Min. Biomass_: 0.05
* _Biomass Signal_: "OD"

In **Plot Options** select:
* _Normalize_: "Temporal Mean".
* _Subplots_: "Signal".
* _Lines/Markers_: "Vector".
* _Plot_: "Mean".

Hit Plot and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Figure5E_RFP.png">
</kbd>
</p>

For the rest of the plasmids, for the field _Vector_ in **Query** select the plasmids of each figure.

#### YFP
Same as for RFP, keep the same fields selected in **Query**, **Analysis** and **Plot Options**, just change the _Signal_ for "YFP" and _Vector_ when applies. You will obtain the figures:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Figure5E_YFP.png">
</kbd>
</p>

For the rest of the plasmids, for the field _Vector_ in **Query** select the plasmids of each figure.

#### CFP
As for RFP and YFP, we will obtain the expression rate (indirect) but for all of this study plasmids. For _Vector_ in **Query** select all the plasmids: pBAA, pBCA, pBDA, pBFA, pAAA, pGDA, pGAA, pEDA, pGFA, pGEA, pECA, pEAA, pEFA, pGCA. For _Signal_ select "CFP".

Hit Plot and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure5/Figure5E_CFP.png">
</kbd>
</p>