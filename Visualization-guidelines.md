Just some guidelines and pitfalls to watch out for.

## Visual level
- Is it clear? Colors.. fonts..
- Is it showing up any difference / disparity, or (in case of time-based) change?
- If interactive, is it understandable?

## Documentation
- Create a `Readme.md` doc to accompany the visualization(s), which explains about them.

## Meta level
- Is it conveying an insight coming out of the data?
- Is it raising any questions?
- Is it relevant to the larger social issue?
- Is it pointing out possible anomalies or gaps in the data that need to be addressed?

## Tips
### Python
- `mpld3` library in python combines the standard `matplotlib` viz's with d3.js and makes the viz _interactive_ . [Check it out](http://mpld3.github.io/).
- `folium` package in python converts your data having lat-longs into interactive, zoomable maps using leaflet.js library. It takes care of a lot of the coding grunt work. [Check out their code examples](https://python-visualization.github.io/folium/quickstart.html). 
- [Kyso.io](https://kyso.io) : A platform for sharing data science notebooks similar to nbviewer but with some more features, direct upload and better support for displaying visualizations. [Here's a notebook](http://kyso.io/KyleOS/plotly-chart-editor?utm_campaign=News&utm_medium=Community&utm_source=DataCamp.com) that showcases a plotly integration in which after we create our viz, we can manually edit it with point-and-click to put labels etc.
- [Trackanimation](https://github.com/JoanMartin/trackanimation/) : Python library that can generate plots and animations of GPS tracks.

### Javascript
- Highcharts JS : Good visualization library. Examples: https://www.highcharts.com/demo/dark-unica
- Charts JS : Another viz library. Examples: https://www.chartjs.org/samples/latest/

