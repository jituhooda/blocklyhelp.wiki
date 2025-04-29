InstantAR provides features that allow users to edit and display data in different ways using tables. Most table blocks require users to create tables under the "My Assets" menu on the side of the development website. Table assets can then be accessed through blockly.

# Properties

* TitleBackgroundColor
  * The background color of the table banner that contains the title.
* TitleFont
  * The title's font.
* TitleFontStyle
  * The title's font style.
* TitleFontSize
  * The title's font size.
* TitleTextColor
  * The title's text color.
* TitleTextAlignment
  * The title text alignment
* TitleTextHorizontalOverflow
  * Affects how title text is displayed when the text grows bigger horizontally than its container.
  * Options
    * Wrap
      * Extra text will go to the next line.
    * Overflow
      * Extra text will continue growing out of bounds until newlines.
* TitleTextVerticalOverflow
  * Affects how title text is displayed when the text grows bigger than the container.
  * Options
    * Truncate
      * Extra text will be cut off.
    * Overflow
      * Extra text will continue going out of bounds.
* TitleTextBestFit
  * If true, if the title text is too big to fit inside the container, shrink the font size until the entire text can fit.
* TitleHeight
  * The title banner's height.
* TitleName
  * The table name and the text that is displayed for the title.
* HeaderBackgroundColor
  * The header row's background color.
* HeaderMinHeight
  * The header row's minimum height.
* HeaderFont
  * The font for the header row text.
* HeaderFontStyle
  * The header row's font style.
* HeaderFontSize
  * The header row's font size.
* HeaderTextColor
  * The header row's text color.
* HeaderTextAlignment
  * The header row's text alignment.
* HeaderTextHorizontalOverflow
  * Affects how header text is displayed when the text grows bigger horizontally than its container.
  * Options
    * Wrap
      * Extra text will go to the next line.
    * Overflow
      * Extra text will continue growing out of bounds until newlines.
* HeaderTextVerticalOverflow
  * Affects how header text is displayed when the text grows bigger than the container.
  * Options
    * Truncate
      * Extra text will be cut off.
    * Overflow
      * Extra text will continue going out of bounds.
* RowEvenColor
  * The background color of even rows.
  * The first row's index is 0, so it's even.
* RowOddColor
  * The background color of odd rows.
  * The first row's index is 0, so it's odd.
* RowMinHeight
  * The minimum height of rows.
* RowFont
  * Row text's font.
* RowFontStyle
  * Row text's font style.
* RowFontSize
  * Row text's font size.
* RowTextColor
  * Row text's color.
* RowTextAlignment
  * Row text's alignment.
* RowTextHorizontalOverflow
  * Affects how row text is displayed when the text grows bigger horizontally than its container.
  * Options
    * Wrap
      * Extra text will go to the next line.
    * Overflow
      * Extra text will continue growing out of bounds until newlines.
* RowTextVerticalOverflow
  * Affects how row text is displayed when the text grows bigger than the container.
  * Options
    * Truncate
      * Extra text will be cut off.
    * Overflow
      * Extra text will continue going out of bounds.
* BorderColor
  * The color of the lines that separate cells.
* ColumnLineWidth
  * The width of the lines that separate columns.
* RowLineWidth
  * The width of the lines that separate rows.
* UseLocalContent
  * If set to true, use the data directly set in the table from 'My Assets'

# Blocks

## TableBlock

![TableBlock CSV Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableBlock-CSV.png?raw=true)

* From CSV
  * Creates and returns a new table from the given CSV text.
  * The first row of the CSV will be converted into columns, and each following row will serve as the content.

![TableBlock Columns Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableBlock-Columns.png?raw=true)

* With Columns
  * Creates and returns a new empty table with the given columns as input.
  * You can add additional columns through the block parameters.
  * Each column takes a Text as input, and each column should be unique.

![TableBlock JSON Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableBlock-JSON.png?raw=true)

* With JSON
  * Creates and returns a new table from the given JSON text.
  * You can add additional columns through the block parameters.
  * Each column takes a Text as input, and each column should be unique.

## UpdateTablePropertyBlock

![UpdateTablePropertyBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/UpdateTablePropertyBlock.png?raw=true)

Update the target table's selected property to the input value. For more information, look at the section on [table properties](https://github.com/jituhooda/blocklyhelp/wiki/Table#properties).

## ShowTableBlock

![ShowTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/ShowTableBlock.png?raw=true)

Show the selected table as a child that takes up the entire width and height of the parent container. If the parent container is set to Popup, it displays a popup table instead.

## ShowTableWithCardBlock

![ShowTableWithCardBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/ShowTableWithCardBlock.png?raw=true)

Create cards under the selected parent container using the data from each row of a table. If the card has a child that matches the name of a column in the table, the card will attempt to match the cell data from that row and column.

## GetTableBlock

**DEPRECATED. Use [GetRefreshTableBlock](https://github.com/jituhooda/blocklyhelp/wiki/Table#getrefreshtableblock) instead.**

![GetTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetTableBlock.png?raw=true)

Returns the selected table. The table can come from either My Assets or a variable if the variable was assigned to a table previously like in the below picture.

![Table Variable](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/Table-Variable.png?raw=true)

Table variables can be used in place of tables from My Assets.

![Table variable Example](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/Table-Variable-Usage-Example.png?raw=true)

## GetInnerTableBlock

![GetInnerTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetInnerTableBlock.png?raw=true)

If the table has an inner table in one of its cells, and the user clicked on it, returns the clicked inner table. This table can be assigned to a variable and used like a normal table.

If an inner table was not clicked, returns null.

## GetInnerTablePerColumnBlock

![GetInnerTablePerColumnBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetInnerTablePerColumnBlock.png?raw=true)

If the user clicked on a table row, look at that row's column, specified by the input column name. Return that cell's inner table if it contains one in the form of a list of dictionaries, else return null.

## GetInnerJoinTableBlock

![GetInnerJoinTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetInnerJoinTableBlock.png?raw=true)

Returns a new table in the form of a list of dictionaries, made by inner joining the columns of the left and right tables.

[Click here for more information on inner joins.](https://www.w3schools.com/sql/sql_join_inner.asp)

## GetOuterJoinTableBlock

![GetOuterJoinTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetOuterJoinTableBlock.png?raw=true)

Returns a new table in the form of a list of dictionaries, made by outer joining the columns of the left and right tables.

[Click here for more information on outer joins.](https://www.w3schools.com/sql/sql_join_full.asp)

## GetTableColumnsBlock

![GetTableColumnsBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetTableColumnsBlock.png?raw=true)

Returns a Dictionary where every column name in the table is a key, and each value is a list of strings of each value of each row of that column.

## GetRefreshTableBlock
![GetRefreshTableBlock Get Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetRefreshTableBlock-Get.png?raw=true)
* Get
  * Returns a list of of dictionaries, where each each element is a row, and each dictionary is that row's columns and values, where each key is a column name. This list can be assigned to a table using the **JSON** variation of **TableBlock**.

![GetRefreshTableBlock Refresh Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetRefreshTableBlock-Refresh.png?raw=true)
* Refresh
  * Returns a list of of dictionaries, where each each element is a row, and each dictionary is that row's columns and values, where each key is a column name. This list can be assigned to a table using the **JSON** variation of **TableBlock**.
  * This block will force a refresh of the table to ensure that the latest values are pulled for the table.

![GetRefreshTableBlock Delete All Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetRefreshTableBlock-DeleteAll.png?raw=true)
* Delete All
  * Sets the contents of the selected table to empty.

## GetTreeHeaderTableBlock

![GetTreeHeaderTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetTreeHeaderTableBlock.png?raw=true)

TODO

**NOT IMPLEMENTED AS OF April 29, 2025.**

## UpdateTableContentBlock

![UpdateTableContentBlock Replace Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/UpdateTableContentBlock-Replace.png?raw=true)

* Replace
  * Replaces the contents of the selected table with the provided value. The value should be another table that matches the columns in the form of a dictionary of lists, where each key is a column name or a list of dictionaries, where each dictionary contains the values of each row for each column key.

![UpdateTableContentBlock Append Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/UpdateTableContentBlock-Append.png?raw=true)

* Append
  * Appends the provided value to the selected table. The value should be another table that matches the columns in the form of a dictionary of lists, where each key is a column name or a list of dictionaries, where each dictionary contains the values of each row for each column key.

## FilterTableBlock

![FilterTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/FilterTableBlock.png?raw=true)

Searches through the table to find any cell that contains the given input and returns a table of each row that contains the given input.

## GetClickedRowBlock

![GetClickedRowBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetClickedRowBlock.png?raw=true)

Returns the last clicked row in the form of a dictionary, where each key is a column name and each value is the cell of that row's column.

## GetClickedRowNumberBlock

![GetClickedRowNumberBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetClickedRowNumberBlock.png?raw=true)

If the user clicked on a row, returns the row's index.

If the user hasn't clicked on a row, returns -1.

## DeleteClickedRowBlock

![DeleteClickedRowBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/DeleteClickedRowBlock.png?raw=true)

If the user clicked on a row, delete that row from the table.

## TableGetDeleteBlock

![TableGetDeleteBlock Get Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteBlock-Get.png?raw=true)

Responsible for selecting a row and performing an operation on it. If getting a row, the row will be in the form of a dictionary, where each key is a column name and each value is the cell of that row's column.

* Operation options
  * Get
    * Returns the selected row.
  * Get and Delete
    * Returns the selected.
    * Additionally, remove the row from the table.
  * Delete
    * Deletes the row from the table.

* Selection options
  * Row #
    * Selects the row by its index, where the first row is index '1' and the last row is (number of rows).
  * Row # from end
    * Selects the row by its index from the end, where the end is (number of rows) and the start is (1).
  * First Row
    * Selects the first row. Equivalent to row #1 from the start.
  * Last Row
    * Selects the last row. Equivalent to row #1 from the end.

## GetTablePageBlock

![GetTablePageBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetTablePageBlock.png?raw=true)

Returns a list of rows in the form of a list of dictionaries.

These rows are selected by the selected page they would appear on according to the table's page settings.

## ShortTableByColumnBlock

![ShortTableByColumnBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/ShortTableByColumnBlock.png?raw=true)

Sorts a table by the values in the selected column.

## TableGetRowWhereBlock

![TableGetRowWhereBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetRowWhereBlock.png?raw=true)

Returns a list of of dictionaries, where each each element is a row, and each dictionary is that row's columns and values, where each key is a column name. This list can be assigned to a table using the **JSON** variation of **TableBlock**.

## TableGetRowsWithSearchTextBlock

Returns a new table with the rows and values set by searching the input table for rows with the given keywords.

## TableGetColumnFromRowBlock

Returns the value of the cell in the specified **Column Name** of the selected **Row**.

![TableGetColumnFromRowBlock Row # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnFromRowBlock-Num.png?raw=true)

Row selection options
* \#
  * Selects the row by its index from the start, where the start is (1) and the end is (number of rows).
* \# from end
  * Selects the row by its index from the end, where the end is (number of rows) and the start is (1).
* first
  * Selects the first row. Equivalent to row #1 from the start.
* last
  * Selects the last row. Equivalent to row #1 from the end.

## TableGetColumnValuesBlock

![TableGetColumnValuesBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnValuesBlock.png?raw=true)

Returns a list of strings that contains all values of the selected column from the selected table.

## GenericTableGetColumnValuesBlock

![GenericTableGetColumnValuesBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GenericTableGetColumnValuesBlock.png?raw=true)

Returns a list of strings that contains all values of the selected column from the selected table.

## GenericTableColumnNamesDropdownBlock

![GenericTableColumnNamesDropdownBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GenericTableColumnNamesDropdownBlock.png?raw=true)

**NOT IMPLEMENTED AS OF APRIL 29, 2025**

Use [GetTableColumnsBlock](https://github.com/jituhooda/blocklyhelp/wiki/Table#gettablecolumnsblock) instead.

## TableGetColumnValuesWhereBlock

![From Table Get Values of Column Where](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetValuesOfColumnWhere.png?raw=true)

Returns a list of strings that contains all values of the selected column from the selected table that satisfy the given condition.

## ColumnNameBlock

![ColumnNameBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/ColumnNameBlock.png?raw=true)

Returns the value of the selected column from the last selected row.

## CellClickedColumn

![CellClickedColumn](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/CellClickedColumn.png?raw=true)

Returns the column name of the last selected cell.

## CellClickedValue

![CellClickedValue](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/CellClickedValue.png?raw=true)

Returns the value of the last selected cell.

## TableSetInsertBlock

![TableSetInsertBlock Set Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Set.png?raw=true)

Takes an input row and sets/inserts it into the table at the specified position.

Operation options
* Set
  * Replaces the selected row with the input row.
* Insert
  * Inserts the input row at the selected index, increasing the index of every row after it by 1.

Row number options
* \#
  * Selects the row by its index from the start, where the start is (1) and the end is (number of rows).
* \# from end
  * Selects the row by its index from the end, where the end is (number of rows) and the start is (1).
* first
  * Selects the first row. Equivalent to row #1 from the start.
* last
  * Selects the last row. Equivalent to row #1 from the end.


Column options
* name
  * Selects the column by the given name.
* first
  * Selects the leftmost column.
* \#
  * Selects the column by its index from the left, where the leftmost column is (1) and the end is (number of columns).
* \# from end
  * Selects the column by its index from the right, where the rightmost column is (1) and the end is (number of columns).
* last
  * Selects the column by rightmost column.

## GenericWhereAndOr

![GenericWhereAndOr](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GenericWhereAndOr.png?raw=true)

Performs a logical operation on two GenericWhereOperator blocks or nested GenericWhereAndOr blocks.

Options
* AND: Returns true if both left and right hand operands evaluate to true, else returns false.
* OR: Returns true if either left or right hand operands evaluate to true, else returns false.

## GenericWhereOperator

![GenericWhereOperator](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GenericWhereOperator.png?raw=true)

A utility block that selects rows where this operation evaluates to true.

This block takes the column name from the left-hand side and compares the value of the row's cell to the value at the right-hand side (RHS).

Operations
* =
  * Evaluates to true if the cell and RHS are the same.
* !=
  * Evaluates to true if the cell and RHS are not the same.
* <
  * Evaluates to true if the cell is less than the RHS.
* <=
  * Evaluates to true if the cell is less than or equal to the RHS.
* \>
  * Evaluates to true if the cell is greater than the RHS.
* \>=
  * Evaluates to true if the cell is greater than or equal to the RHS.
* IN
  * First, splits the RHS into a list of strings, splitting by comma ','.
  * Evaluates to true if the cell is one of the split values.
* NOT IN
  * First, splits the RHS into a list of strings, splitting by comma ','.
  * Evaluates to true if the cell is not one of the split values.
* Null
  * Evaluates to true if the cell is empty.
* Not Null
  * Evaluates to true if the cell is not empty.
* Contains
  * Evaluates to true if the cell is contained within the RHS.
* Starts With
  * Evaluates to true if the cell starts with the RHS.
* Ends With
  * Evaluates to true if the cell ends with the RHS.

## TableSetDeleteConditionalBlock

![TableSetDeleteConditionalBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetDeleteConditionalBlock.png?raw=true)

A block that uses GenericWhereOperator and GenericWhereAndOr blocks to perform operations on multiple rows at the same time.

Options
* Get
  * Gets rows that satisfy the condition.
* Select
  * Selects rows that satisfy the condition, and then returns only the selected columns of those rows.
  * Columns can be selected through CSVs (comma separated values.)
* Set
  * Updates the rows that satisfy the condition to the input row.
  * The input row is the form of a JSON.
* Delete
  * Deletes rows that satisfy the condition.

## TableSetInsertCellBlock

![TableSetInsertBlock Column Name Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-Name.png?raw=true)

Takes an input row and sets/inserts it into the table at the specified position.

Operation options
* Set
  * Replaces the selected row with the input row.
* Insert
  * Inserts the input row at the selected index, increasing the index of every row after it by 1.

Row number options
* \#
  * Selects the row by its index from the start, where the start is (1) and the end is (number of rows).
* \# from end
  * Selects the row by its index from the end, where the end is (number of rows) and the start is (1).
* first
  * Selects the first row. Equivalent to row #1 from the start.
* last
  * Selects the last row. Equivalent to row #1 from the end.

Column options
* name
  * Selects the column by the given name.
* first
  * Selects the leftmost column.
* \#
  * Selects the column by its index from the left, where the leftmost column is (1) and the end is (number of columns).
* \# from end
  * Selects the column by its index from the right, where the rightmost column is (1) and the end is (number of columns).
* last
  * Selects the column by rightmost column.

## TableGetDeleteCellBlock

![TableGetDeleteCellBlock Get Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Get.png?raw=true)

Gets or deletes the value located in the cell at the selected row and the selected column.

Operation options
* Get
  * Returns the cell value
* Get and delete
  * Returns the cell value
  * Sets the cell value to blank
* Delete
  * Sets the cell value to blank

Row number options
* \#
  * Selects the row by its index from the start, where the start is (1) and the end is (number of rows).
* \# from end
  * Selects the row by its index from the end, where the end is (number of rows) and the start is (1).
* first
  * Selects the first row. Equivalent to row #1 from the start.
* last
  * Selects the last row. Equivalent to row #1 from the end.

Column options
* name
  * Selects the column by the given name.
* first
  * Selects the leftmost column.
* \#
  * Selects the column by its index from the left, where the leftmost column is (1) and the end is (number of columns).
* \# from end
  * Selects the column by its index from the right, where the rightmost column is (1) and the end is (number of columns).
* last
  * Selects the column by rightmost column.

## TableSetInsertCellBlock

Replaces the value in the cell at the selected row and selected column with the given input.

![TableSetInsertCellBlock Set Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Set.png)

Replaces the value in the cell at the selected row and selected column with the given input.

Operation options
* Set
  * Replaces the value in the selected cell.
* INSERT
  * Replaces the value in the selected cell.

Row number options
* \#
  * Selects the row by its index from the start, where the start is (1) and the end is (number of rows).
* \# from end
  * Selects the row by its index from the end, where the end is (number of rows) and the start is (1).
* first
  * Selects the first row. Equivalent to row #1 from the start.
* last
  * Selects the last row. Equivalent to row #1 from the end.

Column options
* name
  * Selects the column by the given name.
* first
  * Selects the leftmost column.
* \#
  * Selects the column by its index from the left, where the leftmost column is (1) and the end is (number of columns).
* \# from end
  * Selects the column by its index from the right, where the rightmost column is (1) and the end is (number of columns).
* last
  * Selects the column by rightmost column.

## TableForEachIteratorBlock

![TableForEachIteratorBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableForEachIteratorBlock.png?raw=true)

Loops through each row in the table, setting the given variable to the current row being iterated.

## BreakoutBlock

![BreakoutBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/BreakoutBlock.png?raw=true)

Breaks out of a [TableForEachIteratorBlock](https://github.com/jituhooda/blocklyhelp/wiki/Table#tableforeachiteratorblock)

## TableRowCount

![TableRowCount](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableRowCount.png?raw=true)

Returns how many rows are in the table.

## SearchBlock

![SearchBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/SearchBlock.png?raw=true)

TODO

**NOT IMPLEMENTED AS OF April 29, 2025.**

## SetCellPropertyBlock

![SetCellPropertyBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/SetCellPropertyBlock.png?raw=true)

Goes through each row and checks each cell. If the cell's value evaluates to true with the given input condition, changes the cell's visual properties to match the properties in the input property options.

When you click on the properties block, it brings up the following popup menu where you can change the cell's properties.

![SetCellPropertyBlock Options](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/SetCellPropertyBlock%20Options.png?raw=true)