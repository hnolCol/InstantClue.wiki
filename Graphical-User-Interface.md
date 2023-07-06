In this section, we will explore the graphical user interface (GUI) of InstantClue. Each function particular useful widget will be explained in detail. We will go through individual settings as well at the end of this page.

On the left side of the GUI you will find several boxes that can be closed and open to ensure good visibility. The image below indicates the areas, each of which will be discussed below.

### Content
* [Data Frame](https://github.com/hnolCol/instantclue/wiki/Graphical-User-Interface#data--and--analysis--frame) 
* [Slice & Marks](https://github.com/hnolCol/instantclue/wiki/Graphical-User-Interface#slice--marks-frame) 
* [Receiver Boxes & Main Figure](https://github.com/hnolCol/instantclue/wiki/Graphical-User-Interface#receiver-boxes-and-main-figure-frame) 
* [Plot/Graph options](https://github.com/hnolCol/instantclue/wiki/Graphical-User-Interface#plot-option-frame)

# Data and Analysis Frame 

## Load & Save Data

The Load & Save Data box contains widgets to load files (txt, tsv, csv, xlsx files). Additionally, you can save and load InstantClue sessions.
Additionally, you can view the data in a spread sheet format (see image below). 

<img src="https://github.com/hnolCol/instantclue/blob/master/img/LoadSaveDataDesc.png" height="85%" width="85%">


## Data Treeview
### Introduction
This widget displays the currently selected data frame by its column headers/names, which are separated by their data type. There are three data types in Instant Clue namely: *Numeric Floats* (decimal point) such as 1.2 or 2000.23, *Integers* such as 2 or 4000 and *Categories* containing all text/string type columns. It is essential that the parameter for reading a file is setup correctly otherwise the software will not be able to define the type of the columns correctly. As an example, your operating system is using ',' as a decimal point, but InstantClue reads the txt file assuming that a "." separates floating numbers. In then end, the columns containing numeric values such 1,3 (comma as decimal point) will end up in the *Categories*. Please go to the tutorial page [Load files](https://github.com/hnolCol/instantclue/wiki/Load-files) for a detailed introduction to how to load several types of data into Instant Clue correctly. 
### Context Menu 
Numerous transformations and calculations (including dimensional reduction) can be performed from the context menu which is shown upon right-click on any column header name. Notably, the content of the menu depends on the data types showing only suitable functions to you. 
The context menu is relatively complex and therefore, we have created a [separate tutorial page](https://github.com/hnolCol/instantclue/wiki/Context-Menu). 

### Topbar

#### Data Frame Menu

The menu allows you to
* Define, delete and activate [groupings](https://github.com/hnolCol/instantclue/wiki/Groupings)
* Rename data frames (especially useful when using pasting to load data into Instant Clue)
* Correlate features of multiple data frames (for example proteins vs transcripts vs metabolites)
* Proteomics toolkit
  * Create sample lists
  * Start Protein/Peptide view

#### Find & Replace

The Find & Replace Dialog allows to perform find & replace procedure within the column headers but also within the data. 
Usefully, you can define multiple strings to perform several replacements in a row. Be aware that replacements are performed sequentially. To enable the sequential replacement the following has to be fulfilled:
* The _search strings_ must be separated by a comma and the individual search strings must be in quotes. For example: "dog","Dogg".
* If you entered multiple search strings, the number of _replace strings_ must match exactly (e.g. for the example above, we must specify two replace strings such as "cat","kitty". Then "dog" will be replaced by "cat" and "Dogg" will be replaced by "kitty". Alternatively, you can also specify a single *replace string* such as "catty" (no "" actually required here). Leading to the replacement of "dog" and "Dogg" by "catty". This also works for numeric data. 

An important setting is the *Entire match* bool. If enabled, the replacement will only be performed if the entire string matches. Assuming you defined the search string "dog" and the *replace string" as "cat". In you data column you have something like ["dog","doggy","kitty-dog"]. With **enabled** *entire matching* the expected result is ["cat","doggy","kitty-dog"] if **disabled** the expected result would be ["cat","catgy","kitty-cat"]. 


## Quick Select

### General introduction/modes

The Quick Select widget was introduced only recently and it is supposed to fulfil the following task/needs. We distinguish between two modes: 'annotation' and 'masking'. 
* _annotation mode_
  * Easy searching of particular entries (for example genes, proteins)
  * Annotation of numerous entries in every plot type.
  * Saving/Loading the list of selected features in other sessions
* _masking mode_
  * Filtering of data by selection (all others will be masked). 
  * Saving/Loading the list of selected features in other sessions

Additionally to the two modes, the Quick Select can also read data in different ways.
* Raw values; each single row of the data will be displayed in the QuickSelect view. Duplicates are not filtered out and the data are not sorted in any way. This mode is suitable to annotate or mask single rows. Example: you have created a fantastic scatter plot and want to display a specific entry such as a protein. 
* Unique values with split string

The image below indicates the functionality of the individual buttons

<img src="https://github.com/hnolCol/instantclue/blob/master/img/QuickSelectDesc.png" height="45%" width="45%">

The data are from the Tutorial Data 02 using the Gene names column and _raw value data_ as well as _annotation mode_.

### Context menu 

The context menu allows for the following option (just right click on the frame containing the feature names):

* Save/Load/Delete Selection: Feature selection can be saved and deleted and of course loaded from the context menu. Please note that the matching is done by simply comparing the string. Therefore, if you have multiple features with the same name, upon loading all of these features will be annotated. 
* Selection from..: Let's assume you have a long list of Genes that you would like to annotate in your scatter plot. This function allows you to copy data from a spreadsheet software such as Excel. Go to excel and copy the list of names (Ctrl/Cmd+c) and go to the Quick Select context menu and select: _Selection from .. - Clipboard_. Instant Clue reads the data from clipboard and compares the data to the data in the Quick Select widget. Matching features will be selected. 
* Annotate select in scatter plot: If you have created a scatter plot you will notice that the selection of the Quick Select widget is displayed by coloured points. In Scatter plots, you can additionally annotate these points by the data in the Quick Select widget (e.g. if you have drag & dropped the Gene names column onto the Quick Select widget, then these data will be used for annotation. 
* Deselect all: Simply deselect all.


### Interaction with other widgets

The below shows in the interaction with the LiveGraph Widget as well as the Graph. An omitted functionality is that if you are using QuickSelect in 'Mask' mode, the data view will display the filtered (masked) data.

<img src="https://github.com/hnolCol/instantclue/blob/master/img/QuickSelectLiveGraph.png" height="50%" width="50%">

## Live Graph

The LiveGraph widget is used to display a current selection of data(see image below). The dashed line describes the median of the utilised data, the dark grey are indicates the the inter quantile range (IQR) between the 25% and 75% quantile. Additionally, the minimum and maximum values are shown by a light grey area. Of note, no filtering for outliers is performed and therefore the light grey area min/max values might not be identical to min/max values shown in standard boxplot. The following steps are required:
* Add data to the LiveGraph: Drag & Drop columns from the [Numeric Floats Box](https://github.com/hnolCol/instantclue/wiki/Graphical-User-Interface#Data) on the LiveGraph. 

<img src="https://github.com/hnolCol/instantclue/blob/master/img/LiveGraphDesc.png" height="50%" width="50%">


* Choose the plot type that you would like to use for visualisation. 
* The LiveGraph widgets responds to selection of data in 
   * Graph (Scatter, hierarchical clustering)
   * Quick Select Widget (see above)
   * Data View (see above)

## Analysis



# Slice & Marks Frame
The Slice & Marks Frame is shown in the following figure and the functionality is explained below.
 
<img src="https://github.com/hnolCol/instantclue/blob/master/img/SliceMarksFrame.png" height="30%" width="30%">

As illustrated in the figure, the top row of icons ("Slice data") are used to select or filter the currently selected data frame, while the second row of icons (Marks) contain icons which are used to modify the current graph (e.g. encoding values in a column by size, color, marks) or to label certain data points by using labels or tooltips. The drag & drop functionality indicates, if these icons accept drag & drop events from the Data Treeview. 

### Slice Data 

* **Select:** Click opens a context menu that allows for selection of a size that is used for hover selection in specific plot types (such as scatter plot and hierarchical clustering). Users can choose from:
  * Point Selection (single point/data row selection)
  * Rectangle Selection (small (2%), middle (5%), huge (10%) and extra huge (15%). The per cent indicates the size of the rectangle given as a fraction of the axis (x and y axis). Therefore, the width and height are equal in terms of pixels but not in terms of data range. 
* **Split Data:** Icon with a filter and 3 equally sized rectangles indicating that the dataset will be split based on categorical values in a certain categorical column (e.g. only column names from the *Categories* can be drag & dropped onto this icon). To perform the data split, drag a **categorical** column on to the icon. The following will be performed: Find all unique categories in the specific column, split the data set based on those categories (unique values) and them to the Data Frame Selection. Example: Load from the example data the famous Iris.txt dataset. Drag the column "class" onto the split data icon. The column contains three unique classes of the iris flower: Iris-setosa, Iris-versicolor, and Iris-virginica. The data will be split by the unique values into three new data frames. 

<img src="https://github.com/hnolCol/instantclue/blob/master/img/quickSubsetDataDesc.png" height="35%" width="35%">

**Important note**: In InstantClue the categorical value "-" will be treated as a negative set. Therefore this operation will ignore the unique value "-". More accurately, it will ignore the string that is provided in the settings as the "nanString" which defaults to "-". This behaviour can be changed by going to the Settings (bottom-right) dialog and selecting "Data View". There is a parameter called *data.quick.subset.ignore.nanString* which is set to True by default. Change this to False to include these string (e.g. categories) in the data split. 

* **Filter:**


### Marks

* **Color:**
* **Size:**
* **Marker:**
* **Labels:** Drag & drop one or multiple column header(s) from the Treeview onto this icon to enable labelling of certain data. Works currently only for scatter plots and hierarchical clustering. In scatter plots; after drag & drop you can select certain points in a scatter plot and label will appear which can be dynamically moved around and deleted using right-click. The appearance of the label (size, font, etc) and the arrow can be modified in the Settings Dialog selecting *Annotations* from the Combobox. The settings are shown and explained below.

<img src="https://github.com/hnolCol/instantclue/blob/master/img/AnnotationSettings.png" height="65%" width="65%">

* *arrowColor:* hexCode color of the arrow.
* *arrowStyle:* arrow style. Please see the [matplotlib documentation](https://matplotlib.org/stable/tutorials/text/annotations.html#id26) for more information.
* *annotationFontSize:* Gives size in pixel of the label
* *annotationFontFamily:* Font family. In the image you can observe monospaced labels as well as labels using the font Arial. 
* *multiLineAnnotation:* How should multiple labels be handled (e.g. if you drag & drop multiple columns on the label icon). Defaults to new line meaning that multiple annotations will be written into a new line. 
* *annotate.in.all.plots:* Assume that you have created multiple scatter plots next to each other (such as multiple volcano plots) and you would like to label a certain feature (gene or protein) in all of those volcano plots. If this parameter is set to True the labelling will be performed in all scatter plots. 
* *annotate.max.length:* Maximum number of characters of a label/annotation. If the string length exceeds this value, '..' will be added to the label text to indicate an incomplete labelling.
In hierarchical clustering, the labels will be directly written next the row and appear dynamically on the available space. No arrow will be drawn and the _arrowStyle_ and _arrowColor_ parameters will have no effect. Please be redirected to the hierarchical clustering tutorial for more information.
 
* **Tooltip:**. Drag & drop one or multiple column header(s) from the Treeview onto this icon to enable labelling of certain data upon mouse hovering. (e.g. hovering of a scatter point will show the underlying data in a small window). The parameters *annotationFontSize* and *annotationFontFamily* (see above) will be used to display the tooltip information. Importantly, if you have a scatter plot with thousands of data points and selection rectangle covers hundred of data points while hovering, the tooltip will show a random subset of the underlying data. 


# Receiver Boxes and Figure Frame

## Receiver Boxes

The receiver boxes are used to select the columns of your data that should be used for plotting. There are two different types of *receiver boxes*, namely; **Numeric** and **Categories**. This might seem confusing since there are three available data types in Instant Clue: Numeric Floats, Integers, and Categories. Categories are used to split the data by their categorical levels/values. 

<img src="https://github.com/hnolCol/instantclue/assets/24191910/ad85c158-6a89-4d6e-8a5f-42185803dbed" width="80%"/>


As an example, using the Iris.txt example dataset and performing the following steps:
1. Drag & Drop the numeric float column *sepal_length* into the **Numeric** receiver box. A boxplot will be shown. 
2. Drag & Drop the categorical column *class* into the **Categories** receiver box. A boxplot displaying the distribution of *sepal_length* divided into the three unique *class* levels: Iris-setosa, Iris-versicolor and Iris-virginica will be displayed. 

Let's explore why there is not **Integer** receiver box. As discussed above, numeric float columns can also be drag & dropped into the **Numeric** receiver box, while Categorical columns can exclusively be drag & dropped into the **Categories** receiver box. For Integers however there is no such strict separation.  




## Figure Frame

This will be also called main window figure in some parts of the tutorial. 


# Plot option Frame

## Plot types
This frame contains most importantly the available plot types. Depending on the current selection the receiver boxes, some plot types will not be available. A warning message will inform you if the currently selected columns are insufficient. Please not that right-click on some plot types opens a context menu which allows you to select certain options. However for a complete view of parameters please be directed to the Settings dialog (see below). Each individual plot type will explained in the [Plot Type Tutorial](https://github.com/hnolCol/instantclue/wiki/Plot-Types). Please note that depending on the addition of new plot types, you plot option frame might look slightly different. However we are trying to keep this tutorial up to date. 

## Main Figure

The **Main Figure** is a specific dialog in Instant Clue that allows you to save figures that were created in the main window. A main figure is essentially an A4 sized canvas that allows you to create chart axes which can be filled with the current graph from the main window. In such a way one can collect charts of specific size.
The main figure icon opens a new main figure window upon left-click. Right-click opens a context menu to show specific main figures. Please see the the [Main Figure Tutorial](https://github.com/hnolCol/instantclue/wiki/Main-Figure) for more details. 

## Setting Dialog



