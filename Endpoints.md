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
- expected Response:
```
{
    "refresh": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTcxMDQ0Mjk5NSwiaWF0IjoxNzEwMzU2NTk1LCJqdGkiOiIyOTI3ZmRiNmEzZTM0MjYwYWFjODc3N2ZjM2FlMTg0YSIsInVzZXJfaWQiOjN9.Bd44Pa3jeDU7UhBNYReelYpDgwEdt34tfzuBg-A9l0M",
    "access": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNzEwMzYwMTk1LCJpYXQiOjE3MTAzNTY1OTUsImp0aSI6IjFjNzAwYTI2NjkwNDQ3MmVhMjhmNmFkZDJjYTA5NGY5IiwidXNlcl9pZCI6M30.KqbMzH8xXOPVrbg9Kkl2tmusi2pi2gjvnbSNHI36SfM",
    "user_id": 3,
    "email": "rudeyko.oleksiy@gmail.com"
}
```
***

# 3. logout/

- blacklists the token and it's no more available for authentication

***


# 4. api/token/refresh/

- generates refresh token for authentication
- expected Response:

***


# 5. messages/

***


# 6. companies/

- Method: GET

- retrieves the list of all companies

## 6.1. companies/<int:pk>/

## 6.2. companies/subscribe/

- Method: POST

- subscribes to company

- raw data example:
```
{
    "company": "1",
    "get_email_newsletter": "false"
}
```
- expected Response:



***
