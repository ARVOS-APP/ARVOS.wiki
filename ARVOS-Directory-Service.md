ARVOS Directory Service

Only **one single** instance of this service is run for ARVOS on the Web. 

The service manages lists of available augments and their properties, such as 
- **arvosVersion**, used so we can mix augments of different versions
- **name**, the name of the augment
- **author**, the name of the author of the augment
- **url**, the url to be used for fetching the actual augment
- **lat**, the latitude of the augment's location, e.g. 45.123456
- **lon**, the longitude of the augment's location, e.g. 100.123456 
- **alt**, the altitude of the augment's location, in meters relative to sea level
- **description**, a short description of the augment
- **radius**, radius in meters inside which this augment is visible
- **developerKey**, a random string that can be set by the author

The developer key is used in order to allow to keep augments invisible during development. If the author sets the key, only clients that supply the same key will be able to 'see' the augment

The ARVOS client applications connect to this service in order to query available augments for a given location.

A client request has the following parameters:
- **id**, the session id of the client session
- **lat**, the latitude of the client's current location 
- **lon**, the longitude of the client's current location
- **alt**, the altitude of the client's current location
- **azi**, the client's current azimuth, e.g. 180.123456
- **ver**, the ARVOS version used by the client
- **plat**, the platform of the client, iOS or android
- **dkey**, the developer key set on the client

