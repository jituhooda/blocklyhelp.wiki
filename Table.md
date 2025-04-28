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

## UpdateTablePropertyBlock

![UpdateTablePropertyBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/UpdateTablePropertyBlock.png?raw=true)

Update the target table's selected property to the input value. For more information, look at the section on [table properties](https://github.com/jituhooda/blocklyhelp/wiki/Table#properties).

## GetTableBlock

![GetTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetTableBlock.png?raw=true)

Returns the selected table. The table can come from either My Assets or a variable if the variable was assigned to a table previously like in the below picture.

![Table Variable](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/Table-Variable.png?raw=true)

Table variables can be used in place of tables from My Assets.

![Table variable Example](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/Table-Variable-Usage-Example.png?raw=true)

## ShowTableWithCardBlock

![ShowTableWithCardBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/ShowTableWithCardBlock.png?raw=true)

Create cards under the selected parent container using the data from each row of a table. If the card has a child that matches the name of a column in the table, the card will attempt to match the cell data from that row and column.

## ShowTableBlock

![ShowTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/ShowTableBlock.png?raw=true)

Show the selected table as a child that takes up the entire width and height of the parent container. If the parent container is set to Popup, it displays a popup table instead.

## GetTableColumnsBlock

![GetTableColumnsBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetTableColumnsBlock.png?raw=true)

Returns a Dictionary where every column name in the table is a key, and each value is a list of strings of each value of each row of that column.

## GetRefreshTableBlock

Options
  * Get
    * ![GetRefreshTableBlock Get Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetRefreshTableBlock-Get.png?raw=true)
    * Returns a list of of dictionaries, where each each element is a row, and each dictionary is that row's columns and values, where each key is a column name. This list can be assigned to a table using the **JSON** variation of **TableBlock**.

![GetRefreshTableBlock Refresh Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetRefreshTableBlock-Refresh.png?raw=true)

The **Refresh** variation also returns a list of of dictionaries, where each each element is a row, and each dictionary is that row's columns and values, where each key is a column name. This list can be assigned to a table using the **JSON** variation of **TableBlock**.

This block will force a refresh of the table to ensure that the latest values are pulled for the table.

![GetRefreshTableBlock Delete All Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetRefreshTableBlock-DeleteAll.png?raw=true)

The **Delete** variation sets the contents of the selected table to empty.

## UpdateTableFromSearchBlock

![UpdateTableFromSearchBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/UpdateTableFromSearchBlock.png?raw=true)

_TODO_

## UpdateTableContentBlock

![UpdateTableContentBlock Replace Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/UpdateTableContentBlock-Replace.png?raw=true)

The **Replace** variation replaces the contents of the selected table with the provided value. The value should be another table that matches the columns in the form of a dictionary of lists, where each key is a column name or a list of dictionaries, where each dictionary contains the values of each row for each column key.

![UpdateTableContentBlock Append Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/UpdateTableContentBlock-Append.png?raw=true)

The **Append** variation appends the provided value to the selected table. The value should be another table that matches the columns in the form of a dictionary of lists, where each key is a column name or a list of dictionaries, where each dictionary contains the values of each row for each column key.

## FilterTableBlock

![FilterTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/FilterTableBlock.png?raw=true)

Searches through the table to find any cell that contains the given input and returns a table of each row that contains the given input.

## TableBlock

![TableBlock CSV Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableBlock-CSV.png?raw=true)

Creates and returns a new table from the given CSV text.

![TableBlock Columns Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableBlock-Columns.png?raw=true)

Creates and returns a new empty table with the given columns as input. _TODO: What form should it be?_

![TableBlock JSON Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableBlock-JSON.png?raw=true)

Creates and returns a new table from the given JSON text.

## GetClickedRowBlock

![GetClickedRowBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetClickedRowBlock.png?raw=true)

Returns the last clicked row in the form of a dictionary, where each key is a column name and each value is the cell of that row's column.

## TableGetDeleteBlock

![TableGetDeleteBlock Get Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteBlock-Get.png?raw=true)

Returns the last clicked row in the form of a dictionary, where each key is a column name and each value is the cell of that row's column.

![TableGetDeleteBlock Get and Delete Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteBlock-GetAndDelete.png?raw=true)

Returns the last clicked row in the form of a dictionary, where each key is a column name and each value is the cell of that row's column. Additionally, delete the row from the table itself.

![TableGetDeleteBlock Delete Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteBlock-Delete.png?raw=true)

Deletes the selected row from the table.

![TableGetDeleteBlock Row # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteBlock-Num.png?raw=true)

Selects the row by its index from the start, where the start is index (1) and the last row is (number of rows).

![TableGetDeleteBlock Row # From End Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteBlock-FromEnd.png?raw=true)

Selects the row by its index from the end, where the end is (number of rows) and the start is (1).

![TableGetDeleteBlock First Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteBlock-First.png?raw=true)

Selects the first row. Equivalent to row #1 from the start.

![TableGetDeleteBlock Last Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteBlock-Last.png?raw=true)

Selects the last row. Equivalent to row #1 from the end.

## TableGetRowWhereBlock

![TableGetRowWhereBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetRowWhereBlock.png?raw=true)

Returns a list of of dictionaries, where each each element is a row, and each dictionary is that row's columns and values, where each key is a column name. This list can be assigned to a table using the **JSON** variation of **TableBlock**.

## TableGetRowsWithSearchTextBlock

Returns a new table with the rows and values set by searching the input table for rows with the given keywords.

## TableGetColumnFromRowBlock

Returns the value of the cell in the specified **Column Name** of the selected **Row**.

![TableGetColumnFromRowBlock Row # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnFromRowBlock-Num.png?raw=true)

Selects the row by its index from the start, where the start is (1) and the end is (number of rows).

![TableGetColumnFromRowBlock Row # From End Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnFromRowBlock-FromEnd.png?raw=true)

Selects the row by its index from the end, where the end is (number of rows) and the start is (1).

![TableGetColumnFromRowBlock First Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnFromRowBlock-First.png?raw=true)

Selects the first row. Equivalent to row #1 from the start.

![TableGetColumnFromRowBlock Last Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnFromRowBlock-Last.png?raw=true)

Selects the last row. Equivalent to row #1 from the end.

## TableGetColumnValuesBlock

![TableGetColumnValuesBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnValuesBlock.png?raw=true)

Returns a list of strings that contains all values of the selected column from the selected table.

## GenericTableGetColumnValuesBlock

![GenericTableGetColumnValuesBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GenericTableGetColumnValuesBlock.png?raw=true)

Returns a list of strings that contains all values of the selected column from the selected table.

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

Replaces the selected row with the given input row.

![TableSetInsertBlock Insert Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Insert.png?raw=true)

Inserts the given input row into the table at the selected row index.

![TableSetInsertBlock Row # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Row-Num.png?raw=true)

Selects the row by its index from the start, where the start is (1) and the end is (number of rows).

![TableSetInsertBlock Row # From End Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Row-FromEnd.png?raw=true)

Selects the row by its index from the end, where the end is (number of rows) and the start is (1).

![TableSetInsertBlock First Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Row-First.png?raw=true)

Selects the first row. Equivalent to row #1 from the start.

![TableSetInsertBlock Last Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Row-Last.png?raw=true)

Selects the last row. Equivalent to row #1 from the end.

![TableSetInsertBlock Column Name Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-Name.png?raw=true)

Selects the column by the given name.

![TableSetInsertBlock First Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-First.png?raw=true)

Selects the leftmost column.

![TableSetInsertBlock Column # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-No.png?raw=true)

Selects the column by its index from the left, where the leftmost column is (1) and the end is (number of columns).

![TableSetInsertBlock Column # From End Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-FromEnd.png?raw=true)

Selects the column by its index from the right, where the rightmost column is (1) and the end is (number of columns).

![TableSetInsertBlock Last Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-Last.png?raw=true)

Selects the column by rightmost column.

## TableGetDeleteCellBlock

![TableGetDeleteCellBlock Get Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Get.png?raw=true)

Gets the value located in the cell at the selected row and selected column.

![TableGetDeleteCellBlock Get And Delete Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-GetAndDelete.png?raw=true)

Gets the value located in the cell at the selected row and selected column and sets the cell to blank.

![TableGetDeleteCellBlock Delete Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Delete.png?raw=true)

Sets the the cell at the selected row and selected column to blank.

![TableGetDeleteCellBlock Row # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Row-Num.png?raw=true)

Selects the row by its index from the start, where the start is (1) and the end is (number of rows).

![TableGetDeleteCellBlock Row # From End](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Row-FromEnd.png?raw=true)

Selects the row by its index from the end, where the end is (number of rows) and the start is (1).

![TableGetDeleteCellBlock First Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Row-First.png?raw=true)

Selects the first row. Equivalent to row #1 from the start.

![TableGetDeleteCellBlock Last Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Row-Last.png?raw=true)

Selects the last row. Equivalent to row #1 from the end.

![TableGetDeleteCellBlock Column Name Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Column-Name.png?raw=true)

Selects the column by the given name.

![TableGetDeleteCellBlock First Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Column-First.png?raw=true)

Selects the leftmost column.

![TableGetDeleteCellBlock Column # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Column-No.png?raw=true)

Selects the column by its index from the left, where the leftmost column is (1) and the end is (number of columns).

![TableGetDeleteCellBlock Column # From End](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Column-FromEnd.png?raw=true)

Selects the column by its index from the right, where the rightmost column is (1) and the end is (number of columns).

![TableGetDeleteCellBlock Last Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Column-Last.png?raw=true)

Selects the column by rightmost column.

## TableSetInsertCellBlock

![TableSetInsertCellBlock Set Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Set.png)

Replaces the value in the cell at the selected row and selected column with the given input.

![TableSetInsertCellBlock Insert Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Insert.png?raw=true)

Replaces the value in the cell at the selected row and selected column with the given input.

![TableSetInsertCellBlock Row # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-No.png?raw=true)

Selects the row by its index from the start, where the start is (1) and the end is (number of rows).

![TableSetInsertCellBlock Row # From End Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-FromEnd.png?raw=true)

Selects the row by its index from the end, where the end is (number of rows) and the start is (1).

![TableSetInsertCellBlock First Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-First.png?raw=true)

Selects the first row. Equivalent to row #1 from the start.

![TableSetInsertCellBlock Last Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-Last.png?raw=true)

Selects the last row. Equivalent to row #1 from the end.

![TableSetInsertCellBlock Column Name Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-Name.png?raw=true)

Selects the column by the given name.

![TableSetInsertCellBlock First Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-First.png?raw=true)

Selects the leftmost column.

![TableSetInsertCellBlock Column # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-No.png?raw=true)

Selects the column by its index from the left, where the leftmost column is (1) and the end is (number of columns).

![TableSetInsertCellBlock Column # From End](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-FromEnd.png?raw=true)

Selects the column by its index from the right, where the rightmost column is (1) and the end is (number of columns).

![TableSetInsertCellBlock Last Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-Last.png?raw=true)

Selects the column by rightmost column.

## TableForEachIteratorBlock

![TableForEachIteratorBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableForEachIteratorBlock.png?raw=true)

Loops through each row in the table, setting the given variable to the current row being iterated.

## TableRowCount

![TableRowCount](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableRowCount.png?raw=true)

Returns how many rows are in the table.

## SearchBlock

![SearchBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/SearchBlock.png?raw=true)

# TODO

## GenericWhereOperator

A utility block that selects rows where the value at the column specified by the left input matches the input on the right.

## GenericWhereAndOr

A utility block that selects rows from the results given by GenericWhereOperator blocks.

## TableSetDeleteConditionalBlock

A block that uses GenericWhereOperator and GenericWhereAndOr blocks to perform operations on multiple rows at the same time.

## GetAssetTablesBlock