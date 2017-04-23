# Welcome to the Animapi docs!

### This is the backend of [petAppy](https://github.com/felipesoares6/petAppy). An app to help find lost pets and unite the community with an easy to use way to know who's pet has been found or lost.

## Login Sequence

### Create user

POST at `/auth` with the following keys: `name, email, password, password_confirmation, confirm_success_url`.
The body should look like this:
```json
{
  "name": "John Bihdu",
  "password": "12345678",
  "password_confirmation": "12345678",
  "email": "john.bihdu@gmail.com",
  "confirm_success_url": "localhost:3000/"
}
```

An email will be sent to the user with a confirmation link. After the confirmation, the User is able to log in.

### Login

Post to `/auth/sign_in` with the following keys: `email, password`.
The body should look like this:

```json
{
  "password": "12345678",
  "email": "john.bihdu@gmail.com"
}
```

The response, if the request matches a user, will be a set of tokens used to make authenticated requests. The tokens will come in form of headers e should be sent as headers too.

The set of tokens is `['access-token', 'token-type', 'uid', 'client']`.

Each request must have the four headers and on every response will come with a new `access-token`, and will make the old one obsolete.

More can be read in [Devise](https://github.com/plataformatec/devise/) and [Devise Token Auth](https://github.com/lynndylanhurley/devise_token_auth). 