Only **one single** instance of this service is run for ARVOS on the Web. 

**Augment Data**

***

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

_The developer key is used in order to allow to keep augments invisible during development. If the author sets the key, only clients that supply the same key will be able to 'see' the augment._

**Client Request**

***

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

Example:


    http://www.arvos-app.com/directory-service?id=12345678&lat=48.123456&lon=-90.123456&ver=1&plat=iOS


**Server response**

***

The server response is encoded as a JSON document.

Example:

    # Arvos augments list example.
    # 
    # Copyright (C) 2013, Peter Graf,
    #    This program is free software: you can redistribute it and/or modify
    #    it under the terms of the GNU General Public License as published by
    #    the Free Software Foundation, either version 3 of the License, or
    #    (at your option) any later version.
    #
    # I know it is against the JSON spec, but Arvos allows lines starting with '#' as comment lines.
    #
    {
        # Redirect to another url
        #
        # "redirect": "http://www.mission-base.com/arvos/augments.json",
        
        # A session id to be used for requests to the Arvos server
        #
        "sessionId" : "abcdef01",
        
        # List of augments
        #
        "augments": [
            {
                "arvosVersion" : 1,
                "name": "Test Augment 1",
                "author": "Peter Graf",
                "url": "http://www.mission-base.com/augments/augment1.json",
                "lat": 45.123456,
                "lon": 100.123456,
                "description": "This is the first test augment.",
                "category": "Art"
            },
            {
                "arvosVersion" : 1,
                "name": "Test Augment 2",
                "author": "Peter Graf",
                "url": "http://www.mission-base.com/augments/augment2.json",
                "lat": 45.123456,
                "lon": 100.123456,
                "description": "This is the second test augment.",
                "category": "Art"
            },
            {
                "arvosVersion" : 1,
                "name": "Test Augment 3",
                "author": "Peter Graf",
                "url": "http://www.mission-base.com/augments/augment3.json",
                "lat": 45.123456,
                "lon": 100.123456,
                "description": "This is the third test augment.",
                "category": "Art"
            },
            {
                "arvosVersion" : 1,
                "name": "Test Augment 4",
                "author": "Peter Graf",
                "url": "http://www.mission-base.com/augments/augment4.json",
                "lat": 45.123456,
                "lon": 100.123456,
                "description": "This is the forth test augment.",
                "category": "Art"
            }
        ]
    }