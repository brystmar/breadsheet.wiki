Welcome to the breadsheet wiki!

This app is structured as follows:
* **Backend:** RESTful APIs built on Flask.  Data stored in DynamoDB.
* **Frontend (currently):** WTForms using Jinja2 templates and Bootstrap.
* **Frontend (soon!):** React

# Backend API Documentation
## Formatting
All responses will have the form:
```json
{
	"data": "Mixed type holding the content of the response."
	"message": "Description of what happened."
}
```

Note that all further response definitions will only include the value of the `data` field.

## Usage
### Get data for all recipes
`GET /recipes`

**Response**
- `200 - OK` on success.

```json
[
	{
		"id": "1560122081.000008",
		"name": "Country Sourdough: Pain de Campagne",
		"author": "Unnamed technical writer",
		"source": "FWSY",
		"length": 163500,
		"difficulty": "Advanced",
		"date_added": "2019-02-15T17:00:00.000000+0000",
		"start_time": "2019-06-11T10:55:08.000000+0000",
		"steps": [
				{
					"number": 1,
					"text": "Revive stored levain",
					"when": "2019-06-11T10:55:08.000000+0000",
					"then_wait": 72000,
					"note": "12-24 hours.  Repeat as necessary, or skip entirely if your starter is already active.",
				},
				{
					"number": 2,
					"text": "Feed the levain",
					"when": "2019-06-12T06:55:08.000000+0000",
					"then_wait": 25200,
					"note": "6-8 hours.  Levain must already be mature and active before this step.",
				}
			]
	},
	{
		"id": "123456.789",
		"name": "Second Bread Example",
		"author": "Unnamed technical writer",
		"source": "Grandmother's recipe cards",
		"length": 0,
		"difficulty": "Intermediate",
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
