| Action | Layer | Command |
| ------ | ----- | ------- |
| Read data sets | `zowex server` | `{"jsonrpc":"2.0","method":"readDataset","params":{"dsname":"USER.PS"},"id":1}` |
| | `zowex` | `./zowex view data-set "USER.PS"` |
| Read data sets w/ encoding | `zowex server` | `{"jsonrpc":"2.0","method":"readDataset","params":{"dsname":"USER.PS","encoding":"ISO8859-1"},"id":1}` |
| | `zowex` | `./zowex view data-set "USER.PS" --encoding "ISO8859-1"` |
| Read USS file | `zowex server` | `{"jsonrpc":"2.0","method":"readFile","params":{"fspath":"/u/users/user/aDirectory/file.txt"},"id":1}` |
| | `zowex` | `./zowex view uss-file "/u/users/user/aDirectory/file.txt"` |
| Read USS file w/ encoding | `zowex server` | `{"jsonrpc":"2.0","method":"readFile","params":{"fspath":"/u/users/user/aDirectory/file.txt","encoding":"ISO8859-1"},"id":1}` |
| | `zowex` | `./zowex view uss-file "/u/users/user/aDirectory/file.txt" --encoding "ISO8859-1"` |
| Write data sets | `zowex server` | `{"jsonrpc":"2.0","method":"writeDataset","params":{"dsname":"USER.PS","data":"aGVsbG8gd29ybGQ="},"id":1}` |
| | `zowex` | `./zowex upload file-to-data-set local.txt "USER.PS"` |
| Write data sets w/ encoding | `zowex server` | `{"jsonrpc":"2.0","method":"writeDataset","params":{"dsname":"USER.PS","data":"aGVsbG8gd29ybGQ=","encoding":"ISO8859-1"},"id":1}` |
| | `zowex` | `./zowex upload file-to-data-set local.txt "USER.PS" --encoding "ISO8859-1"` |
| Write USS files | `zowex server` | `{"jsonrpc":"2.0","method":"writeFile","params":{"fspath":"/u/users/user/aDirectory/file.txt","data":"aGVsbG8gd29ybGQ="},"id":1}` |
| | `zowex` | `./zowex upload file-to-uss local.txt "/u/users/user/aDirectory/file.txt"` |
| Write USS files w/ encoding | `zowex server` | `{"jsonrpc":"2.0","method":"writeFile","params":{"fspath":"/u/users/user/aDirectory/file.txt","data":"aGVsbG8gd29ybGQ=","encoding":"ISO8859-1"},"id":1}` |
| | `zowex` | `./zowex upload file-to-uss local.txt "/u/users/user/aDirectory/file.txt" --encoding "ISO8859-1"` |
| List data sets | `zowex server` | `{"jsonrpc":"2.0","method":"listDatasets","params":{"pattern":"USER.*"},"id":1}` |
| | `zowex` | `./zowex list data-set "USER.*"` |
| List data set members | `zowex server` | `{"jsonrpc":"2.0","method":"listDsMembers","params":{"dsname":"USER.PDS"},"id":1}` |
| | `zowex` | `./zowex list all-members "USER.PDS"` |
| List USS files | `zowex server` | `{"jsonrpc":"2.0","method":"listFiles","params":{"fspath":"/u/users/self"},"id":1}` |
| | `zowex` | `./zowex list uss-files "/u/users/self"` |
| Issue USS command | `zowex server` | `{"jsonrpc":"2.0","method":"unixCommand","params":{"commandText":"whoami"},"id":1}` |
| | `zowex` | _Not directly available (use issue uss-command when implemented)_ |
| List jobs | `zowex server` | `{"jsonrpc":"2.0","method":"listJobs","params":{},"id":1}` |
| | `zowex` | `./zowex list jobs` |
| List jobs by owner | `zowex server` | `{"jsonrpc":"2.0","method":"listJobs","params":{"owner":"USER"},"id":1}` |
| | `zowex` | `./zowex list jobs --owner USER` |
| List spool files for job | `zowex server` | `{"jsonrpc":"2.0","method":"listSpools","params":{"jobId":"JOB01234"},"id":1}` |
| | `zowex` | `./zowex list spool-files JOB01234` |
| Read spool file | `zowex server` | `{"jsonrpc":"2.0","method":"readSpool","params":{"jobId":"JOB01234","spoolId":2},"id":1}` |
| | `zowex` | `./zowex view job-file JOB01234 2` |
| Submit JCL | `zowex server` | `{"jsonrpc":"2.0","method":"submitJcl","params":{"jcl":"aGVsbG8gd29ybGQ="},"id":1}` |
| | `zowex` | `./zowex submit local-file jcl.txt` |
| Submit data set as job | `zowex server` | `{"jsonrpc":"2.0","method":"submitJob","params":{"dsname":"USER.JCL(MEMBER)"},"id":1}` |
| | `zowex` | `./zowex submit ds "USER.JCL(MEMBER)"` |
| Cancel job | `zowex server` | `{"jsonrpc":"2.0","method":"cancelJob","params":{"jobId":"JOB01234"},"id":1}` |
| | `zowex` | `./zowex cancel job JOB01234` |
| Delete job | `zowex server` | `{"jsonrpc":"2.0","method":"deleteJob","params":{"jobId":"JOB01234"},"id":1}` |
| | `zowex` | `./zowex delete job JOB01234` |
| Get job status | `zowex server` | `{"jsonrpc":"2.0","method":"getJobStatus","params":{"jobId":"JOB01234"},"id":1}` |
| | `zowex` | `./zowex view job-status JOB01234` |
| Create data set | `zowex server` | `{"jsonrpc":"2.0","method":"createDataset","params":{"dsname":"USER.NEW","attributes":{"primary":10,"lrecl":80}},"id":1}` |
| | `zowex` | `./zowex create data-set "USER.NEW" --primary 10 --lrecl 80` |
| Delete data set | `zowex server` | `{"jsonrpc":"2.0","method":"deleteDataset","params":{"dsname":"USER.OLD"},"id":1}` |
| | `zowex` | `./zowex delete data-set "USER.OLD"` |
| Create USS file | `zowex server` | `{"jsonrpc":"2.0","method":"createFile","params":{"fspath":"/u/users/user/newfile.txt"},"id":1}` |
| | `zowex` | `./zowex create uss-file "/u/users/user/newfile.txt"` |
| Create USS directory | `zowex server` | `{"jsonrpc":"2.0","method":"createFile","params":{"fspath":"/u/users/user/newdir","isDir":true},"id":1}` |
| | `zowex` | `./zowex create uss-directory "/u/users/user/newdir"` |
| Delete USS file/directory | `zowex server` | `{"jsonrpc":"2.0","method":"deleteFile","params":{"fspath":"/u/users/user/oldfile.txt"},"id":1}` |
| | `zowex` | `./zowex delete uss-item "/u/users/user/oldfile.txt"` |