[Official OneBusAway API Docs](http://developer.onebusaway.org/modules/onebusaway-application-modules/current/api/where/index.html)

All calls to OBA require a `key`, you can just use `TEST` to start with.

Contents:

* [Nearby Trips and Arrival Times for a Trip](#nearby-trips)
* [Agency Info](#agency)
* [Nearby Routes](#nearby-routes)
* [Arrival Times for a Stop](#arrival-times-for-stop)
* [All Routes](#all-routes)
* [Trip Shape](#trip-shape)
* [Trips for a Route](#trips-for-a-route)
* [Stops for a Route](#stops-for-a-route)

## Nearby Trips

### Get the trips that are nearby a location:
```
/api/where/trips-for-location.json?key=TEST&lat=47.653&lon=-122.307&latSpan=0.008&lonSpan=0.008&includeSchedule=true
```

**[trips-for-location.json](https://gist.github.com/scascketta/0ee07dcdc9415b2db521)**

Params:

* `lat`, `lon` - Your location
* `latSpan`, `lonSpan` (bounding box around your location provided above)
* `includeSchedule` (should always be true)

The response has a list of the nearby trips accessible as `data.list`. The ID for these trips are named `tripId`. To include the schedule for a trip, pass the `includeSchedule=true` query param. Sometimes the schedule is not included.


### Get the arrival times for a trip:
```
/api/where/trip-details/<trip_id>.json?key=TEST
```

#### Example
**[trip-details.json](https://gist.github.com/scascketta/16b5d2d8a426fe6c2220)**

Get a list of arrival times from the response:
```javascript
data.entry.schedule.stopTimes
```

**NOTE:** The arrival times listed are just the seconds after the `serviceDate` (which is listed in milliseconds). So to compute the actual arrival time in milliseconds, do `((serviceDate / 1000) + arrivalTime) * 1000`.

## Agency

Info for agencies is included in most responses from OBA as a list in responses at `data.references.agencies`.

You can also call:
```
/api/where/agency/<agency-id>.json?key=TEST
```

#### Example
**[agency.json](https://gist.github.com/scascketta/01dcc5aa935cef3a9975)**

## Nearby Routes

Get nearby routes:
```
/api/where/routes-for-location.json?key=TEST&lat=27.9681&lon=-82.4764&latSpan=0.08&lonSpan=0.08
```

#### Example
**[routes-for-location.json](https://gist.github.com/scascketta/fdfa8fbc32439062ec7e)**

Get the route data from a response at `data.list`.

## Arrival Times for Stop

```
/api/where/arrivals-and-departures-for-stop/<stop-id>.json?key=TEST
```

Get the predicted (based on real-time data not scheduled data) at `data.entry.arrivalsAndDepartures[i].predictedArrivalTime`.

#### Example
**[arrivals-and-departures-for-stop.json](https://gist.github.com/scascketta/88d21782a9fabe3d1e48)**

## All Routes
```
/api/where/routes-for-agency/<agency-id>.json?key=TEST
```

#### Example
**[routes-for-agency.json](https://gist.github.com/scascketta/3df0e4795c1e9c49adc2)**

## Trip Shape

Shapes belong to trips, so you need to get the details for a trip to find its shapes. The responses from `trips-for-route` or `trips-for-location` will include the shape ID for a trip in the `references.trips` section.

Shapes are described using polylines, which are encoded using Google's [Encoded Polyline Algorithm](https://developers.google.com/maps/documentation/utilities/polylinealgorithm). Might be able to use [Leaflet.encoded](https://github.com/jieter/Leaflet.encoded) to decode polylines. One of the `Leaflet.encoded` examples:

```javascript
var encoded = "_p~iF~cn~U_ulLn{vA_mqNvxq`@";
var polyline = L.Polyline.fromEncoded(encoded);

// prints an array of 3 LatLng objects.
console.log(polyline.getLatLngs());
```

Google made an [interactive utility](https://developers.google.com/maps/documentation/utilities/polylineutility) where you can encode and decode polylines.

Link:

```
/api/where/shape/<shape-id>.json?key=TEST
```

#### Example
**[shape.json](https://gist.github.com/scascketta/835ec641c76bbe60b4bb)**

## Trips for a Route

In order to render routes on a map, we need to get shape (polyline) data from OBA. To get a polyline for a shape, we need the shape's ID. Shapes belong to trips, so we need to get all the trips for a route. You can ask for the trip details (with stop times) with the query param `includeSchedules=true`, but sometimes it doesn't include it (even if the route has active trips).

:warning: `trips-for-route` will return trips that aren't on the requested route. These trips are linked by block ID. https://github.com/OneBusAway/onebusaway-application-modules/issues/90

#### Example
**[trips-for-route.json](https://gist.github.com/scascketta/82a7db1f7b7edf153b94)**

Link:
```
/api/where/trips-for-route/<route-id>.json?key=TEST&includeSchedules=true&includeStatus=true
```

## Stops for a Route

The locations of all the stops are encoded using Google's [Encoded Polyline Algorithm](https://developers.google.com/maps/documentation/utilities/polylinealgorithm) as well.


Link:
```
/api/where/stops-for-route/Hillsborough%20Area%20Regional%20Transit_2.json?key=TEST
```

#### Example
**[stops-for-route.json](https://gist.github.com/scascketta/3aad6a94b6c9ffd9502d)**
