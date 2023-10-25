# Auth

For authentication `accessToken` and `refreshToken` are stored in local storage. On the time of logout they are cleared. For the next middleware to handle routing  a token is set with accessToken for route management.

In case of 401 error the error interceptor of `axios` requests the url for accessing `accesstoken` from `refreshtoken` and request is move forwarded.