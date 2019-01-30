Test list type:


Sub testParagraph()
'
' testParagraph 宏
' test which type the list is
'Dim StrMsg
With ActiveDocument.Range.Paragraphs.Last
  Select Case .Range.ListFormat.ListType
    Case wdListNoNumbering
      StrMsg = "List with no bullets, numbering, or outlining."
    Case wdListListNumOnly
      StrMsg = "ListNum fields that can be used in the body of a paragraph."
    Case wdListBullet
      StrMsg = "Bulleted list."
    Case wdListSimpleNumbering
      StrMsg = "Simple numeric list."
    Case wdListOutlineNumbering
      StrMsg = "Outlined list."
    Case wdListMixedNumbering
      StrMsg = "Mixed numeric list."
    Case wdListPictureBullet
      StrMsg = "Picture bulleted list."
      Case Else
  End Select
  MsgBox "The last paragraph is formatted as:" & vbCr & StrMsg
End With

End Sub

* apply your template to the defined test list style.
Sub applyListTestStyle()
'
' applyListTestStyle 宏
'

Dim oPara As Word.Paragraph

   For Each oPara In ActiveDocument.Paragraphs
         If oPara.Range.ListFormat.ListType = wdListOutlineNumbering Then
            oPara.Range.Select
            oPara.Style = ActiveDocument.Styles("ul-1")
         End If
     Next


End Sub


refer:
1. UI set list style
   [Using Alternating Styles](https://wordribbon.tips.net/T007117_Using_Alternating_Styles.html)
2. All type of lists
   [WORD VBA to detect if a paragraph is a ListParagraph or not](https://social.msdn.microsoft.com/Forums/office/en-US/2ad57338-e3da-4531-a05c-b2b87e284951/word-vba-to-detect-if-a-paragraph-is-a-listparagraph-or-not?forum=worddev)