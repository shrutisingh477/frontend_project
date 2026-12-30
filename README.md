# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

# 📄 AI Resume Analyzer

An AI-powered web application that analyzes resumes and provides useful feedback to help users improve their resume content and presentation.

## 🚀 About the Project

AI Resume Analyzer is a web-based application developed using React.js and Google's Gemini API. It allows users to upload their resumes in PDF format and receive AI-generated feedback based on the resume content.

The main goal of this project is to make resume analysis easier and help users identify areas where their resumes can be improved.

## ✨ Features

- Upload resumes in PDF format.
- Extract text from PDF documents.
- Analyze resume content using Gemini AI.
- Generate AI-powered feedback and suggestions.
- Identify areas for improvement.
- Simple and user-friendly interface.
- Responsive design.

## 🛠️ Technologies Used

- React.js
- JavaScript (ES6+)
- HTML5
- CSS3
- Google Gemini API
- PDF.js
- Vite

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd ai-resume-analyzer
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure Environment Variables**

Create a `.env` file in the root directory:

```env
VITE_GEMINI_API_KEY=your_api_key_here
```

**5. Start the development server**

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 🔄 How It Works

1. User uploads a resume in PDF format.
2. PDF.js extracts text from the uploaded document.
3. Extracted resume content is sent to the Gemini API.
4. Gemini AI analyzes the content and generates feedback.
5. The application displays the analysis and suggestions to the user.

## 🔐 Security

- API credentials are configured using environment variables.
- The `.env` file should not be uploaded to GitHub.
- For production-level security, API requests should be handled through a secure backend.

## 📚 Learning Outcomes

- Learned PDF text extraction using PDF.js.
- Gained practical experience integrating AI APIs.
- Improved React.js component development skills.
- Understood asynchronous API calls and error handling.
- Practiced working with environment variables.
- Improved problem-solving and frontend development skills.

Built with ❤️ by shruti


