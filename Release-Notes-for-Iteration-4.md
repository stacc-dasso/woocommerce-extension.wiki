# STACC's WooCommerce Extension
Version: 1.0.0    Date: 10.12.2018
## New Features
1. Logging is now using threshold.
2. The extension is able to display different products in multiple recommended boxes.
3. The extension is able to check credentials.
4. The extension wont try to communicate with the API if credentials check has not succeeded.
5. The extension is now using Session ID instead of User ID
6. The extension is able to retrieve recommendations for non-logged users.
7. Added endpoints to our extension that start logging and product syncing

## Improvements
1. The extension recommended products boxes are now more customizable
2. Logging and error handling has been improved.
3. Sending events is now non-blocking.

## Fixes
1. Fixed running multiple Travis tests at once (Travis CI is now running only one concurrent job at once).

## Known Issues
1. The real API is always giving us an empty list for recommendations (We are waiting on STACC to see what's going on inside their API, because our extension gets an OK for everything we send towards the API) ([ISSUE](https://github.com/stacc-dasso/woocommerce-extension/issues/98)).  
Because of this we still use the Mockup API on our Demo Site with the recommendations being:  
![](https://i.gyazo.com/44bf3567471b1e218d444aa660065943.png)

## Needs To Be Improved
**None.**
