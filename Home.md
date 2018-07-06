Welcome to the `cr.justice.gov.lb-proxy` wiki!


`cr.justice.gov.lb-proxy` is a web application that allows a user to
- enter a single or multiple register number/place pairs for companies registered in Lebanon, 
- fetch the results from http://cr.justice.gov.lb
- show the results in different formats


## How to use

For single entry, just type in the register number and place in the text boxes.

Depending on how you want to see the results, choose from the `format` dropdown:
- in-page table: to see the results in your browser directly. This will be 2 tables, one labeled `input` and the other `output`
- xlsx file: to download a spreadsheet (for excel, numbers, libreoffice)
- zip of raw html: to download a zip file with the raw html pages of each company
- json: for debugging by a developer

For multiple entries, upload your spreadsheet with the `Upload xlsx file` button, and then choose the `format` dropdown as above.

A sample spreadsheet is available next to the `Upload xlsx file` button.


## Troubleshooting

Sometimes a number that is input is invalid, or the register place is wrong.

To identify these cases, choose `in-page table` from the `format` dropdown.
The resultant `input` table