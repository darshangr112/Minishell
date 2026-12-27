# Minishell

## 📌 Project Description

Mini Shell is a command-line interpreter developed using **C programming in Linux**. It provides a basic shell environment that accepts user commands, identifies built-in and external commands, and executes them using Linux system calls.

The project demonstrates important Linux system programming concepts such as process creation, process management, inter-process communication (IPC), signals, pipes, and job control.

## 🚀 Features

- **Command Execution:** Executes supported Linux external commands.
- **Built-in Commands:** Supports built-in commands such as `cd`, `pwd`, `echo`, and `exit`.
- **Process Creation:** Uses `fork()` to create child processes.
- **Process Execution:** Uses `execvp()` to execute external commands.
- **Process Synchronization:** Uses `waitpid()` to manage child processes.
- **Pipe Implementation:** Supports command piping using `pipe()` and `dup2()`.
- **Job Control:** Supports `jobs`, `fg`, and `bg` commands.
- **Signal Handling:** Handles signals such as `SIGINT`, `SIGTSTP`, and `SIGCHLD`.
- **Custom Prompt:** Allows changing the shell prompt using `PS1`.

## 🛠️ Technologies Used

- Programming Language: C
- Operating System: Linux
- Compiler: GCC
- System Calls: `fork()`, `execvp()`, `waitpid()`, `pipe()`, `dup2()`, `chdir()`, `getcwd()`
- Concepts: Process Management, IPC, Signals, Pipes, Job Control
- Data Structures: Singly Linked List

## 📂 Project Structure

```text
Mini-Shell/
│
├── main.c
├── exe.txt
└── README.md
```

## ⚙️ Compilation and Execution

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/Mini-Shell.git
```

**Step 2: Navigate to the project directory**

```bash
cd Mini-Shell
```

**Step 3: Compile the program**

```bash
gcc -Wall -Wextra main.c -o minishell
```

**Step 4: Run the Mini Shell**

```bash
./minishell
```

## 💻 Supported Commands

### 1. Built-in Commands

| Command | Description |
|---|---|
| `pwd` | Displays the current working directory |
| `cd` | Changes the current directory |
| `echo` | Displays text and supported shell variables |
| `exit` | Exits the shell |
| `jobs` | Displays available jobs |
| `fg` | Brings a stopped job to the foreground |
| `bg` | Resumes a stopped job in the background |

### 2. External Commands

Examples of supported commands:

```bash
ls
date
cat
mkdir
rm
cp
mv
grep
ps
pwd
uname
```

### 3. Pipe Commands

Supports connecting multiple external commands using pipes.

Example:

```bash
ls | wc -l
```

```bash
cat file.txt | grep hello
```

### 4. Job Control

```bash
jobs
fg %1
bg %1
```

### 5. Custom Prompt

```bash
PS1=Darshan
```

## 🧠 Concepts Implemented

| Concept | Description |
|---|---|
| Process Creation | Creating child processes using `fork()` |
| Process Execution | Executing commands using `execvp()` |
| Process Synchronization | Waiting for child processes using `waitpid()` |
| Inter-Process Communication | Communication between processes using pipes |
| File Descriptors | Redirecting input and output using `dup2()` |
| Signal Handling | Handling keyboard-generated signals |
| Job Management | Managing jobs using a linked list |
| Process Groups | Managing foreground process groups |

## 📚 Learning Outcomes

- Gained practical knowledge of Linux system programming.
- Understood the working mechanism of a command-line shell.
- Learned process creation and execution using system calls.
- Implemented IPC using pipes.
- Understood Linux signal handling.
- Gained experience in process groups and job control.
- Improved knowledge of pointers, dynamic memory allocation, and linked lists.

## 👨‍💻 Author

**Darshan G R**

Electronics and Communication Engineering

GitHub: [darshangr112](https://github.com/darshangr112)

---

⭐ If you find this project useful, feel free to explore the repository!
