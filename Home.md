# TravelCompanion: backend

This is an introduction to the TravelCompanion platform.

## Introduction

The TravelCompanion back-end is implemented using the PHP-framework [Laravel](https://www.laravel.com/).

JWT will be used for authentication over the API. Considering there is only a first-party app, JWT seems a good option. The package [JWT-auth](https://github.com/tymondesigns/jwt-auth) is used. In the Setup, the generation of a `JWT_SECRET`-key is included.

~~Front-end will use [Tailwind CSS](https://tailwindcss.com/) and (probably) [Vue.js](https://vuejs.org/). The front-end communicates with the back-end via the back-end api, which is also used by the Android application you can find [here](https://github.com/iw-dbti-2016/travel-companion-app). Both will use the JWT-authentication. Tokens will be stored in the secure storage on android. In Vue, we are currently looking into Vue's JWT options (external packages).~~

Front-end will be made using [Flutter](https://flutter.dev/). The front-end can be found in [another repo](https://github.com/iw-dbti-2016/travel-companion-app). Currently, some front-end code has already been written in [Vue.js](https://vuejs.org/) and [Tailwind CSS](https://tailwindcss.com/). This code will still be used untill the flutter-codebase's functionalities superseeds the functionalities of the current front-end. The front-end will **no longer be developed** in this repo.

We plan to use following services at some point:

* [OpenStreetMap](https://www.openstreetmap.org/)\
	For showing maps in the reports.
* [Pusher](https://pusher.com/) or we might implement our own using [Node](https://nodejs.org/en/), [Redis](https://redis.io/) and [Socket.io](https://socket.io/)\
	For pushing messages to clients and to the mobile app.
* [Open Exchange Rates](https://openexchangerates.org/)\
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
