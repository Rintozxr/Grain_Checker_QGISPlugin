# Grain Checker — QGIS Plugin

**A lightweight research tool for testing the sensitivity of spatial relationships to aggregation scale (MAUP).**

![Grain Checker interface](grainchecker.png)

[Video demonstration](https://www.youtube.com/watch?v=s5FHzwQrjZk)

## Research Motivation

Spatial relationships can change substantially depending on how observations are aggregated. This is a central concern of the Modifiable Areal Unit Problem (MAUP).

In practice, spatial analysis often relies on a single predefined grid size without examining whether the resulting associations remain stable across aggregation scales.

Grain Checker was developed to address a methodological question:

> To what extent does an observed spatial relationship depend on the spatial grain at which it is measured?

The plugin provides a rapid sensitivity diagnostic before downstream statistical modelling, helping researchers identify potentially scale-dependent spatial associations.

## Key Features

- Automated grid generation at three user-defined spatial scales.
- Point counting and density estimation within grid cells.
- Bivariate Pearson correlation analysis across aggregation scales.
- Comparative summary statistics and grain-sensitivity diagnostics.
- Direct integration into the QGIS environment.

## Methodology

The plugin accepts two point layers and three user-defined grid sizes.

For each aggregation scale, it:

1. Generates a spatial grid.
2. Counts event and covariate points within each grid cell.
3. Converts point counts into densities.
4. Calculates Pearson correlation between the two density variables.
5. Compares the resulting correlations across the selected scales.

The resulting diagnostics allow users to examine how the magnitude and direction of a spatial association respond to changes in aggregation grain.

## Inputs and Outputs

| Inputs | Outputs |
| --- | --- |
| Event point layer | Grid layers at three spatial scales |
| Covariate point layer | Cell-level point counts and densities |
| Three grid sizes | Pearson correlation at each scale |
| | Summary statistics |
| | Grain-sensitivity indicator |

## Installation

The current version is a research prototype intended for local installation in QGIS.

1. Download or clone this repository.
2. Rename the plugin folder to `grain_checker`.
3. Copy the folder into your QGIS profile's Python plugins directory.

   On Windows, this is typically:

       %APPDATA%\QGIS\QGIS3\profiles\default\python\plugins\

4. Restart QGIS.
5. Open **Plugins → Manage and Install Plugins** and enable Grain Checker.
6. Launch the plugin from the toolbar or Plugins menu.

## Usage

1. Load the event and covariate point layers into QGIS.
2. Open Grain Checker.
3. Select the two input layers.
4. Specify three grid sizes.
5. Run the analysis and compare the resulting correlations.

## Interpreting the Results

A relationship that changes substantially across aggregation scales may be sensitive to the choice of spatial grain.

Conversely, similar correlations across the tested scales suggest relative robustness within the examined scale range.

These results should be treated as diagnostic evidence rather than definitive statistical conclusions. The plugin does not automatically identify an optimal spatial scale or establish whether an association is causal.

## Potential Applications

- Environmental exposure and health research.
- Urban accessibility and service distribution analysis.
- Spatial epidemiology.
- Exploratory spatial data analysis.
- Sensitivity assessment before spatial statistical modelling.

## Limitations

- Both input datasets must be point layers.
- Line-based covariates require preprocessing into point representations.
- A suitable common projected coordinate reference system is recommended for meaningful distance and density calculations.
- Very fine grids may produce sparse observations and unstable correlations.
- The current implementation focuses on aggregation-scale sensitivity rather than a comprehensive examination of all MAUP effects, including zoning effects.
- Pearson correlation captures linear association and does not account for spatial autocorrelation.

## Project Status

Research prototype developed independently by Xinran Zhang.

The tool is intended to support transparent methodological evaluation in GIScience and urban research.

## Author

**Xinran Zhang**

[Personal Website](https://rintozxr.github.io/) |
[GitHub Profile](https://github.com/Rintozxr)
