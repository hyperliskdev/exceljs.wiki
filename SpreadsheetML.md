# SpreadsheetML

First of all, Excel files (.xlsx) are effectivly just a zip archive that contains several different XML files. These XML files contain the actual data of the workbook, information on the worksheets and tables within worksheets and stylings, pivot tables and much more. There is a standard structure for this called Open Office XML - SpreadsheetML (OOXML). <br/>

Here is a summary of the general structure of an excel file. ![PartSummaryConnected](https://github.com/hyperliskdev/exceljs/assets/32578619/acaebe9d-a6f4-49d2-b63f-e49d9afc6968)

In the end, there should be some extra items on the root model of the excel file. It should include likely a model for core details and app details which appear in the `docProps/core.xml` and `docProps/app.xml`
