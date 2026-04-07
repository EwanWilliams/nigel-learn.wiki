A detailed description of the server API calls handling back-end and database queries for nigel-learn. In the current implementation all API calls made to the server are designated with `/api/`, e.g. `HOSTNAME/api/module/new`.

# `/module`

The `/module` API path deals with all things to do with the learning modules that can be created using our form (or in a raw JSON format as long as it matches the [schema](https://github.com/EwanWilliams/nigel-learn/wiki/Server-API#module-json-schema)).

## `POST /module/new`

TBD

## `GET /module/data/:id`

TBD

## `GET /module/list`

TBD

---

# `/classroom`

The `/classroom` API path handles most of the user interactions for using the application in a teaching environment. Classroom creation, student mark retrieval, class module retrieval and code generation for both classrooms and students are functions of this path.

## `POST /classroom/new`

TBD

## `GET /classroom/:classId`

TBD

## `GET /classroom/:classId/marks`

TBD

## `GET /classroom/userClasses/:username`

TBD

## `GET /classroom/study/:classCode/:studentCode`

TBD

---

# Module JSON Schema

nigel-learn allows for the creating of custom learning modules for delivery through the nigel-learn web app. Learning modules can be created using our module creator functionality within the web app itself, or can be written in raw JSON so long as the schema is followed.

## TBC JSON Schema

JSON Schema is a work in progress, only the schema as implemented in mongoose [here](https://github.com/EwanWilliams/nigel-learn/blob/main/src/server/models/Module.mjs) is to be trusted currently.

```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Module",
  "type": "object",
  "required": ["title", "brief", "weekPool"],
  "properties": {
    "title": {
      "type": "string",
      "maxLength": 30
    },
    "brief": {
      "type": "string",
      "maxLength": 1000
    },
    "weekPool": {
      "type": "array",
      "items": { "$ref": "#/definitions/week" }
    }
  },
  "definitions": {
    "week": {
      "type": "object",
      "required": ["dateStarting"],
      "properties": {
        "dateStarting": {
          "type": "string",
          "format": "date-time"
        },
        "mailPool": {
          "type": "array",
          "items": { "$ref": "#/definitions/mail" }
        },
        "incomePool": {
          "type": "array",
          "items": { "$ref": "#/definitions/income" }
        },
        "expensePool": {
          "type": "array",
          "items": { "$ref": "#/definitions/expense" }
        }
      },
      "additionalProperties": false
    },
    "mail": {
      "type": "object",
      "required": ["label", "type", "sender", "date", "subject", "body"],
      "properties": {
        "label": { "type": "string", "maxLength": 20 },
        "type": { "type": "string", "enum": ["expense", "income", "info"] },
        "sender": { "type": "string", "maxLength": 30 },
        "date": { "type": "string", "format": "date-time" },
        "subject": { "type": "string", "maxLength": 50 },
        "body": { "type": "string", "maxLength": 300 },
        "amount": { "type": "number" }
      },
      "additionalProperties": false
    },
    "income": {
      "type": "object",
      "required": ["label", "category", "amount"],
      "properties": {
        "label": { "type": "string", "maxLength": 20 },
        "category": { "type": "string", "enum": ["paye", "invoice", "casual"] },
        "amount": { "type": "number" }
      },
      "additionalProperties": false
    },
    "expense": {
      "type": "object",
      "required": ["label", "category", "amount"],
      "properties": {
        "label": { "type": "string", "maxLength": 20 },
        "category": {
          "type": "string",
          "enum": ["rent", "travel", "food", "phone", "subscriptions", "savings", "fun", "other"]
        },
        "amount": { "type": "number" }
      },
      "additionalProperties": false
    }
  },
  "additionalProperties": false
}
```
