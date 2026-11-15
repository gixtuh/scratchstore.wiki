# Backend

From the [README.md](https://github.com/gixtuh/scratchstore/blob/main/README.md), you learn about the **very basics** of integrating ScratchStore into your code.

This is the example code provided by the README.md:

```python
import scratchstore

file = scratchstore.add("store", "./store.json")
scratchstore.connection.setup(1439699440, "Policerdarm111", "1234567890") # Not my actual password!
scratchstore.connection.use([file])
scratchstore.start(True, True)
```

But there's more.

## Events

ScratchStore allows you to create events that do things every time a user either sets or gets a value.

### Event functions

There are 2 event functions: `on_set` and `on_get`.

- `on_set`
  - Has 2 types
    - 1: Set
    - 2: Delete
  - Tracks the database, key, value and the username

- `on_get`
  - Has 3 types
    - 1: Key
    - 2: All Keys
    - 3: All Databases
  - Tracks the database, key and username

```python
import scratchstore
from scratchstore import events

file = scratchstore.add("store", "./store.json")

scratchstore.connection.setup(1439699440, "Policerdarm111", "1234567890") # Not my actual password!
scratchstore.connection.use([file])


@events.event
def on_set(type, database, key, value, username):
	if type == 1:
		print(f"{username} set {key} to {value} in {database}")
	elif type == 2:
		print(f"{username} deleted {key} in {database}")

@events.event
def on_get(type, database, key, username):
	if type == 1:
		print(f"{username} got {key} in {database}")
	elif type == 2:
		print(f"{username} got all keys in {database}")
	elif type == 3:
		print(f"{username} got all databases")

scratchstore.start(False, True)
```

## Connection
You should also know a little bit of it from the [README.md](https://github.com/gixtuh/scratchstore/blob/main/README.md)

Setting up the connection is as easy as just inserting this line into your code:
```python
scratchstore.connection.setup(_id, username, password)
```

To include the databases, use this:
```python
scratchstore.connection.use([db1, db2, db3, db4, ...])
```

Starting the connection is just this:
```python
scratchstore.start(verbose=True, automatic=True)
```

## Starting the connection

Starting the connection can be written in multiple ways:

```python
scratchstore.start() # will default to False, True.
```
,
```python
scratchstore.start(True, True)
```
and
```python
scratchstore.start(verbose=True, automatic=True)
```