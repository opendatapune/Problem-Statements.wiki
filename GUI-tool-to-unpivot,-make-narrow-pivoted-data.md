## Situation
A lot of data is maintained like this:

![pivoted](https://i.imgur.com/8eE3mkG.jpg)

This structure is referred to as "pivoted", "wide" or "2-dimensional". It makes human-reading more convenient.

But for a program / visualization tool to read this data, it needs to be like this:

![unpivoted](https://i.imgur.com/pEXzt8u.jpg)

This structure is referred to as "unpivoted", "narrow" or "1-dimensional".

So we have a lot of data on PODP that's in the former form. Obviously to be able to analyse or work with it in a programmatic way we need to "unpivot" it.

Programming and data analysis platforms like R, Python do have well-established libraries and functions that do this unpivoting / narrowing work. In python we have the `melt()` function under the popular pandas library.

This task is to take these already existing standard functions to a larger non-coder audience, by means of a user-friendly interface, preferably a website running in web browser with a server at back-end doing the heavy lifting.

## Parameters for GUI
- User can upload or paste in a table having pivoted data
- Basic analysis of uploaded data to catch problems, identify columns
- User gets to specify which columns have to be kept and which to collapse.
- ..and what the values that are collected in one column should be named as (eg: in above screenshots the values column was named "fare_id").

## References
- https://github.com/datameet-pune/datameet-pune.github.io/issues/13 : R program to unpivot created by an SICSR student after datameet session.

## Participate
-https://github.com/opendatapune/Problem-Statements/wiki/GUI-tool-to-unpivot%2C-make-narrow-pivoted-data