This app is structured as follows:
* **Backend:** RESTful APIs built on Flask.  Data stored in DynamoDB.
* **Frontend (currently):** WTForms using Jinja2 templates and Bootstrap.
* **Frontend (soon!):** React

# Format
All responses use JSON formatting and take the following form:
```json
{
	"data": "Mixed type holding the content of the response",
	"message": "Description of what happened"
}
```

Note that all further response definitions will only include the value of the `data` field.

# Usage
## Get data for a single recipe
`GET /get_recipe?id=:id`
Returns a single recipe object, including any embedded steps.

| param | Description |
| ----- | ----------- |
| id | **string** (required) |
|    | Internal ID of the desired recipe. |

**Responses**

| Code | Title | Description |
| ---- | ----- | ----------- |
| 200 | OK | The request was successful. |
| 404 | Not found | The provided recipe ID does not exist. |
| 50X | Internal Server Error | An error occurred with the API. |

### Example Response
```json
{
	"id": "123456.789",
	"name": "First Example Recipe",
	"difficulty": "Beginner",
	"author": "Unnamed technical writer",
	"source": "Grandmother's recipe cards",
	"length": 0,
	"date_added": "2019-10-17T21:02:00.000000+0000",
	"start_time": "2019-10-19T10:30:00.000000+0000",
	"steps": []
}
```

## Get data for all recipes
`GET /get_recipes`
Returns a list of all recipes (including their embedded steps) in the database.

**Responses**

| Code | Title | Description |
| ---- | ----- | ----------- |
| 200 | OK | The request was successful. |
| 50X | Internal Server Error | An error occurred with the API. |

```json
[
	{
		"id": "1560122081.000008",
		"name": "Country Sourdough: Pain de Campagne",
		"difficulty": "Advanced",
		"author": "Ken Forkish",
		"source": "Flour Water Salt Yeast",
		"length": 163500,
		"date_added": "2019-02-15T17:00:00.000000+0000",
		"start_time": "2019-06-11T10:55:08.000000+0000",
		"steps": [
				{
					"number": 1,
					"text": "Revive stored levain",
					"then_wait": 72000,
					"note": "12 to 24 hours, if necessary.",
				},
				{
					"number": 2,
					"text": "Feed the levain",
					"then_wait": 25200,
					"note": "6 to 8 hours.",
				}
			]
	},
	{
		"id": "987654.321",
		"name": "Second Bread Example",
		"difficulty": "Intermediate",
		"author": "Unnamed technical writer",
		"source": "Mom",
		"length": 0,
		"date_added": "2019-10-17T21:02:00.000000+0000",
		"start_time": "2019-10-19T10:30:00.000000+0000",
		"steps": []
	}
]
```

## Add a new recipe
`POST /add_recipe`
Adds a new recipe to the database.  The API returns the full data model for that recipe.
Note:
* Any values provided for `id`, `date_added`, `start_time`, or `length` will be ignored
* It's recommended to create a step-free recipe first, then add steps later

## Example Request
```json
{
	"name": "Paratha",
	"difficulty": "Beginner",
	"source": "https://www.seriouseats.com/recipes/2018/07/paratha-flaky-south-asian-flatbread.html"
}
```

## Example Response
```json
{
	"name": "Paratha",
	"difficulty": "Beginner",
	"source": "https://www.seriouseats.com/recipes/2018/07/paratha-flaky-south-asian-flatbread.html",
	"length": 0,
	"date_added": "2019-10-17T22:36:00.000000+0000",
	"start_time": "2019-10-17T22:36:00.000000+0000",
	"steps": []
}
```

**Responses**

| Code | Title | Description |
| ---- | ----- | ----------- |
| 201 | Created | The resource was successfully created. |
| 202 | Async created | The resource was asynchronously created. |
| 422 | Validation error | A validation error occurred. |
| 50X | Internal Server Error | An error occurred with our API. |

## Data Structures
### Recipe
_All attributes are required unless specified otherwise._

| Attribute | Description |
| --------- | ----------- |
| id | **string** (hash key) <br /> ID |
|    | Internal ID |
| | |
| name | **string** <br /> Name!|
|      | Recipe name |
| | |
| difficulty | **string** |
|            | Indicates how challenging this recipe is: Beginner, Intermediate, Advanced |
| | |
| author | **string** (optional) |
|        | Name of the recipe author |
| | |
| source | **string** (optional) |
|        | Where this recipe came from |
| | |
| length | **integer** |
|        | Total number of seconds to complete the recipe from start to finish.  Automatically updated by the app when steps are added, modified, or removed. |
| | |
| date_added | **string** |
|            | UTC timestamp when this recipe was added to the database |
| | |
| start_time | **string** |
|            | UTC timestamp of the most recent start time for this recipe |
| | |
| steps | **list** |
|       | List of Step objects.  Note: this list can be empty. |

#### Recipe Example
```json
{
	"id": "123456.789",
	"name": "First Example Recipe",
	"difficulty": "Beginner",
	"author": "Unnamed technical writer",
	"source": "Grandmother's recipe cards",
	"length": 0,
	"date_added": "2019-10-17T21:02:00.000000+0000",
	"start_time": "2019-10-19T10:30:00.000000+0000",
	"steps": []
}
```

### Step
_All attributes are required unless specified otherwise._

| Attribute | Description |
| --------- | ----------- |
| number | **integer** |
|        | Step number (sequential) |
| | |
| text | **string** |
|      | Brief summary of the step |
| | |
| then_wait | **integer** |
|           | Once this step is complete, wait this long (in seconds) before starting the next step |
| | |
| note | **string** (optional)|
|      | Additional notes/directions for this step |

#### Step Example
```json
{
	"number": 1,
	"text": "Combine ingredients in a large bowl",
	"then_wait": 0,
	"note": "Do not over-mix!"
}
```

## HTTP Status codes

| Code | Title | Description |
| ---- | ----- | ----------- |
| 200 | OK | The request was successful. |
| 201 | Created | The resource was successfully created. |
| 202 | Async created | The resource was asynchronously created. |
| 400 | Bad request | Bad request. |
| 401 | Unauthorized | Your API key is invalid. |
| 404 | Not found | The resource does not exist. |
| 422 | Validation error | A validation error occurred. |
| 50X | Internal Server Error | An error occurred with our API. |
