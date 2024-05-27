# SpreadsheetML

First of all, Excel files (.xlsx) are effectivly just a zip archive that contains several different XML files. These XML files contain the actual data of the workbook, information on the worksheets and tables within worksheets and stylings, pivot tables and much more. There is a standard structure for this called Open Office XML - SpreadsheetML (OOXML). <br/>

Here is a summary of the general structure of an excel file. ![PartSummaryConnected](https://github.com/hyperliskdev/exceljs/assets/32578619/acaebe9d-a6f4-49d2-b63f-e49d9afc6968)

We can slowly create what the full Excel.Workbook object model should look like. 


***
Excel.File
```
{
    # Likely include the values from core 
    coreProps: {
        title: "",
        subject: "",
        creator: "",
        keywords: "",
        description: "",
        lastModifiedBy: "",
        category: "",
        contentStatus: ""
    },
    appProps: {
        application: "",
        security
    },
}
```
