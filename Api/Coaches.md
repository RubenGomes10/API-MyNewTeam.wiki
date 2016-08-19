## Coaches ##

- A Coach can manage athletes, competitions, workouts, events, results.

### Model ###

- Coach model uses the [`UserModel`](Users#user) (*userSchema*)

### Routes ###

- `GET /api/v1/coaches` - Get all coaches.
	 
- `POST /api/v1/coaches` - Creates a new coach, given required parameters specified in [`userSchema`](Users#user) and [`accountSchema`](Users#account).

- `GET /api/v1/coaches/:id` - Get the coach with identifier `id`.
	
- `PUT /api/v1/coaches/:id` - Updates the coach with identifier `id`.
	
- `DELETE /api/coaches/:id` - Deletes the coach with identifier `id`.
 
- `GET /api/v1/coaches/:id/athletes` - Get all the athletes who belongs to a coach with identifier `id`.
 
- `POST /api/v1/coaches/:id/athletes` - This http request doesn't exists since it's done by request `POST /api/v1/athletes/:id/coaches` specified in [Athletes documentation](Athletes#routes).

- `GET api/v1/coaches/:id/workouts?state=['Open','Scheduled','Completed','Canceled']` - Get all workouts of the coach with identifier `id` by default if no query parameters are passed in http request. This request can be filtered by state of workout on query parameter `state` if is passed into http request. The state parameter can have four values:
	- `Open` - Get all open workouts. This workouts are just created and aren`t yet scheduled.
	- `Scheduled` - Get all scheduled workouts.
	- `Completed` - Get all completed workouts.
	- `Canceled`  - Get all canceled workouts.
<p/>     

- `GET api/v1/coaches/:id/competitions?state=['Active','Completed','Canceled']` - Get all competitions of coach with identifier `id` by default if no query parameters are passed in http request. This request can be filtered by state of competition on query parameter `state` if it's passed in http request. The query parameter `state` can have three values:
	- `Active` - Get all active competitions. This competitions are already scheduled but aren`t completed. 
	- `Completed` - Get all completed competitions.
	- `Canceled` -   Get all canceled competitions.
<p/>

- `POST api/v1/coaches/:id/competitions` - Adds a new competition to the coach with indentifier `id`, given require parameters in the body of http request:
	- `"competition"` - competition `id`.   
