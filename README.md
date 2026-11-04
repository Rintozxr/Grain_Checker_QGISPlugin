# Grain_Checker_QGISPlugin
**A lightweight QGIS plugin for MAUP sensitivity stress testing of bivariate point-density relationships**

<figure style="max-width: 900px; margin: 2rem auto;">
  <img
    src="/assets/images/aftermath/aftermath-01-terminal-comparison.png"
    alt="Two task-complete robot arrangements with different accessibility outcomes"
    style="width: 100%; height: auto; display: block;"
  >
  <figcaption style="margin-top: 0.5rem; color: #666; font-size: 0.9rem;">
    Figure 1. Different successful robot plans can leave substantially different accessibility conditions for subsequent users.
  </figcaption>
</figure>

![Uploading eb98f1a706af36d9636aeaa2f7759a1e.png…]()

Grain-Checker is a prototype QGIS plugin designed to quickly test whether a spatial relationship is sensitive to aggregation grain.In spatial analysis, conclusions can change when the aggregation unit changes.In practice, many workflows choose one grid size and proceed directly to modeling, without checking whether the observed relationship is stable across scales. Grain-Checker is meant to act as a quick methodological stress test before downstream modeling.

## Video demo: https://www.youtube.com/watch?v=s5FHzwQrjZk

🔴Installation (prototype / local use)
Copy the plugin folder into your QGIS plugins directory (e.g. on Windows):
C:\Users\<username>\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\grain_checker
1)Restart QGIS.
2)Enable the plugin in Plugins → Manage and Install Plugins.
3)Run Grain Checker from the toolbar/menu.

## What it accepts:
1)Event point layer
<br/>
2)Covariate point layer
<br/>
3)3 grid sizes

## For each scale:
1)Creates a grid
<br/>
2)Counts event points per grid cell
<br/>
3)Counts covariate points per grid cell
<br/>
4)Converts counts to densities
<br/>
5)Computes Pearson correlation between event density and covariate density

## Returns:
1)correlation at each scale
<br/>
2)summary statistics
<br/>
a simple grain-sensitivity label (fine/medium/coarse)

## Workflow:
1)Load two point layers in QGIS (event + covariate).
<br/>
2)Open Grain-Checker.
<br/>
3)Select the two layers and specify three grid sizes.
<br/>
4)Run the plugin, and the plugin will do:<br/>
  a)creates three grid layers,<br/>
  b)counts points in each cell,<br/>
  c)computes density–density Pearson correlation for each scale,<br/>
  d)reports the grain sensitivity of the relationship.<br/>

## Notes on input data 
1) Both layers must be point layers.
<br/>
3) If your covariate is a line layer, preprocess it into points.
<br/>
5) Very fine grids may produce highly sparse event densities; this can make correlation unstable or less interpretable.

  
