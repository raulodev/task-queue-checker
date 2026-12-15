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
from task_queue_checker.storage import PersistQueueSQLite
from task_queue_checker.types import Task
from task_queue_checker import TaskQueueChecker

storage = PersistQueueSQLite(database_url="queue.db", tablename="_persistqueue")
storage.add({"name": "Raul", "action": "send_email"})
storage.add("Exportar informe")

def consumer(task: Task):
    print(task.id, task.data)

    if task.data == "Exportar informe":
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

# Stop the monitor before ending the process:
monitor.stop()
```

The monitor processes one task per interval and leaves the first task pending until the consumer calls `done()`, `cancel()`, or `put_last()`.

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
