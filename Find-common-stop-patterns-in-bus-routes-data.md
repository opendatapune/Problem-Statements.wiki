## Data
- Static GTFS data of PMPML as of Jan 2019 : Get from [data repo](https://github.com/opendatapune/data).

## Application
In a transport system like PMPML, there are stretches where multiple routes operate along the same sequence of bus stops. In some cases there are route "families" that are same for most of the way, with only slight differences. If these common patterns can be detected, this can help in following ways:  
- For researchers and planners, to study combined traffic on road stretches, population movement during the day in the city, evolution of bus routes.
- For the transport authority planners, if they make a change like discontinuing a stop or adding a new one, then editing a "pattern" will ripple the change out to all the routes that are involved, making it much easier than manually having to edit each route's data.

## Machine Learning
- We don't know from advance what the patterns are; these have to be detected programmatically.
- This is a good application for Machine Learning.

## Possible output
- JSON like: 
```
[
{ "pattern" : [ .. stop_id's.. ],
  "routes": [ { "route_id": ___ , "start_position": __ , "end_position": __ },
              ... ]
},
...
]
```
- Or table: `Pattern (array or list of stop_id's), route_id, start_position, end_position, direction_id`  (with one pattern repeating for multiple routes)

## Tips
- Study the [static GTFS specifications](https://developers.google.com/transit/). It is a global common standard for transport data. So what you learn and implement here, you can replicate for several other transport systems in the world.
- Analogy : Think of stops as letters in an alphabet. Then routes are words. We have to find the words with common patters, eg: `betting, vetting, sorting` : common pattern is "ting". But just `betting, vetting` have "tting" as common pattern.
- Further application : detect routes diverging from the pattern. eg: R1, R2, R4 have stops A,B,C,D,E . But R3 has A,B,D,E . This could be an error in the data, so it's useful if a program flags it.

## Participate
- https://github.com/opendatapune/Problem-Statements/issues/17