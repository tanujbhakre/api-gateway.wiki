**Getting User Details**:
When user tries to log in, API Gateway needs to validate the incoming credentials. To achieve this API Gateway uses **UserService** interface. 

Current implementation of API Gateway uses **DummyUserService** implementation which uses in memory configuration. 
To get the details from other source **UserService** needs to be implemented and that implementation needs to be used in API Gateway.
