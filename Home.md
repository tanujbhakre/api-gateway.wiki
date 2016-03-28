#Welcome to the API gateway wiki!

##Functionality

When a request is receive by API Gateway: 

**Case 1:**
If incoming request is for log-in it gets the login details from incoming request and gets the user details (by invoking another micro service or in memory database). If the user credentials are correct Gateway generates a token and adds it to response header.

**Case 2:** 
If the URL is not for login gateway retrieves the token from the request header and validates it. If the token is valid the gateway gets context URL for micro-service with the help of incoming request, and delegates the incoming request to micro-service and responds to incoming request with the response received from micro-service.

**Getting User Details**:
When user tries to log in, API Gateway needs to validate the incoming credentials. To achieve this API Gateway uses **UserService** interface. 
Current implementation of API Gateway uses **DummyUserService** implementation which uses in memory configuration. 
To get the details from other source **UserService** needs to be implemented and that implementation needs to be used in API Gateway.

**Configuring the delegation details:**
API Gateway needs a mechanism to understand which micro-service is responsible to handle the incoming request. This is achieved by using the request URL. API Gateway uses **ContextRootProvider** interface. 
Current implementation of API Gateway uses **PropertiesContextRootProvider** implementation, this implementation reads the details from */environment/context-path-mapping.json* to read the configuration on server start up.
Below is sample configuration in **context-path-mapping.json**:

    [
     {
      "patterns":["/user/.*","/login/.*"],
      "context":"https://user.userdetails/"
     },{
      "patterns":["/api/datastore/.*"],
      "context":"https://data.gov.in"
     }
    ]

**pattens**:List of regular expression against which incoming request will be matched.
**context**:Context root for which will be used for request delegation.

The request URL is matched with the all the regular expressions present in pattern and if request URL matches any one of the pattern, corresponding context is used as context path of the micro-service where request is to be delegated.

To get the context root from other source **ContextRootProvider** needs to be implemented and that implementation needs to be used in API Gateway.
