# Data Browser

On opening the window it will start to scan the selected project folder for compatible measurement files.
If a cache file (spectrafox.sfc) could be found in the folder this file will be loaded, which speeds up
the display of the list, but keeps no track of file changes in the folder. If you are missing some files,
click on the reload button in the menu bar !(images/ReloadButton.png), and SpectraFox will rescan the whole directory.

[[images/DataBrowser.png]]

The data browser is devided into three parts:

1. The (measurement data list)[DataBrowser#measurement-data-list], which contains the details of all discovered files \(A\),
2. the (spectroscopy viewer)[DataBrowser#spectroscopy-viewer] \(B\), and
3. the (scanimage viewer)[DataBrowser#scanimage-viewer] \(C\).


## Measurement Data List

The list contains a row for each measurement file:

[[images/DataListRows.png]]

One-dimensional data, such as spectroscopy data is displayed with a light gray background.
Two-dimensional data, such as topography images are marked in dark gray.

Each entry shows as small preview image of the data columns and channels,
that are selected for the preview in the settings-menu:

[[images/SettingsMenu.png]]

The general properties of the data are shown right to the preview image.
It shows the measurement dimensions, the comment entered by the user during the measurement,
the available data columns and channels, and a box with quick access tools.
The latter two can be hidden, if the window width is too low.

### Search and Filter

The data browser allows to search and filter the list for specific entries.
For this open the filter menu:

[[images/FilterMenu.png]]

For the filter and search patterns you can use \* as a placeholder for arbitrary text.
For a quicker access SpectraFox stores the last used patterns.

The sorting of the list is by default given by the file date. It can be changed via the sorting menu:

[[images/SortMenu.png]]

### Spectroscopy File Selection

If you select a *single* one-dimensional data file, such as spectroscopy data, 
the data will be get loaded to the (spectroscopy viewer)[DataBrowser#spectroscopy-viewer]
on the right hand side of the window. Thereby the record location of one-dimensional spectra
will be marked on top of the topography image in the (scanimage viewer)[DataBrowser#scanimage-viewer]
by an "x", if a scan image at the right location was selected before.

### Image File Selection

If you select a *single* topography image it will get plotted as a color scale plot in the
(scanimage viewer)[DataBrowser#scanimage-viewer]. On selection of *multiple* topography images SpectraFox will combine them
to a single image which gets be plotted.

[[images/CombinedTopography.png]]

## Spectroscopy Viewer

## Scanimage Viewer