## Create Shortcut
method: `POST` <br>
route: `/create` <br>
parameters: <br>

* `link`: _string_ &nbsp;&nbsp;&nbsp; **REQUIRED** <br>
The link which you want to be shortened

* `short`: _string_ &nbsp;&nbsp; **OPTIONAL** <br>
The name of the shortcut you want to create <br> <br>

Example request parameters:
```JSON
link: "https://johannespour.de"
short: "jp"
```
Example response:
```JSON
{
    "short": "jp",
    "token": "18a25043e9"
}
```