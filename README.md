🤖 AI Code Reviewer
An AI-powered web application that provides instant, actionable feedback on code snippets. Built with the MERN Stack and integrated with Google Gemini AI, this tool helps developers identify bugs, optimize performance, and follow best practices in real-time.

🚀 Key Features
AI-Driven Analysis: Leverages Google’s Gemini-1.5-flash model to provide human-like code reviews.

Real-time Feedback: Instantly get suggestions for bug fixes, efficiency improvements, and security patches.

Live Code Editor: Features a built-in code editor with syntax highlighting for a seamless developer experience.

Modern UI/UX: A clean, responsive dashboard built with React and Tailwind CSS.

🛠️ Tech Stack
Frontend: React.js, Tailwind CSS

Backend: Node.js, Express.js

AI Integration: Google Generative AI (Gemini API)

🏗️ Project Structure
Plaintext
AICodeReviewer/
├── Frontend/           # React client-side application
├── BackEnd/            # Node.js & Express server
│   ├── routes/         # API endpoints
│   ├── services/       # AI logic & Gemini integration
│   └── .env            # Environment variables (API Keys)
└── .gitignore          # Global ignore file
⚙️ Installation & Setup
Clone the repository:

Bash
git clone https://github.com/ayushx7r/AICodeReviewer.git
cd AICodeReviewer
Setup Backend:

Navigate to the BackEnd folder.

Install dependencies: npm install

Create a .env file and add your Gemini API Key:

Code snippet
GOOGLE_GEMINI_KEY=your_api_key_here
PORT=3000
Start the server: npm run dev

Setup Frontend:

Navigate to the Frontend folder.

Install dependencies: npm install

Start the application: npm run dev

🤝 Contact
Author: Ayush Kumar

GitHub: @ayushx7r

Email: ayush.x7r@gmail.com