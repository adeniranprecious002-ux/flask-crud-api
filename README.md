# Flask REST API

A simple REST API built with Flask.

## Features

- Get data summary
- Search people by first name
- Count records
- Get person by UUID
- Delete person
- Create person
- Custom error handlers

## Endpoints

GET /data

GET /count

GET /name_search?q=John

GET /person/<uuid>

DELETE /person/<uuid>

POST /person

## Run locally

```bash
pip install flask
flask --app server --debug run
```