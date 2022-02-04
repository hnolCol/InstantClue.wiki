# Data Filtering

In this section, we will discuss the filtering options. In general, we distinguish between filtering procedure of numeric data [Numeric Floats Filtering](https://github.com/hnolCol/instantclue/wiki/Filtering#numeric-filtering) and categorical data [Categorical Filtering](https://github.com/hnolCol/instantclue/wiki/Filtering/_edit#categorical-filtering). 

## Numeric Filtering

### Define filter column by column 
You can find the numeric filtering task in the context menu (Numeric Floats Columns -> Filtering -> Numeric Filtering) or by drag & drop of column headers (Numeric Floats) to the Filter icon. 

### Define one filter for multiple columns
Image you would like to filter multiple columns based on the same criteria such as values in all columns must be > 25. To do this in a fast manner, we established the **Numeric Filter (Selection)** functions. You can find it in the context menu: Numeric Floats Columns -> Filtering -> Numeric Filtering (Selection). A dialog window will be shown allowing you to set the following properties:

* **Selected columns:** Columns that were selected when the dialog opened, which can be altered by clicking on the label.
* **Filter mode:** Here you have two options: a) 'On individual columns' and b) 'On columns metric'. The filter mode 'On individual columns' applies the filter to each column individually. The filters for each column are then _combined_ using the operator (and or or) if _Annotate Matches_ and _Subset Matches_ is used (see below). The filter mode  'On columns metric' first combines the column row-wise and applies then the filter. For example, if the metric is 'mean', first the row-mean is calculated and then the filter is applied (for example > 25). 
* **Filter metric:**  Metric that should be used to combine the columns. Disabled and ignored if *Filter mode* is 'On individual columns'.
* **Operator:** How to combine the results for the column specific filtering using the _and_ (all=True) or _or_(any=True) operator.
* **Filter type:** Type of filter: 'Greater than', 'Smaller than', 'In between', 'Not Between', 'n largest', 'n_smallest'.
<img src="https://github.com/hnolCol/instantclue/blob/0.11.1/img/numericSubsetFilter.png" height="50%" width="50%">

The result of the filtering can also be selected by you. There are three options for this type of filtering.
* **Annotate Matches:** Matching rows are annotate using a '+' sign
* **Subset Matches:** Matching rows are subsetted and a new data frame is added. 
* **Set NaN:** Matching rows are set NaN. If you are using the 'On columns metric' filter mode. NaN will be set for matching rows in all columns.  
 

## Categorical Filtering

In general the result of a categorical filtering can be:
* Annotation column indicating matches by a "+" sign or by the search string.
* A new data frame containing the data rows that match the filtering.

### Categorical Filtering

Categorical filtering was designed initially to enable filtering of Gene Ontology terms. Gene ontology terms usually occur like this: "membrane;mitochondrion". In InstantClue each of these terms is considered as a category (e.g. "membrane" and "mitochondrion"). Therefore the categorical filtering requires a proper definition of the separator (here ";"). However, the categorical filtering works naturally also for signal category entries (e.g. if the separators does not occur at all in the row).

The Filtering dialog (as shown below) contains a field in which you can enter the desired semicolon. After refreshing, the detected categories are shown in the table below as the identified categories. 

You can search for categories, please note that the table updates only after a total string length of 3 (e.g. three letters). 
Furthermore, the filtering can either result in an additional column or a new dataset. 

### Custom Categorical Filter 

The custom categorical filter is very similar to the categorical filter however multiple categorical columns can be used. When using drag & drop on the filter icon, the custom categorical filter is automatically utilised. 

### Find Strings

Compared to the categorical filter, the 'Find String' functionality is comparable to a simple string search in spreadsheet software tools such as excel. In Instant Clue however the options are more flexible, allowing you to search for multiple strings and also to annotate the search string. This powerful function will be discussed below. 

#### Single Search String

If the checkbox **Annotate matches by search string** is enabled, matching rows (e.g. that contain the string) will be annotated by the search string itself. When disabled, matches will be annotated simply by a "+" sign.
 

#### Multiple Search Strings

The pattern for searching multiple strings in the desired categorical column is:

"String1","String2" meaning that each search string must be encapsulated in quotation marks.









