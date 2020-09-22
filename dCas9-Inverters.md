In this tutorial we will show how to obtain figures 7B and 7D from the paper (REF) using the View page. The data on Figure 7C can be obtained using the [notebook](https://github.com/SynBioUC/flapjack/blob/master/notebooks/Figure%204%20-%20CRISPRi%20Inverters.ipynb) from the [Flapjack's Python package](https://github.com/SynBioUC/flapjack).

## Figure 7B, Induction curves
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure7/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "dCas9 Inverters".
* _Assays_: Leave the default (all studies).
* _Vector_: "CcaT+TMA2", "CcaT+TMA4", "CcaT+TMA5".
* _Strain_: "Top10".
* _Media_: "M9-glicerol".
* _Signal_: "OD", "YFP", "CFP".

In the **Analysis** tab select:
* _Analysis_: Induction Curve
* _Chemical_: IPTG
* _Function_: Mean Expression
* _Std. Devs_: 2
* _Min. Biomass_: 0.05
* _Biomass Signal_: OD

Now for **Plot Options** tab select:
* _Normalize_: "None".
* _Subplots_: "Signal".
* _Lines/Markers_: "Vector".
* _Plot_: "Mean".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure7/Figure7B.png">
</kbd>
</p>

## Figure 7D, Kymographs
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure7/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "dCas9 Inverters".
* _Assays_: Leave the default (all studies).
* _Vector_: "CcaT+TMA2", "CcaT+TMA4", "CcaT+TMA5".
* _Strain_: "Top10".
* _Media_: "M9-glicerol".
* _Signal_: "OD", "YFP", "CFP".

For the **Analysis** tab select:
* _Analysis_: Kymograph
* _Chemical_: IPTG
* _Function_: Expression Rate (indirect)
* _Initial Smoothing_: 11
* _Final Smoothing_: 11
* _Std. Devs: 2
* _Min. Biomass_: 0.05
* _Biomass Signal_: OD

In **Plot Options**:
* _Normalize_: "None".
* _Subplots_: "Signal".
* _Lines/Markers_: "Vector".
* _Plot_: "Mean".

Hit the Plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure7/Figure7D.png">
</kbd>
</p>