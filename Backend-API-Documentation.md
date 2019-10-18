# Table of Contents

[Format](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#format)
[Usage](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#usage)
* [Get data for a single recipe](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#get-data-for-a-single-recipe)
* [Get data for all recipes](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#get-data-for-all-recipes)
* [Add a new recipe](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#add-a-new-recipe)
* [Update an existing recipe](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#update-an-existing-recipe)
* [Add a new step](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#add-a-new-step)
* [Update an existing step](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#update-an-existing-step)

[Data Structures](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#data-structures)
* [Recipe](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#recipe)
* [Step](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#recipe)

[Error Types](https://github.com/brystmar/breadsheet/wiki/Backend-API-Documentation#error-types)

***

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
| id | **string** (required) <br /> Internal ID of the desired recipe. |

### Responses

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

### Responses

| Code | Title | Description |
| ---- | ----- | ----------- |
| 200 | OK | The request was successful. |
| 50X | Internal Server Error | An error occurred with the API. |

### Example Response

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
* Any values provided for `id`, `date_added`, `start_time`, or `length` are ignored
* It's recommended to create a step-free recipe first, then add steps later

### Responses

| Code | Title | Description |
| ---- | ----- | ----------- |
| 201 | Created | The resource was successfully created. |
| 202 | Async created | The resource was asynchronously created. |
| 422 | Validation error | A validation error occurred. |
| 50X | Internal Server Error | An error occurred with the API. |

### Example Request
```json
{
	"name": "Paratha",
	"difficulty": "Beginner",
	"source": "https://www.seriouseats.com/recipes/2018/07/paratha-flaky-south-asian-flatbread.html"
}
```

### Example Response
```json
{
	"id": "1232101001.98765",
	"name": "Paratha",
	"difficulty": "Beginner",
	"source": "https://www.seriouseats.com/recipes/2018/07/paratha-flaky-south-asian-flatbread.html",
	"length": 0,
	"date_added": "2019-10-17T22:36:00.000000+0000",
	"start_time": "2019-10-17T22:36:00.000000+0000",
	"steps": []
}
```

## Update an existing recipe
`PUT /update_recipe?id=:id`

Modifies data of the recipe identified by the provided ID.  Updates are made to all attributes provided.  The response for this endpoint only returns a status.

| param | Description |
| ----- | ----------- |
| id | **string** (required) <br /> Internal ID of the desired recipe. |

### Responses

| Code | Title | Description |
| ---- | ----- | ----------- |
| 200 | OK | The request was successful. |
| 404 | Not found | The provided recipe ID doesn't exist. |
| 50X | Internal Server Error | An error occurred with the API. |

### Example Request
```json
{
	"id": "1232101001.98765",
	"name": "Flaky South Asian Flatbread (Paratha)",
	"difficulty": "Intermediate"
}
```

## Add a new step
`POST /add_step?recipe_id=:recipe_id`

Adds a step to the recipe identified by the provided ID.  Step number is required!  The response for this endpoint only returns a status.

| param | Description |
| ----- | ----------- |
| recipe_id | **string** (required) <br /> Internal ID of the desired recipe. |

### Responses

| Code | Title | Description |
| ---- | ----- | ----------- |
| 201 | Created | The resource was successfully created. |
| 202 | Async created | The resource was asynchronously created. |
| 404 | Not found | The resource doesn't exist. |
| 422 | Validation error | A validation error occurred. |
| 50X | Internal Server Error | An error occurred with the API. |

### Example Request
```json
{
	"recipe_id": "1232101001.98765",
	"number": 1,
	"text": "Whisk flour and salt until combined",
	"then_wait": 300
}
```

## Update an existing step
`PUT /update_step?recipe_id=:recipe_id&number=:number`

Modifies the step number indicated.  Updates are made to all attributes provided.  The response for this endpoint only returns a status.

| param | Description |
| ----- | ----------- |
| recipe_id | **string** (required) <br /> Internal ID of the desired recipe. |
| number | **integer** (required) <br /> Number of the step to modify. |

### Responses

| Code | Title | Description |
| ---- | ----- | ----------- |
| 200 | OK | The request was successful. |
| 404 | Not found | The provided recipe ID or step number doesn't exist. |
| 50X | Internal Server Error | An error occurred with the API. |

### Example Request
```json
{
	"recipe_id": "1232101001.98765",
	"number": 1,
	"text": "Whisk flour and salt until combined",
	"then_wait": 300
}
```

# Data Structures
## Recipe
All attributes are required unless otherwise specified.

| Attribute | Description |
| --------- | ----------- |
| id | **string** (hash key) <br /> Internal ID |
| | |
| name | **string** <br /> Recipe name |
| | |
| difficulty | **string** <br /> Indicates how challenging this recipe is: Beginner, Intermediate, Advanced |
| | |
| author | **string** (optional) <br /> Name of the recipe author |
| | |
| source | **string** (optional) <br /> Where this recipe came from |
| | |
| length | **integer** (system field) <br /> Total number of seconds to complete the recipe from start to finish.  Automatically updated by the app when steps are added, modified, or removed. |
| | |
| date_added | **string** (system field) <br /> UTC timestamp when this recipe was added to the database |
| | |
| start_time | **string** (system field) <br /> UTC timestamp of the most recent start time for this recipe |
| | |
| steps | **list** <br /> List of Step objects.  Note: this list can be empty. |

### Recipe Example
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

## Step
All attributes are required unless otherwise specified.

| Attribute | Description |
| --------- | ----------- |
| number | **integer** <br /> Step number (sequential) |
| | |
| text | **string** <br /> Brief summary of the step |
| | |
| then_wait | **integer** <br /> Once this step is complete, wait this long (in seconds) before starting the next step |
| | |
| note | **string** (optional) <br /> Additional notes/directions for this step |

### Step Example
```json
{
	"number": 1,
	"text": "Combine ingredients in a large bowl",
	"then_wait": 0,
	"note": "Do not over-mix!"
}
```

## HTTP Status Codes

| Code | Title | Description |
| ---- | ----- | ----------- |
| 200 | OK | The request was successful. |
| 201 | Created | The resource was successfully created. |
| 202 | Async created | The resource was asynchronously created. |
| 400 | Bad request | Bad request. |
| 401 | Unauthorized | Your API key is invalid. |
| 404 | Not found | The resource does not exist. |
| 422 | Validation error | A validation error occurred. |
| 50X | Internal Server Error | An error occurred with the API. |

## Error Types

| Type | Description |
| ---- | ----------- |
| params_invalid | Your parameters were not valid.|
| unknown_record | Record was not found.|
| unknown_route | URL was not valid.|

### Example Error Response
```json
{
	"error": {
		"type": "params_invalid",
		"message": "Name is required"
	}
}
```