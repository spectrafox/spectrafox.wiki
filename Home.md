#Welcome to the SpectraFox Wiki!

This wiki is the manual for all features of SpectraFox.

After a short introduction of how to install and launch the software,
each window will have its own short tutorial. Here we will cover
the basic functionalities, how to use them, and if there is a physical reason
for this feature we want to explain its background.

Please feel free to contribute to this wiki.

## Introduction

1. [Download and Setup](DownloadAndSetup)
2. [First Start](FirstStart)
3. [Automatic Update](Update)

## Main Windows

1. [Main Window](MainWindow) - program settings and window management
2. [Folder Browser](FolderBrowser) - project folder selection
3. [Data Browser](DataBrowser) - browse through measurement data, apply data treatment procedures
4. [Spectroscopy Data Viewer](SpectroscopyDataViewer) - shows details of a single measurement file, allows data point extraction
5. [Topography Data Viewer](TopographyDataViewer) - shows details of a single topography image
6. [Data Export](DataExport) - exports measurement data to third party file formats, e.g. for Origin or Mathematica compatibility

## Data Treatment Procedures

In the following you find all data treatment procedures that are accessible
from the [Data Browser](DataBrowser) after loading a batch of measurement files.

1. *Data Manipulation Procedures*: provides tools to change data in a direct way

  [[DataTreatments/images/ContextMenuDataManipulationLarge.png]]
  - [average columns in a single file](Spectroscopy_AverageColumns#average-columns-within-a-single-file)
  - [average columns between multiple files](Spectroscopy_AverageColumns#average-columns-between-multiple-files)
  - [add or substract scalars or reference columns](Spectroscopy_AddOrSubstract)
  - [multiply or divide scalars or reference columns](Spectroscopy_MultiplyOrDivide)
  - [crop data columns](Spectroscopy_Crop)
  
2. *Numeric Manipulation Procedures*: provides tools that are suited for further data evaluation

  [[DataTreatments/images/ContextMenuNumericManipulationLarge.png]]
  - [reverse the order of data](Spectroscopy_ReverseOrder)
  - [smooth data](Spectroscopy_Smooth)
  - [normalize data](Spectroscopy_Normalize)
  - [calculate the numeric derivative of measurement data](Spectroscopy_NumericDerivative)
  - [regauge dI/dV data to the numeric derivative of the current](Spectroscopy_Regauge)
  
3. *Visualization Tools*: provides tools for data visualization

  [[DataTreatments/images/ContextMenuVisualizationToolsLarge.png]]
  - [plot spectra as stacked contour plot](Spectroscopy_LinePlot)
  
4. *Non-linear Data Fitting*: provides non-linear fit procedures of single or multiple models to measurement data

  [[Windows/NonLinearFit/images/ContextMenuNonLinearFitSingle.png]]
  [[Windows/NonLinearFit/images/ContextMenuNonLinearFitDouble.png]]
  - [fitting a single data set](NonLinearFitSingle)
  - [fitting of two coupled data sets](NonLinearFitDouble)
  
5. *Special Tools*: specialized tools, that are not limited to the selection of items in the list

  [[images/SpecialToolsLarge.png]]
  - [spectral intensity map plotter](SpectralIntensityMapPlotter)