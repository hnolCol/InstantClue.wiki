In this section we collected frequently asked questions which can be of very different topics but can facilitate a quick introduction of InstantClue to new users. Here is an overview of the questions.

**FAQs**
  * [How can I save/load a session?]()
  * [What is a grouping and how can I use them to compare two groups (such as WT and KO)]()
  * [How to change change charts appearance (label size, font, ticks)]()
  * [How to plot a volcano plot?]()
  * [How to filter for categorical values such as Gene Ontologies?]()
  * [How can I subset Gene Ontology terms and visualise enrichments?]() 
  
# How can I save/load a session?





# How to plot a volcano plot? 

First let's define what a [volcano plot](https://en.wikipedia.org/wiki/Volcano_plot_(statistics)) is; Technically it is a scatter plot using the log transformed fold change (x-axis) versus -log 10 transformed p-value (y-value). A [p-value](https://en.wikipedia.org/wiki/P-value) is the probability of obtaining test results at least as extreme as the results actually observed, under the assumption that the null hypothesis is correct. In science, a t-test is often used to compare two groups. If the p-value is lower (often a cutoff of 0.05 is used) the more likely it is that there is a difference between the groups. A -log10 transformation is useful because it puts the "interesting area" (for example: between 0.0000000001-0.05 to 1.3 - 10) into a wider range. Hence, this transformation results in data points with low p values (highly significant) appearing toward the top of the plot. The x axis is the logarithm (base 2) of the fold change between the two conditions. The log2 of the fold change is used so that differences in both directions (down and up regulation) appear in equal distance from the center (0 - since log(1) = 0) . Visualisation of features in such way results in two regions of interest in the plot: those points that are found toward the top of the plot that are far to either the left- or right-hand sides. Those features are the most regulated ones and represent likely the (in context of omics) the biological significant features (proteins/genes).

Next let's explore how to plot a volcano plot in Instant Clue. 

### I want to calculate the pairwise comparison between groups in Instant Clue 


### I have already calculated the pairwise comparison between groups (for example: WT vs WT)


# How to change change charts appearance (label size, font, ticks)?

Instant Clue allows to change almost all settings for the appearance of the charts. The software uses the plotting library matplotlib. Therefore the Settings tab is called [matplotlib](https://matplotlib.org). Changing any of the parameters will affect all charts. 
Below is a figure that shows how to get to the Settings. Tip: Hover over the parameter name to get more information (tooltip). 

<img src="https://github.com/hnolCol/instantclue/blob/master/src/main/python/icons/matplotlibSettings.png" height="35%" width="35%">

# How to filter for categorical values such as Gene Ontologies?


# How can I subset Gene Ontology terms and visualise enrichments?

  
