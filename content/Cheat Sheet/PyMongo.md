---
title: PyMongo Cheat Sheet
tags:
  - CheatSheet
---
## Connect

**Install PyMongo**
```bash
pip install pymongo
```

Run this in a virtual environment. See [[Cheat Sheet/Python Package|Python Package]].

**Connect to a local server**
```python
import pymongo

client = pymongo.MongoClient("mongodb://localhost:27017/")
```

For Amazon DocumentDB, see [[Guide/AWS/DocumentDB|Connect to DocumentDB from Your Computer]].

**Select a database and a collection**
```python
collection = client["database_name"]["collection_name"]
```

## Insert

```python
collection.insert_one({"name": "a", "temp": 12})
collection.insert_many([{"name": "b", "temp": 10}, {"name": "c", "temp": 15}])
```

## Find

**Get one document, or `None`**
```python
query = {"name": "a"}
document = collection.find_one(query)
```

**Get all documents that match**
```python
for document in collection.find(query):
    print(document)
```

**Get all documents as a list**
```python
documents = list(collection.find())
```

## Update

```python
update = {"$set": {"temp": 13}}
collection.update_one(query, update)
collection.update_many(query, update)
```

## Delete

```python
collection.delete_one(query)
collection.delete_many(query)
```

## Filter

| Filter | Definition               |
|:------ |:------------------------ |
| `$lt`  | less than                |
| `$gt`  | greater than             |
| `$lte` | less than or equal to    |
| `$gte` | greater than or equal to |
| `$ne`  | not equal                |

**And**
```python
query = {"temp": {"$gte": 11, "$lt": 13}}
```

**Or**
```python
query = {"$or": [{"temp": {"$gt": 13}}, {"temp": {"$lt": 11}}]}
```
