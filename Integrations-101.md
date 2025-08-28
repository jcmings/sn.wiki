# Integrations 101

Follow along with me in this intro-to-integrations post! We're going to focus on `REST` (or Representational State Transfer) APIs in this post. 

## Methods

There are a few different "methods" for us to interact with data with a REST API. I'll explain how they would relate to ServiceNow records (but these methods would apply to any system). They are:

* `GET` -- to "read" a record
* `POST` -- to "create" a record
* `PATCH` -- to "update" a record with specific info; for example, if we just wanted to update the short description of a record
* `PUT` -- to "update" a record entirely; this basically clears out fields not mentioned in the request
* `DELETE` -- to "delete" a record

