## Data
- http://opendata.punecorporation.org/Citizen/CitizenDatasets/Index?categoryId=19
- There is one excel each from Jan 2018 through to Dec 2018. There are other months' reports too.

## Aggregation exercise
- The data is in "wide" or "pivoted" form. Table laid out in two dimensions.
- To combine multiple months' data together, we will need to make it "narrow" or "unpivoted".
- And add month, year columns to each file's data
- There are some attributes that have totals across all depots and aren't applicable to per-depot. They're values are in a column with number of days of the month written on top. 
- This data needs to be collected separately, and removed from the depot-wise This can be done by different team members.

## OpenRefine
- http://openrefine.org
- In OpenRefine, the "narrowing" or "unpivoting" task can be done through: column-dropdown > Transpose > "Transpose cells across columns into rows"
- Sharing screenshots applicable to this problem statement

![path](https://nikhilvj.co.in/files/podp/openrefine-unpivot-path.jpg)

![options](https://nikhilvj.co.in/files/podp/openrefine-unpivot-path.jpg)

## Participate
https://github.com/opendatapune/Problem-Statements/issues/25

