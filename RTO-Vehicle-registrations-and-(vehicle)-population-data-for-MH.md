## Data
- [MH RTO New vehicle registrations 2000-2017.pdf](https://github.com/opendatapune/data/blob/master/MH%20RTO%20New%20vehicle%20registrations%202000-2017.pdf): New vehicles registered at all RTOs in Maharashtra, split by vehicle types, spanning 17 years (FY 2000-01 to 2016-17)
- [MH RTO vehicle population 2000-2017.pdf](https://github.com/opendatapune/data/blob/master/MH%20RTO%20vehicle%20population%202000-2017.pdf): Cumulative number of vehicles in registries of all RTOs in Maharashtra, split by vehicle types, spanning 17 years (FY 2000-01 to 2016-17)

## Data cleaning
- Data is in PDFs. It can be extracted using [Tabula](https://tabula.technology/) tool.
- Each year spans 4 pages, with index being same (vehicle types) but top header cycling through all RTOs in Maharashtra. So every set of 4 pages will have to be combined horizontally _after_ extraction with Tabula. 
- After each year's data is converted to separate csv, all years' data to be combined. (add extra column to show year)
- See [Sample cleaned data, from the new vehicles pdf, for 2000-01](https://gist.github.com/answerquest/737eda3265e0eb902fbb0e41c7984de2). It has also been transposed (so places comes as rows and vehicle types come as columns), and the place names are cleaned (eg: `A'bad` > `Aurangabad`)
- Transpose the table so vehicle types become the headers. Then the data becomes usable for geo-mapping as well.
- Totals and subtotals are better off removed.
- Keep the new-vehicles and the population datasets separate, but check whether they have same vehicle-types and places.
- This guide may be handy: [[Clean CSV preparation]]

## Data analysis
Some things we can do
- Analyse year on year trends.
- Compare between cities, regions.
- Tie in with contemporary historical events like legislation, governance decisions.
- Find relation between new registrations and population numbers. Do they add up? Would there be expiration numbers of any kind?
- Compare growth of vehicles with other datasets like population growth, public transport ridership, GDP growth etc.

## Participate
- Work on New Registration data : https://github.com/opendatapune/Problem-Statements/issues/19
- Work on Vehicle Populations data : https://github.com/opendatapune/Problem-Statements/issues/23 