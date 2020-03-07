# API Reference (API v1)

**Warning:** this document will change when new endpoints are added/modified/removed.

## Note about this document

**We will largely follow the [JSON:API](https://jsonapi.org/format/) guidelines, there might be some custom modifications.**

This document lists all API endpoints. It specifies the responses and in particular the exact fields in the response (on success). The fields defined in this document are guaranteed to be returned from the respective endpoints. The client (web or app) can use those fields safely.

The document about the [API Response Format](./APIResponseFormat) lists the required format for the responses in different situations (i.e. ordered by HTTP method and response code, and possibly by number of results).

This document is definitely distict from that one. This document specifies every endpoint available in the API. It also shows what HTTP methods can be used on the endpoint and along with every endpoint, there is a small explanation about the behaviour. The response shown in this document defines the *exact* fields that will be returned **to a successful request**! This is in contrast with the other document, that shows a general format of the responses. If an error occurs, it's obvious that the [API Response Format](./APIResponseFormat) will be followed.

## Contents

* [Routes](https://github.com/iw-dbti-2016/columbo-backend/wiki/APIReference.md#routes)
* [Authentication](https://github.com/iw-dbti-2016/columbo-backend/wiki/APIReference.md#authentication)
* [Trips](https://github.com/iw-dbti-2016/columbo-backend/wiki/APIReference.md#trips)
* [Reports](https://github.com/iw-dbti-2016/columbo-backend/wiki/APIReference.md#reports)
* [Sections](https://github.com/iw-dbti-2016/columbo-backend/wiki/APIReference.md#sections)

## Routes

This is a list of all available endpoints. Again, this list might change as the application is under development.

### Authentication

* `[POST  ] /api/v1/auth/register`
* `[POST  ] /api/v1/auth/login`
* `[PATCH ] /api/v1/auth/refresh`
* `[POST  ] /api/v1/auth/password/email`
* `[POST  ] /api/v1/auth/email/resend`

### Trips

* `[GET   ] /api/v1/trips/:tripid`
* `[POST  ] /api/v1/trips/create`
* `[PATCH ] /api/v1/trips/:tripid`
* `[DELETE] /api/v1/trips/:tripid`


* `[GET   ] /api/v1/trips/:tripid/relationships/reports`
* `[POST  ] /api/v1/trips/:tripid/relationships/reports`
* `[PATCH ] /api/v1/trips/:tripid/relationships/reports`
* `[DELETE] /api/v1/trips/:tripid/relationships/reports`

* `[GET   ] /api/v1/trips/:tripid/relationships/members`
* `[POST  ] /api/v1/trips/:tripid/relationships/members`
* `[PATCH ] /api/v1/trips/:tripid/relationships/members`
* `[DELETE] /api/v1/trips/:tripid/relationships/members`

* `[GET   ] /api/v1/trips/:tripid/relationships/visitors`
* `[POST  ] /api/v1/trips/:tripid/relationships/visitors`
* `[PATCH ] /api/v1/trips/:tripid/relationships/visitors`
* `[DELETE] /api/v1/trips/:tripid/relationships/visitors`

* `[GET   ] /api/v1/trips/:tripid/relationships/payments`
* `[POST  ] /api/v1/trips/:tripid/relationships/payments`
* `[PATCH ] /api/v1/trips/:tripid/relationships/payments`
* `[DELETE] /api/v1/trips/:tripid/relationships/payments`

### Reports

* `[GET   ] /api/v1/reports`
* `[GET   ] /api/v1/reports/:reportid`
* `[POST  ] /api/v1/reports/create`
* `[PATCH ] /api/v1/reports/:reportid`
* `[DELETE] /api/v1/reports/:reportid`


* `[GET   ] /api/v1/reports/:reportid/relationships/plans`
* `[POST  ] /api/v1/reports/:reportid/relationships/plans`
* `[PATCH ] /api/v1/reports/:reportid/relationships/plans`
* `[DELETE] /api/v1/reports/:reportid/relationships/plans`

* `[GET   ] /api/v1/reports/:reportid/relationships/sections`
* `[POST  ] /api/v1/reports/:reportid/relationships/sections`
* `[PATCH ] /api/v1/reports/:reportid/relationships/sections`
* `[DELETE] /api/v1/reports/:reportid/relationships/sections`

### Sections

* `[GET   ] /api/v1/sections`
* `[GET   ] /api/v1/sections/:sectionid`
* `[POST  ] /api/v1/sections/create`
* `[PATCH ] /api/v1/sections/:sectionid`
* `[DELETE] /api/v1/sections/:sectionid`

* `[GET   ] /api/v1/sections/:sectionid/relationships/payments`
* `[POST  ] /api/v1/sections/:sectionid/relationships/payments`
* `[PATCH ] /api/v1/sections/:sectionid/relationships/payments`
* `[DELETE] /api/v1/sections/:sectionid/relationships/payments`

* `[GET   ] /api/v1/sections/:sectionid/relationships/locationable`
* `[POST  ] /api/v1/sections/:sectionid/relationships/locationable`
* `[PATCH ] /api/v1/sections/:sectionid/relationships/locationable`
* `[DELETE] /api/v1/sections/:sectionid/relationships/locationable`

### Locations

* `[GET   ] /api/v1/locations/:locationid`
* `[GET   ] /api/v1/locations/closest/:params`
* `[POST  ] /api/v1/locations/:locationid`
* `[PATCH ] /api/v1/locations/:locationid`
* `[DELETE] /api/v1/locations/:locationid`

### POIs

*There's no way to insert POI's, they are system-wide defined. One can only query them.*

* `[GET   ] /api/v1/pois/:poiid`
* `[GET   ] /api/v1/pois/closest/:params`

### Plans

* `[GET   ] /api/v1/reports/:reportid`
* `[POST  ] /api/v1/reports/create`
* `[PATCH ] /api/v1/reports/:reportid`
* `[DELETE] /api/v1/reports/:reportid`

* `[GET   ] /api/v1/reports/:reportid/relationships/locationables`
* `[POST  ] /api/v1/reports/:reportid/relationships/locationables`
* `[PATCH ] /api/v1/reports/:reportid/relationships/locationables`
* `[DELETE] /api/v1/reports/:reportid/relationships/locationables`

### Users

* `[GET   ] /api/v1/users/:userid`
* `[PATCH ] /api/v1/users/:userid`
* `[DELETE] /api/v1/users/:userid`
* `[GET   ] /api/v1/users/:userid/places`

* `[DELETE] /api/v1/users/:userid/detach/places/:placeid`

* `[GET   ] /api/v1/users/:userid/relationships/trips/`
* `[GET   ] /api/v1/users/:userid/relationships/reports`
* `[GET   ] /api/v1/users/:userid/relationships/sections`
* `[GET   ] /api/v1/users/:userid/relationships/locations`
* `[GET   ] /api/v1/users/:userid/relationships/plans`
* `[GET   ] /api/v1/users/:userid/relationships/payments`

### Places

* `[GET   ] /api/v1/places/:placeid`
* `[GET   ] /api/v1/places/closest/:params`
* `[POST  ] /api/v1/places/create`
* `[PATCH ] /api/v1/places/:placeid`
* `[DELETE] /api/v1/places/:placeid`

### Payments

*Payments are fully handled within the trip or section API sub-points.*

### Documents

TBD, these are not very important and they are some of the last features to implement in the platform.

### Links

TBD, these are not very important and they are some of the last features to implement in the platform.

### Actions

*Users cannot add or modify actions, the system inserts rows in this table automatically on every action. The API does allow users to look at actions.*

* `[GET   ] /api/v1/actions`

### Comments

TBD if this is even going to be implemented. In any case it would be the last step.


## Authentication

### `POST /api/v1/auth/register`

### `POST /api/v1/auth/login`

### `PATCH /api/v1/auth/refresh`

### `DELETE /api/v1/auth/logout`? (I think not for API?)

### `POST /api/v1/auth/password/email`

### `POST /api/v1/auth/password/email`

### `POST /api/v1/auth/email/resend`

## Trips

### `GET /api/v1/trips/:id`

Returns the trip with id equal to the url-parameter.
  If the user has access to this trip.

Returns: (preliminary, this is an example of the format to be used in this document)
```JSON
{
	"success": true,
	"data": {
		"id": 1,
		"user": {
			"first_name": "John",
			"middle_name": "",
			"last_name": "Doe",
			"username": "john.doe007",
		},
		"name": "Trip Name",
		"synopsis": "Short description",
		"start_date": "2020-01-01",
		"end_date": "2020-01-02",
		"description": "Complete trip description",
		"visibility": "public",
		"published_at": "2019-11-14 12:52:13",
		"created_at":" 2019-11-14 11:52:13",
		"updated_at": "2019-11-14 11:52:13",
		"deleted_at": null,
	},
}
```

## Reports

## Sections

### `POST /api/v1/trips/:id/reports/:id/sections/:id/locations`

## Locations
## POIs
## Plans
## Users
## Places
## Payments
## Documents
## Links
## Actions
## Comments
