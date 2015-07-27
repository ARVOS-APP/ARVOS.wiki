## Technology Considerations for the ARVOS Directory Service

### Implementation

The ARVOS Directory Service could be implemented in any of the popular web service technologies, like PHP or a Java based web technology. It is run only once on the web as a central service. 

**Requirements:**

- The directory service must be very fast for channel queries.
- Ease of deployment is not a consideration.
- HTTPS must be used as protocol for the administration interface.
- The administration interface for managing the channels must work on all web browsers used by authors.