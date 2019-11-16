# API Reference (API v1)

**Warning:** this document will change when new endpoints are added/modified/removed.

## Note about this document

This document lists all API endpoints. It specifies the responses and in particular the exact fields in the response (on success). The fields defined in this document are guaranteed to be returned from the respective endpoints. The client (web or app) can use those fields safely.

The document about the [API Response Format](./APIResponseFormat) lists the required format for the responses in different situations (i.e. ordered by HTTP method and response code, and possibly by number of results).

This document is definitely distict from that one. This document specifies every endpoint available in the API. It also shows what HTTP methods can be used on the endpoint and along with every endpoint, there is a small explanation about the behaviour. The response shown in this document defines the *exact* fields that will be returned **to a successful request**! This is in contrast with the other document, that shows a general format of the responses. If an error occurs, it's obvious that the [API Response Format](./APIResponseFormat) will be followed.

## Contents

* [Trips](https://github.com/iw-dbti-2016/travel-companion-web/wiki/APIReference.md#trips)
* [Reports](https://github.com/iw-dbti-2016/travel-companion-web/wiki/APIReference.md#reports)
* [Sections](https://github.com/iw-dbti-2016/travel-companion-web/wiki/APIReference.md#sections)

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
