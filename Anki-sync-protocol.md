** Warning: This protocol information has been reverse engineered from the anki (and ankidroid, and anki-sync-server) source code to the best of my abilities. It may be incorrect or inaccurate. Discuss at https://github.com/Catchouli/learny/issues/12 **

BASE_URL is the base url for syncing (e.g. "").

Operations are post requests and are made relative to the base url. For example, the operation "/sync/hostKey" is a POST request to the address "${BASE_URL}/sync/hostKey", with the parameters and response as below. Responses are in json.

# Operations:

## /sync/hostKey
### Parameters
* 'u' - The username for authentication
* 'p' - The password for authentication
### Response
* 'key' - 

## /sync/meta
## /sync/start
## /sync/applyChanges
## /sync/chunk
## /sync/applyChunk
## /sync/sanityCheck2
## /sync/finish
## /sync/upload
## /sync/download