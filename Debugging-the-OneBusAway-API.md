#### Is OBA online?

- http://52.88.82.199:8080/onebusaway-api-webapp/api/where/agencies-with-coverage.json?key=TEST

#### Do the vehicles have locations?

- http://52.88.82.199:8080/onebusaway-api-webapp/api/where/vehicles-for-agency/1.json?key=TEST

#### Is OBA consuming the protobuf feeds correctly?

- http://52.88.82.199:8080/onebusaway-api-webapp/api/gtfs_realtime/vehicle-positions-for-agency/1.pbtext?key=TEST&debug
- http://52.88.82.199:8080/onebusaway-api-webapp/api/gtfs_realtime/trip-updates-for-agency/1.pbtext?key=TEST&debug

#### Are the protobuf feeds working?

- trips updates: http://52.88.82.199:6996/json?url=https://data.texas.gov/download/rmk2-acnw/application/octet-stream&cleanup=true
- vehicles: 
http://52.88.82.199:6996/json?url=https://data.texas.gov/download/eiei-9rpf/application/octet-stream

#### When was the last time the feeds were updated?

- look at header.timestamp
- look at trip.start_time

#### Was a new gtfs file released?

- https://data.texas.gov/capital-metro

#### Are there any errors in the log files?

```
tail -f /var/www/onebusaway-script/separate/obatemp/apache-tomcat-8.0.30/logs/*
```

- I think “stop not found with id” errors can be ignored

#### Try to restart the oba server

```
/var/www/onebusaway-script/separate/obatemp/apache-tomcat-8.0.30/bin/shutdown.sh
/var/www/onebusaway-script/separate/obatemp/apache-tomcat-8.0.30/bin/startup.sh
```

#### Try to restart the protobuf cleanup server

```
sudo service lambda-gtfsrt status
sudo service lambda-gtfsrt stop
sudo service lambda-gtfsrt start
```