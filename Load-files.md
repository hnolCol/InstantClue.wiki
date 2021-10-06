In this section, we will explore how to setup the parameters for loading a file in a way that it matches your data file. This is essential because Instant Clue will otherwise not be able to identify the data type of the columns correctly. 

You have the following options of how to load data into InstantClue:

* Using the + button in the Load Files frame, which will open a file dialog. The file type is then inferred from the file extension. 
* Drag & drop a file from the finder(Mac OS) or Explorer (Windows) onto the + button or into the Data Frame Treeview. (see figure below).
* Copy data from Excel or a Text editor to the clipboard using Cmd-c (Mac OS) or Ctrl-c (Windows) and click on the Data Frame Treeview followed by Cmd-v (Mac OS) or Ctrl-v (Windows)

*Importantly, independent of the method the parameter for loading the files will be the same. To modify those you have to go first to the Settings and then selected "Load File" from the combobox (see figure below).*

* **load.file.float.decimal**. The string by which decimal points are separated. The available options are '.' and ','

* **load.files.na.values**. This parameter allows you to define strings that should be considered as NaNs (not a number). For example, if you are running excel in your native language (let's assume German) then an error from a formula for some calculation that returns a numeric float would be indicated by #WERT! When using the default settings, columns that contain such a value in any cell will be considered as *Categories* because InstantClue doesn't know what such a string would mean. However, after adding #WERT! to default: #VALUE!;#DIV/0!;#WERT! (please not that they are separated by a semicolon) InstantClue will recognise the column as Numeric Float. 

* **Object Replace String**. This parameter defaults to '-' and indicates that if there is categorical column (strings) which has missing values (e.g. categorical na) then this string value will be used to replace those values. Importantly, this parameter value is global and will also be used when annotating categories by using specific filters. 

