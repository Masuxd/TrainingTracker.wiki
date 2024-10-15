API POST routes require data in JSON-object. POST routes are used for authentication and when data is added or updated in server.

example:
```
final response = await http.post(
  Uri.parse('$baseUrl/login'),
  headers: {'Content-Type': 'application/json'},
  body: jsonEncode({'username': username, 'password': password}),
);
```

API GET routes require information in URL, and return data in JSON. GET routes are used for fetching data from server when secure data isn't sent to server (password for example)

example:
```
final response = await http.get(
  Uri.parse('$baseUrl/users?username=$username'),
);
```

cookies are stored and loaded by cookie_storage.dart

it can be used to load the cookies to variable, which is then included in API-call

example:
```
final cookies = await secureStorage.readAll();
final cookieHeader = cookies.entries.map((e) => '${e.key}=${e.value}').join('; ');

final response = await http.get(
  Uri.parse('$baseUrl/users?username=$username'),
  headers: {
    'Cookie': cookieHeader,
  },
);
return response;
```
***

current authentication related API-routes, they all use POST:


* login:
  * http://localhost:3000/auth/login
  * requires username and password, gives session-ID as cookie
* register:
  * http://localhost:3000/auth/register
  * requires email, username and password
* logout:
  * http://localhost:3000/auth/logout
  * requires session-ID
* forgot-password-request:
  * http://localhost:3000/auth/password-reset-request
  * requires email
* insert-password-reset-code:
  * http://localhost:3000/auth/verify-reset-code
  * requires password-reset-code
* new password:
  * http://localhost:3000/auth/password-reset
  * requires password-reset-code and new password
