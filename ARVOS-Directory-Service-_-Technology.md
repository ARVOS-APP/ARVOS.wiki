##![logo](http://arvos-app.com/images/arvos_logo_rgb-weiss32.png) ARVOS
##Technology Considerations for the [ARVOS Directory Service](https://github.com/peterGraf/ARVOS/wiki/ARVOS-Directory-Service)

The ARVOS Directory Service could be implemented in any of the popular web service technologies, like PHP or a Java based web technology. It is run only once on the web as a central service. 

### Requirements

- The directory service must be very fast for channel queries.
- Ease of deployment of the service is not a consideration.
- The channel data must be stored in a way that allows efficient queries by location, channel name and author name.
- Channel name and author name queries should allow matching of channels, e.g. a query for author name 'doe' should show all channels by 'John Doe' and by 'Jane Doe'.
- Channel queries should use HTTP as request protocol. Query responses should be given back in JSON.
- The data storage technology used should have zero administration overhead.
- HTTPS must be used as protocol for the administration interface.
- The administration interface should work on all web browsers used by the authors.
- The administration interface must have a super user mode, which allows the super users to override data managed by the authors.
- The administration interface must allow new authors to register with ARVOS. 
- The registration of new authors must verify the author's email by sending a registration response email before the author's account is activated.
- The author registration used should have zero administration overhead.
- The author registration must not store the author's passwords in the service. Properly salted hashes to the passwords have to be used.
- The author registration should allow the authors to reset their passwords, this process must include email verification.
- It should be possible for authors to keep channels in 'develop mode' so that they are only visible for a selectable group of users.
- The administration interface should provide a map interface to the authors for placing channels at specific locations.
- More than one location must be possible per channel.