It is really a very hard work when you copy many tables from HTML, and then do follows:
* add a column in a fix field and name it
* reform some of the contents.
* copy some data from one cell to another cell

I have done these for excel many years ago and it hurts my shoulders a lot. So after I copied around 30 tables, I think as a senior technical writer I shouldn't do copies thing so much, please use tools.

Here is the Word VBA for my parts:
`Sub addColumnReset()
'
' addColumnReset 宏
' add Colum Reset before the column3
'
Dim t As Table
Dim newCol As Column

For Each t In ActiveDocument.Tables
    
    Set newCol = t.Columns.Add(BeforeColumn:=t.Columns(4))
    With t.Cell(1, 2).Range
         .Text = "Field Name"
    End With
    
    With t.Cell(1, 3).Range
         .Text = "RW"
    End With
    
    With t.Cell(1, 4).Range
         .Text = "Reset"
    End With
    
Next t


End Sub`

Ref:
1. Loop table: 
   [How to select every table in a Microsoft Word document using VBA Macro](https://stackoverflow.com/questions/27552157/how-to-select-every-table-in-a-microsoft-word-document-using-vba-
2. Assign table Cell value:
   [MS WORD 2010 Using VBA to type text into table cell then reformat and type more text w/o deleting previous text](https://stackoverflow.com/questions/40096713/ms-word-2010-using-vba-to-type-text-into-table-cell-then-reformat-and-type-more)
   
    