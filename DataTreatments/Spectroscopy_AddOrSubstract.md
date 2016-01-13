# Add or Substract Scalars or Reference Columns

SpectraFox can add or substract scalar values to or from data columns,
or add or substract the data of a reference-column within the same file.
A possible usage scenario in scanning tunneling microscopy would be to substract a small voltage offset in the bias voltage.

[[images/DataSummation.png]]

On the top right corner of the window you select whether to add or substract a constant scalar to or from the data,
or to add or substract the data of a reference column.

[[images/AddSubstract_AddScalar.png]] [[images/AddSubstract_AddColumn.png]]

The settings for both cases are stored separately. So if you want to apply the procedure to
multiple files simultaneously you do not have to set up each batch processing separately.

# Add or Substract Two Datasets

SpectraFox also allows to add or substract two datasets from two different files from each other.
This may be helpful to determine differences between two spectra.

To start the summation tool you have to select two spectroscopy files in the list
of the [data browser](DataBrowser). Then open the menubar on top of the list, and click on the following button:

[[images/ContextMenuSummationOfTwoDataset.png]]

The tool that opens is divided into different areas:

[[images/DataSummationOfTwoDatasets.png]]

- In \(A\) and \(B\) you select the two data columns that should be summed. This can also be done in the right panel next to \(C\).
- The factor with which the first data column is added to the second can be determined in \(C\).
- In \(D\) you can check the result.

