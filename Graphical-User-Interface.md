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

<img src="https://github.com/hnolCol/instantclue/blob/master/img/LoadSaveDataDesc.png" height="70%" width="70%">


## Data

This widget displays the currently selected data frame by its column headers/names, which are separated by their data type. There are three data types in Instant Clue namely: *Numeric Floats* (decimal point) such as 1.2 or 2000.23, *Integers* such as 2 or 4000 and *Categories* containing all text/string type columns. It is essential that the parameter for reading a file is setup correctly otherwise the software will not be able to define the type of the columns correctly. As an example, your operating system is using ',' as a decimal point, but InstantClue reads the txt file assuming that a "." separates floating numbers. In then end, the columns containing numeric values such 1,3 (comma as decimal point) will end up in the *Categories*. Please go to the tutorial page [Load files](https://github.com/hnolCol/instantclue/wiki/Load-files) for a detailed introduction to how to load several types of data into Instant Clue correctly. 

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

The so called slice & marks frame/box contains an icon collection called "Slice data" in the top row, which can be used to slice and select data. The functionality is as follows:
* Select: Click opens a context menu that allows for selection of a size that is used for hover selection in specific plot types (such as scatter plot and hierarchical clustering). Users can choose from:
  * Point Selection (single point/data row selection)
  * Rectangle Selection (small (2%), middle (5%), huge (10%) and extra huge (15%). The per cent indicates the size of the rectangle given as a fraction of the axis (x and y axis). Therefore, the width and height are equal in terms of pixels but not in terms of data range. 
* Split Data: Icon with a filter and 3 equally sized rectangles indicating that the dataset will be split based on categorical values in a column. To perform the data split, drag a **categorical** column on to the icon. The following will be performed: Find all unique categories in the specific column, split the data set based on those categories (unique values) and them to the Data Frame Selection. Example: Load from the example data the famous Iris.txt dataset. Drag the column "class" onto the split data icon. The column contains three unique classes of the iris flower: Iris-setosa, Iris-versicolor, and Iris-virginica. The data will be split by the unique values into three new data frames. 
**Important note**: In InstantClue the categorical value "-" will be treated as a negative set. Therefore this operation will ignore the unique value "-". More accurately, it will ignore the string that is provided in the settings as the "nanString" which defaults to "-". This behaviour can be changed by going to the Settings (bottom-right) dialog and selecting "Data". There is a parameter called *data.quick.susbset.ignore.nanString* which is set to True by default. Change this to False to include these string (e.g. categories) in the data split.
* Filter Icon. 


# Receiver Boxes and Main Figure Frame


# Plot option Frame




