## Use Case 1 - Buying a product

### Preconditions
* User is signed into the web store
* User loads the main page

### Primary Actor
* Customer of the web store

### Main scenario
1. The extension - using STACC's API - informs the STACC recommender system of a new user browsing the web store.
2. The extension receives a list of recommended products to display from the STACC recommender system.
3. The extension generates a box containing information on the products received from the STACC recommender system.
4. The user finds a product they would like to purchase from the recommended products and clicks on it in the recommender box.
5. This event is caught by the extension and STACC's recommender system is informed that the user has clicked on a product and new recommendations should be generated.
6. The user is directed to the product's page in the web store (product view).
7. The extension receives a list of recommended products to display from the STACC recommender system.
8. The extension generates a box containing information on the products received from the STACC recommender system.
9. The user proceeds to add the product to their shopping cart.
10. The extension catches the add-to-cart event and informs the STACC recommender system.
11. The user proceeds to checkout.
12. A recommendation box with recommendations based on the user's shopping cart is displayed on the checkout page.
13. The user pays for the item.
14. The purchase event is caught and sent to STACC.

### Alternative scenarios
* If instead of clicking on one of the recommended items, the user instead clicks on an unrelated product in the store, that information is still sent to STACC and a new recommendation box generated in product view.
* If instead of going straight to checkout after selecting an item, the user continues to browse items, events are still sent to STACC and new recommendation boxes generated.