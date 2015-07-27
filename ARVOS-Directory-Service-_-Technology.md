## Technology Considerations for the ARVOS Directory Service

### Implementation

The ARVOS Directory Service could be implemented in any of the popular web service technologies, like PHP or a Java based web technology. It is run only once on the web as a central service. 

**Requirements:**

- The directory service must be very fast for channel queries.
- Ease of deployment is not a consideration.
- The channel data must be stored in a way that allows efficient queries by location and channel and author name.
- The data storage technology used should have zero administration overhead.
- HTTPS must be used as protocol for the administration interface.
- The administration interface for managing the channels should work on all web browsers used by the authors.
- The administration interface must have a super user mode, which allows the super users to override data managed by the authors.
- The administration interface should provide a map interface to the authors for placing channels at specific locations.
- The administration interface must allow new authors to register with ARVOS. The registration of new users must verify the author's email by sending a registration response email before the the authors account is activated.
- The author registration 
- It should be possible for authors to keep channels in 'develop mode' so that they are only visible for a selectable group of users
