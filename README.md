# To-Do List com arquivos binários

**Português** · [English](README.en.md)

Lista de tarefas web com servidor em Java puro, que guarda usuários e tarefas em arquivos binários próprios em vez de um banco de dados.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Funcionalidades

- Cadastro e login de usuários
- Criação de tarefas com descrição e data limite
- Edição, conclusão e exclusão de tarefas
- Filtro por todas, pendentes ou concluídas

## Tecnologias

| Camada | Escolha |
|---|---|
| Back-end | Java 11+, com `com.sun.net.httpserver` |
| Front-end | HTML, CSS e JavaScript |
| Persistência | Arquivos binários, com o padrão DAO |

## Como executar

```bash
git clone https://github.com/maria-brito15/todolist-bin.git
cd todolist-bin
```

```bash
javac -d out $(find logic -name "*.java")
java -cp out logic.Main
```

O programa tenta abrir o navegador em `http://localhost:8080/view/index.html`.

## Estrutura do projeto

```
logic/
├── Main.java     # inicia o servidor e abre o navegador
├── Server.java   # rotas HTTP e arquivos estáticos
├── dao/          # leitura e gravação dos arquivos binários
├── model/        # Usuario e Tarefa
└── util/         # entrada e saída binária
view/             # interface web
files/            # usuarios.bin e tarefas.bin
```

## API

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/register` | Cria um usuário |
| `POST` | `/api/login` | Autentica um usuário |
| `GET` | `/api/tarefas` | Lista as tarefas de um usuário |
| `POST` | `/api/tarefas` | Cria uma tarefa |
| `POST` | `/api/tarefas/concluir` | Alterna entre concluída e pendente |
| `POST` | `/api/tarefas/editar` | Altera a descrição |
| `POST` | `/api/tarefas/deletar` | Marca a tarefa como excluída |

---

Desenvolvido por [Maria Brito](https://mariabdev.netlify.app/)
