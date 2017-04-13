# Welcome to the API gateway wiki!

## Functionality

When a request is receive by API Gateway: 

**Case 1:**
If incoming request is for log-in, API Gateway gets the login details from incoming request and also gets the user details against which incoming details are to be verified. If the user provided credentials are correct Gateway generates a token and adds it to response header.

**Case 2:** 
If the URL is not for login, API Gateway retrieves the token from the request header and validates it. If the token is valid the gateway gets context URL for micro-service with the help of request URL, and delegates the incoming request to microservice and responds to incoming request with the response received from microservice.
