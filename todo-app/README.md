# 📋 To-Do List Application

A modern, feature-rich to-do list application with local storage functionality. Perfect for managing your daily tasks with a beautiful and responsive interface.

## ✨ Features

### Core Features
- ✅ **Add Tasks** - Create new tasks with categories
- ✅ **Edit Tasks** - Modify existing tasks
- ✅ **Delete Tasks** - Remove individual tasks
- ✅ **Mark Complete** - Check off completed tasks
- ✅ **Local Storage** - Tasks automatically saved to browser
- ✅ **Persistent Data** - Tasks survive page refreshes

### Filtering & Organization
- 📊 **Filter by Status** - View all, active, or completed tasks
- 📂 **Categories** - Organize tasks by type (Work, Personal, Shopping, Health, Other)
- 🔄 **Sort Options** - Newest, oldest, or by category
- 📈 **Progress Tracking** - See completion percentage

### User Interface
- 🎨 **Modern Design** - Clean and intuitive interface
- 🌓 **Dark Mode** - Automatic dark mode support
- 📱 **Responsive Layout** - Works perfectly on all devices
- ⚡ **Smooth Animations** - Delightful user experience
- 💬 **User Feedback** - Notifications for actions

### Statistics
- 📊 **Total Tasks** - Count of all tasks
- ✓ **Completed Tasks** - Count of finished tasks
- 📈 **Progress Percentage** - Visual completion rate

### Bulk Actions
- 🗑️ **Clear Completed** - Remove all finished tasks
- 🗑️ **Clear All** - Delete all tasks at once

## 🚀 Getting Started

### Quick Start
1. Download or clone the repository
2. Open `index.html` in your web browser
3. Start adding tasks!

### File Structure
```
todo-app/
├── index.html      # Main HTML structure
├── styles.css      # Responsive styling
├── script.js       # Application logic
└── README.md       # Documentation
```

## 📖 How to Use

### Adding a Task
1. Type your task in the input field
2. (Optional) Select a category from the dropdown
3. Click "Add Task" or press Enter
4. Task appears at the top of the list

### Managing Tasks
- **Complete Task** - Click the checkbox next to the task
- **Edit Task** - Click the "Edit" button and modify the text
- **Delete Task** - Click the "Delete" button
- **Delete Completed** - Click "Clear Completed" button
- **Delete All** - Click "Clear All" button

### Filtering Tasks
- Click "All" to see every task
- Click "Active" to see only incomplete tasks
- Click "Completed" to see only finished tasks

### Sorting Tasks
- **Newest First** - Recently added tasks appear first
- **Oldest First** - Original tasks appear first
- **By Category** - Tasks grouped by category

## 📂 Task Categories

Tasks can be organized into 5 categories:

1. **Work** 💼 - Work-related tasks (Blue)
2. **Personal** 💜 - Personal tasks (Pink)
3. **Shopping** 🛍️ - Shopping list items (Purple)
4. **Health** 💚 - Health and fitness (Green)
5. **Other** ⚫ - Miscellaneous tasks (Gray)

## 💾 Local Storage

All tasks are automatically saved to your browser's local storage. This means:
- Your tasks persist even after closing the browser
- No internet connection required
- Data stored locally on your device
- Each browser/device has its own storage

### Storage Details
- Storage Key: `todoAppTasks`
- Storage Limit: Typically 5-10MB per domain
- Format: JSON array of task objects

## 🎯 Task Object Structure

```javascript
{
  id: 1704067200000,              // Unique timestamp ID
  text: "Buy groceries",           // Task description
  category: "shopping",            // Category type
  completed: false,                // Completion status
  createdAt: "2024-01-01T..."     // ISO timestamp
}
```

## 🎨 Customization

### Change Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #6366f1;
    --success-color: #10b981;
    --danger-color: #ef4444;
    /* ... more colors ... */
}
```

### Add New Categories
1. Add option to `<select id="categorySelect">` in HTML
2. Add color variable in CSS
3. Add category styling class

### Modify Notifications
Edit the `showNotification()` method in `script.js` to use a toast library.

## 🔒 Privacy & Security

- ✅ All data stored locally on your device
- ✅ No data sent to external servers
- ✅ No tracking or analytics
- ✅ No accounts or logins required
- ✅ Works completely offline

## 📱 Browser Compatibility

- ✅ Chrome/Edge (Latest)
- ✅ Firefox (Latest)
- ✅ Safari (Latest)
- ✅ Mobile browsers
- ✅ Tablets and desktops

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Enter | Add task (when input is focused) |
| Click Checkbox | Toggle task completion |
| Edit Button | Edit task text |
| Delete Button | Remove task |

## 🎓 Learning Resources

This project demonstrates:
- Modern JavaScript (ES6+)
- DOM manipulation
- Local Storage API
- Event handling
- CSS Grid & Flexbox
- Responsive design
- Object-oriented programming

## 🐛 Known Limitations

- Maximum storage: ~5-10MB (browser dependent)
- Data not synced across devices
- Clearing browser data will delete tasks
- No backup functionality

## 💡 Future Enhancements

- Cloud sync across devices
- Due dates and reminders
- Recurring tasks
- Task priority levels
- Tags and labels
- Search functionality
- Drag & drop reordering
- Export/Import tasks
- Dark mode toggle
- Offline PWA support

## 📄 License

Free to use and modify for personal or commercial projects.

## 🤝 Contributing

Feel free to fork, modify, and improve this project!

## 📞 Support

For issues or questions, please check the code comments or refer to the HTML structure.

---

**Made with ❤️ for productivity lovers**

Enjoy organizing your tasks! 🚀
