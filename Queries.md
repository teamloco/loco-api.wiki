## Basic structure
Only get requests are permitted at this time. All requests will need to be prefaced with /loco/, and a sub type must be designated. For convenience, a list of acceptable subs is below. Example queries will also be provided

### Subs
Briefly, subs are simply the acronym specifying the transit authority providing the transit data. Simply replace <sub> with the desired transit authority

<strong> Supported </strong>
* mta

### Stops
Stops are referenced by stop_id.

#### Get all stops: /loco/stops?sub=\<sub\>
* Retrieves all stops for a given transit authority 


#### Get a stop's name by stop_id 
