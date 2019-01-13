All responses are in the json format
- games `/games/` Only available if a player is logged in, otherwise will always return 403
   - `/games/` `GET` List of all games that this user is allowed to see
   - `/games/%d` `GET` Show details of game with id %d
   - `/games/play` `POST` parameters: `selected`: json of array of ids of selected features, `useless`: json of array of features that are marked useless. returns an integer of the score of that round

- Login `/login/`
   - `/login` `POST` parameters: `email` `password` `organiser`( on if it is an organiser, anything else if not) Logs a user in
   - `/login/logout` `GET` logs the user out
- GameCreation `/create` Only available if an organiser is logged in, otherwise will always return 403
   - `/create/` `POST` creates a game with selected parameters
   - `/create/patterns` `GET` list of all patterns of this organiser as json
   - `/create/setParam` `POST` parameters: `option`: name of the option, `data`: data string of the option
   - `/create/savePattern` `POST` parameters `title`: title of the new pattern. saves the current selection of paramets as pattern with given title
   - `/create/loadPattern` `POST` parameter: `pattern`: json object of the pattern that is to be loaded. Best to just use the objects that were returned in `/create/patterns`