# Internal Acceptance Testing
Internal acceptance testing will test both of our [Use Cases](https://github.com/stacc-dasso/woocommerce-extension/wiki/Use-Cases).
## Use Case 1
### 1. I am on the front page of the shop, logged in as admin (Preconditions filled)

### 2. Front page Recommender Box case
* This is the settings for the Front Page Recommender Box
![](https://i.gyazo.com/7593f3de0833c0611717032e918a3959.png)
* The data received from the API (Notice that the block_id's match):
![](https://i.gyazo.com/25a0efa7e55cef122c2cc863fa1b2d05.png)
* Box on the Front Page (The recommendations give by the API are preset IDs 10 and 11):
![](https://i.gyazo.com/07a038a8ad082a5c233a4f9fb6f5b864.png)

### 3. Clicked on a product I liked from the Recommender Box(Big Beanie) (Product View catching)
* URL of the product (ID is 10):
![](https://i.gyazo.com/84b63780af45ceaa91f663e634e9738e.png)
* Info about the product that the API received:
![](https://i.gyazo.com/ceda25ed56a9669af9fd9a76226218b0.png)
* We are on the page of the product:
![](https://i.gyazo.com/157d65525c6d389b6b406327f989eb17.png)
* Settings of the box present on the page:
![](https://i.gyazo.com/496c3a85a3721a57759afda881fba586.png)
* Data that API send back:
![](https://i.gyazo.com/7a199c80da7a4ac517801b6ed6ef1324.png)
* Recommendation Box in the Product View:
![](https://i.gyazo.com/81340d6ee2eac237f8635662eaf3192e.png)

### 4. Added Big Beanie to cart (Add to Cart catching)
* Prompt that I have added the product to cart:
![](https://i.gyazo.com/103cd6ccf1cf161d8a9bab8ffefaff27.png)
* Data about the object that was sent to API:
![](https://i.gyazo.com/b16c8dbae1b1a73ea537d36e4cf0b0ac.png)

### 5. Went to see my cart
* My cart:
![](https://i.gyazo.com/33e2b8f9e7931702ee53ad1c18812d0b.png)
* Cart box settings:
![](https://i.gyazo.com/e475ab0f03d5338c1dde5fedde7d8790.png)
* Data got from API:
![](https://i.gyazo.com/608588572fe7f836219b790acdafe520.png)
* Cart Box:
![](https://i.gyazo.com/db96efa506afe826f426c851001ca19f.png)

### 6. Proceeding to checkout and doing the payment
* After payment:
![](https://i.gyazo.com/75e9631e35745f4d67e110973539d7aa.png)
* Data sent to the API:
![](https://i.gyazo.com/3c2f6ca2f92276030a85b59b55f44397.png)

### Alternative Scenario Tests
1. When API is Offline
* No Recommender Box is present
![](https://i.gyazo.com/24fdaa52ba8593de58bbdcf5e7129e49.png)
* Logging that a Recommender Box didnt receive any products.
![](https://i.gyazo.com/8cf606d6d305dfd194741fac4742fa18.png)

## Use Case 2
### API Endpoints used  
![](https://i.gyazo.com/2da05453d1e120760557b0e63a96eacd.png)
### Successful credential checking  
![](https://i.gyazo.com/cff1c59a847830292fcc9d810fc073b3.png)
### Unsuccessful credential checking  
![](https://i.gyazo.com/79df0a539a267368448a4cc5ce8c212e.png)
### API Offline  
![](https://i.gyazo.com/04ea41d50bc52c3ec3c918598ce4adc8.png)