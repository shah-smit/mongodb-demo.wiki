Welcome to the mongodb-demo wiki!

### With 5 Million

Loading the whole data into memory and dumping into MongoDB (Mac lagged to die - after 1.5HR)

Hence went into loading in 100K Chunks - taking approx 35 seconds per 100K. Led to 50mins loading 5Million records. Total Duration including generating date: 1Hr 2min 53secs

To run the same query as below with Top 10, took 2minutes: 148704ms (to be exact) for 6000002 (6 million records)

--

Loading 5million with bulk_write function (but in 100K calls) 

Time for Entire run with data generation: 1 hr 18 min 12secs

For Querying to 10 as above query, for records count: 11,645,583, took 338359ms i.e ~6min

For Querying top 10 as above query with timestamp frame 3 years for records count: 11,645,583, took 80358 ms (~1min)

For Querying top 10 as above query with timestamp frame 10 (complete dataset) years for records count: 11,645,583, took 383836 ms (~6min)

--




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


### Code Used


****Display top Max(Sum(Txn_AMT)) limit 10****

```javascript
// Capture the start time
var startTime = new Date();
print("Start time: " + startTime);

// Execute the aggregation query
var result = db.test_timeseries.aggregate([
  {
    $group: {
      _id: "$account_id",
      total_txn_amt: { $sum: "$txn_amt" }
    }
  },
  {
    $sort: { total_txn_amt: -1 }
  },
  {
    $limit: 10
  },
  {
    $project: {
      _id: 0,
      account_id: "$_id",
      total_txn_amt: 1
    }
  }
]).toArray();

// Capture the end time
var endTime = new Date();
print("End time: " + endTime);

// Print the results
print("Result: ");
printjson(result);

// Calculate and print the execution time
var executionTime = endTime - startTime;
print("Execution time: " + executionTime + " ms");
```


** Display top Max(Sum(Txn_AMT)) limit 10 only last 3 years **
```javascript
// Capture the start time
var startTime = new Date();
print("Start time: " + startTime);

// Execute the aggregation query
var result = db.test_timeseries.aggregate([
  {
    $match: {
      timestamp: {
        $gt: new Date(new Date().getTime() - (3 * 365.25 * 24 * 60 * 60 * 1000))
      }
    }
  },
  { $group: { _id: "$account_id", total_txn_amt: { $sum: "$txn_amt" } } },
  { $sort: { total_txn_amt: -1 } },
  { $limit: 10 }
]).toArray();

// Capture the end time
var endTime = new Date();
print("End time: " + endTime);

// Print the results
print("Result: ");
printjson(result);

// Calculate and print the execution time
var executionTime = endTime - startTime;
print("Execution time: " + executionTime + " ms");
```



