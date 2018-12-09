## Code Review
That's good to hear.
## Installation
All the releases already have ready to install zip's. Just download and add extension through WooCommerce. For development branch we don't really think there should be a script for doing like 3 clicks for packing the right folder.
## User Acceptance Testing
When having a fresh wordpress install you have to enable the default log:

`define( 'WP_DEBUG_LOG', true );`

Also our extension is using modification of WooCommerce logger and all the logs can be accessed from admin panel:

`Woocommerce -> Status -> Logs` or from `wordpress\wp-content\uploads\wc-logs`

For recording any activity you could have used your own API and API logs just for testing purpose. Or just ask the plugin authors for mock API.