# KeepNotes API

## 🚀 About The Project

KeepNotes is a full-stack note-taking application. This is the **backend RESTful API** built with Django REST Framework. It provides secure authentication and CRUD operations for user notes.

**Key Feature:** The API integrates with the **Groq AI API** to intelligently break down user tasks into actionable bullets. Additionally, it includes a smart "Help" component that can format any user prompt into **3 different output styles**: Paragraph, Table, or 6-7 Bullet Points.

## 🛠️ Built With

- Python
- Django
- Django REST Framework
- Groq API (AI Integration)
- SQLite

## ✨ Key Features

- User Authentication (JWT / Token-based)
- Full CRUD for Notes (Create, Read, Update, Delete)
- AI Task Breakdown (Convert tasks into bullets using Groq)
- AI Help Formatter (Prompt in 3 styles: Paragraph, Table, Bullets)

## ⚙️ Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/sundar-abbas/KeepNotes-API.git
   cd KeepNotes-API
   ```

## 📦 Install Dependencies

```bash
uv sync
```

## ▶️ Activate Virtual Environment

```bash
.venv\Scripts\activate
```

## 🔐 Environment Variables

Create a `.env` file in the project root.

> **Note:** Create a free Groq API key from the Groq Console and add it to your `.env` file before using the AI features.



```env
GROQ_API_KEY=your_groq_api_key
```

## 🚀 Run the Server

```bash
python manage.py migrate
uv run python manage.py runserver
```

## ScreenShots

![APIs](KeepNotes_Backend_Api.png)

## 🚀 Future Improvements

- Rich Text Editor
- File Attachments
- AI Note Summarization
- Dark Mode
- Note Sharing

## 🔗 Frontend Repository

https://github.com/sundar-abbas/KeepNotes-UI
