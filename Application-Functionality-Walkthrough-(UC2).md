# [Use Case 2](https://github.com/stacc-dasso/woocommerce-extension/wiki/Use-Cases#use-case-2---linking-a-web-store-to-the-stacc-recommender-system)
## Preconditions
![User is in the Recommender's option menu](https://i.gyazo.com/08ca32cf3efa47ac73c749c42f1d9db1.png)
## Scenario
User enters the Shop ID and API Key:  
![User has entered the Shop ID and API Key](https://i.gyazo.com/a2881ad289be6c81ce37f3c0686345c4.png)  
If the fields validate (alphanumeric characters only), the extension will do two things:  
1. Try to communicate with the API  
2. If the extension can communicate with the API it will start the inventory sync process (Currently a dummy method)  

This is the result of a successful installation:  
![API has been contacted and the product sync started](https://i.gyazo.com/4c9fe54ed1959921bada9d1169ab2026.png)

## Covered Alternative Scenarios
1. Invalid input (Shop ID = "++-a"; API Key = "")
![Response to invalid input](https://i.gyazo.com/f8aceac105de51f88541af7f775893b5.png) 