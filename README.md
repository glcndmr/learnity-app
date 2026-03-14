# Learnity App

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white" alt="Express.js" />
  <img src="https://img.shields.io/badge/EJS-8BC34A?style=for-the-badge&logo=ejs&logoColor=white" alt="EJS" />
  <img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
</p>

<p align="center">
  <b>🎓 AI-Powered Learning Management Web Application</b><br>
  Interactive web interface for intelligent study planning, note management, and AI-assisted learning
</p>

<p align="center">
  <a href="README-tr.md">Türkçe README</a> | <a href="#features">Features</a> | <a href="#installation">Installation</a> | <a href="#screenshots">Screenshots</a>
</p>

---

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Project Structure](#project-structure)
- [Client Architecture](#client-architecture)
- [API Integration](#api-integration)
- [License](#license)

---

## 🎯 About

**Learnity App** is the web application frontend for the Learnity learning platform. It provides an interactive user interface for managing study materials, taking notes, organizing subjects, and leveraging AI-powered learning assistance. The application communicates with the [Learnity API](../learnity-api) to provide a seamless learning experience.

---

## ✨ Features

### 🎨 User Interface
- **EJS Templates**: Server-side rendered dynamic pages
- **Responsive Design**: Mobile-friendly interface
- **Modern UI/UX**: Clean and intuitive design
- **Static Assets**: Optimized CSS and images

### 👤 User Features
- **Authentication**: Login, register, logout functionality
- **Profile Management**: Update user information
- **Secure Sessions**: Cookie-based authentication

### 📝 Study Management
- **Dashboard**: Overview of all study materials
- **Notes**: Create, edit, view, and organize study notes
- **Subjects**: Categorize notes by subjects/courses
- **Search**: Find notes and subjects quickly

### 🤖 AI Integration
- **AI Assistant**: Interact with Google Gemini AI
- **Content Generation**: AI-powered study material creation
- **Summarization**: Get summaries of long texts
- **Smart Suggestions**: Personalized learning recommendations

### 📊 Content Rendering
- **Markdown Support**: Render notes with markdown formatting
- **Rich Content Display**: Support for formatted text and code
- **Image Handling**: Display and manage study images

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| **Runtime** | Node.js 18+ |
| **Language** | TypeScript 5.8+ |
| **Framework** | Express.js 5.x |
| **Template Engine** | EJS 3.x |
| **Database** | MySQL 8.0+ |
| **ORM** | Sequelize 6.x |
| **HTTP Client** | Axios |
| **Markdown** | Marked |
| **Styling** | CSS3 |

---

## 🚀 Installation

### Prerequisites
- Node.js 18 or higher
- MySQL 8.0 or higher
- Running [Learnity API](../learnity-api) instance
- npm or yarn package manager

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/learnity.git
   cd learnity/learnity-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Build and start the application**
   ```bash
   npm run build
   npm start
   ```

5. **Start development server**
   ```bash
   npm run dev
   ```

---

## 🔐 Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Server Configuration
PORT=3001
NODE_ENV=development

# Database Configuration (optional, for local features)
DB_HOST=localhost
DB_PORT=3306
DB_NAME=learnity_app_db
DB_USER=root
DB_PASSWORD=your_password

# API Configuration
API_BASE_URL=http://localhost:3000/api
API_TIMEOUT=30000

# Session Configuration
SESSION_SECRET=your_session_secret_key
COOKIE_MAX_AGE=86400000

# Other Settings
LOG_LEVEL=info
```

---

## 📁 Project Structure

```
learnity-app/
├── app.ts                  # Application entry point
├── client/                 # Client-side code
│   ├── controller/        # Route controllers
│   │   ├── homeController.ts
│   │   ├── authController.ts
│   │   ├── noteController.ts
│   │   └── ...
│   ├── public/            # Static assets
│   │   ├── css/          # Stylesheets
│   │   │   ├── style.css
│   │   │   └── ...
│   │   └── img/          # Images and icons
│   │       ├── logo.png
│   │       └── ...
│   ├── services/          # Client-side services
│   │   └── apiService.ts  # API communication
│   ├── views/             # EJS templates
│   │   ├── layouts/      # Layout templates
│   │   ├── partials/     # Reusable components
│   │   ├── home/          # Home page views
│   │   ├── auth/          # Authentication views
│   │   ├── notes/         # Notes views
│   │   └── ...
│   └── index.ts           # Client route aggregator
├── config/                 # Configuration files
│   └── index.ts          # Environment configuration
├── data/                   # Database connection
│   └── db.ts             # Sequelize initialization
├── middlewares/            # Express middlewares
│   ├── auth.ts           # Authentication middleware
│   └── ...
├── models/                 # Sequelize models
│   ├── index.ts          # Model exports
│   └── ...
├── services/               # Business logic services
│   ├── logger.ts         # Logging service
│   └── ...
├── types/                  # TypeScript type definitions
│   ├── globalTypes.ts    # Global type declarations
│   └── ...
├── .env                    # Environment variables (not in git)
├── .env.example            # Example environment file
├── .gitignore              # Git ignore rules
├── package.json            # Dependencies & scripts
├── tsconfig.json           # TypeScript configuration
└── README.md               # This file
```

---

## 🏗️ Client Architecture

### View Layer (EJS Templates)
- **Layouts**: Base page structure (`layouts/main.ejs`)
- **Partials**: Reusable components (header, footer, navigation)
- **Pages**: Specific view templates for each route

### Controller Layer
- **HomeController**: Landing page, dashboard
- **AuthController**: Login, register, logout handling
- **NoteController**: Note CRUD operations
- **SubjectController**: Subject management
- **GeminiController**: AI interaction pages

### Service Layer
- **ApiService**: HTTP client for API communication
- **AuthService**: Session and authentication handling
- **Logger**: Application logging

---

## 🔌 API Integration

The application communicates with the Learnity API using Axios:

```typescript
// Example API call
import axios from 'axios';

const api = axios.create({
    baseURL: process.env.API_BASE_URL,
    timeout: 30000,
    withCredentials: true
});

// Fetch notes
const getNotes = async () => {
    const response = await api.get('/notes');
    return response.data;
};
```

### Authentication Flow
1. User submits credentials → App sends to API
2. API returns JWT token → App stores in cookie
3. Subsequent requests include token → API validates
4. Token refresh handled automatically

---

## 📱 Available Routes

| Route | Description | Authentication |
|-------|-------------|----------------|
| `/` | Home/Landing page | No |
| `/login` | Login page | No |
| `/register` | Registration page | No |
| `/dashboard` | User dashboard | Yes |
| `/notes` | List all notes | Yes |
| `/notes/new` | Create new note | Yes |
| `/notes/:id` | View note details | Yes |
| `/notes/:id/edit` | Edit note | Yes |
| `/subjects` | List all subjects | Yes |
| `/subjects/:id` | View subject details | Yes |
| `/ai-assistant` | AI interaction page | Yes |
| `/profile` | User profile | Yes |

---

## 🤝 Related Projects

- **[Learnity API](../learnity-api)** - Backend API that powers this application

---

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

Developed with ❤️ for better learning experiences.

---

<p align="center">
  <sub>Built with ☕ and 💻</sub>
</p>
