##![logo](http://arvos-app.com/images/arvos_logo_rgb-weiss32.png) ARVOS

Only **one single** instance of this service is run for [ARVOS](https://github.com/peterGraf/ARVOS/wiki) on the Web. See als the [technical considerations](https://github.com/peterGraf/ARVOS/wiki/ARVOS-Directory-Service-_-Technology)

***

**Channel Data**

***

The service manages lists of available channels and their properties. 
- **arvosVersion**, used so we can mix channels of different versions.
- **name**, the name of the channel.
- **author**, the name of the author of the channel.
- **url**, the url to be used for fetching the actual augment.
- **description**, a short description of the channel (optional).
- **thumbnail**, the url of a thumbnail image to be shown with the channel (optional).
- **information**, the url of a web page giving more information about the channel (optional).
- **developerKey**, a random string that can be set by the author (optional).


_The developer key is used in order to allow to keep augments invisible during development. If the author sets the key, only clients that supply the same key will be able to 'see' the augment._

For each channel the service manages a list of zero or more locations. If no location is stored for a channel at all, the channel is treated as being available globally.
- **lat**, the latitude of the channel's location, e.g. 45.123456.
- **lon**, the longitude of the channel's location, e.g. 100.123456.
- **alt**, the altitude of the channel's location, in meters relative to sea level (optional).
- **radius**, radius in meters inside which this channel is visible.

***

**Client Request**

***

The ARVOS client applications connect to this service in order to query available channels for a given location.

A client request has the following parameters:
- **id**, the session id of the client session
- **lat**, the latitude of the client's current location 
- **lon**, the longitude of the client's current location
- **alt**, the altitude of the client's current location
- **azi**, the client's current azimuth, e.g. 180.123456
- **name**, the name of the channel
- **author**, the name of the author of the channel
- **ver**, the ARVOS version used by the client
- **plat**, the platform of the client, iOS or android
- **dkey**, the developer key set on the client

The attributes **name** and **author** are optional. If given they are used for matching the real names or author names of the channels.

Example:


    http://www.arvos-app.com/directory-service?id=12345678&lat=48.123456&lon=-90.123456&ver=1&plat=iOS

***

**Server response**

***

The server response is encoded as a JSON document.

Example:

    # Arvos channel list example.
    # 
    # I know it is against the JSON spec, but Arvos allows lines starting with '#' as comment lines.
    #
    {
        # Redirect to another url
        #
        # "redirect": "http://www.mission-base.com/arvos/channels.json",
        
        # A session id to be used for requests to the Arvos services
        #
        "sessionId" : "abcdef01",
        
        # List of channels
        #
        "channels": [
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