Data cleaning example, before and after : 

![screenshot](https://i.imgur.com/GMLzzm0.jpg)

Following can be considered as "gold standard" of clean data:
- flat table stored as .csv
- no formatting
- no line-breaks inside any cells or leading/trailing spaces
- header only in top row
- in headers, as far as possible avoid spaces and special chars (can use `_` or `-` to join words).
- no merged cells (repeat values across a range instead)
- no blank rows till the data is over
- remove unnecessary subtotalling, totalling rows that would be necessary in print form for human readers but can lead to accidental miscalculations when a program reads the column and does arithmetic operations.
- extra columns added to indicate which sheet it was if multiple sheets combined
- one serial number column for whole dataset so there's a primary key
- If the original excel had multiple sheets and they are different kinds of data that cannot be combined, then create a separate csv for each sheet and name appropriately (worksheet name, and if order is important then a number too)
- If there are different types of rows that should not be mixed in calculations, then add a column and populate it to disambiguate. eg: In the screenshot, rows for circle and zone are marked by a "circle_zone" column.

The cleaned csv is then readable by your standard python program, data-viz tool, etc. So this is one major initial task in all data science, and something that needs to be done with nearly all the datasets on Pune Open Data Portal. These will be the micro-tasks of the hackathon that anyone can pick, do and get a proper output ready in a short time (and get credit for it!)

### Readme doc
- Create a readme doc to accompany the CSV
- List the columns and in case the name isn't clear, define them.
- In case there was extra information about the data in the original file(s) that is feared to be lost in the cleaned CSV, then write it in the readme.

### Tools we can use
- [OpenRefine](http://openrefine.org/) - A swiss army knife for all things data. Great for doing bulk operations, resolving spelling differences, etc. Has infinite undo/redo like photoshop, tasks can be captured in script and repeated on other datasets. Look it up on youtube!
- [LibreOffice Calc](https://www.libreoffice.org/discover/calc/) - Paste by Ctrl+Shift+V, paste as unformatted text and control how each column is interpreted, find+replace using regexp's, have complete control over all aspects of the data.
- Advanced text editors - Notepad++, VSCode, Geany, SumblimeText, Atom.. there's many, and all do a great job in helping us clean our data