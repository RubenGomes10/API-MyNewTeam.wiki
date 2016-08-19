## Results ##

- A result is described as a mark or score of an athlete in your competition.

### Model ###

- Each product has a [`event`](Events#event), [`athlete`](Users#user), [`competition`](Competitions#competition) and `mark` fields

- Each product has a unique identifier `id` auto-generated.

- Below ([`resultSchema`](Results#result)) is specified the Event Model. The required fields for insertion are prefixed with `*` and opcional fields are suffixed with `[optional]`:

#### Result ####

```Javascript
{
    *event:  { type: Schema.Types.ObjectId, ref: 'Event' },
    *athlete: { type: Schema.Types.ObjectId, ref: 'User' },
    *competition: { type: Schema.Types.ObjectId, ref: 'Competition' },
    *mark: { type: String, require: true }
}
```
<br/>

### Routes ###

- `GET api/v1/results?athlete={athleteID}&competition={competitionID}` - Get all results by default, with identifier `id` if no query parameters are passed in http request. This request can be filtered by athlete, competition or both of params if it's specified on query parameters the values of `athlete` and `competition` fields. 
	
	- If it's passed just `athlete` query parameter on http request the response data returned are the results of a specific athlete.
	- If it's passed just `competition` query parameter on http request the response data is made of by results of a specific competition.
	- If it's passed both of query parameters on http request the response data is made by results of a specific athlete on specific competition.
<p/>
- `POST api/v1/results` - Creates a new result, given the follow parameters in Json Object format:
	
	- `"event"` - Required field. Describes the ref [event](Events#event) of result.
	- `"athlete"` - Required field. Describes the [athlete](Users#user) that this result belongs ".
	- `"competition"` - Required field. Describes the [competition](Competitions#competition)
	- `"mark"`- Required field. Describes the mark / score of athlete in competition. 