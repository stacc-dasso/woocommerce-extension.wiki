3. The syncing of the inventory will be done in batches of 250 products.
10. The recommender box shall be customizable via css.

### Scalability
1. For web stores containing less than 500 product types, syncing shall be done in less than 10 seconds. (lihtsalt mingi estimate)
2. The extension shall be able to support ??? amount of users concurrently without affecting the response time in a perceivable way.
3. kui ostukorv liiga suureks, ei tohi kuluda pool tundi, et lahti parseda, mis ostukorvis on.

### Usability
1. A web store administrator shall be able to establish a link to the STACC recommender system in less than 1 hour.

### Adaptability
1. The recommender box shall be viewable in different screen sizes/resolutions and adapt accordingly.

### Fault tolerance
1. The extension shall not change the look of the web store if no recommendations are available.
2. The extension shall perform tasks asynchronously.
3. The extension shall not affect the rest of the web store upon encountering a problem. 

### Compatibility
* Recommender boxes shall work on Firefox version 40.0 and above, Google Chrome version 40.0 and above.