## Workouts ##

- A workout specifies a scheduled event for athletes and coachs to periodically evaluate the marks and  performance of athletes.

- A workout can be scheduled to be performed daily , weekly or monthly by athletes and coaches.

### Model ###

- Each workout has a `title`, `duration`, `description`, `workoutDate` and `state` as required fields.

- Each workout has a unique identifier `id` auto-generated.

- Below ([`workoutSchema`](Workouts#workout)) is specified the Event Model. The required fields for insertion are prefixed with `*` and opcional fields are suffixed with `[optional]`:

#### Workout ####

```Javascript
{
    *title: { type: String, require: true },
    *duration:  { type:String, require: true},
    *description: { type: Number, require: true},
    workoutDate: { type: Date, require: true, default: '' }, //[optional]
    state: { type: String, require: true, default: 'Open'} //[optional]
}
```
<br/>

### Routes ###

- `GET api/v1/workouts?state=['Open','Scheduled','Completed','Canceled']` - Get all workouts with identifier `id` by default if no query parameters are passed in http request. This request can be filtered by state of workout on query parameter `state` if is passed into http request. The state parameter can have four values:

	- `Open` - Get all open workouts. This workouts are just created and aren`t yet scheduled.
	- `Scheduled` - Get all scheduled workouts.
	- `Completed` - Get all completed workouts.
	- `Canceled`  - Get all canceled workouts.

<p/>
- `POST api/v1/workouts` - Creates a new workout, given the follow parameters in Json Object format:
	- `"title"` - Required field. Describes the title of Workout.
	- `"duration"` - Required field. Describes the duration of Workout expressed in hours and minutes.	
	- `"description"` - Required field. Describes the description of workout.
	- `"workoutDate"` - Optional field. Describes the Date of scheduled workout.
	- `"state"` - Optional field. Describes the state of workout. By default his value are 'Open'. This state can have four values - ['Open', 'Scheduled', 'Completed', 'Canceled'].		
		- Example
		
			```Json  
			{ 
              "title": "Race workout",  
			  "duration": "2.5",  
			  "description": "10 circle runs , 5 sprints.",
			  "workoutDate" : "2016:06:08 17:30:00",  
			  "state": "Scheduled"  
			}
               ```
		
<p/>

- `GET /api/v1/workouts/:id` - Get the workout with identifier `id`.

- `PUT api/v1/workouts/:id` - Updates a workout with identifier `id`, given the follow parameters in Json Object format:
	- `"title"` - Required field. Describes the title of Workout.
	- `"duration"` - Required field. Describes the duration of Workout expressed in hours and minutes.	
	- `"description"` - Required field. Describes the description of workout.
	- `"workoutDate"` - Optional field. Describes the Date of scheduled workout.
	- `"state"` - Optional field. Describes the state of workout. By default his value are 'Open'. This state can have four values - ['Open', 'Scheduled', 'Completed', 'Canceled'].		
		- Examples
 
			> <pre>PUT /api/v1/workouts/5739d8065adfd9f813b962c8  
			> 
			>{  
			>  "title": "Sprint workout",  
			>  "duration": "1.5" (1,5h),  
			>  "description": "25 sprints of 100 meters.",
			>  "workoutDate" : "2016:06:09 17:30:00",  
			>  "state": "Scheduled"  
			> }
			>   
			> PUT /api/v1/workouts/5739d8065adfd9f8133972c9  
			> 
			>{  
			>  "state": "Completed"  
			>}</pre>     
<p/>

- `DELETE /api/v1/workouts/:id` - Deletes a workout with identifier `id`.

 