# Station census API

This describes the server side of the station census added in WeeWX 5.7
(`weewx.restx.StdStationCensus`). The API server is
[weereg-py](https://github.com/tkeffer/weereg-py), not this repository. It is
implemented in weereg-py 1.12.0, whose README is the full reference. The
pages in this repository that use it are `statistics/index.html` and
`statistics/main.js`.

## Why

Before 5.7, the station registry (`POST /api/v2/stations/`) received the
Python version, platform, and installation paths along with the station URL
and location. From 5.7 on, the registry receives only what it needs for the
map, and the installation details go to the census. The census is keyed by a
random UUID instead of the station URL, so it cannot be linked to a station
on the map.

## Registry: `POST /api/v2/stations/` (changed)

From WeeWX 5.7 the body is:

```json
{
  "station_url": "https://example.com",
  "description": "Beach side weather",
  "latitude": 45.0,
  "longitude": -122.0,
  "station_type": "Vantage",
  "station_model": "Vantage Pro2",
  "weewx_info": "5.7.0"
}
```

`python_info`, `platform_info`, `config_path` and `entry_path` are no longer
sent. Older clients still send them, so the server keeps accepting them, and
treats them as optional.

### Older clients

WeeWX 5.6 and earlier have no UUID. When they send installation details to the
registry, weereg-py stores those details in the census table, not in
`stations`, keyed by a UUID derived from `station_url` (the same every time for
a station). `flask --app weereg migrate-census` copies the details already in
`stations` into the census table, so census statistics cover the full history.
A `source` column tells these rows (`registry`, `history`) from real census
posts (`census`). The derived key can be traced back to the URL, which exposes
nothing new, because the registry always held these details with the URL.

## Census: `POST /api/v2/census/` (new)

Content type `application/json`. At most one post per installation per day.

```json
{
  "station_uuid": "680888cc-d15d-4123-9ac1-82272cc032ac",
  "weewx_info": "5.7.0",
  "python_info": "3.13.5",
  "platform_info": "Linux-6.12.0-amd64-x86_64-with-glibc2.41",
  "config_path": "/etc/weewx/weewx.conf",
  "entry_path": "/usr/share/weewx/weewxd.py"
}
```

| Field           | Required | Notes                                                       |
|-----------------|----------|-------------------------------------------------------------|
| `station_uuid`  | yes      | A UUID. The key. Reject anything that is not a valid UUID.  |
| `weewx_info`    | yes      | Always sent by the client.                                  |
| `python_info`   | no       | Left out if `send_python_info = false`.                     |
| `platform_info` | no       | Left out if `send_platform_info = false`.                   |
| `config_path`   | no       | Left out if `send_config_path = false`.                     |
| `entry_path`    | no       | Left out if `send_entry_path = false`.                      |

A field that is left out means "not shared", not "unchanged": store NULL for
it rather than keeping an earlier value. Ignore unknown fields.

Response: a body whose first line starts with `OK` on success, or `FAIL` and
a reason if the post is rejected (for example, a bad UUID). The client does
not retry after `FAIL`. Any other HTTP error is retried by the client.

Do not store the client's IP address with the census record, or store it
only as long as is needed for rate limiting. Storing it would make it
possible to match census records to registry records.

As implemented in weereg-py 1.12.0, each post adds a row to a `census` table,
like the `stations` table, so that statistics can show change over time.
There is no IP address column. See `weereg/census_schema.sql` in weereg-py.
Create the table on a running server, without touching `stations`, with:

```shell
python3 -m flask --app weereg init-census-db
```

Records not seen for about a month should be treated as stale, as the
registry does.

## Census statistics: `GET /api/v2/census/stats/<info_type>` (new)

Used by `statistics/main.js`. Same response format as the existing
`GET /api/v2/stats/<info_type>`: an object mapping each value to
`[[timestamps...], [counts...]]`. The optional query `?consolidate=1` groups
versions as the registry stats do.

`info_type` is one of `weewx_info`, `python_info`, `platform_info`, and
`installer_info`. `installer_info` is worked out from `config_path` and
`entry_path`, as the registry stats do now. Installations that left out a
field are not counted for that report.

`GET /api/v2/stats/python_info`, `platform_info` and `installer_info` are
served from the census table too, so they give the same answer. The registry
stats endpoint still serves `weewx_info`, `station_type`, `station_model` and
`churn` from `stations`.

## Deploying

Deploy in this order, so that nothing points at an endpoint that does not
exist yet:

1. **weereg-py 1.12.0** on the API server. Follow "Upgrading an existing
   server to 1.12.0" in the weereg-py README. It creates the `census` table
   with `flask --app weereg init-census-db`, restarts the `weereg` service, then
   copies the existing history with `flask --app weereg migrate-census`.
2. **This website.** Check that the API is up first:

    ```shell
    curl -s https://weewx.com/api/v2/census/stats/weewx_info    # expect {} or data
    ```

    Then upload from a checkout of the reviewed branch:

    ```shell
    make upload
    ```

    `make upload` copies the whole site, not only the changed pages
    (`stations.html`, `statistics/`), so upload from a clean checkout of the
    reviewed commit. `register/` is not uploaded; this file is reference only.
3. **WeeWX 5.7.** Nothing to deploy on the server. Stations start posting to
   the census as they upgrade and turn it on.

After step 2, check:

- https://weewx.com/stations.html shows the new "How to Add Your Station" text.
- https://weewx.com/statistics/ lists the census reports, and a registry
  report such as "Station type" still draws a plot. Census reports show the
  history copied from the registry.
- The links to `/docs/5.7/...` work only after the 5.7 docs are published.
  Until then they return 404.

**Rolling back the website:** upload the previous commit with `make upload`.
The registry reports keep working whether or not weereg-py has been upgraded.
