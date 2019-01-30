Openstreetmap.org (OSM for short) is the people's alternative to google maps, where all the geospatial data collected is available open source without any limitations for both non-profit and commercial uses. As GIS technologies emerge, the importance of this common pool of open data is only increasing.

Openstreetmap is like a wiki, in geospatial terms. Hence, the data in it is only what is contributed by people like you and me. Urban areas in India have gotten pretty good coverage, but rural areas have lesser. So it's up to us to close that gap. 

So in this hackathon we are keeping a mapping track, for the Maharashtra rural roads mapping project. We are using Tasking Manager tool created by OSM volunteers community : It splits a large area into grid squares. Each participant can take up a grid square, map it, save to OSM, then move on to another.

We have identified two talukas to target for this hackathon:

- Latur Taluka roads mapping task : https://tasks.teachosm.org/project/763
- Achalpur Taluka roads mapping task : https://tasks.teachosm.org/project/824

The primary aim is to ensure that all sizeable human settlements have the road connecting them with the nearest road network (like state highway) marked. The default road-type is "Minor / Unclassified road".
This is also a great way to learn many things about mapping and GIS.

This task is a catch-all : Does not require any prior skills other than point-and-click. In fact, some of the done work you will see in the tasks has been done by a group of children in Pune.

### Getting started
- You must have an account made on openstreetmap.org . You can use your github or google or other account for simplified signup.
- Please visit tasks.teachosm.org and sign in from the top left. There will be an access-grant to do so you can be logged in here too with your OSM account.
- Check out the videos on https://tasks.teachosm.org/learn . Our task comprises mapping roads mainly, so focus there. For more videos, tutorials see http://www.missingmaps.org/learn/
- If you get the drift, you can start mapping! 

### More exploration
- https://hdyc.neis-one.org : How Did You Contribute : put in your username to get full data analysis of your contributions on OSM.
- http://www.missingmaps.org/
- JOSM : Advanced OSM editor - preferred by power users
- The taluka shapefiles were obtained through processing MH Villages shapefile in QGIS. The shapefile is available from the data repo. Filter down to the taluka, then dissolve. In Achalpur's case, a .5km buffer was first created to catch the disjointed areas in one polygon.

### Participate
https://github.com/opendatapune/Problem-Statements/wiki/Mapping-Rural-Roads-of-Maharashtra-on-OpenStreetMap