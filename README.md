# ✅ Task Scheduler (Tkinter GUI)

A simple and effective desktop task manager built in Python using Tkinter, with tasks stored persistently in a JSON file. Organize, complete, and manage your to-do's with clear deadlines and a straightforward interface!

---

## ✨ Features

- **Visual task list**: All tasks shown in a clean Tkinter window
- **Add new tasks** with title and due date (`YYYY-MM-DD`)
- **Mark tasks as completed** for easy progress tracking
- **Delete tasks** you don't need any more
- **Persistent storage in `tasks.json`**
- **No extra libraries required** (just Python 3 standard modules)

---

## 🚀 How to Run

1. **Python 3 required**
2. **Place `task.py` and `tasks.json` in the same folder** (Json will be created if it's missing)
3. **Run:**
    ```
    python task.py
    ```
    or double-click the script.

---

## 🧑‍💻 Usage

- **Add task**: Enter task title and due date, then click **Add Task**
- **Mark as completed**: Select a task and press **Mark as Completed**
- **Delete**: Remove a completed or unwanted task with **Delete Task**
- All changes are automatically saved to `tasks.json`

---

## 🗂️ Data Format (`tasks.json`)

Each task:
{
"title": "Complete Python project",
"duedate": "2025-01-25",
"completed": true
}
- The file contains a list of such objects.

---

## 📝 Example `tasks.json`

[
{
"title": "Complete Python project",
"duedate": "2025-01-25",
"completed": true
},
{
"title": "Learn AI",
"duedate": "2025-02-25",
"completed": true
},
{
"title": "Go to Geneva",
"duedate": "2025-12-30",
"completed": true
}
]

---

## 📄 License

MIT License — free for learning, teaching, and tinkering.

---

A great fit for students and anyone who needs a small, portable task/to-do list!
