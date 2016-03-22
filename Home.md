#Welcome to the SpectraFox Wiki!

This wiki is the manual for the scanning probe microscopy (SPM)
and spectroscopy (SPS) data analysis and management tool SpectraFox.

SpectraFox is a free, manufacturer independent open source software.
Its aim is to accompany the researcher during data acquisition as a data management tool, and to simplify the evaluation afterwards.
It bundles many often needed data treatment procedures, which can be applied in parallel to a batch of measurement data.
SpectraFox contains a powerful non-linear fit engine, which allows to lock parameters together,
and supports coupled fits between two independent data sets.
The visualization tools range from simple one- and two-dimensional plots of spectroscopy data and topography images
to complex spectral intensity maps, which help the sophisticated researcher to discover more details in his or her data.

This manual will start with a short introduction of how to install and launch SpectraFox.
Afterwards each window will have its own short tutorial.
This will cover the basic functionalities, and teach you how to use them.
Also the physical backgrounds of important features will be sketched briefly.

Please feel free to contribute to this wiki.

## Introduction

1. [System Requirements and SPM manufacturer compatibility](RequirementsAndCompatibility)
2. [Download and Setup](DownloadAndSetup)
3. [First Start of SpectraFox](FirstStart)
4. [Automatic Software Update](Update)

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
  - [add or subtract scalars or reference columns](Spectroscopy_AddOrSubtract)
  - [add or subtract two datasets from each other](Spectroscopy_AddOrSubtract#add-or-subtract-two-datasets)
  - [multiply or divide scalars or reference columns](Spectroscopy_MultiplyOrDivide)
  - [crop data columns](Spectroscopy_Crop)
  
2. *Numeric Manipulation Procedures*: provides tools that are suited for further data evaluation

  [[DataTreatments/images/ContextMenuNumericManipulationLarge.png]]
  - [reverse the order of data](Spectroscopy_ReverseOrder)
  - [smooth data](Spectroscopy_Smooth)
  - [normalize data](Spectroscopy_Normalize)
  - [calculate the numeric derivative of measurement data](Spectroscopy_NumericDerivative)
  - [regauge dI/dV data by known lockin parameters](Spectroscopy_Regauge#regauging-by-lockin-parameters)
  - [regauge dI/dV data to the numeric derivative of the current](Spectroscopy_Regauge#regauging-to-the-numeric-derivative-of-the-current)

3. *atomic force microscopy tools*: provides tools that are suited for atomic force microscopy experiments

  [[DataTreatments/images/ContextMenuAFMToolsLarge.png]]
  - [force and current deconvolution](AFM_ForceCurrentDeconvolution)
    
4. *Visualization Tools*: provides tools for data visualization

  [[DataTreatments/images/ContextMenuVisualizationToolsLarge.png]]
  - [plot spectra as stacked color plot](Spectroscopy_LinePlot)
  
5. *Non-linear Data Fitting*: provides non-linear fit procedures of single or multiple models to measurement data

  [[Windows/NonLinearFit/images/ContextMenuNonLinearFitSingle.png]]
  [[Windows/NonLinearFit/images/ContextMenuNonLinearFitDouble.png]]
  - [fitting a single dataset](NonLinearFit#non-linear-fit-of-single-spectroscopy-files)
  - [fitting of two coupled datasets](NonLinearFit#non-linear-fit-of-two-spectroscopy-files)
  - [overview of fit-models](FitModels)
  
6. *Special Tools*: specialized tools, that are not limited to the selection of items in the list

  [[images/SpecialToolsLarge.png]]
  - [spectral intensity map plotter](SpectralIntensityMapPlotter)