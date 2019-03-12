# Client

## Pages
* Pages go in the `/pages` folder. These are named fairly intuitively, if you need the feed, go to `feed.dart`.
* `splash` is currently not being used.

## Models
* Right now the only data model we need is `post`. We're using auto-generated JSON here, so make sure you read up on that [here](https://flutter.dev/docs/development/data-and-backend/json).

## Singletons "services"
* `client.dart` in `data/` is our singleton network client service which sends requests to the server.
