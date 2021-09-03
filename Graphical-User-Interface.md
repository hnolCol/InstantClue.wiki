
# Graphical User Interface

In this section, we will explore the graphical user interface (GUI) of InstantClue. Each function particular useful widget will be explained in detail. We will go through individual settings as well at the end of this page.

On the left side of the GUI you will find several boxes that can be closed and open to ensure good visibility. The image below indicates the areas, each of which will be discussed below.

## Load & Save Data

## Data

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


<img src="https://github.com/hnolCol/instantclue/blob/master/img/QuickSelectDesc.png" height="50%" width="50%">
### Context menu 


### Interaction with other widgets

The below shows in the interaction with the LiveGraph Widget as well as the Graph. An omitted functionality is that if you are using QuickSelect in 'Mask' mode, the data view will display the filtered (masked) data.

<img src="https://github.com/hnolCol/instantclue/blob/master/img/QuickSelectLiveGraph.png" height="50%" width="50%">

## Live Graph

The LiveGraph widget is used to display a current selection of data. The following steps are required:
* Add data to the LiveGraph: Drag & Drop columns from the [Numeric Floats Box](https://github.com/hnolCol/instantclue/wiki/Graphical-User-Interface#Data) on the LiveGraph. 
* Choose the plot type that you would like to use for visualisation. 
* The LiveGraph widgets responds to selection of data in 
   * Graph (Scatter, hierarchical clustering)
   * Quick Select Widget (see above)
   * Data View (see above)

## Analysis


