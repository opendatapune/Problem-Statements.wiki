Data cleaning example, before and after : 

![screenshot](https://i.imgur.com/GMLzzm0.jpg)

Following can be considered as "gold standard" of clean data:
- flat table stored as .csv
- no formatting
- no line-breaks inside any cells or leading/trailing spaces
- header only in top row
- no merged cells (repeat values across a range instead)
- no blank rows till the data is over
- extra columns added to indicate which sheet it was if multiple sheets combined
- one serial number column for whole dataset so there's a primary key

The cleaned csv is then readable by your standard python program, data-viz tool, etc. So this is one major initial task in all data science, and something that needs to be done with nearly all the datasets on Pune Open Data Portal. These will be the micro-tasks of the hackathon that anyone can pick, do and get a proper output ready in a short time (and get credit for it!)