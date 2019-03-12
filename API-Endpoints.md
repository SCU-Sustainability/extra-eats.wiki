# Endpoints

Our api is located on the route `/api`, not the root `/`, so keep that in mind. `/login` is really `/api/login`.

## GET `/`
* Ping route to wake up the Heroku instance

## POST `/login`
* Input: `email`, `password`
* Response: `token`, `user_id`, `provider`
* Logs a user in, and returns a boolean whether the user is a provider or not