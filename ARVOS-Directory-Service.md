ARVOS Directory Service

Only one instance of this service is run for ARVOS on the Web. All ARVOS client applications connect to this service in order to query available augments for a given location an channel.

The service manages lists of available augments and their properties, such as 
- **arvosVersion**, used so we can mix augments of different versions
- **name**, the name of the augment
- **author**, the name of the author of the augment
- **url**, the url to be used for fetching the actual augment
- **lat**, the latitude of the augment's location, e.g. 45.123456
- **lon**, the longitude of the augment's location, e.g. 100.123456 
- **description**, a short description of the augment
- **radius**, radius in meters inside which this augment is visible