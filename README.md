# to-do-list-
# ✅ Do It. — To-Do List App

A clean, responsive To-Do List web app built with pure **HTML, CSS, and JavaScript** — no frameworks, no dependencies.

![Light Theme](https://img.shields.io/badge/Theme-Light-brightgreen) ![Responsive](https://img.shields.io/badge/Responsive-Yes-blue) ![No Dependencies](https://img.shields.io/badge/Dependencies-None-orange)

---

## 🖥️ Live Preview

> Open `todo-app.html` directly in any browser — no server needed!

---

## ✨ Features

- ➕ **Add Tasks** — Type and press Enter or click "Add Task"
- ✏️ **Edit Tasks** — Inline editing with updated priority & due date
- 🗑️ **Delete Tasks** — Confirm modal prevents accidental deletion
- ✅ **Mark Complete** — Checkbox to toggle task done/undone
- 🔴🟡🔵 **Priority Levels** — High, Medium, Low with color indicators
- 📅 **Due Dates** — Set deadlines; overdue tasks highlighted in red
- 🔃 **Sort Options** — Sort by Newest, Oldest, Priority, or Due Date
- 🔍 **Filter Tabs** — View All, Active, or Completed tasks
- ✅ **Mark All Done** — Complete all tasks in one click
- 🧹 **Clear Completed** — Remove all done tasks at once
- 🖱️ **Drag to Reorder** — Rearrange tasks by dragging
- 📊 **Progress Bar** — Visual completion percentage
- 🔔 **Toast Notifications** — Feedback on every action
- 💾 **LocalStorage** — Tasks persist after page refresh

---

## 📱 Responsive Design

| Device | Experience |
|--------|-----------|
| 🖥️ Desktop | Full layout with hover interactions |
| 💻 Tablet | Compact spacing, always-visible action buttons |
| 📱 Mobile | Floating ➕ FAB button, bottom-sheet delete modal, stacked inputs |

---

## 🚀 Getting Started

### Option 1 — Direct Open
```bash
# Just open the file in your browser
double-click todo-app.html
```

### Option 2 — Clone & Open
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
open todo-app.html        # macOS
start todo-app.html       # Windows
xdg-open todo-app.html    # Linux
```

### Option 3 — Live Server (VS Code)
1. Install the **Live Server** extension in VS Code
2. Right-click `todo-app.html` → **Open with Live Server**

---

## 📁 Project Structure

```
📦 your-repo-name/
 ┣ 📄 todo-app.html    # Main app (HTML + CSS + JS all-in-one)
 ┗ 📄 README.md        # You are here
```

> All HTML, CSS, and JavaScript is contained in a single file for simplicity.

---

## 🛠️ Built With

| Technology | Usage |
|-----------|-------|
| HTML5 | Structure & layout |
| CSS3 | Styling, animations, responsive design |
| Vanilla JavaScript | Logic, localStorage, drag & drop |
| Google Fonts | Bebas Neue + DM Sans typography |

---

## 📸 Screenshots

> *(Add your own screenshots here)*
>
> `![App Screenshot](screenshot.png)`

---

## 🔧 Customization

Want to change colors? Edit the CSS variables at the top of `todo-app.html`:

```css
:root {
  --bg: #f4f6f0;        /* Background color */
  --card: #ffffff;      /* Card/task background */
  --accent: #5a9e1f;    /* Primary accent color */
  --text: #1a1f12;      /* Main text color */
  --danger: #d93025;    /* Delete/error color */
}
```

---

## 📝 How to Use

1. **Add a task** — Type in the input box, choose priority & due date, press **Enter** or click **Add Task**
2. **Complete a task** — Click the checkbox on the left
3. **Edit a task** — Click the ✏️ pencil icon, update details, click **Save**
4. **Delete a task** — Click the 🗑️ trash icon, confirm in the popup
5. **Reorder tasks** — Drag and drop tasks to rearrange
6. **Filter tasks** — Use All / Active / Done tabs at the top of the list

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙋‍♂️ Contributing

Pull requests are welcome! For major changes, please open an issue first.

1. Fork the repo
2. Create your branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

> Made with ❤️ using plain HTML, CSS & JS
