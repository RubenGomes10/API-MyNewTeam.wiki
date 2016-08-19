## Events ##

- An event is the specification of a phase / step of a particular competition.

- A competition can have multiple events. 
	- For example:
		 
		>   Step 1 - 100 meter race.
		>   
		>   Step 2 - High jump etc.
		>   
		>   Step 3 - 400 meter race.

### Model ###

- Each event has `name` and `description` fields.

- Each event has a unique identifier `id` auto-generated.

- Below ([`eventSchema`](Events#event)) is specified the Event Model. The required fields for insertion are prefixed with `*` and opcional fields are suffixed with `[optional]`:

#### Event ####

```Javascript
{
	*name: { type:String, require: true },
	*description: { type: String, require: true }
}
```
<br/>

### Routes ###

- `GET api/v1/events` - Get all events with identifier `id`.

- `POST api/v1/events` - Creates a new event, given the follow parameters in Json Object format:
	- `"name"` - Require field. Describes the name of Step.
	- `"description"` - Require field. Describes the description of Step.
		- Example
 
			> <code>{ "name": "Step1", "description": "100 meter race }</code>
<p/>

- `GET /api/v1/events/:id` - Get the event with identifier `id`.

- `PUT api/v1/events/:id` - Updates an event with identifier `id`, given the follow parameters in Json Object format:
	- `"name"` - Optional field. Describes the name of Step.
	- `"description"` - Optional field. Describes the description of Step.
		- Example
 
			> <code> PUT /api/v1/events/5739d8065adfd9f813b962c8
			> 
			> body { "name": "Step1", "description": "100 meter race }   
<p/>

- `DELETE /api/v1/events/:id` - Deletes an event with identifier `id`.

 