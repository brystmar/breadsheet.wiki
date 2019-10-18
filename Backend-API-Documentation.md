This app is structured as follows:
* **Backend:** RESTful APIs built on Flask.  Data stored in DynamoDB.
* **Frontend (currently):** WTForms using Jinja2 templates and Bootstrap.
* **Frontend (soon!):** React

# Format
All responses will have the form:
```json
{
	"data": "Mixed type holding the content of the response",
	"message": "Description of what happened"
}
```

Note that all further response definitions will only include the value of the `data` field.

# Usage
## Get data for a single recipe
`GET /recipe?id=:id`

| param | Description |
| ----- | ----------- |
| id | **string (required)** |
|    | Internal ID of the desired recipe. |

**Response**
- `200 - OK` on success.

### Recipe Data Structure
| Attribute | Description |
| --------- | ----------- |
| id | **string** (hash key) |
|    | Internal ID |
| | |
| name | **string** |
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
|        | Total number of seconds to complete the recipe from start to finish |
| | |
| date_added | **string** |
|            | UTC timestamp when this recipe was added to the database |
| | |
| start_time | **string** |
|            | UTC timestamp of the most recent start time for this recipe |
| | |
| steps | **list** |
|       | List of Step objects (see below).  Can be an empty list. |

### Step Data Structure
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
| note | **string** |
|      | Additional notes/directions for this step |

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

- `404 - Not Found` when the provided id doesn't have a corresponding value in the database.

### Get data for all recipes
`GET /recipes`

**Response**
- `200 - OK` on success.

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
					"note": "12-24 hours.  Repeat as necessary, or skip entirely if your starter is already active.",
				},
				{
					"number": 2,
					"text": "Feed the levain",
					"then_wait": 25200,
					"note": "6-8 hours.  Levain must already be mature and active before this step.",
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
