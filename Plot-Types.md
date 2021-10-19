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