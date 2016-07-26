API Gateway needs a mechanism to understand which micro-service is responsible to handle the incoming request i.e. **Service Discovery**. This is achieved with the help of request URL. API Gateway uses **ContextRootProvider** interface which returns with the context root of the microservice responsible for handling the request. Custom implementation of **ContextRootProvider** can be used to achieve [Client-side service discovery](http://microservices.io/patterns/client-side-discovery.html) or [Server Side service discovery.](http://microservices.io/patterns/server-side-discovery.html)

Current implementation of API Gateway uses **PropertiesContextRootProvider** implementation, this implementation reads the details from */environment/context-path-mapping.json* to read the configuration on application start up.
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

-  **pattens** : List of regular expression against which incoming request will be matched.
-  **context** : Context root for which will be used for request delegation.

The request URL is matched with the all the regular expressions present in pattern and if request URL matches any one of the pattern, corresponding context is used as context path of the micro-service where request is to be delegated.

To get the context root from other source **ContextRootProvider** needs to be implemented which should then be used in API Gateway.