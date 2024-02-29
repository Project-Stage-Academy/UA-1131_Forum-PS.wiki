# 1. admin/

- access to Django REST Framework admin panel

***

# 2. login/

- Method: POST

- at this endpoint the user provides credentials and gets access token.

- raw data example for credentials:
```
{
    "email": "email@email.com",
    "password": "yourpassword"
}
```

***

# 3. logout/

- blacklists the token and it's no more available for authentication

***


# 4. api/token/refresh/

- generates refresh token for authentication

***


# 5. messages/

***


# 6. companies/

- Method: GET

- retrieves the list of all companies

***
