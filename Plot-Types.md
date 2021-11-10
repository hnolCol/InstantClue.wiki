In this section we will explore the available plot types in Instant Clue. For each, you will find a **Requirements** section which indicates the required number of columns but also the limiting number of columns. Additionally, you will find an explanation of the individual settings that are specific for the plot type. Settings that affect all plot types such as the font size of the axis or tick labels, the background of an axis etc are discussed in this [tutorial](https://github.com/hnolCol/instantclue/wiki/Chart-Appearance-Settings-(Font-size,-ticks,-grids..)).

Here, we will use the included Tutorial Data to use the functionality of each plot type ([example Data?](https://github.com/hnolCol/instantclue/wiki/Example-Data)). 

1. [Lineplot](https://github.com/hnolCol/instantclue/wiki/Plot-Types#lineplot)
2. [Pointplot]()
3. [Scatter plot](https://github.com/hnolCol/instantclue/wiki/Plot-Types#scatterplot)
4. [XY-plot]()
5. [Scatter matrix]()
6. [Barplot](https://github.com/hnolCol/instantclue/wiki/Plot-Types#barplot)
7. [Boxplot](https://github.com/hnolCol/instantclue/wiki/Plot-Types#boxplot)
8. [Violinplot](https://github.com/hnolCol/instantclue/wiki/Plot-Types#violinplot)
9. [Hierarchical clustering](https://github.com/hnolCol/instantclue/wiki/Heatmap---Hierarchical-Clustering) (separate page)
10. [Correlation matrix]()
11. [Cluster plot]()
12. [Countplot](https://github.com/hnolCol/instantclue/wiki/Plot-Types#countplot)
13. [Wordcloud](https://github.com/hnolCol/instantclue/wiki/Plot-Types#wordcloud)


## Lineplot
> **Requirements**: Lineplots require at least **2** Numeric Float column and can handle up to **2** Categorical columns.

## Pointplot 
> **Requirements**: Pointplots require at least **1** Numeric Float column and can handle up to **1** Categorical columns.

## Scatterplot 
> **Requirements**: Scatterplots require at least **1** Numeric Float column and can handle up to **2** Categorical columns.


## XY-plot
> **Requirements**: XY-plots require at least **1** Numeric Float column and can handle up to **1** Categorical column.

The XY-plot visualises values of two columns similar to a scatter plot. However, the XY-plot is designed to 
* plot lines between data points
* use a single column as the x-axis value

hence it is especially useful to plot profiles in long format. As an example for an input dataset we will use the following table to demonstrate the versatile settings of the XY plot. We recommend to go first to the **Setting Detail** section since we use example plots with specific settings. 

| Column_01  | Column_02 | Column_03 | Column_04 |
| ------------- | ------------- |------------- |------------- |
| 2.0  | 0.4  | 1.0 | 0.65  |
| 4.0  | 0.84  | 1.1 | 1.3  |
| 8.0  | 1.0  | 1.3  | 1.28  |
| 12.0 | 0.75  | 1.7  | 1.4  |

Below, find a MainFigure made in InstantClue of the XY Plot with different settings using the small example dataset.
<img src="https://github.com/hnolCol/instantclue/blob/master/img/XY_plot.png" height="80%" width="80%">

The plot series in the first row (a-c) is plotted using the settings **xy.plot.against.index** = False and **xy.plot.single.x** = True and **xy.plot.separate.column.pairs** = True. This means that the first column is used for the x-axis for all other added columns.
The second row (d-g) uses **xy.plot.against.index** = True, which means that each value is plotted against the row number (0-3). Of note, if you sort the table in a different way the plot will change since the data are not sorted prior plotting. 
The plot in subplot **h** uses **xy.plot.separate.column.pairs** = False and **xy.plot.single.x** = True, which combines individual lines for the columns 2-4 (y-axis) against column_01 (x-axis). 
For subplot **i** the parameter **xy.plot.single.x** was set to False. We hope that these examples show of the XY-plot can be used in different ways. 
> It should be noted that the axis limits are set individually for the data series that it is showing and not aligned throughout subplots. To set equal axis limits use the context menu of the main figure .. Axis limits ... _Set equal axis limits in subplots_ or _Set equal y-axis limits in subplots_.

We will now explore the stem mode. For the next plot we have set **xy.plot.separate.column.pairs** = True, **xy.plot.stem.mode** = True and **xy.plot.against.index** = True resulting in 4 subplots displaying the example data in a stem plot.

<img src="https://github.com/hnolCol/instantclue/blob/master/img/XY_plot2.png" height="80%" width="80%">

### Setting Details

The XY-plot can be used for multiple visualisation techniques as shown above. Each parameter is shown below:

* **xy.plot.separate.column.pairs** [bool:: True,False]:  If enabled, each pair (x/index and y columns) will be plotted in a separate axis.
* **xy.plot.against.index** [bool:: True,False]: If enabled, all columns in the receiver box will be plotted on the y-axis. The x-axis is just the row number for each column. 
* **xy.plot.single.x** [bool:: True,False]: If enabled, the XY-plot will use the first column in receiver box as a x-value for all other columns which will be then plotted on the y-axis. Please see the example above for more information. This setting is ignored if **xy.plot.against.index** is set tot True.
* **xy.plot.show.marker** [bool:: True,False]: If enabled, for each data point a marker will be rendered. 
* **xy.plot.stem.mode** [bool:: True,False]: If enabled, the data will be displayed in a stem mode. This means that for each datapoint, a line will be drawn from the **xy.plot.bottom.stem** value to the data value at the given x-value.
* **xy.plot.bottom.stem** [float] The bottom of the stem line. Defaults to 0.
* **xy.plot.marker** [str] The marker style. Only applicable if **xy.plot.show.marker** is True.
* **xy.plot.marker.edge.width**
* **xy.plot.line.style** [str] The linestyle (solid, dashed..) of the line.
* **xy.plot.linewidth** [float] Linewidth of the line in pixel. 
* **xy.plot.alpha** [float] The transparency of the marker and line.



## Scatter-matrix
> **Requirements**: A scatter-matrix requires at least **1** Numeric Float column and can handle up to **1** categorical column.

## Barplot

> **Requirements**: Barplots require at least **1** Numeric Float column and can handle up to **3** Categorical columns.

### How to change the error bar metric and design.

### How to change the color. 


## Boxplot 
> **Requirements**: Boxplots require at least **1** Numeric Float column and can handle up to **3** categorical columns.


## Violinplot
> **Requirements**: Boxplots require at least **1** Numeric Float column and can handle up to **3** categorical columns.


## Heatmaps/ Hierarchical clustering

> **Requirements**: Heatmaps require at least **1** Numeric Float column and can handle no categorical columns.
Due to the complexity of the settings and the options, we have moved the introduction to the heat map to a separate [page](https://github.com/hnolCol/instantclue/wiki/Heatmap---Hierarchical-Clustering). 

## Countplot
 
> **Requirements**: Countplots require at least **1** Categorical column. Numeric Float columns are ignored.


#### Example (Tutorial Data 02)

The countplot can only be used with categorical columns (anythin that is not an integer or float). In case of a single categorical column, the countplot displays the occurance of each unique value. The countplot is particular useful, when using multiple categorical colums, each combination of unique values in all columns is considered and displayed. The combinations are indicated by connecting categorical values below the barplot (see example below). Of note, the QuickSelect (see below) works with the countplot in such way, that hovering over the connection lines, will show the underlying rows in the QuickSelect widget.
An example is shown below using the Tutorial_Data_02.txt finding the overlap of mitochondrial proteins and proteins that were found to be significantly regulated. To find the mitochondrial proteins, drag & drop the column header "GOCC name" to the filter icon, and type "mitochondrion" into the search field. Select the GO term and click the check button. A new columns is created assigning rows containing the category "mitochondrion" by a "+" sign. Drag & Drop the columns "t-test SignificantS277A_CTRL" and "mitochondrion:GOCC name" to the reviever box (Catgerories) and the countplot shown below appears.

An example plot is shown below:

<img src="https://github.com/hnolCol/instantclue/blob/master/img/countplot.png" width = "60%">

## Wordcloud

> **Requirements**: Boxplots require exactly **1** Categorical column. Numeric Float columns are ignored.

The word cloud is generate based on the [wordcloud package](https://github.com/amueller/word_cloud). If you are using this type of chart, please acknowledge amueller's (Andreas Mueller) work. WordClouds have become less on-vogue but many users requested this type of chart. Input is a simple categorical column. You can find unique values by spliting the text in each row first using a specific string (customizable in the settings) or just merge the text to each other. An idea would be to visualize occurance of GO terms (but any other text like data can be used) as shown below. 

<img src="https://github.com/hnolCol/instantclue/blob/master/img/wordcloud.png" width="50%">