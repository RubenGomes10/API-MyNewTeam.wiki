## Users ##
	
- There are four types of users: **anonymous**, **athletes**, **coaches** and **managers**.
	
- A Anonymous user is an user non authenticated. He just can see existing clubs, coaches, athletes , competitions and locations of the clubes.

- A [Athlete](Athletes) can edit his information an visualize his competitions, workouts, coaches, events, managers, places, results and monthlyFees.
	
- A [Coach](Coaches) can manage athletes, competitions, workouts, events, results.
	
- A [Manager](Managers) can manage all business on his club. He can manage coaches, athletes, products and everything the coaches do.

### Model ###
	
- Each authenticated user has a local account with unique `username`, `password` and an `email` address.
	
- Each authenticated user can add external accounts, such as `Google` and `Facebook` in your local account.
	
- Each user has a unique `id` auto-generated.   
  	
- Below ([`userSchema`](Users#user)) is specified the User Model. The required fields for insertion are prefixed with `*` and opcional fields are suffixed with `[optional]`:

#### User ####

```Javascript
{
	*name : String,
	*fullName:{
		*first: String,
		mid: String, //[optional]
		*last: String
	},
    //[Fields required - username, password and email]
	*account:{ type: Schema.Types.ObjectId, ref: 'Account' },
	//[optional if the user is an athlete]
    role:{ type: String, require: true, default: 'Athlete' },
	*location: String,
	*phone: String,
	age: Number, //[optional- Auto-generate using birthday field]
	*birthday: Date,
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
	},
	*documentation: {
		*nif: Number,
		*citizen_card: String,
		driving_license: String //[optional]
	},
	coaches: [{ type: Schema.Types.ObjectId, ref: 'User' }], //[optional]
	athletes: [{ type: Schema.Types.ObjectId, ref: 'User' }], //[optional]
	managers: [{ type: Schema.Types.ObjectId, ref: 'User' }], //[optional]
	competitions: [{ type: Schema.Types.ObjectId, ref: 'Competition' }], //[optional]
	workouts: [{ type: Schema.Types.ObjectId, ref: 'Workout' }], //[optional]
	monthlyFees: [{ type: Schema.Types.ObjectId, ref: 'MonthlyFee' }], //[optional]
	*club: { type: Schema.Types.ObjectId, ref: 'Club' }
}
```


- User need a local account for your registration. Below ([`accountSchema`](Users#account))] is specified the Account Model which stores a reference id of user. The required fields for insertion are prefixed with `*` and opcional fields are suffixed with `[optional]`:

#### Account ####

```Javascript
{
	*user: { type: Schema.Types.ObjectId, ref: 'User' },
	*local: {
		*username:{ type: String, required: true, index:{ unique: true } },
		*password:{ type: String, require: true },
		*email: String
	},
	google: { //[optional]
		id: String, //[optional]
		token: String, //[optional]
		name: String, //[optional]
		email: String //[optional]
	},
	facebook: { //[optional]
		id: String, //[optional]
		token: String, //[optional]
		name: String, //[optional]
		email: String //[optional]
	}
}
```

### Routes ###

- `GET /api/v1/users` - Get all users.
	 
- `POST /api/v1/users` - Creates a new user, given require parameters specified above in [`userSchema`](Users#user) and [`accountSchema`](Users#account).

- `GET /api/v1/users/:id` - Get the user with identifier `id`.
	
- `PUT /api/v1/users/:id` - Updates the user with identifier `id`.
	
- `DELETE /api/users/:id` - Deletes the user with identifier `id`. 