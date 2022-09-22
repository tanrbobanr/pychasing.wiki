# Usage basics
### `Creating a pychasing.Client`
The pychasing Client is where all https://ballchasing.com API endpoints are exposed.
```py
import pychasing

pychasing_client = pychasing.Client(
    "<your_token>", # your API token
    True, # whether or not to automatically rate limit
    pychasing.types.PatreonTier.Regular # your Patreon tier; Regular = no tier
)
```
### `pychasing.Client responses`
When one of the API functions are used, it will return a **pychasing.client.Response** object. This object contains various values from the API call:
```py
res = pychasing_client.get_replay("<replay_id>")

print(res.response)
>>> <class 'requests.Response'>
print(res.operation)
>>> "get_replay"
print(res.value)
>>> {...} # if an abnormal status code is returned, i.e. 409, an appropriate error will be raised, i.e. pychasing.exceptions.DuplicateReplay
```
Each function's **value** attribute of its returned **pychasing.client.Response** object, assuming no error is encountered, returns either a **dict**, **bytes**, or **None**. For example, **get_replay** returns a **dict**, while **download_replay** returns **bytes**. The return type of each function's **Response.value** is noted within its docstring.



# Ping
## Example
```py

```
## Response
