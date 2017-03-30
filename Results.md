# Some performance results

## Amazon AWS S3 service 


## Google Cloud Storage service

### 5 Files, 1 kb each, parallel transfer

    $ ./s3perf.sh -n 5 -s 1024 -p
    ...
    Required time to create the bucket:                 1.415s
    Required time to upload the files:                  2.096s
    Required time to download the files:                2.088s
    Required time to erase the objects:                 3.893s
    Required time to erase the bucket:                  0.920s
    Required time to perform all S3-related operations: 10.412s

### 5 Files, 2 kb each, parallel transfer

    $ ./s3perf.sh -n 5 -s 2048 -p
    ...
    Required time to create the bucket:                 1.575s
    Required time to upload the files:                  2.440s
    Required time to download the files:                2.076s
    Required time to erase the objects:                 4.069s
    Required time to erase the bucket:                  1.142s
    Required time to perform all S3-related operations: 11.302s

### 5 Files, 4 kb each, parallel transfer

    $ ./s3perf.sh -n 5 -s 4096 -p
    ...
    Required time to create the bucket:                 1.497s
    Required time to upload the files:                  2.072s
    Required time to download the files:                1.739s
    Required time to erase the objects:                 4.112s
    Required time to erase the bucket:                  1.275s
    Required time to perform all S3-related operations: 10.695s

### 5 Files, 8 kb each, parallel transfer

    $ ./s3perf.sh -n 5 -s 8192 -p
    ...
    Required time to create the bucket:                 1.593s
    Required time to upload the files:                  2.269s
    Required time to download the files:                2.047s
    Required time to erase the objects:                 4.205s
    Required time to erase the bucket:                  1.171s
    Required time to perform all S3-related operations: 11.285s

### 5 Files, 16 kb each, parallel transfer

    $ ./s3perf.sh -n 5 -s 16384 -p
    ...
    Required time to create the bucket:                 1.558s
    Required time to upload the files:                  2.514s
    Required time to download the files:                2.042s
    Required time to erase the objects:                 4.017s
    Required time to erase the bucket:                  1.094s
    Required time to perform all S3-related operations: 11.225s

### 5 Files, 32 kb each, parallel transfer

    $ ./s3perf.sh -n 5 -s 32768 -p
    ...
    Required time to create the bucket:                 1.540s
    Required time to upload the files:                  2.492s
    Required time to download the files:                2.287s
    Required time to erase the objects:                 4.212s
    Required time to erase the bucket:                  1.137s
    Required time to perform all S3-related operations: 11.668s

### 5 Files, 1 MB each, parallel transfer

    $ ./s3perf.sh -n 5 -s 1048576 -p  
    ...
    Required time to create the bucket:                 1.592s
    Required time to upload the files:                  13.479s
    Required time to download the files:                3.278s
    Required time to erase the objects:                 3.950s
    Required time to erase the bucket:                  1.119s
    Required time to perform all S3-related operations: 23.418s

