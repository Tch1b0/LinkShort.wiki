## Use shortcut
method: `GET` <br>
route: `/<shortcut>` <br> <br>

The Server responds with a **redirect** to the **destination link** that was declared

## Get all shortcuts
method: `GET` <br>
route: `/links` <br>

Example Response:
```JSON
{
    "79427957":"https://johannespour.de",
    "17a76043":"https://www.youtube.com/watch?v=dQw4w9WgXcQ",
    "a2480aea":"https://ls.johannespour.de/site"
}
```

## Get `JSON` data of certain shortcut
method: `GET` <br>
route: `/<shortcut>/json`

Example response:
```JSON
{
    "short": "17a76043",
    "destination": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
}
```