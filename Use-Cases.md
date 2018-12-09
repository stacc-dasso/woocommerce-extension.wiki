## Use Case 1 - Buying a product

### Preconditions
* User is signed into the web store
* User loads the main page

### Primary Actor
* Customer of the web store

### Main scenario
1. The user is on the main page of the web store.
2. The extension asks the STACC recommender system for a list of recommended products to display, based on the user's identificator and the identificator of the page's recommendation box.
3. [The extension generates a box containing information on the products received from the STACC recommender system.](https://github.com/stacc-dasso/woocommerce-extension/wiki/UI-Mockup#multiple-product-view-recommender-box)
4. The user finds a product they would like to purchase from the recommended products and clicks on it in the recommender box.
5. This event is caught by the extension and information about the product (product ID, properties) are sent to STACC's recommender system.
6. The user is directed to the product's page in the web store (product view).
7. The extension asks the STACC recommender system for a list of recommended products to display, based on the user's identificator and the identificator of the pages recommendation box.
8. [The extension generates a box containing information on the products received from the STACC recommender system.](https://github.com/stacc-dasso/woocommerce-extension/wiki/UI-Mockup#single-product-view-recommender-box)
9. The user proceeds to add the product to their shopping cart.
10. The extension catches the add-to-cart event and sends infromation to the STACC recommender system.
11. The user proceeds to cart.
12. The extension asks the STACC recommender system for a list of recommended products to display, based on the user's identificator and the identificator of the pages recommendation box.
13. [The extension generates a box containing information on the products received from the STACC recommender system.](https://github.com/stacc-dasso/woocommerce-extension/wiki/UI-Mockup#checkout-recommender-box)
14. The user proceeds to checkout.
15. The user pays for the item.
16. The purchase event is caught and sent to STACC.

### Alternative scenarios
* If instead of clicking on one of the recommended items, the user clicks on an unrelated product in the store, that information is still sent to STACC and a new recommendation box generated in product view.
* If instead of going straight to checkout after selecting an item, the user continues to browse items, events are still sent to STACC and new recommendation boxes generated.
* If STACC's recommender system has never seen the user's identificator it will send general recommendations, instead of personalized ones.
* If sending events or receiveing and displaying recommendations runs into an error, it will be logged locally.
* If the API is offline/inaccessible or there is any other error when receiving/displaying recommendations, no recommendation box will be displayed to the user.

[Related issues](https://github.com/stacc-dasso/woocommerce-extension/issues?utf8=%E2%9C%93&q=label%3AUC1+)

## Use Case 2 - Linking a web store to the STACC recommender system

### Preconditions
* User is logged into the web store as an admin
* [User has opened the extension's admin panel](https://github.com/stacc-dasso/woocommerce-extension/wiki/UI-Mockup#extensions-settings-in-admin-panel)
* User has received an API key and a shop ID from STACC

### Primary actor
* Web store admin

### Main Scenario
1. User enters valid API key into the API key field in the admin panel.
2. User enters valid shop ID into the shop ID field in the admin panel.
3. User clicks on "Confirm".
4. The extension attempts to communicate with STACC's API.
5. Upon success, the user is notified that the install was a success.
6. The web store's products are synced to STACC's server.

### Alternative scenarios
* If invalid credentials are provided, both fields are cleared and the user is informed.
* If unable to reach STACC's API after successfully validating shop ID and API key, the user is informed and a new attempt is made every 30 seconds.
* Once the API supports it, after clicking "Confirm" the API key and shop ID is sent to STACC and verified.

[Related issues](https://github.com/stacc-dasso/woocommerce-extension/issues?utf8=%E2%9C%93&q=label%3AUC2+)
