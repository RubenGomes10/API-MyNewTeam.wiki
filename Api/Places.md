## Places ##

- A place is the location where a competition or a workout will be held. 

### Model ###

- Each place has a `address` and `google` fields. 

- Each place has a unique identifier `id` auto-generated.

- The `address` field is an object that contains the follow parameters:
	- `"street"`  
	- `"zip_code"`
	- `"city"` 
	- `"country"` 	  

<p/>

- The `google` field is an object that describes the place on google maps given the follow parameters: 
	
	- `"latitude"`
	- `"longitude"`
	- `"link"`    

<p/>
- Below ([`placeSchema`](Places#place)) is specified the place Model. The required fields for insertion are prefixed with `*` and opcional fields are suffixed with `[optional]`:

#### Place ####

```Javascript
{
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

- `GET api/v1/places` - Get all places with identifier `id`.

- `POST api/v1/events` - Creates a new place base on `address` and `google` fields specified above.

- `GET /api/v1/places/:id` - Get the place with identifier `id`.

- `PUT api/v1/places/:id` - Updates a place with identifier `id`.

- `DELETE /api/v1/places/:id` - Deletes an event with identifier `id`.

 