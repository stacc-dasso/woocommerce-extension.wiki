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
* If instead of clicking on one of the recommended items, the user clicks on an unrelated product in the store, that information is still sent to STACC and a new recommendation box generated in product view.
* If instead of going straight to checkout after selecting an item, the user continues to browse items, events are still sent to STACC and new recommendation boxes generated.

[Related issues](https://github.com/stacc-dasso/woocommerce-extension/issues?utf8=%E2%9C%93&q=label%3AUC1+)

## Use Case 2 - Linking a web store to the STACC recommender system

### Preconditions
* User is logged into the web store as an admin
* User has opened the extension's admin panel
* User has received an API key and a shop ID from STACC

### Primary actor
* Web store admin

### Main Scenario
1. User enters valid API key into the API key field in the admin panel.
2. User enters valid shop ID into the shop ID field in the admin panel.
3. User clicks on "Confirm".
4. The data is sent to STACC.
5. STACC verifies the user's credentials and displays a success message for the user.
6. The extension attempts to communicate with STACC's API.
7. Upon success, the user is notified that the install was a success.
8. The web store's products are synced to STACC's server.

### Alternative scenarios
* If invalid credentials are provided, both fields are cleared and the user is informed.
* If unable to reach STACC's API after successfully verifying shop ID and API key, the user is informed and a new attempt is made every 30 seconds.

[Related issues](https://github.com/stacc-dasso/woocommerce-extension/issues?utf8=%E2%9C%93&q=label%3AUC2+)
