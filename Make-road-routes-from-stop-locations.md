We have Pune's bus routes data is in the form of sequence of stops, which translates to a series of lat-long points like in the screenshot below.  

![bus-route-lines](https://i.imgur.com/MtsaFEo.png)

1. Make a program that takes in this array of lat-long points, and generates an on-road route, with the sequence properly maintained. 
- You can use any routing API like google, openstreetmap, tomtom, graphhopper etc. Some will need payment for more advanced services so try to use free version only.
- One approach could be to break up the route into `A>B, B>C, C>D...`, make road-route of each, and then merge them to create one contiguous route.

2. Run this program on Pune's static-gtfs bus routes data. (available in data repo)
- Will need to process the existing dataset to get the desired input of lat-long points.

3. Layover multiple routes over one another and see if they coincide. Identify stretches of roads where most vehicles pass on. Create visualizations based on this density metric.

### Participate
-https://github.com/opendatapune/Problem-Statements/issues/3