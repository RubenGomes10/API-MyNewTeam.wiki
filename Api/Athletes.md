## Athletes ##

- A Athlete can edit his information an visualize his competitions, workouts, coaches, events, managers, places, results and monthlyFees.

### Model ###

- Athlete model uses the [`UserModel`](Users#user) (*userSchema*)

### Routes ###

- `GET /api/v1/athletes` - Get all athletes.
	 
- `POST /api/v1/athletes` - Creates a new athlete, given required parameters specified in [`userSchema`](Users#user) and [`accountSchema`](Users#account).

- `GET /api/v1/athletes/:id` - Get the athlete with identifier `id`.
	
- `PUT /api/v1/athletes/:id` - Updates the athlete with identifier `id`.
	
- `DELETE /api/athletes/:id` - Deletes the athlete with identifier `id`.
 
- `GET /api/v1/athletes/:id/coaches` - Get all the coaches of a athlete with identifier `id`.
 
- `POST /api/v1/athletes/:id/coaches` - Adds a new coach to the athlete with indentifier `id`, given require parameters in the body  of http request:
	- `"coach"` - coach `id`.		
<p/>

- `GET api/v1/athletes/:id/monthlyFees` - Get all monthlyFees of athlete with identifier `id`.

- `POST api/v1/athletes/:id/monthlyFees` - Creates a new monthlyFlee to the athlete with identifier `id`, given the follow parameters in Json Object format:
	- `"value"` - Require field. Describes the payment price.
	- `"paymentDate"` - Optional `Date` field in format `mm/dd/yyyy`. If this field is `undefined` the default value are the current month, year and day 31. 
	- `"month"` - Optional `Number` field. This field describe the month of payment. Default value - Current month.
	- `"year"` - Optional Number field. This field describe the year of payment. Default value - Current year.
	- `"paid"`- Optional Boolean field. This field describe if the payment has already paid or not. Default value - false. 
<p/>
- `PUT api/v1/athletes/:id/monthlyFees?monthlyFee={monthlyFeeId}` - Updates the monthlyFee of the athlete with identifier `id`, passing the `"monthlyFee"` query parameter with the `id` of monthlyFee to update and given the follow parameters in Json Object format to the body of http request:
	- `"value"` - Optional `Number` field. Describes the payment price.
	- `"paid"` - Optional `Boolean` field. Describes if the payment already been paid or not.
<p/>

- `GET api/v1/athletes/:id/workouts?state=['Open','Scheduled','Completed','Canceled']` - Get all workouts of the athlete with identifier `id` by default if no query parameters are passed in http request. This request can be filtered by state of workout on query parameter `state` if is passed into http request. The state parameter can have four values:
	- `Open` - Get all open workouts. This workouts are just created and aren`t yet scheduled.
	- `Scheduled` - Get all scheduled workouts.
	- `Completed` - Get all completed workouts.
	- `Canceled`  - Get all canceled workouts.
<p/>     

- `GET api/v1/athletes/:id/competitions?state=['Active','Completed','Canceled']` - Get all competitions of athlete with identifier `id` by default if no query parameters are passed in http request. This request can be filtered by state of competition on query parameter `state` if it's passed in http request. The query parameter `state` can have three values:
	- `Active` - Get all active competitions. This competitions are already scheduled but aren`t completed. 
	- `Completed` - Get all completed competitions.
	- `Canceled` -   Get all canceled competitions.
<p/>

- `POST api/v1/athletes/:id/competitions` - Adds a new competition to the athlete with indentifier `id`, given require parameters in the body of http request:
	- `"competition"` - competition `id`.   
<p/>

- `GET api/v1/athletes/:id/results?competition=competitionId` - Get all results, by default, of all competitions that athlete participated with identifier `id` if no query parameters are passed in http request. This request can be filtered by results of specific competition on query parameter `competition` if it's passed in http request. The query parameter `competition` specifies the `id` of competititon that athlete participated.

  