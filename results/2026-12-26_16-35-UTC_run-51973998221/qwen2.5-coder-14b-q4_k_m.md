

Loading model... 

▄▄ ▄▄
██ ██
██ ██  ▀▀█▄ ███▄███▄  ▀▀█▄    ▄████ ████▄ ████▄
██ ██ ▄█▀██ ██ ██ ██ ▄█▀██    ██    ██ ██ ██ ██
██ ██ ▀█▄██ ██ ██ ██ ▀█▄██ ██ ▀████ ████▀ ████▀
                                    ██    ██
                                    ▀▀    ▀▀

build      : b13721-9835ebd03
model      : /home/runner/work/_temp/models/Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf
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
import sqlite3
from datetime import datetime
import csv
import json
import sys

# Database setup
def setup_db():
    conn = sqlite3.connect('tasks.db')
    cursor = conn.cursor()
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS tasks (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            priority TEXT NOT NULL,
            due TEXT,
            status TEXT NOT NULL DEFAULT 'todo',
            tags TEXT,
            created TEXT DEFAULT CURRENT_TIMESTAMP
        )
    ''')
    conn.commit()
    conn.close()

# Add task
def add_task(title, priority, due, tags):
    if priority not in ['low', 'medium', 'high']:
        print("Invalid priority. Must be low, medium, or high.", file=sys.stderr)
        sys.exit(1)
    if due:
        try:
            datetime.strptime(due, '%Y-%m-%d')
        except ValueError:
            print("Invalid date format. Must be YYYY-MM-DD.", file=sys.stderr)
            sys.exit(1)
    conn = sqlite3.connect('tasks.db')
    cursor = conn.cursor()
    cursor.execute('''
        INSERT INTO tasks (title, priority, due, tags)
        VALUES (?, ?, ?, ?)
    ''', (title, priority, due, ','.join(tags) if tags else None))
    conn.commit()
    conn.close()

# List tasks
def list_tasks(status, priority, tag, sort):
    valid_sorts = ['due', 'priority', 'created']
    if sort not in valid_sorts:
        print(f"Invalid sort option. Must be one of {', '.join(valid_sorts)}.", file=sys.stderr)
        sys.exit(1)
    conn = sqlite3.connect('tasks.db')
    cursor = conn.cursor()
    query = 'SELECT * FROM tasks WHERE 1=1'
    params = []
    if status:
        query += ' AND status = ?'
        params.append(status)
    if priority:
        query += ' AND priority = ?'
        params.append(priority)
    if tag:
        query += ' AND tags LIKE ?'
        params.append(f'%{tag}%')
    query += f' ORDER BY {sort}'
    cursor.execute(query, params)
    tasks = cursor.fetchall()
    conn.close()
    for task in tasks:
        print(task)

# Mark task as done
def mark_done(task_id):
    conn = sqlite3.connect('tasks.db')
    cursor = conn.cursor()
    cursor.execute('''
        UPDATE tasks SET status = 'done' WHERE id = ?
    ''', (task_id,))
    conn.commit()
    conn.close()

# Reopen task
def reopen_task(task_id):
    conn = sqlite3.connect('tasks.db')
    cursor = conn.cursor()
    cursor.execute('''
        UPDATE tasks SET status = 'todo' WHERE id = ?
    ''', (task_id,))
    conn.commit()
    conn.close()

# Delete task
def delete_task(task_id):
    conn = sqlite3.connect('tasks.db')
    cursor = conn.cursor()
    cursor.execute('''
        DELETE FROM tasks WHERE id = ?
    ''', (task_id,))
    conn.commit()
    conn.close()

# Edit task
def edit_task(task_id, title, priority, due, tags):
    if priority and priority not in ['low', 'medium', 'high']:
        print("Invalid priority. Must be low, medium, or high.", file=sys.stderr)
        sys.exit(1)
    if due:
        try:
            datetime.strptime(due, '%Y-%m-%d')
        except ValueError:
            print("Invalid date format. Must be YYYY-MM-DD.", file=sys.stderr)
            sys.exit(1)
    conn = sqlite3.connect('tasks.db')
    cursor = conn.cursor()
    query = 'UPDATE tasks SET'
    params = []
    if title:
        query += ' title = ?,'
        params.append(title)
    if priority:
        query += ' priority = ?,'
        params.append(priority)
    if due:
        query += ' due = ?,'
        params.append(due)
    if tags:
        query += ' tags = ?,'
        params.append(','.join(tags))
    query = query.rstrip(',')
    query += ' WHERE id = ?'
    params.append(task_id)
    cursor.execute(query, params)
    conn.commit()
    conn.close()

# Show statistics
def show_stats():
    conn = sqlite3.connect('tasks.db')
    cursor = conn.cursor()
    cursor.execute('SELECT COUNT(*) FROM tasks WHERE status = "done"')
    done_count = cursor.fetchone()[0]
    cursor.execute('SELECT COUNT(*) FROM tasks')
    total_count = cursor.fetchone()[0]
    completion_rate = (done_count / total_count) * 100 if total_count else 0
    cursor.execute('''
        SELECT COUNT(*) FROM tasks WHERE status = "todo" AND due < CURRENT_DATE
    ''')
    overdue_count = cursor.fetchone()[0]
    cursor.execute('''
        SELECT priority, COUNT(*) FROM tasks GROUP BY priority
    ''')
    priority_breakdown = cursor.fetchall()
    cursor.execute('''
        SELECT tags, COUNT(*) FROM tasks GROUP BY tags
    ''')
    tag_breakdown = cursor.fetchall()
    conn.close()
    print(f"Completion Rate: {completion_rate:.2f}%")
    print(f"Overdue Tasks: {overdue_count}")
    print("Priority Breakdown:")
    for priority, count in priority_breakdown:
        print(f"  {priority}: {count}")
    print("Tag Breakdown:")
    for tags, count in tag_breakdown:
        print(f"  {tags}: {count}")

# Export tasks
def export_tasks(format, out_file):
    conn = sqlite3.connect('tasks.db')
    cursor = conn.cursor()
    cursor.execute('SELECT * FROM tasks')
    tasks = cursor.fetchall()
    conn.close()
    if format == 'json':
        with open(out_file, 'w') as f:
            json.dump([dict(zip([desc[0] for desc in cursor.description], task)) for task in tasks], f, indent=4)
    elif format == 'csv':
        with open(out_file, 'w', newline='') as f:
            writer = csv.writer(f)
            writer.writerow([desc[0] for desc in cursor.description])
            writer.writerows(tasks)
    else:
        print("Invalid export format. Must be json or csv.", file=sys.stderr)
        sys.exit(1)

# Main function
def main():
    setup_db()
    parser = argparse.ArgumentParser(description='Task Manager')
    subparsers = parser.add_subparsers(dest='command')
    # Add task
    add_parser = subparsers.add_parser('add', help='Add a new task')
    add_parser.add_argument('title', help='Task title')
    add_parser.add_argument('--priority', choices=['low', 'medium', 'high'], default='medium', help='Task priority')
    add_parser.add_argument('--due', help='Due date in YYYY-MM-DD format')
    add_parser.add_argument('--tags', help='Comma-separated tags')
    add_parser.set_defaults(func=add_task)
    # List tasks
    list_parser = subparsers.add_parser('list', help='List tasks')
    list_parser.add_argument('--status', choices=['todo', 'done', 'all'], default='all', help='Task status')
    list_parser.add_argument('--priority', help='Task priority')
    list_parser.add_argument('--tag', help='Tag filter')
    list_parser.add_argument('--sort', choices=['due', 'priority', 'created'], default='created', help='Sort order')
    list_parser.set_defaults(func=list_tasks)
    # Mark task as done
    done_parser = subparsers.add_parser('done', help='Mark a task as done')
    done_parser.add_argument('id', type=int, help='Task ID')
    done_parser.set_defaults(func=mark_done)
    # Reopen task
    reopen_parser = subparsers.add_parser('reopen', help='Reopen a task')
    reopen_parser.add_argument('id', type=int, help='Task ID')
    reopen_parser.set_defaults(func=reopen_task)
    # Delete task
    delete_parser = subparsers.add_parser('delete', help='Delete a task')
    delete_parser.add_argument('id', type=int, help='Task ID')
    delete_parser.set_defaults(func=delete_task)
    # Edit task
    edit_parser = subparsers.add_parser('edit', help='Edit a task')
    edit_parser.add_argument('id', type=int, help='Task ID')
    edit_parser.add_argument('--title', help='New task title')
    edit_parser.add_argument('--priority', choices=['low', 'medium', 'high'], help='New task priority')
    edit_parser.add_argument('--due', help='New due date in YYYY-MM-DD format')
    edit_parser.add_argument('--tags', help='New comma-separated tags')
    edit_parser.set_defaults(func=edit_task)
    # Show statistics
    subparsers.add_parser('stats', help='Show task statistics').set_defaults(func=show_stats)
    # Export tasks
    export_parser = subparsers.add_parser('export', help='Export tasks')
    export_parser.add_argument('--format', choices=['json', 'csv'], required=True, help='Export format')
    export_parser.add_argument('--out', required=True, help='Output file')
    export_parser.set_defaults(func=export_tasks)
    args = parser.parse_args()
    if args.command:
        args.func(**{k: v for k, v in args.__dict__.items() if k != 'command' and k != 'func'})
    else:
        parser.print_help()

if __name__ == '__main__':
    main()
```

### Usage
```
usage: taskflow.py [-h] {add,list,done,reopen,delete,edit,stats,export

[ Prompt: 11.3 t/s | Generation: 2.6 t/s ]


Exiting...
