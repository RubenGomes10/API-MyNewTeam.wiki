## Products ##

- A product is used by the Manager for perform some requests and needs into the club.

- An example of this is to rent an bus to transport athletes and coaches to competitions.  

### Model ###

- Each product has a `name`, `quantity` and `price` fields.

- Each product has a unique identifier `id` auto-generated.

- Below ([`productSchema`](Products#product)) is specified the Event Model. The required fields for insertion are prefixed with `*` and opcional fields are suffixed with `[optional]`:

#### Product ####

```Javascript
{
    *name:  { type:String, require: true },
    *quantity: { type: Number, require: true, default: 0 },
    *price: { type: Number, require: true, default: 0.00 }
}
```
<br/>

### Routes ###

- `GET api/v1/products` - Get all products.
	 
- `POST api/v1/products` - Creates a new product, given the follow parameters in Json Object format:
	- `"name"` - Required field. Describes the name of product.
	- `"quantity"` - Required field. Describes the quantity of resources of product to rent / buy. Default value is "0".
	- `"price"` - Required field. Describes the price of product. Default value is "0.00".
<p/>
		
- `GET api/v1/products/:id` - Get a product with identifier `id`.
	
- `PUT api/v1/products/:id` - Updates a product with identifier `id`.
	
- `DELETE api/products/:id` - Deletes a product with identifier `id`.