# Usage basics
### `Creating a pychasing Client`
The pychasing Client is where all https://ballchasing.com API endpoints are exposed.
```py
import pychasing

pychasing_client = pychasing.Client(
    "<your_token>", # your API token
    True, # whether or not to automatically rate limit
    pychasing.types.PatreonTier.Regular # your Patreon tier; Regular = no tier
)
```




# Ping
## Example
```py

```
## Response
