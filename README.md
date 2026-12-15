# task-queue-checker

Lightweight library for creating and consuming persistent task queues in Python.

[![Tests](https://github.com/raulodev/task-queue-checker/actions/workflows/test.yml/badge.svg)](https://github.com/raulodev/task-queue-checker/actions/workflows/test.yml)
[![Downloads](https://static.pepy.tech/badge/task-queue-checker)](https://pepy.tech/project/task-queue-checker)
[![PyPI version](https://badge.fury.io/py/task-queue-checker.svg)](https://badge.fury.io/py/task-queue-checker)
![Repo Size](https://img.shields.io/github/repo-size/raulodev/task-queue-checker)
![PyPI - License](https://img.shields.io/pypi/l/task-queue-checker)

## Features

- Persistent FIFO queues for tasks stored in SQLite, PostgreSQL, MySQL, or Redis.
- Background monitor based on `threading.Thread`.
- Configurable interval between executions.
- Python data serialized with `pickle`, including common types such as lists, dictionaries, and scalar values.
- Shared API for adding, retrieving, counting, and modifying tasks.

## Requirements

- Python 3.8 or newer.
- SQLite is available without additional dependencies.
- PostgreSQL, MySQL, and Redis require their respective drivers.

## Installation

```console
pip install task-queue-checker
```

Also install the driver for the storage backend you plan to use:

```console
# PostgreSQL
pip install psycopg2-binary

# MySQL
pip install pymysql

# Redis
pip install redis[hiredis]
```

## Quick Start with SQLite

The default storage is saved in `queue.db` and automatically creates the `_persistqueue` table.

```python
import time

from task_queue_checker.storage import PersistQueueSQLite
from task_queue_checker.types import Task
from task_queue_checker import TaskQueueChecker

storage = PersistQueueSQLite(database_url="queue.db", tablename="_persistqueue")
storage.add({"name": "Raul", "action": "send_email"})
storage.add("Generate report")

def consumer(task: Task):
    print(task.id, task.data)

    if task.data == "Generate report":
        task.done()
    else:
        task.cancel()

monitor = TaskQueueChecker(
    consumer=consumer,
    task_storage=storage,
    sleep_interval=5,
    daemon=True,
)
monitor.start()

try:
    while True:
        time.sleep(1)
except KeyboardInterrupt:
    monitor.stop()
```

`TaskQueueChecker` runs as a background thread. It checks the storage every `sleep_interval` seconds and leaves the current task pending until the consumer calls `done()`, `cancel()`, or `put_last()`. Calling `stop()` signals the thread to exit after its current wait.

## Available Storage Backends

### SQLite

```python
from task_queue_checker.storage import PersistQueueSQLite

storage = PersistQueueSQLite(
    database_url="queue.db",
    tablename="_persistqueue",
)
```

### PostgreSQL

```python
from task_queue_checker.storage import PersistQueuePostgres

storage = PersistQueuePostgres(
    database_url="postgres://postgres:example@localhost:5432/postgres",
    tablename="_persistqueue",
)
```

### MySQL

You can use a connection URL or pass the parameters separately:

```python
from task_queue_checker.storage import PersistQueueMySql

storage = PersistQueueMySql(
    database_url="mysql://root:example@localhost:3306/taskqueue",
    tablename="_persistqueue",
)
```

### Redis

```python
from task_queue_checker.storage import PersistQueueRedis

storage = PersistQueueRedis(
    host="localhost",
    port=6379,
    user=None,
    password=None,
    tablename="_persistqueue",
)
```

## Queue Operations

```python
storage.add({"job": "resize-image", "path": "/tmp/photo.jpg"})

task = storage.get()       # Next task or None
tasks = storage.get(True)  # All tasks
count = storage.len()      # Number of tasks
count = len(storage)       # Same as storage.len()
```

The consumer can modify the task:

```python
def consumer(task):
    task.done()       # Marks the task as complete and removes it
    # task.cancel()   # Removes the task
    # task.put_last() # Moves the task to the end of the queue
```

The `done()` and `cancel()` methods remove the current task in all implemented storage backends.

| API | Description |
| --- | --- |
| `storage.add(data)` | Adds a serializable Python value to the queue. |
| `storage.get()` | Returns the next `Task`, or `None` when the queue is empty. |
| `storage.get(True)` | Returns all queued tasks as a list. |
| `storage.len()` | Returns the number of queued tasks. |
| `len(storage)` | Uses the storage backend's length implementation. |
| `task.done()` | Removes the task after successful processing. |
| `task.cancel()` | Removes the task after cancellation or rejection. |
| `task.put_last()` | Moves the task to the end of the queue. |

## Development

Create a virtual environment and install the project dependencies:

```console
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -e .
```

Build the package locally with the build backend:

```console
python -m pip install build
python -m build
```

## Running Tests

The tests can use SQLite, Redis, PostgreSQL, and MySQL services. To run them with Docker Compose:

```console
docker compose -f docker-compose.tests.yml up --build --abort-on-container-exit
docker compose -f docker-compose.tests.yml down --volumes
```

You can also run the suite locally when the environment variables and external services are configured:

```console
pip install -r requirements.txt
python -m pytest tests/
```

## License

MIT. See [LICENSE](LICENSE).
