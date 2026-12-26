

Loading model... 

▄▄ ▄▄
██ ██
██ ██  ▀▀█▄ ███▄███▄  ▀▀█▄    ▄████ ████▄ ████▄
██ ██ ▄█▀██ ██ ██ ██ ▄█▀██    ██    ██ ██ ██ ██
██ ██ ▀█▄██ ██ ██ ██ ▀█▄██ ██ ▀████ ████▀ ████▀
                                    ██    ██
                                    ▀▀    ▀▀

build      : b13721-9835ebd03
model      : /home/runner/work/_temp/models/Qwen_Qwen3-30B-A3B-Q2_K.gguf
ftype      : Q2_K - Medium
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

[Start thinking]

Okay, I need to design a Python command-line task manager called taskflow. Let me start by understanding the requirements. The main points are storing tasks in an SQLite database, handling various commands, input validation, and using only standard libraries.

First, the database schema. I'll need a table for tasks. Each task should have a title, priority, due date, status (todo or done), creation date, and tags. Maybe also an ID as the primary key. The tags could be stored as a comma-separated string or in a separate table. But since the user wants to handle tags with the --tags option, maybe it's easier to store them as a single string in the tasks table. Alternatively, maybe a separate tags table with a many-to-many relationship. But for simplicity, perhaps store tags as a comma-separated string in the tasks table. That might be easier for the initial implementation, but I need to think about how to handle tags when listing or filtering. For example, when a user uses --tag a, I need to check if the task's tags include 'a'. So storing as a string might be manageable.

Next, the commands. The add command requires title, optional priority, due date, and tags. The list command has various filters like status, priority, tag, sort. The done and reopen commands take an ID. Delete, edit, stats, export.

For the database, I'll use SQLite with the standard library's sqlite3 module. Need to create the database if it doesn't exist. The schema would be something like:

CREATE TABLE tasks (
    id INTEGER PRIMARY KEY,
    title TEXT NOT NULL,
    priority TEXT CHECK(priority IN ('low', 'medium', 'high')),
    due_date DATE,
    status TEXT CHECK(status IN ('todo', 'done')),
    created DATETIME DEFAULT CURRENT_TIMESTAMP,
    tags TEXT
);

But I need to make sure that the tags are stored properly. When adding tags, the user can pass them as a comma-separated list. So when storing, split them and store as a string. When retrieving, split again. But for filtering, like checking if a tag is present, I need to check if the task's tags contain the specified tag. For example, if a task has tags 'a,b', then checking for 'a' would match.

Now, input validation. For each command, I need to parse the arguments and ensure they are valid. For example, the priority must be one of low, medium, high. The due date must be a valid date string. The tags must be a comma-separated list. Also, the commands need to handle the different options correctly. For example, the 'add' command requires the title, and the other options are optional.

For the commands, I need to parse the command-line arguments. Using argparse would be helpful here. Each command (add, list, done, etc.) can be a subcommand. But since the user wants a single file, I need to structure the code with argparse, handling each command.

Let me outline the structure:

- The main function will parse the command-line arguments.
- For each command, call the corresponding function.
- For the database, create a connection, and handle queries with parameterized queries to prevent SQL injection.

Now, the database operations. For adding a task, insert into the tasks table. For listing, query based on the filters. For done and reopen, update the status. For edit, update the fields. For stats, aggregate data. For export, fetch all tasks and write to CSV or JSON.

Error handling: if the user provides invalid arguments, like an invalid priority, the program should print an error message and exit with a non-zero code. For example, if the user tries to add a task with priority 'medium', that's allowed, but if it's 'high', that's allowed. Wait, the priority is allowed to be low, medium, high. So need to check that the priority is one of those. Also, the due date must be in the correct format.

For the 'list' command, the user can specify --status (todo, done, all), --priority (low, medium, high), --tag (a, b, etc.), and --sort (due, priority, created). The sort options need to be handled in the query.

For the 'edit' command, the user can update any of the fields. So when editing, the user can specify --title, --priority, etc., but the ID is required.

The 'stats' command needs to calculate the completion rate (number of done tasks / total tasks), overdue count (tasks with due date before today and status todo), and breakdown by priority and tags.

The 'export' command needs to output the tasks in JSON or CSV format. For CSV, the headers would be the fields, and each row represents a task. For JSON, a list of task objects.

Now, the code structure. The taskflow.py file will have functions for each command. Let's start writing the code.

First, import the necessary modules: argparse, sqlite3, os, datetime, json, csv, etc.

But the user said to use only standard library modules. So no external libraries. So for CSV, use the csv module. For JSON, use the json module.

The main function will handle the parsing. For example:

def main():
    parser = argparse.ArgumentParser(description='TaskFlow CLI')
    subparsers = parser.add_subparsers(dest='command')

    add_parser = subparsers.add_parser('add', help='Add a new task')
    add_parser.add_argument('title', type=str, help='Title of the task')
    add_parser.add_argument('--priority', choices=['low', 'medium', 'high'], default='medium')
    add_parser.add_argument('--due', type=str, help='Due date in YYYY-MM-DD format')
    add_parser.add_argument('--tags', type=str, help='Comma-separated tags')

    list_parser = subparsers.add_parser('list', help='List tasks')
    list_parser.add_argument('--status', choices=['todo', 'done', 'all'], default='all')
    list_parser.add_argument('--priority', choices=['low', 'medium', 'high'], nargs='*')
    list_parser.add_argument('--tag', nargs='*')
    list_parser.add_argument('--sort', choices=['due', 'priority', 'created'], default='created')

    # Similarly for other commands...

Then, for each command, handle the arguments and perform the corresponding action.

But the problem is that argparse can be complex here. For example, the 'list' command has multiple options, and the 'edit' command requires the ID and optional parameters.

Wait, the commands are:

- add: requires title, optional args
- list: optional args
- done: requires id
- reopen: requires id
- delete: requires id
- edit: requires id, and optional args
- stats: no args
- export: format and out

So each command has its own set of arguments.

Now, the code structure:

Initialize the database. When the program starts, check if the database exists, if not, create it. The schema is as discussed.

Then, for each command, perform the required actions.

Now, the database functions. For example, a function to get the database connection. Then, functions for adding, listing, etc.

But the code must be written in a single file. So, the code will have functions like:

def create_db():
    conn = sqlite3.connect('tasks.db')
    cursor = conn.cursor()
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS tasks (
            id INTEGER PRIMARY KEY,
            title TEXT NOT NULL,
            priority TEXT CHECK(priority IN ('low', 'medium', 'high')),
            due_date DATE,
            status TEXT CHECK(status IN ('todo', 'done')),
            created DATETIME DEFAULT CURRENT_TIMESTAMP,
            tags TEXT
        )
    ''')
    conn.commit()
    conn.close()

But need to make sure that the database is properly created. Also, need to handle the case where the database is already there.

Then, for each command, the code will interact with the database.

For the 'add' command:

When the user runs taskflow add "title" --priority low --due 2023-10-01 --tags tag1,tag2

We need to validate the priority, due date, and tags. For example, the due date should be in the correct format. So, in the code, when parsing the arguments, we can check if the due date is valid.

But how to handle that? For example, when the user provides --due, the code can try to parse it as a date. If it's invalid, raise an error.

So, in the add command's handler, after parsing the arguments, check the due date.

For example, in the code:

def add_task(title, priority, due, tags):
    conn = sqlite3.connect('tasks.db')
    cursor = conn.cursor()
    # Validate due date
    if due:
        try:
            datetime.datetime.strptime(due, '%Y-%m-%d')
        except ValueError:
            print("Invalid due date format. Use YYYY-MM-DD.")
            return
    # Validate priority
    if priority not in ['low', 'medium', 'high']:
        print("Invalid priority. Use low, medium, or high.")
        return
    # Validate tags
    if tags:
        tags = tags.split(',')
    else:
        tags = []
    # Insert into database
    cursor.execute('INSERT INTO tasks (title, priority, due_date, status, tags) VALUES (?, ?, ?, ?, ?)', 
                  (title, priority, due, 'todo', ','.join(tags)))
    conn.commit()
    conn.close()

But this is just a rough idea. Need to handle the parameters properly.

Now, the 'list' command. The user can filter by status, priority, tag, and

[ Prompt: 27.2 t/s | Generation: 7.5 t/s ]


Exiting...
