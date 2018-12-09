### Scalability
* For web stores containing less than 500 product types, syncing shall be done in less than 10 seconds.
  * Testing with 512 products, syncing finished in 4 seconds:

  ![](https://i.imgur.com/4DiaFsS.jpg)

### Fault tolerance
* The extension shall not change the look of the web store if it is unable to fetch recommendations for the user (no unnecessary empty box).

  * Testing with Mock API running:

  ![](https://i.gyazo.com/fe10403a5ec4f5b71cacdf95b8348bd2.png)
  
  * Testing with no API:

  ![](https://i.gyazo.com/47a488d9e6c86ab8866b1293ba6bedb4.png)

  ![](https://i.gyazo.com/bc41c50b22346336012e9c656485c2eb.png)

* When there's a problem with receiving products the recommendations box wont show up at all and the shop works as usual.

