Welcome to the mongodb-demo wiki!

### With 5 Million

Loading the whole data into memory and dumping into MongoDB (Mac lagged to die - after 1.5HR)

Hence went into loading in 100K Chunks - taking approx 35 seconds per 100K.

### With 1 Million

Ingestion:

1M -> 13Minutes
Size -> 1.76 GB
Index -> account_id, cust_id

```
Generation Start Time: 2024-06-22 19:42:29.040674
Generation End Time: 2024-06-22 19:47:14.021765
Generation Duration: 0:04:44.981091
Start Time: 2024-06-22 19:47:14.022012
End Time: 2024-06-22 20:00:27.022680
Duration: 0:13:13.000668
Inserted 1000000 records into the collection.
```

Query

Limit 1 (Show only 1 record) -- SUM(TXN_AMT) GROUP BY account_id LIMIT 1 (max SUM(TXN_AMT)) - `5568 ms`







