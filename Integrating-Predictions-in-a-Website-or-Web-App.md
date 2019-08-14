Once predictions are generated through the MorphL API, they can be consumed in a website or web application.

## Overview

The steps for integrating with the API are:

### 1) Generate authentication token

Using the API key and API secret provided by the MorphL Orchestrator, call the `/authorize` endpoint to generate an access token. The format of the request is described [here](https://github.com/Morphl-AI/MorphL-Model-Ecommerce-Shopping-Stage/wiki/API-Endpoints).

As a requirement for protecting the API credentials, the authentication request must be implemented in the backend.

### 2) Get prediction for the current client ID

Once the authentication token has been generated, call the `/shopping-stage/getprediction/<client_id>` endpoint for obtaining the prediction value. The request parameters are described [here](https://github.com/Morphl-AI/MorphL-Model-Ecommerce-Shopping-Stage/wiki/API-Endpoints).

The prediction endpoint will return a response with the following format:

```
{
    "prediction": {
        "client_id": "GA123456.7890912",
        "shopping_stages": {
            "add_to_cart": 0.001,
            "all_visits": 0.161,
            "checkout_with_add_to_cart": 0.0003,
            "checkout_without_add_to_cart": 0,
            "prediction_date": "2019-07-24",
            "product_view": 0.8414,
            "transaction": 0.0002
        }
    },
    "status": 1
}
```

### 3) Process response and take actions

By processing the response, we can identify the shopping stage with the highest probability and implement an adequate call to action. From the above API response, the next shopping stage will the identified as `product_view`.

### Integrating Predictions - Vanilla Javascript


