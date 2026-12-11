<p align="center"><img src="assets/icon-512.png" width="128" height="128" alt="MuslimSalat"></p>

# MuslimSalat Prayer Times API

MuslimSalat gives Islamic prayer times (Fajr, sunrise, Dhuhr, Asr, Maghrib, Isha), Hijri dates, Ramadan suhoor and iftar times, and the Qibla direction for any place. The API has been free since 2012 and answers in JSON, JSONP or iCalendar.

Each place gets the timetable its local mosque or authority follows, and every reply names it: Regent's Park Mosque for London, Umm al-Qura for Makkah, and so on. You can choose another one with `method=`. `/api/methods.json` lists all 67 methods and local timetables.

- Base URL: `https://muslimsalat.com`
- OpenAPI 3.1 spec: [`openapi.yaml`](openapi.yaml)
- Postman collection: [`postman_collection.json`](postman_collection.json)
- Documentation: https://muslimsalat.com/developers and https://muslimsalat.com/api/

## API key

Get a free key at https://docs.globalquran.com/keys?for=salat. New apps, sites and widgets should send it, either as `?key=YOUR_KEY` or in the `X-API-Key` header. Apps that already use the API keep working without a key. Use is subject to fair use, and the limits depend on your key.

## Examples

Today's times for a place, by coordinates (recommended) or by name:

```sh
curl "https://muslimsalat.com/51.5074,-0.1278/daily.json?key=YOUR_KEY"
curl -H "X-API-Key: YOUR_KEY" "https://muslimsalat.com/london.json"
```

A week from a given date, with the ISNA method and Hanafi Asr:

```sh
curl "https://muslimsalat.com/40.7128,-74.0060/weekly.json?date=2026-12-28&method=isna&asr=hanafi&key=YOUR_KEY"
```

The whole of Ramadan, with imsak and iftar:

```sh
curl "https://muslimsalat.com/21.4225,39.8262/ramadan.json?key=YOUR_KEY"
```

A calendar feed with an alert 10 minutes before each prayer (subscribe with `webcal://`):

```sh
curl "https://muslimsalat.com/51.5074,-0.1278/monthly.ics?alert=10&key=YOUR_KEY"
```

JSONP:

```sh
curl "https://muslimsalat.com/london/daily.json?jsoncallback=showTimes&key=YOUR_KEY"
```

The list of methods, and a Qibla compass image:

```sh
curl "https://muslimsalat.com/api/methods.json"
curl -o qibla.png "https://muslimsalat.com/qibla_compass/200/118.99.png?style=astrolabe"
```

## Things to know

- A place that is not found still returns HTTP 200, with `"status_valid": 0`. Always check `status_valid`.
- Place names are matched loosely. Send `lat,lng` when you have them, and check `address` and `country_code` in the reply.
- Times are 12-hour strings such as `"6:05 am"`, local to `timezone_name`, with daylight saving applied. Dates are not zero-padded (`"2026-12-6"`).
- Near the poles, a time that does not occur that day is an empty string.
- `/daily.json` with no place uses the caller's IP address. Called from a server, it returns the server's location.
- Ramadan start and Hijri dates are calculated; local moon sighting can differ by a day.

## Links

- Terms: https://muslimsalat.com/terms
- Privacy: https://muslimsalat.com/privacy
- Support: info@muslimsalat.com
- MCP server for AI assistants: https://mcp.muslimsalat.com
