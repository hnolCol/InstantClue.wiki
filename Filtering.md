# Data Filtering

In this section, we will discuss the filtering options. In general, we distinguish between filtering procedure of numeric data (Numeric Floats) and categorical data (Categories). 

## Numeric Filtering

You can find the numeric filtering task in the context menu (Numeric Floats Columns -> Filtering -> Numeric Filtering) or by drag & drop of column headers (Numeric Floats) to the Filter icon (see figure below). 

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









