All responses are in the json format
- games `/games/`
   - `/games/` `GET` List of all games that this user is allowed to see
   - `/games/%d` `GET` Show details of game with id %d

- Login `/login/`
   - `/login` `POST` parameters: `email` `password` `organiser`( on if it is an organiser, anything else if not) Logs a user in
   - `/login/logout` `GET` logs the user out