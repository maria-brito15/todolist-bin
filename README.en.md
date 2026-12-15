# Binary-file to-do list

[Português](README.md) · **English**

A web to-do list with a plain Java server that stores users and tasks in its own binary files instead of a database.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Features

- User sign-up and login
- Tasks with a description and due date
- Editing, completing and deleting tasks
- Filter by all, pending or completed

## Tech stack

| Layer | Choice |
|---|---|
| Back end | Java 11+, with `com.sun.net.httpserver` |
| Front end | HTML, CSS and JavaScript |
| Storage | Binary files, with the DAO pattern |

## Getting started

```bash
git clone https://github.com/maria-brito15/todolist-bin.git
cd todolist-bin
```

```bash
javac -d out $(find logic -name "*.java")
java -cp out logic.Main
```

The program tries to open the browser at `http://localhost:8080/view/index.html`.

## Project structure

```
logic/
├── Main.java     # starts the server and opens the browser
├── Server.java   # HTTP routes and static files
├── dao/          # reads and writes the binary files
├── model/        # Usuario (user) and Tarefa (task)
└── util/         # binary input and output
view/             # web interface
files/            # usuarios.bin and tarefas.bin
```

## API

| Method | Route | Description |
|---|---|---|
| `POST` | `/api/register` | Creates a user |
| `POST` | `/api/login` | Authenticates a user |
| `GET` | `/api/tarefas` | Lists a user's tasks |
| `POST` | `/api/tarefas` | Creates a task |
| `POST` | `/api/tarefas/concluir` | Toggles between completed and pending |
| `POST` | `/api/tarefas/editar` | Changes the description |
| `POST` | `/api/tarefas/deletar` | Marks the task as deleted |

---

Developed by [Maria Brito](https://mariabdev.netlify.app/)
