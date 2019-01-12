All responses are in the json format
- games `/games/`
   - `/games/` `GET` List of all games that this user is allowed to see
   - `/games/%d` `GET` Show details of game with id %d

- Login `/login/`
   - `/login` `POST` parameters: `email` `password` `organiser`( on if it is an organiser, anything else if not) Logs a user in
   - `/login/logout` `GET` logs the user out
- GameCreation `/create`
   - `/create/` `POST` creates a game with selected parameters
   - `/create/patterns` `GET` list of all patterns of this organiser as json
   - `/create/setParam` `POST` parameters: `option`: name of the option, `data`: data string of the option
   - `/create/savePattern` `POST` parameters `title`: title of the new pattern. saves the current selection of paramets as pattern with given title
   - `/create/loadPattern` `POST` parameter: `pattern`: json object of the pattern that is to be loaded. Best to just use the objects that were returned in `/create/patterns`