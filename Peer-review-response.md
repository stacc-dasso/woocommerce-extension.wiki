## Code Review
That's good to hear.
## Installation
All the releases already have ready to install zip's. Just download and Add New -> Upload Plugin through WordPress. For development branch we don't really think there should be a script for doing like 3 clicks for packing the right folder.

Image that shows the Upload Plugin feature of WordPress:
![](https://i.gyazo.com/26a30225f5e45c349fbc0ab8ef0bfb9e.png)
## User Acceptance Testing
When having a fresh wordpress install you have to enable the default log:

`define( 'WP_DEBUG_LOG', true );`

Also our extension is using modification of WooCommerce logger and all the logs can be accessed from admin panel:

`Woocommerce -> Status -> Logs` or from `wordpress\wp-content\uploads\wc-logs`

For recording any activity you could have used your own API and API logs just for testing purpose. Or just ask the plugin authors for mock API.

We have mentioned these logging specific things in the ReadMe of the extension, so thank you for pointing that out.