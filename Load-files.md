In this section, we will explore how to setup the parameters for loading a txt-file in a way that it matches your data file. This is essential because Instant Clue will otherwise not be able to identify the data type of data in the columns correctly. 

You have the following options of how to load data into InstantClue:

1.  Using the + button in the Load Files frame, which will open a file dialog. The file type is then inferred from the file extension. 
2.  Drag & drop a file from the finder(Mac OS) or Explorer (Windows) onto the + button or into the Data Frame Treeview. (see figure below).
3.  Copy data from Excel or a Text editor to the clipboard using Cmd-c (Mac OS) or Ctrl-c (Windows) and click on the Data Frame Treeview followed by Cmd-v (Mac OS) or Ctrl-v (Windows). **Important, to be able to read data from clipboard, the load.file.ecoding parameter (see below) must be set to _utf-8_**. 

<img src="https://github.com/hnolCol/instantclue/blob/master/img/_loadFiles.png" height="65%" width="65%">

> *Importantly, independent of the method the parameters for reading files will be the same. To modify those, please go the Settings dialog and then selected "Load File" from the combobox (see figure below).*

### Setting details 
* **load.file.encoding**. Select the encoding. Defaults to utf-8.

* **load.file.skiprows**. Number of rows to skip. This might be useful, if your file contains extra rows in the beginning that should be ignored by Instant Clue. 

* **load.file.float.decimal**. The string by which decimal points are separated. The available options are '.' and ','

* **load.files.na.values**. This parameter allows you to define strings that should be considered as NaNs (not a number). For example, if you are running excel in your native language (let's assume German) then an error from a formula for some calculation that returns a numeric float would be indicated by #WERT! When using the default settings, columns that contain such a value in any cell will be considered as *Categories* because InstantClue doesn't know what such a string would mean. However, after adding #WERT! to default: #VALUE!;#DIV/0!;#WERT! (please not that they are separated by a semicolon) Instant Clue will recognise the column as Numeric Float. Please note that the following values are always considered as NaN: ‘#N/A’, ‘#N/A N/A’, ‘#NA’, ‘-1.#IND’, ‘-1.#QNAN’, ‘-NaN’, ‘-nan’, ‘1.#IND’, ‘1.#QNAN’, ‘<NA>’, ‘N/A’, ‘NA’, ‘NULL’, ‘NaN’, ‘n/a’, ‘nan’, ‘null’. However, you cannot edit them. 

* **Object Replace String**. This parameter defaults to '-' and indicates that if there is categorical column (strings) which has missing values (e.g. categorical na) then this string value will be used to replace those values. Importantly, this parameter value is global and will also be used when annotating categories by using specific filters. 

<img src="https://github.com/hnolCol/instantclue/blob/master/img/_loadFilesSettings.png" height="50%" width="50%">

***

### When things go wrong. 

It is very frustrating if the first simple step of your amazing analysis is not working as expected. To assist you in loading your files, we list below certain settings parameter with table examples that could help you. If you have further problems please post a [GitHub issue](https://github.com/hnolCol/instantclue/issues) and we will try to help you as fast as possible. 

### Setting examples

#### load.file.na.values

In this short example, we will explore how to use the **load.file.na.values** parameter. Consider the txt file below in which we have two columns. The first column contains Numeric Floats, but also missing data indicated by NaN and Filtered. By default the Float Column will be considered to be Categorical/Text Column since Instant Clue does not know that Filtered is presenting a missing number.

| Float Column  | Text Column |
| ------------- | ------------- |
| 2.5 | Gene1  |
| NaN  | Gene2  |
| Filtered  | Gene3  |
| 5.0  | Gene5  |
| 4.2  | Gene5  |

To successfully upload such a file, we need to modify the **load.file.na.values** parameter from **#VALUE!;#DIV/0!** to **#VALUE!;#DIV/0!;Filtered**. After this simple change, the Float Column will be identified correctly and added the Numeric Floats Table. This setting will be saved and used even after closing the software. 

#### load.file.float.decimal

Consider the table below, it looks very similar to the table from the previous example. However, the numeric float decimal separator is a comma (,) instead of point (.). Loading the file using the default settings will unexpectedly define the Float Column as a Text/Categorical column. After setting **load.file.float.decimal** to comma (,). The file will be loaded correctly. 

| Float Column  | Text Column |
| ------------- | ------------- |
| 2,5 | Gene1  |
| NaN  | Gene2  |
| 4,2  | Gene3  |
| 1,0  | Gene5  |
| 3,8  | Gene5  |




Upon loading the file, the data tree view display the file by its column names. Double check the datatype of the columns. 
