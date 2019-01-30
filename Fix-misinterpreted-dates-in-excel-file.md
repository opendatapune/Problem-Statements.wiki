### Situation
There are cases on Pune Open Data Portal where the excel file as submitted by concerned department has messed up dates, interpreting dd/mm/yyyy as mm/dd/yyyy.

### To do
- Devise a program that reads in a full column/array of dates both good and bad,
- and intelligently figures out which dates have problems and need fixing.
- And gives as output two columns : one being input and other being fixed output
- Both input and output needed so that user can inspect and see changes
- Also generate log of which values were changed, and count of how many changes were made.

### Sample data which has such problems
- http://opendata.punecorporation.org/Citizen/CitizenDatasets/Index?categoryId=50 : Birth and Death records
 on PODP. For details with screenshots see [[Birth-and-Death-records]]

### Participate
https://github.com/opendatapune/Problem-Statements/wiki/Fix-misinterpreted-dates-in-excel-file