## The purpose

The InstantClue graph share web application is a tool which under development. The purpose of such a web application is to allow users to share and publish graphs. Initially, the idea was pursued because of static graphs in a scientific publication is hard to explore, for omics data you will have to go and find the accompanied supplementary table. Hence, we hypothesised that graphs such as a volcano plot that contains far more information then can be transferred in a static plot (you can simply not label all data points in a scatter with > 8000 data points) could be easily share via a short link (url). This link should then be inserted into figure legend of a paper and allows reads to click on it and be redirected to a live-version of the graph in the InstantClue Web application that allows to explore every aspect of the underlying data. 
The image below describes the general workflow. There is no login required with your personal information such as an mail address. However, once you open InstantClue on you computer for the first time an app-id is created which is used to share graphs in a graph-dependent way. 

<img src="https://github.com/hnolCol/instantclue/blob/master/img/WebAppWorkflow.png" height="50%" width="50%">


## How to share a graph from InstantClue

### AppID Verification

### Sharing a graph

The plot types that can currently be shared are 
1. Scatter plot and
2. Hierarchical clustering / heat map. 

If one of these plot types was used, opening the graph/chart context menu will allow you to select *Share Graph*, which opens a dialog window (shown below). 

<img src="https://github.com/hnolCol/instantclue/blob/master/img/WebAppWorkflow.png" height="50%" width="50%">


### Share Settings

* *New graph/ Update graph*
* *Title*
* *Subtitle*
* *Project/Experiment Information*
* *Text is markdown*
* *Graph valid till*





## How to import graph data into Instant Clue from the web application?

Usefully, the underlying data of shared graphs can also be directly loaded into Instant Clue. Each graph in the web application has a specific ID. This *graphID* is unique and is visible in the link *instantclue.de/s/<graphID>*. Hence, the graphID parameter can be used to import data from the web application into the Instant Clue standalone software by following these steps:
* Go to *Share* menu and click on *Retrieve Data*.
* Enter the *graphID* and click **Ok**. 
* Optional: If the graph is protected by a password. Instant Clue will ask you to enter the graph specific password. 
* The data will be loaded into InstantClue as a new data frame with the name **GraphData(<graphID>)**.

This procedure does not required a verified appID (see above). 

