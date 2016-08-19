## Managers ##

- A Manager can manage all business logic on his club.
- He can manage coaches, athletes, products and everything the [coaches](Coaches) can do.
- Manager can manage all routes of yours junior roles ('Athlete' and 'Coach'). so we can omit a lot routes.

### Model ###

- Manager model uses the [`UserModel`](Users#user) (*userSchema*)

### Routes ###

- `GET /api/v1/managers` - Get all managers.
	 
- `POST /api/v1/managers` - Creates a new manager, given required parameters specified in [`userSchema`](Users#user) and [`accountSchema`](Users#account).

- `GET /api/v1/managers/:id` - Get the manager with identifier `id`.
	
- `PUT /api/v1/managers/:id` - Updates the manager with identifier `id`.
	
- `DELETE /api/managers/:id` - Deletes the manager with identifier `id`.
 
- Since Manager can request all routes of yours junior roles ('Athlete' and 'Coach') we can omit a lot of routes. Bellow are specified some of that routes and explanation:

	- `GET /api/v1/managers/:id/athletes` - This http request doesn't exists since we can obtain this data from http request `GET /api/v1/clubes/:id/athletes` querying the data by club id specified in [Clubs documentation](Clubs#routes).
 
	- `POST /api/v1/managers/:id/athletes` - This http request doesn't exists since it's can be done by request `POST /api/v1/athletes` specified in [Athletes documentation](Athletes#routes).

	- `GET /api/v1/managers/:id/coaches` - This http request doesn't exists since we can obtain this data from http request `GET /api/v1/clubes/:id/coaches` querying the data by club id specified in [Clubs documentation](Clubs#routes).
 
	- `POST /api/v1/managers/:id/coaches` - This http request doesn't exists since it's can be done by request `POST /api/v1/coaches` specified in [Coaches documentation](Coaches#routes).


	- `GET api/v1/managers/:id/competitions`- This http request doesn't exists since we can obtain this data from http request `GET /api/v1/competitions` [Competitions documentation](Competitions#routes) because the manager it's always registered in competitions of your club as supervisor.

