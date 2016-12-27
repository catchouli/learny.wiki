** Warning: This protocol information has been reverse engineered from the anki (and ankidroid) source code to the best of my abilities. It may be incomplete or incorrect. Discussion at https://github.com/Catchouli/learny/issues/12 **

BASE_URL is the base url for syncing (e.g. "").

Operations are post requests and are made relative to the base url. For example, the operation "/sync/hostKey" is a POST request (multipart/formdata) to the address "${BASE_URL}/sync/hostKey", with the parameters and response as below. Some of the parameters are sent as post parameters (e.g. the host key), and the rest is sent as JSON encoded data in the attached file called 'data'. Responses are in json.

# Operations:

## /sync/hostKey
Authenticate, creating a session. Requires the username and password of the user who wishes to authenticate, and returns a session key.

### POST parameters
none

### JSON ('data') Parameters
* 'u' - The username for authentication
* 'p' - The password for authentication

### Response
* 'key' - The generated session key, which ties this session to the session data on the server, or an error. Required in other requests

## /sync/meta

### POST parameters
* 'k' - The host key, obtained by authenticating with /sync/hostKey
* 's' - The sync key (presumably), generated randomly by the client for a single sync operation, to prevent another client from syncing at the same time. Only one client should be able to sync at once.

### JSON ('data') Parameters
* 'cv' - Client version, comma separated values "client,version,platform" e.g. "ankidesktop,2.0.13,blarg". Anki sync server has special behaviour for "ankidroid,2.3,*"+ and "ankidesktop,2.0.13,*"+ so you might want to choose one of those if using it, otherwise you will get the old response (see below).

### Response
Anki 2.0.13+ and AnkiDroid 2.3+:


## /sync/start
## /sync/applyChanges
## /sync/chunk
## /sync/applyChunk
## /sync/sanityCheck2
## /sync/finish
## /sync/upload
## /sync/download