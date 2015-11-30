Find vehicle locations where the car has not moved
```
@connection = ActiveRecord::Base.connection
result = @connection.exec_query("select vin, longitude, count(*) c from vehicle_locations  group by longitude, vin")
doubles = result.map {|dub| dub['c'] != '1'}
doubles.count
```