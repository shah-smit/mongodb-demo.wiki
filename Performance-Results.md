Welcome to the mongodb-demo wiki!

### With 14 Million

To run the same query as below with Top 10, took ~3 minutes: 227023ms (to be exact) for 14645583 (14 million records)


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


**** Display top Max(Sum(Txn_AMT)) limit 10 only last 3 years ****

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

**** Code to generate random data to add to MongoDB ****


```python
import random
import uuid
import datetime
import pymongo
from pymongo import MongoClient, InsertOne
import string

# Connect to MongoDB (modify the connection string as needed)
client = MongoClient("mongodb://localhost:27017/")
db = client['test_database']
collection = db['test_timeseries']

# Ensure the collection is a timeseries collection (you only need to run this once)
try:
    db.create_collection("test_timeseries", timeseries={"timeField": "timestamp"})
    # Create indexes on account_id and cust_id
    collection.create_index("account_id")
    collection.create_index("cust_id")
except pymongo.errors.CollectionInvalid:
    pass  # Collection already exists



# List of txn_typ_cd values
txn_typ_cd_list = [114, 116, 117, 118, 119, 220, 221, 222, 223, 224, 655, 994, 993]

# Function to generate random timestamp within the last 10 years
def random_timestamp(start, end):
    return start + datetime.timedelta(
        seconds=random.randint(0, int((end - start).total_seconds())),
    )

# Function to generate a random string of letters and digits
def random_string(length=10):
    letters_and_digits = string.ascii_letters + string.digits
    return ''.join(random.choice(letters_and_digits) for i in range(length))

# Generate data
start_date = datetime.datetime.now() - datetime.timedelta(days=365*10)
end_date = datetime.datetime.now()

# Number of records to generate
num_records = 1000000

start_time = datetime.datetime.now()
print(f"Generation Start Time: {start_time}")

data = []
for x in range(num_records):
    record = {
        "txn_id": str(uuid.uuid4()),
        "account_id": str(random.randint(1, 3000000)),
        "txn_amt": round(random.uniform(10.0, 10000.0), 2),
        "txn_typ_cd": random.choice(txn_typ_cd_list),
        "cust_id": str(random.randint(1, 3000000)),
        "timestamp": random_timestamp(start_date, end_date),
    }
    # Adding 100 random additional string columns
    for i in range(100):
        record[f'random_col_{i+1}'] = random_string(10)
    data.append(InsertOne(record))

    # if x != 0 and x % 100000 == 0:
    #     in_start_time = datetime.datetime.now()
    #     print(f"Insertion of 100000 records Start Time: {in_start_time}")
    #     collection.bulk_write(data)

    #     in_end_time = datetime.datetime.now()
    #     print(f"Insertion of 100000 records End Time: {in_end_time}")

    #     # Calculate the duration of the method execution
    #     duration = in_end_time - in_start_time
    #     print(f"Insertion of 100000 records Duration: {duration}")
    #     data = []

end_time = datetime.datetime.now()
print(f"Generation End Time: {end_time}")

# Calculate the duration of the method execution
duration = end_time - start_time
print(f"Generation Duration: {duration}")

in_start_time = datetime.datetime.now()
print(f"Insertion of {num_records} records Start Time: {in_start_time}")
collection.bulk_write(data)

in_end_time = datetime.datetime.now()
print(f"Insertion of {num_records} records End Time: {in_end_time}")

# Calculate the duration of the method execution
duration = in_end_time - in_start_time
print(f"Insertion of {num_records} records Duration: {duration}")


print(f"Inserted {num_records} records into the collection.")
```

