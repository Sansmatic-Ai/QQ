

Loading model... 

▄▄ ▄▄
██ ██
██ ██  ▀▀█▄ ███▄███▄  ▀▀█▄    ▄████ ████▄ ████▄
██ ██ ▄█▀██ ██ ██ ██ ▄█▀██    ██    ██ ██ ██ ██
██ ██ ▀█▄██ ██ ██ ██ ▀█▄██ ██ ▀████ ████▀ ████▀
                                    ██    ██
                                    ▀▀    ▀▀

build      : b13721-9835ebd03
model      : /home/runner/work/_temp/models/Qwen2.5-Coder-7B-Instruct-Q4_K_M.gguf
ftype      : Q4_K - Medium
modalities : text
using custom system prompt

available commands:
  /exit or Ctrl+C     stop or exit
  /regen              regenerate the last response
  /clear              clear the chat history
  /read <file>        add a text file
  /glob <pattern>     add text files using globbing pattern



> Design and write a complete, production-ready Python command-line task manager called `taskflow`.

Requirements:
1. Store tasks in a local SQLite database (`tasks.db`) with proper schema, indexes, and safe parameterized queries.
2. Commands:
   - `add "title" --priority low|medium|high --due YYYY-MM-DD --tags a,b`
   - `list --status todo|done|all --priority ... --tag ... --sort due|priority|created`
   - `done <id>` and `reopen <id>`
   - `delete <id>`
   - `edit <id> --title ... --priority ... ... (truncated)
```python
import argparse
import csv
import json
from datetime import datetime
import sqlite3

# Initialize database connection
conn = sqlite3.connect('tasks.db')
c = conn.cursor()

# Create table
c.execute('''
CREATE TABLE IF NOT EXISTS tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    priority TEXT NOT NULL,
    due DATE,
    status TEXT NOT NULL,
    tags TEXT,
    created TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
''')
conn.commit()

def add_task(title, priority, due, tags):
    if priority not in ['low', 'medium', 'high']:
        raise ValueError("Invalid priority. Must be 'low', 'medium', or 'high'.")
    if due and not due.isdigit():
        raise ValueError("Invalid due date. Must be YYYY-MM-DD.")
    if tags:
        tags = ','.join(tags)
    c.execute('INSERT INTO tasks (title, priority, due, status, tags) VALUES (?, ?, ?, ?, ?)',
              (title, priority, due, 'todo', tags))
    conn.commit()

def list_tasks(status='all', priority=None, tag=None, sort='created'):
    query = 'SELECT * FROM tasks WHERE status = ?'
    args = (status,)
    if priority:
        query += ' AND priority = ?'
        args += (priority,)
    if tag:
        query += ' AND tags LIKE ?'
        args += ('%' + tag + '%',)
    c.execute(query, args)
    tasks = c.fetchall()
    if sort:
        tasks = sorted(tasks, key=lambda x: getattr(x, sort))
    for task in tasks:
        print(f"ID: {task[0]}, Title: {task[1]}, Priority: {task[2]}, Due: {task[3]}, Status: {task[4]}, Tags: {task[5]}")

def update_task(id, title=None, priority=None, due=None, status=None, tags=None):
    task = get_task(id)
    if title:
        task[1] = title
    if priority:
        if priority not in ['low', 'medium', 'high']:
            raise ValueError("Invalid priority. Must be 'low', 'medium', or 'high'.")
        task[2] = priority
    if due:
        if due and not due.isdigit():
            raise ValueError("Invalid due date. Must be YYYY-MM-DD.")
        task[3] = due
    if status:
        task[4] = status
    if tags:
        task[5] = ','.join(tags)
    c.execute('UPDATE tasks SET title = ?, priority = ?, due = ?, status = ?, tags = ? WHERE id = ?',
              (task[1], task[2], task[3], task[4], task[5], id))
    conn.commit()

def get_task(id):
    c.execute('SELECT * FROM tasks WHERE id = ?', (id,))
    task = c.fetchone()
    if not task:
        raise ValueError(f"Task with ID {id} not found.")
    return task

def delete_task(id):
    get_task(id)
    c.execute('DELETE FROM tasks WHERE id = ?', (id,))
    conn.commit()

def done_task(id):
    update_task(id, status='done')

def reopen_task(id):
    update_task(id, status='todo')

def stats():
    c.execute('SELECT COUNT(*) FROM tasks WHERE status = "done"')
    done_count = c.fetchone()[0]
    total_count = c.execute('SELECT COUNT(*) FROM tasks').fetchone()[0]
    completion_rate = done_count / total_count if total_count else 0
    overdue_count = c.execute('SELECT COUNT(*) FROM tasks WHERE due < CURRENT_DATE AND status = "todo"').fetchone()[0]
    priority_stats = c.execute('SELECT priority, COUNT(*) FROM tasks GROUP BY priority').fetchall()
    tag_stats = c.execute('SELECT tags, COUNT(*) FROM tasks GROUP BY tags').fetchall()
    print(f"Completion Rate: {completion_rate:.2%}")
    print(f"Overdue Count: {overdue_count}")
    print("Priority Stats:")
    for priority, count in priority_stats:
        print(f"  {priority}: {count}")
    print("Tag Stats:")
    for tag, count in tag_stats:
        print(f"  {tag}: {count}")

def export_tasks(format='json', out=None):
    c.execute('SELECT * FROM tasks')
    tasks = c.fetchall()
    if format == 'json':
        data = [dict(zip([desc[0] for desc in c.description], task)) for task in tasks]
        if out:
            with open(out, 'w') as f:
                json.dump(data, f, indent=2)
        else:
            print(json.dumps(data, indent=2))
    elif format == 'csv':
        if out:
            with open(out, 'w', newline='') as f:
                writer = csv.writer(f)
                writer.writerow([desc[0] for desc in c.description])
                writer.writerows(tasks)
        else:
            writer = csv.writer(sys.stdout)
            writer.writerow([desc[0] for desc in c.description])
            writer.writerows(tasks)
    else:
        raise ValueError("Invalid format. Must be 'json' or 'csv'.")

def main():
    parser = argparse.ArgumentParser(description='Task Manager')
    subparsers = parser.add_subparsers()

    add_parser = subparsers.add_parser('add', help='Add a new task')
    add_parser.add_argument('title', help='Task title')
    add_parser.add_argument('--priority', choices=['low', 'medium', 'high'], help='Task priority')
    add_parser.add_argument('--due', help='Task due date (YYYY-MM-DD)')
    add_parser.add_argument('--tags', nargs='+', help='Task tags')
    add_parser.set_defaults(func=add_task)

    list_parser = subparsers.add_parser('list', help='List tasks')
    list_parser.add_argument('--status', choices=['todo', 'done', 'all'], default='all', help='Task status')
    list_parser.add_argument('--priority', choices=['low', 'medium', 'high'], help='Task priority')
    list_parser.add_argument('--tag', help='Task tag')
    list_parser.add_argument('--sort', choices=['due', 'priority', 'created'], default='created', help='Sort by')
    list_parser.set_defaults(func=list_tasks)

    done_parser = subparsers.add_parser('done', help='Mark a task as done')
    done_parser.add_argument('id', type=int, help='Task ID')
    done_parser.set_defaults(func=done_task)

    reopen_parser = subparsers.add_parser('reopen', help='Reopen a task')
    reopen_parser.add_argument('id', type=int, help='Task ID')
    reopen_parser.set_defaults(func=reopen_task)

    delete_parser = subparsers.add_parser('delete', help='Delete a task')
    delete_parser.add_argument('id', type=int, help='Task ID')
    delete_parser.set_defaults(func=delete_task)

    edit_parser = subparsers.add_parser('edit', help='Edit a task')
    edit_parser.add_argument('id', type=int, help='Task ID')
    edit_parser.add_argument('--title', help='New task title')
    edit_parser.add_argument('--priority', choices=['low', 'medium', 'high'], help='New task priority')
    edit_parser.add_argument('--due', help='New task due date (YYYY-MM-DD)')
    edit_parser.add_argument('--tags', nargs='+', help='New task tags')
    edit_parser.set_defaults(func=update_task)

    stats_parser = subparsers.add_parser('stats', help='Show task stats')
    stats_parser.set_defaults(func=stats)

    export_parser = subparsers.add_parser('export', help='Export tasks')
    export_parser.add_argument('--format', choices=['json', 'csv'], default='json', help='Output format')
    export_parser.add_argument('--out', help='Output file')
    export_parser.set_defaults(func=export_tasks)

    args = parser.parse_args()
    args.func(**vars(args))

if __name__ == '__main__':
    main()
```

### Usage
```
Usage: taskflow.py [command] [options]

Commands:
  add       Add a new task
  list      List tasks
  done      Mark a task as done
  reopen    Reopen a task
  delete    Delete a task
  edit      Edit a task
  stats     Show task stats
  export    Export tasks

Options:
  --priority low|medium|high
  --due YYYY-MM-DD
  --tags a,b
  --status todo|done|all
  --sort due|priority|created
  --format json|csv
  --out file
```

### Example Tests
```python
import pytest

def test_add_task():
    add_task("Test Task", "high", "2023-12-31", ["test"])
    tasks = list_tasks(status='all')
    assert tasks[-1] == (tasks[-1][0], "Test Task", "high", "2023-12-31", "todo", "test")

def test_done_task():
    add_task("Test Task", "high", "2023-12-31", ["test"])
    done_task(tasks[-1][0])
    tasks = list_tasks(status='all')
    assert tasks[-1][4] == "done"

def test_export_json():
    add_task("Test Task", "high", "2023-12-31", ["test"])
    export_tasks(format='json', out='tasks.json')
    with open('tasks.json') as f:
        data = json.load(f)
        assert data[0]['title'] == "Test

[ Prompt: 49.2 t/s | Generation: 4.4 t/s ]


Exiting...
