## Alvaro users
Alvaro has a built-in user class to make automating logins and managing accounts easy.

### Creating a new user on a server
```python
server = alvaro.Host("localhost", 8888, loginRequired=True)

server.addUser("username", "password123")
```
If the `loginRequired` variable is set to `True`, the server will automatically end connections that do not verify with the proper credentials in time.

You can also change the timeout for clients to log in before getting kicked.
```python
server.loginTimeout = 6
```

### Saving a user
Alvaro offers the ability to save user information in an encrypted file.
```python
user.save(directory)
```
A new file will be created with the username as the filename (ending with .json) and will be automatically encrypted with the user password.