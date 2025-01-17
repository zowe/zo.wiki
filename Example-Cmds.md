| Action | Layer | Command |
| ------ | ----- | ------- |
| Read data sets | `ioserver` | `{ "command": "readDataset", "dataset": "USER.PS" }` |
| | `zowex` | `./zowex data-set view "USER.PS"` |
| Read data sets w/ encoding | `ioserver` | `{ "command": "readDataset", "dataset": "USER.PS", "encoding": "ISO8859-1" }` |
| | `zowex` | `./zowex data-set view "USER.PS" --encoding "ISO8859-1"` |
| Write data sets | `ioserver` | `{ "command": "writeDataset", "dataset": "USER.PS", "contents": "<Base64 encoded data>" }` |
| | `zowex` | `./zowex data-set write dsn "USER.PS" "<text data ONLY>"` |
| Write data sets w/ encoding | `ioserver` | _Not yet implemented_ |
| | `zowex` | _Not yet implemented_ |
| List data sets | `ioserver` | `{ "command": "listDatasets", "pattern": "USER.*" }` |
| | `zowex` | `./zowex data-set list "USER.*"` |
| List data set members | `ioserver` | `{ "command": "listDsMembers", "pattern": "USER.PDS" }` |
| | `zowex` | `./zowex data-set list-members "USER.PDS"` |
| List USS files | `ioserver` | `{ "command": "listFiles", "fspath": "/u/users/self" }` |
| | `zowex` | _Not yet implemented_ |
| List jobs | `ioserver` | `{ "command": "listJobs" }` |
| | `zowex` | `./zowex job list` |
| List jobs by owner | `ioserver` | `{ "command": "listJobs", "owner": "USER" }` |
| | `zowex` | `./zowex job list --owner USER` |