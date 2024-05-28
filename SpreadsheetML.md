# SpreadsheetML

First of all, Excel files (.xlsx) are effectivly just a zip archive that contains several different XML files. These XML files contain the actual data of the workbook, information on the worksheets and tables within worksheets and stylings, pivot tables and much more. There is a standard structure for this called Open Office XML - SpreadsheetML (OOXML). <br/>

Here is a summary of the general structure of an excel file. 
![PartSummary](https://github.com/hyperliskdev/exceljs/assets/32578619/acaebe9d-a6f4-49d2-b63f-e49d9afc6968)

Here is another screenshot from ECMA-376 about the minimum file structure for an XLSX file with three worksheets.
![Basic Zip Structure](https://github.com/hyperliskdev/exceljs/assets/32578619/68021c6a-433b-40e6-b7e9-b9b0139028e6)

## Shared XML

There are some extra folders and files that may exist inside any document that falls under the OOXML file structure (.pptx and .docx).

- `/xl/media/` --> Contains image files (.jpeg, .gif, .png and .pict). 
- `/customXml/` --> Contains most of the shared XML parts with items like SVG markup for drawings or item definitions.
