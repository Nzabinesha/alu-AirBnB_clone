
AirBnB Clone - The Console
📌 Description

This project is the first step towards building a full web application: the AirBnB clone.

The goal of this step is to create a command interpreter (like a shell) that allows us to manage AirBnB objects. These objects include User, State, City, Place, and others.

Later stages will build upon this by adding:

HTML/CSS templating

Database storage

RESTful API

Front-end integration

🖥️ The Command Interpreter

The console is built using Python’s cmd module.
It allows you to:

Create new objects (e.g., User, Place)

Retrieve objects from storage

Perform operations on objects (e.g., count)

Update attributes of an object

Destroy objects

It works in both interactive and non-interactive mode.

🚀 How to Start

Clone the repository and navigate into it:

git clone https://github.com/<your-username>/alu-AirBnB_clone.git
cd alu-AirBnB_clone


Make the file executable:

chmod +x console.py


Run the console:

./console.py

🛠️ How to Use
Interactive Mode
$ ./console.py
(hbnb) help

Documented commands (type help <topic>):
========================================
EOF  help  quit

(hbnb) quit
$

Non-Interactive Mode
$ echo "help" | ./console.py
(hbnb)

Documented commands (type help <topic>):
========================================
EOF  help  quit
(hbnb) 
$

📖 Supported Commands
Command	Usage	Description
help	help or help <command>	Displays help information
quit	quit	Exits the program
EOF	Ctrl+D	Exits the program
create	create <ClassName>	Creates a new object
show	show <ClassName> <id>	Shows the string representation of an object
destroy	destroy <ClassName> <id>	Deletes an object
all	all or all <ClassName>	Displays all objects (optionally filtered by class)
update	update <ClassName> <id> <attr> <value>	Updates an object’s attribute
📂 Project Structure
alu-AirBnB_clone/
│
├── AUTHORS
├── README.md
├── console.py
├── models/
│   ├── __init__.py
│   ├── base_model.py
│   └── engine/
│       └── file_storage.py
└── tests/
    ├── test_models/
    │   ├── test_base_model.py
    │   └── test_user.py
    └── ...

✅ Requirements

Ubuntu 20.04 LTS

Python 3.8.5

pycodestyle (version 2.7.*)

🔎 Examples

Create a user:

(hbnb) create User


Show an object:

(hbnb) show User 1234-5678


Destroy an object:

(hbnb) destroy User 1234-5678


List all objects:

(hbnb) all


Update an object:

(hbnb) update User 1234-5678 email "airbnb@hbnb.com"This intranet project
