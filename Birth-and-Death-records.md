http://opendata.punecorporation.org/Citizen/CitizenDatasets/Index?categoryId=50

There are excels from various years having date-wise birth and death records (anonymised), with gender attribute.

There can be some great trend analysis and time-based visualizations on this, but some data cleaning will be needed first:

#### Dates misinterpreted
![bad1](https://i.imgur.com/i6EpLVM.jpg)  
![bad2](https://i.imgur.com/cx1RG0X.jpg)  

- Excel has interpreted dd/mm/yyyy dates as mm/dd/yyyy dates at many places.
- Example : what was supposed to be 2nd jan, 3rd jan, 4th jan is being interpreted and stored in the excel file as 1st feb, 1st mach, 1st april.
- This issue is being seen wherever the first number is less than 12, so is repeated at many places.
- This could to be resolved, and correct date applied, through a program or spreadsheet formula or other means. So, participants are invited to figure this out and fix the data.

#### Combine datasets
- Combine various years datasets into a clean machine-readable CSV (see [[Clean CSV preparation]])

After data cleaning and compiling is done, then analysis is possible.

#### Analysis
- Derive date-wise, month-wise, year-wise totals by gender and type (birth/death).
- See monthly trends and year-on-year trends
- Locate anomalies if any
- - eg: some month having too low numbers indicating data wasn't collected for those dates properly.
- Compare with historical events, passing of laws like legislation on early sex determination, weather events
- Compare between the genders
- Create time series based visualizations, similar to stock market / currency charts.
- Make interactive visualizations

### Participate
https://github.com/opendatapune/Problem-Statements/issues/5