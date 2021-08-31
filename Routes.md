Request data is sent as `Form` data and responses are in `JSON`

## Create Shortcuts
```
method: "POST",
route: /create

form data: {
    "link":  The destination of your shortcut    (REQUIRED)
    "short": The preferred name of your shortcut (OPTIONAL)
}
```
Example Response:
```JSON
{
  "short": "fo4535jh",
  "token": "ujhdghdfgklnd443"
}
```
The `token` is only sent if you are the owner of the `short`.
You are only the owner of the `short`, if you are the first one to create it.

