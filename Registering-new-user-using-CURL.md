Hi,

Here is how to add new users to the db using Curl.


```
$ curl localhost:8080/register -H "Content-Type: application/json" --request POST --data '{"username":"name","pwd":"password","email":"email@address.com"}' 
```



