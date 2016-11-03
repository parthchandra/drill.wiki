
# Overview

DRILL-4800 introduces many changes that improve the performance of the Drill Parquet Scan operator. The reading of Parquet data is broken into multiple stages i) Disk scan, ii) Decompression and decoding of data and iii) Writing to internal memory structures (value vectors).
The operator then pipelines these stages so that the decompression and decoding of data can continue while the scan operation is waiting for data from the disk. In addition, the disk scan operation  uses a buffering read strategy that allows the file system to perform larger, sequential reads which significantly improve performance.

To take maximum advantage of these changes, Drill sets defaults that will provide the best performance for the widest range of use cases. However, specific use cases may benefit from tuning of the Parquet scan operator. The following outlines some of the configurable parameters added as a part of DRILL-4800.


# Drillbit Configuration parameters
DRILL-4800 introduces a few configuration parameters, that can be overridden in the drill-override.conf file and take effect when a drillbit starts up. 

| Configuration Option | Description |
| ----------| ------------|
|drill.exec.scan.threadpool_size | The size of the thread pool used for reading data for disk. Currently used only by the Parquet reader. This number should ideally be a small multiple of the number of disks on the node. The minimum value is 8. |
|drill.exec.scan.decode_threadpool_size | The size of the thread pool used for decoding Parquet data. The minimum value is half the number of processor cores on the node. |

The following are the defaults for these configuration options :
```
  drill.exec.scan: {
    threadpool_size: 8,
    decode_threadpool_size: <(num_cores+1)/2>
  }
```

## Setting the scan thread pool size
The pipelining of the scan operator is very sensitive the scan thread pool size and to get the best performance the number should be around 1-2 times the number of disks on the node that are available to the distributed file system. 

# Session configurable options
| Option | Description | Type | Default |
| ----------| ------------|----------| ------------|
| store.parquet.reader.pagereader.async         | Enable the asynchronous page reader. This pipelines the reading of data from disk and should almost always be enabled for high performance. | BOOLEAN  | true |
| store.parquet.reader.pagereader.bufferedread  | Enable buffered page reading. Can improve disk scan speeds by buffering data but increases memory usage. This option may be less useful when the number of columns increases. | BOOLEAN  | true |
| store.parquet.reader.pagereader.buffersize    | The size of the buffer (in bytes) to use if bufferedread is true. Has no effect otherwise. The default is | LONG     | 4194304  |
| store.parquet.reader.pagereader.usefadvise    | If the file system supports it, the Parquet file reader will issue an fadvise call to enable file server side sequential reading and caching. Since many HDFS implementations do not support this and because this may have no effect in conditions of high concurrency the option is set to false. Useful for benchmarks and for performance critical queries. | BOOLEAN  | false |
| store.parquet.reader.columnreader.async       | Turn on parallel decoding of column data from Parquet to the in memory format. This increases CPU usage and is most useful for compressed fixed width data. With increasing concurrency, this option may cause queries to run slower and should be turned on only for performance critical queries. | BOOLEAN  | false |


# Operator metrics

When the Asynchronous Page Reader option is turned on for reading Parquet files, the Parquet Scan operator no longer reports an operator wait time. Instead it reports additional operator metrics that are outlined below - 

|    Metric | Description |
| ----------| ------------|
|    NUM_DICT_PAGE_LOADS         | Number of dictionary pages read |
|    NUM_DATA_PAGE_lOADS         | Number of data pages read |
|    NUM_DATA_PAGES_DECODED      | Number of data pages decoded |
|    NUM_DICT_PAGES_DECOMPRESSED | Number of dictionary pages decompressed |
|    NUM_DATA_PAGES_DECOMPRESSED | Number of data pages decompressed |
|    TOTAL_DICT_PAGE_READ_BYTES  | Total bytes read from disk for dictionary pages |
|    TOTAL_DATA_PAGE_READ_BYTES  | Total bytes read from disk for data pages |
|    TOTAL_DICT_DECOMPRESSED_BYTES | Total bytes decompressed for dictionary pages (same as compressed bytes on disk) |
|    TOTAL_DATA_DECOMPRESSED_BYTES | Total bytes decompressed for data pages (same as compressed bytes on disk) |
|    TIME_DICT_PAGE_LOADS          | Time in nanos in reading dictionary pages from disk |
|    TIME_DATA_PAGE_LOADS          | Time in nanos in reading data pages from disk |
|    TIME_DATA_PAGE_DECODE         | Time in nanos in decoding data pages |
|    TIME_DICT_PAGE_DECODE         | Time in nanos in decoding dictionary pages |
|    TIME_DICT_PAGES_DECOMPRESSED  | Time in nanos in decompressing dictionary pages |
|    TIME_DATA_PAGES_DECOMPRESSED  | Time in nanos in decompressing data pages |
|    TIME_DISK_SCAN_WAIT           | Time in nanos spent in waiting for an async disk read to complete |
|    TIME_DISK_SCAN                | Time in nanos spent in reading data from disk |

TIME_DISK_SCAN is the time the Parquet Scan operator spent in getting data from the disk (or more accurately, from the filesystem), while TIME_DISK_SCAN_WAIT is the total time spent by the Parquet Scan operator in waiting for the data to be read from disk. In general, if TIME_DISK_SCAN_WAIT is high, then the query is disk bound and could benefit from faster drives. (Note: TIME_DISK_SCAN is the equivalent metric to the operator wait time reported by the synchronous version of the Parquet reader.)
