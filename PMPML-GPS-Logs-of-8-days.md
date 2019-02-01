## Main data 
PMPML vehicle position logs, from 2019-01-19 16:00 to 2019-01-27 18:00 IST, converted to flat CSV and duplicates removed. 128MB, 3.7 million rows

Download it from our data repo: https://github.com/opendatapune/data

### Data transformations that can be done
- Create individual .gpx format shapefiles, or .geojson shapefiles, of each trip+day, removing the stopped / zero movement entries.
- Convert into input format required by this video-visualization tool : [Runparticles](http://renderfast.com/RunParticles/) and make an awesome video.
- Split the dataset by route, date
- Remove entries of before and after trips

### Guiding questions for analysis
- Find the traffic choke-points, busy corridors, less-frequented stops, etc.
- Compare against scheduled static-gtfs data (also available at tgithub repo)
- Create vehicle-level or route-level performance analysis, like speed charts
- Compare day-on-day movement of same route/trip
- Can we create some visualization like this?
https://dash-gallery.plotly.host/dash-uber-rides
- What is the average speed of vehicles moving within 100 metres of PMC or Deccan or Aundh or Balewadi...
- Time of day and Day of Week analysis.  

### Participate

https://github.com/opendatapune/Problem-Statements/issues/1