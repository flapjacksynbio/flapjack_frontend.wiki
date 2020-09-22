In this tutorial we will show how to obtain figures 8B and 8C from the paper (REF) using the View page. Figure 8D can be obtained using the [notebook](https://github.com/SynBioUC/flapjack/blob/master/notebooks/Figure%206%20-%20Cell-free.ipynb) from the [Flapjack's Python package](https://github.com/SynBioUC/flapjack).

## Figure 8B
#### Raw data
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure8/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "CFPS of CFP YFP variants".
* _Assays_: Leave the default (all studies).
* _Vector_: "pdeCFP", "pCFP", "pdeYFP", "pYFP".
* _Strain_: Leave empty (Cell free has no strain).
* _Media_: "E1".
* _Signal_: "CFP", "YFP".

Now for **Plot Options** tab select:
* _Normalize_: "None".
* _Subplots_: "Signal".
* _Lines/Markers_: "Vector".
* _Plot_: "Mean +/- std".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure8/Figure8B_E1.png">
</kbd>
</p>

## Figure 8C
#### CFP
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure8/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "CFPS of CFP YFP variants".
* _Assays_: Leave the default (all studies).
* _Vector_: "pdeCFP", "pCFP".
* _Strain_: Leave empty (Cell free has no strain).
* _Media_: "E1", "E2", "E3".
* _Signal_: "CFP".

In the **Analysis** tab select:
* _Analysis_: Velocity
* _Initial Smoothing_: 21
* _Final Smoothing_: 21

Now for **Plot Options** tab select:
* _Normalize_: "Mean/std".
* _Subplots_: "Media".
* _Lines/Markers_: "Vector".
* _Plot_: "Mean".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure8/Figure8C_CFP.png">
</kbd>
</p>

#### YFP
Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure8/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "CFPS of CFP YFP variants".
* _Assays_: Leave the default (all studies).
* _Vector_: "pdeYFP", "pYFP".
* _Strain_: Leave empty (Cell free has no strain).
* _Media_: "E1", "E2", "E3".
* _Signal_: "YFP".

In the **Analysis** tab select:
* _Analysis_: Velocity
* _Initial Smoothing_: 21
* _Final Smoothing_: 21

Now for **Plot Options** tab select:
* _Normalize_: "Mean/std".
* _Subplots_: "Media".
* _Lines/Markers_: "Vector".
* _Plot_: "Mean".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure8/Figure8C_YFP.png">
</kbd>
</p>

## Figure 8D
#### One extract at a time
Even though the whole Figure 8D was done using the [Flapjack's Python package](https://github.com/SynBioUC/flapjack), one could achive part of this figure using the UI's capabilities. As you may have noticed, Figure8D contains Max Velocity for all plasmids and all Cell-free extracts in the same plot. We can achieve the Max Velocity for all plasmids for one extract at a time:

Click on the <img width="90" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure8/Add_tab.png"> button and select the following filters for the **Query** tab:
* _Studies_: "CFPS of CFP YFP variants".
* _Assays_: Leave the default (all studies).
* _Vector_: "pdeCFP", "pCFP", "pdeYFP", "pYFP".
* _Strain_: Leave empty (Cell free has no strain).
* _Media_: "E1".
* _Signal_: "CFP", "YFP".

In the **Analysis** tab select:
* _Analysis_: Max Velocity
* _Initial Smoothing_: 21
* _Final Smoothing_: 21

Now for **Plot Options** tab select:
* _Normalize_: "None".
* _Subplots_: "Signal".
* _Lines/Markers_: "Vector".
* _Plot_: "Mean +/- std".

Hit the plot button and you will obtain the figure:

<p align="center">
<kbd>
<img width="500" src="https://github.com/SynBioUC/flapjack_frontend/blob/gh-pages/Tutorials/Figure8/Figure8D_E1.png">
</kbd>
</p>

You can repeat this analysis for extracts E2 and E3. If you select all of them, Flapjack will perform Max Velocity analysis using extracts E1, E2 and E3 in the same data set making no distinction.