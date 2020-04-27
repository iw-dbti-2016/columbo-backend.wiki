# Columbo: backend

This is an introduction to the Columbo platform.

## Introduction

The Columbo back-end is implemented using the PHP-framework [Laravel](https://www.laravel.com/).

Authentication is handled by the laravel platform in combination with the [Laravel Sanctum](https://github.com/laravel/sanctum) package. This package makes authentication for both a SPA and API easy, so it can be used for both the SPA and the authentication in the app, which of course consumes the API.

Front-end will be made using [Flutter](https://flutter.dev/). The front-end can be found in [another repo](https://github.com/iw-dbti-2016/columbo-app). Currently, some front-end code has already been written in [Vue.js](https://vuejs.org/) and [Tailwind CSS](https://tailwindcss.com/). This code will still be worked on untill the flutter-codebase's functionalities superseeds the functionalities of the current front-end. Maybe at a later stage we will decide to keep the Flutter codebase for use on mobile platforms and use the SPA in the browser, therefore it might come in handy to have this available at this point. It is also an easier way to do some quick prototyping on the API.

We plan to use following services at some point:

* [OpenStreetMap](https://www.openstreetmap.org/)\
	For showing maps in the reports.
* Maybe [Pusher](https://pusher.com/) or we might implement our own using [Node](https://nodejs.org/en/), [Redis](https://redis.io/) and [Socket.io](https://socket.io/)\
	For pushing messages to clients and to the mobile app.
* Maybe [Open Exchange Rates](https://openexchangerates.org/) (if this functionality is going to be included)\
	To retreive the exchange rates for price conversion when payments are implemented and an overview of the cost must be generated.
* Probably [Let's Encrypt](https://letsencrypt.org/)\
	For SSL-certificates.
* We are looking into [DigitalOcean](https://www.digitalocean.com/)\
	For hosting
* We are looking into [Cloudflare](https://www.cloudflare.com/)\
	For DDoS Protection & Caching
* To be continued...

To continue, get started here:

* Look into the [functionalities](./Functionalities) that are planned
* Check the [requirements](./Requirements) to run this back-end
* Check the [setup](./Setup) that describes how to run this back-end
