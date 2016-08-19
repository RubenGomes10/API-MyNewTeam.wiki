## Competitions ##

- A competition is an event involving all qualified athletes, through minimum requirements (mark), which compete with each other in order to get the best score and be the winner in this competition.

### Model ###

- Each competition has a `scheduledDate`, `description`, [`place`](Places#place), `state`, an array of [`inventory`](Products#product), an array of [`events`](Events#event) and club fields.

- Each competition has a unique identifier `id` auto-generated.

- Below ([`competitionSchema`](Competitions#competition)) is specified the Event Model. The required fields for insertion are prefixed with `*` and opcional fields are suffixed with `[optional]`:

#### Competition ####

```Javascript
{
  *scheduledDate: Date,
  *description: String,
  *place: { type: Schema.Types.ObjectId, ref: 'Place' },
  state: { type: String, require: true, default: 'Active' }, //[optional]
  inventory: [{type: Schema.Types.ObjectId, ref: 'Product' }], //[optional]
  events: [{type: Schema.Types.ObjectId, ref: 'Event' }], //[optional]
  *club: {type: Schema.Types.ObjectId, ref: 'Club' }
}
```
<br/>

### Routes ###

- `GET api/v1/competitions?state=['Active','Scheduled','Completed','Canceled']` - Get all competitions by default, with identifier `id` if no query parameters are passed in http request. This request can be filtered by state of competition on query parameter `state` if is passed into http request. The state parameter can have four values:

	- `Active` - Get all active competitions. This workouts are just created and aren`t yet scheduled.
	
	- `Scheduled` - Get all scheduled competitions.
	
	- `Completed` - Get all completed competitions.
	
	- `Canceled`  - Get all canceled competitions.
<p/>

- `POST api/v1/competitions` - Creates a new competition, given the follow parameters in Json Object format:
	
	- `"scheduledDate"` - Required field. Describes the Date that begins the competition.
	 
	- `"description"` - Required field. Describes the description of competition.
	
	- `"place"` - Required field. Describes the [place](Places#place) where the competition will be performed.
	
	- `"state"`- Required field. Describes the state of competition. This state can have one of the four values ['Open','Scheduled','Completed','Canceled']. Default value is 'Open'.
	
	- `"club"` - Required field. Describes the club of this competition are registered.

<p/>


- `PUT api/v1/competitions` - Updates a competition with identifier `id`, given the follow parameters:
	
	- `"scheduledDate"`
	
	- `"description"`
	
	- `"state"`
	
	- `"club"`

<p/> 

- `GET api/v1/competitions/:id/athletes` - Get all the athletes that are registered in competition with identifier `id`.

- `GET api/v1/competitions/:id/coaches` - Get all the coaches that are registered in competition with identifier `id`.

- `GET api/v1/competitions/:id/events` - Get all the events of  competition with identifier `id`.

- `POST api/v1/competitions/:id/events` - Adds a new [event](Events#event) in competition with identifier `id`.

- `GET api/v1/competitions/:id/products` - Get all the products of  competition with identifier `id`.

- `POST api/v1/competitions/:id/products` - Adds a new [product](Products#product) in competition with identifier `id`.

- `GET api/v1/competitions/:id/results` - Get all the results of  competition with identifier `id`.