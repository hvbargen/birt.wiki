# Table items

Try to keep your tables simple!

Simple tables (no groups, no merged cells, a single detail row) are correctly tagged automatically.
- Cells in the header row are tagged as `TH`.
- Cells in the detail rows are tagges as `TD`.

For complex tables:

You must link the detail cells explicitly to the corresponding header cells.
This is a bit complicated.

Your header cells must use a unique (for the whole report) bookmark property for each header cell.

![image](https://github.com/user-attachments/assets/6d59a403-c865-4bc3-9dbd-25aa4e6b3485)

The same is true for group header cells.
If your group key is not too exotic, you can use it directly as the bookmark.
But beware, BIRT also uses this for generating the TOC and this results in a conflict.
To avoid this conflict, consider adding a little prefix to the text like in this example:

![image](https://github.com/user-attachments/assets/dd3a6a30-445f-43ef-9200-869435bb2aae)

In addition, you must explicitly set the `tagType` property to `TH` for group header cells.

For the detail cells, link them to *all* corresponding header cells:

![image](https://github.com/user-attachments/assets/de9110f8-1007-4430-a2f2-05cc7bcae3ef)

Use a comma (without blanks) to separate the entries.

You can also use the scope tag with a value of `rows` oder `columns` in some less complex cases.
**TODO check the corect spelling of the values and add an example.** 
