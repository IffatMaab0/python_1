# Python Learning Repository

A structured record of my Python learning journey, from language fundamentals and object-oriented programming to small applications, data libraries, automation, and introductory agentic-AI concepts.

This is a learning repository: the code is organized by topic so that progress and practice projects are easy to explore. It is not presented as a single production application.

## Learning path

| Folder | Focus |
| --- | --- |
| `01-python-fundamentals/` | Core Python syntax, functions, lists, loops, files, decorators, recursion, and error handling. |
| `02-object-oriented-programming/` | Classes, constructors, inheritance, and polymorphism exercises. |
| `03-libraries-and-data/` | NumPy, Pandas, regular expressions, HTTP requests, and practice datasets. |
| `04-agentic-ai-basics/` | Introductory asynchronous-programming material for agentic-AI learning. |
| `05-mini-projects/` | Small Python applications, including games, a currency converter, notifications, file organization, API practice, and OOP projects. |
| `06-file-system-automation/` | `os` module and file-system organization exercises with sample input files. |

## How to explore

Most files are independent learning exercises. Run a script from its own folder so that relative file paths resolve correctly:

```bash
python filename.py
```

Some scripts need third-party packages or API credentials. Install only the packages required by the example you are running, and keep API keys in a local `.env` file rather than committing them.

## Repository hygiene

Editor settings, Python bytecode, virtual environments, and local environment files are excluded with `.gitignore` so the repository stays focused on source code and intentional learning assets.
