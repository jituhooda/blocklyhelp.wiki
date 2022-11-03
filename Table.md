# Table

InstantAR provides features that allow users to edit and display data in different ways using tables. Most table blocks require users to create tables under the "My Assets" menu on the side of the development website. Table assets can then be accessed through blockly.

# Blocks

## UpdateTablePropertyBlock

![UpdateTablePropertyBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/UpdateTablePropertyBlock.png?raw=true)

Update the target table's selected property to the value given.

## GetTableBlock

![GetTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetTableBlock.png?raw=true)

Returns the selected table. The table can come from either My Assets or a variable if the variable was assigned to a table previously like in the below picture.

![Table Variable](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/Table-Variable.png?raw=true)

Table variables can be used in place of tables from My Assets.

![Table variable Example](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/Table-Variable-Usage-Example.png?raw=true)

## ShowTableBlock

![ShowTableBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/ShowTableBlock.png?raw=true)

Show the selected table as a child that takes up the entire width and height of the parent container. If the parent container is set to Popup, it displays a popup table instead.

## GetTableColumnsBlock

![GetTableColumnsBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetTableColumnsBlock.png?raw=true)

Returns a Dictionary where every column name in the table is a key, and each value is a list of strings of each value of each row of that column.

## GetRefreshTableBlock

![GetRefreshTableBlock Get Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetRefreshTableBlock-Get.png?raw=true)

The **Get** variation returns a list of of dictionaries, where each each element is a row, and each dictionary is that row's columns and values, where each key is a column name. This list can be assigned to a table using the **JSON** variation of **TableBlock**.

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

Selects the row by its index from the start, where the table is 0-indexed and the end is (number of rows - 1).

![TableGetDeleteBlock Row # From End Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteBlock-FromEnd.png?raw=true)

Selects the row by its index from the end, where the table is 0-indexed and the end is (number of rows - 1).

![TableGetDeleteBlock First Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteBlock-First.png?raw=true)

Selects the first row. Equivalent to row #0 from the start.

![TableGetDeleteBlock Last Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteBlock-Last.png?raw=true)

Selects the last row. Equivalent to row #0 from the end.

## TableGetRowWhereBlock

![TableGetRowWhereBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetRowWhereBlock.png?raw=true)

Returns a list of of dictionaries, where each each element is a row, and each dictionary is that row's columns and values, where each key is a column name. This list can be assigned to a table using the **JSON** variation of **TableBlock**.

## TableGetColumnFromRowBlock

![TableGetColumnFromRowBlock First Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnFromRowBlock-First.png?raw=true)

![TableGetColumnFromRowBlock Row # From End Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnFromRowBlock-FromEnd.png?raw=true)

![TableGetColumnFromRowBlock Last Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnFromRowBlock-Last.png?raw=true)

![TableGetColumnFromRowBlock Row # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnFromRowBlock-Num.png?raw=true)

## TableGetColumnValuesBlock

![TableGetColumnValuesBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetColumnValuesBlock.png?raw=true)

## GenericTableGetColumnValuesBlock

![GenericTableGetColumnValuesBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GenericTableGetColumnValuesBlock.png?raw=true)

## From Table Get Values of Column Where 

![From Table Get Values of Column Where](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/GetValuesOfColumnWhere.png?raw=true)

## ColumnNameBlock

![ColumnNameBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/ColumnNameBlock.png?raw=true)

## CellClickedColumn

![CellClickedColumn](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/CellClickedColumn.png?raw=true)

## CellClickedValue

![CellClickedValue](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/CellClickedValue.png?raw=true)

## TableSetInsertBlock

![TableSetInsertBlock Insert Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Insert.png?raw=true)

![TableSetInsertBlock First Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Row-First.png?raw=true)

![TableSetInsertBlock Row # From End Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Row-FromEnd.png?raw=true)

![TableSetInsertBlock Last Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Row-Last.png?raw=true)

![TableSetInsertBlock Row # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Row-Num.png?raw=true)

![TableSetInsertBlock Set Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertBlock-Set.png?raw=true)

![TableSetInsertBlock First Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-First.png?raw=true)

![TableSetInsertBlock Column # From End Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-FromEnd.png?raw=true)

![TableSetInsertBlock Last Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-Last.png?raw=true)

![TableSetInsertBlock Column Name Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-Name.png?raw=true)

![TableSetInsertBlock Column # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-No.png?raw=true)

![TableSetInsertBlock Insert Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Insert.png?raw=true)

![TableSetInsertBlock First Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-First.png?raw=true)

![TableSetInsertBlock Row # From End Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-FromEnd.png?raw=true)

![TableSetInsertBlock Last Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-Last.png?raw=true)

![TableSetInsertBlock Row # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-No.png?raw=true)

![TableSetInsertBlock Set Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Set.png?raw=true)

## TableGetDeleteCellBlock

![TableGetDeleteCellBlock First Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Column-First.png?raw=true)

![TableGetDeleteCellBlock Column # From End](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Column-FromEnd.png?raw=true)

![TableGetDeleteCellBlock Last Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Column-Last.png?raw=true)

![TableGetDeleteCellBlock Column Name Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Column-Name.png?raw=true)

![TableGetDeleteCellBlock Column # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Column-No.png?raw=true)

![TableGetDeleteCellBlock Delete Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Delete.png?raw=true)

![TableGetDeleteCellBlock Get Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Get.png?raw=true)

![TableGetDeleteCellBlock Get And Delete Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-GetAndDelete.png?raw=true)

![TableGetDeleteCellBlock First Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Row-First.png?raw=true)

![TableGetDeleteCellBlock Row # From End](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Row-FromEnd.png?raw=true)

![TableGetDeleteCellBlock Last Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Row-Last.png?raw=true)

![TableGetDeleteCellBlock Row # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableGetDeleteCellBlock-Row-Num.png?raw=true)

## TableSetInsertCellBlock

![TableSetInsertCellBlock First Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-First.png?raw=true)

![TableSetInsertCellBlock Column # From End](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-FromEnd.png?raw=true)

![TableSetInsertCellBlock Last Column Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-Last.png?raw=true)

![TableSetInsertCellBlock Column Name Variation](TableSetInsertCellBlock)

![TableSetInsertCellBlock Column # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Column-No.png?raw=true)

![TableSetInsertCellBlock Insert Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Insert.png?raw=true)

![TableSetInsertCellBlock First Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-First.png?raw=true)

![TableSetInsertCellBlock Row # From End Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-FromEnd.png?raw=true)

![TableSetInsertCellBlock Last Row Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-Last.png?raw=true)

![TableSetInsertCellBlock Row # Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Row-No.png?raw=true)

![TableSetInsertCellBlock Set Variation](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableSetInsertCellBlock-Set.png)

## TableForEachIteratorBlock

![TableForEachIteratorBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableForEachIteratorBlock.png?raw=true)

## TableRowCount

![TableRowCount](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/TableRowCount.png?raw=true)

## SearchBlock

![SearchBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/TableBlocks/SearchBlock.png?raw=true)