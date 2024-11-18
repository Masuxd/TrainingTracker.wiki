API can be accessed by service files in ./lib/features/api. There are following service files:
* auth
* user
* training session
* training plan
* exercise

Cookie storage handles saving and loading cookies. It is used by API client which handles the API-calls. API client is used by service files. Service files contain functions for posting and fetching data from API, that can be used in rest of the frontend.

Identifying user is done with cookies so when doing request such as get own profile info or save training session there is no need to specify user in any way. When fetching data like specific training session there is need to specify the session ID.

Functions in service files handle URL and request method automatically, so only request data is needed as function input.

Example:

```
    bool loginSuccess = await login({
      'username': data.name,
      'password': data.password,
    });
```

