BASE_URL is the base url for syncing (e.g. "").

Operations are post requests and are made relative to the base url. For example, the operation "/sync/hostKey" is a POST request to the address "${BASE_URL}/sync/hostKey", with the parameters and response as below.

Operations:

### /sync/hostKey
### /sync/meta
### /sync/start
### /sync/applyChanges
### /sync/chunk
### /sync/applyChunk
### /sync/sanityCheck2
### /sync/finish
### /sync/upload
### /sync/download