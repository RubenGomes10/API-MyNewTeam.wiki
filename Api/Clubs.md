## Clubs ##

- Main Identity managed by its Managers only.

### Model ###

- Each club has a `name`, `description`, `type`, `address` and `google` fields.

- Each club has a unique identifier `id` auto-generated.

- Below ([`clubSchema`](Clubs#clube)) is specified the Event Model. The required fields for insertion are prefixed with `*` and opcional fields are suffixed with `[optional]`:

#### Club ####

```Javascript
{
    *name: { type: String, require: true},
    *description: { type: String, require: true},
    type: { type: String, require: true, default: 'athletics'}, //[optional]
    *address: {
        *street: String,
        *zip_code: String,
        *city: String,
        *country: String
    },
    google: { //[optional]
        latitude: String, //[optional]
        longitude: String, //[optional]
        link: String //[optional]
    }
}
```
<br/>

### Routes ###

- `GET api/v1/clubs` - Get all clubs.
	 
- `POST api/v1/clubs` - Creates a new club, given the follow parameters in Json Object format:
	- `"name"` - Required field. Describes the title of Club.
	- `"description"` - Required field. Describes the description of Club.
	- `"type"` - Optional field. Describes the desportive type of a club. The type can have multiple values. By default this value is "Athletics"
	- `"address"` - Required field. Describes location of club.
	- `"google"` - Optional field. Describes the google maps location of a club.

<p/>
		
- `GET api/v1/clubs/:id` - Get the club with identifier `id`.
	
- `PUT api/v1/clubs/:id` - Updates the club with identifier `id`.
	
- `DELETE api/clubs/:id` - Deletes the club with identifier `id`.
 
- `GET api/v1/clubs/:id/athletes` - Get all athletes of a club with identifier `id`.
 
- `GET api/v1/clubs/:id/coaches` - Get all coaches of a club with identifier `id`.		

- `GET api/v1/clubs/:id/managers` - Get all managers of a club with identifier `id`.
