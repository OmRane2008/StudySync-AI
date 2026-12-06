🎓 StudySync AI — Multimodal AI Study Copilot, College Notes Vault & Peer Learning Hub
An AI-powered collaborative learning platform built for students to share subject notes, get step-by-step assignment help, test concept mastery with auto-generated quizzes, and connect with study partners in real time.

🚀 Overview
Students often struggle with scattered lecture notes lost in chaotic messaging groups, unanswered coding/lab doubts right before submission deadlines, and passive AI copy-pasting that fails to build real exam readiness.
StudySync AI bridges instant artificial intelligence with active peer mentorship:
Multimodal AI First-Responder: Powered by Google Gemini 2.5 Flash, it parses both text queries and uploaded screenshots of code errors or handwritten notes to deliver structured, step-by-step explanations in seconds.
4 Dedicated Student Collaboration Modes: Organizes learning into College Subject Notes, Assignment & Lab Help, Study Partner Requests, and Coding / Concept Doubts.
Active Recall Quiz Engine: Generates a custom 3-question multiple-choice quiz on every post so students verify concept mastery rather than blindly copying answers.
Karma Gamification & Live Leaderboard: Rewards helpful peers (+25 Karma per reply, +15 Karma per quiz answer, +10 Karma per shared resource) to motivate continuous campus collaboration.

✨ Key Features
📚 College Subject Notes Vault: Share and browse unit-wise exam revision notes across 7 core subjects (Operating Systems, DBMS / SQL, Data Structures, Computer Networks, Engineering Maths, Python & AI, and Web Development).
📝 Assignment & Lab Walkthroughs: Post tricky SQL normalization, OS scheduling, or coding assignments and receive guided AI breakdowns alongside peer tips.
🤝 Study Partner & Meetup Matching: Coordinate focused study sessions at specific campus spots (Study Library 2F, Computer Lab 3, or Online Study Rooms).
📷 Multimodal Doubt & Screenshot Solver: Upload images of compiler stack traces, circuit diagrams, or handwritten notes for instant AI diagnosis.
🧠 1-Click AI Practice Quiz Generator: Dynamically builds interactive MCQs for any solved topic and awards bonus Karma points upon completion.
🔐 Personal Student Authentication & Demo Mode: Clean student sign-up/login with persistent localStorage sessions plus a 1-Click Demo Student Login for rapid testing and judge evaluations.
🔍 Real-Time Search & Category Filters: Instant filtering across request types, subjects, keywords, and shared notes.

🛠️ Tech Stack
Layer
Technology
Frontend & UI
HTML5, Tailwind CSS, Responsive Glassmorphic UI, Vanilla JavaScript (ES6+)
AI & Vision Engine
Google Gemini 2.5 Flash API (generateContent multimodal text/image + structured JSON quiz generation)
Authentication & Storage
Client-side Student Auth & localStorage Persistence
Presentation Decks
Standalone Interactive HTML Pitch Decks (studysync_presentation.html, studysync_app_deck.html)


📂 Repository Structure
├── index.html                     # Complete standalone StudySync AI web application
├── studysync_presentation.html    # 8-slide hackathon pitch deck
└── README.md                      # Project documentation & setup guide

⚡ Quick Start & Local Setup
1. Run Locally (Zero Build Step Required)
Clone or download this repository:
git clone https://github.com/your-username/studysync-ai.git
cd studysync-ai
Open index.html in any modern browser (Chrome, Edge, Brave, Safari) or launch it with VS Code Live Server.
2. Connect Live Gemini AI Responses (Optional)
StudySync AI works immediately out of the box with built-in smart fallback responses. To enable live Google Gemini 2.5 Flash vision and dynamic quiz generation:
Get a free API key from Google AI Studio.
Open index.html, locate const apiKey = "";, and insert your API key:
const apiKey = "YOUR_GEMINI_API_KEY";

🎯 How to Demo (60-Second Walkthrough)
Student Login: Open the app and click 🎓 1-Click Demo Student Login (or register a new student profile).
Explore Subjects & Notes: Use the category tabs (College Notes, Assignment Help, Study Partner, Coding Doubt) or search bar to browse OS, DBMS, and DSA resources.
Post a Doubt or Note: Submit a new study post (with an optional code/note screenshot) and watch Gemini AI generate an instant structured explanation.
Take the Practice Quiz: Click 🧠 Generate Practice Quiz (+15 Karma) on any post card, answer the questions, and see your score update on the Top Student Helpers Leaderboard.
Reply to a Peer: Add a helpful tip on any post to earn +25 Karma.

🔮 Future Roadmap
Multi-Page PDF & OCR Note Summarizer: Upload full lecture PDFs to auto-generate flashcards and unit summaries.
Live WebSocket Study Rooms: Real-time collaborative code editor and Pomodoro timer for matched study partners.
Faculty-Verified Notes Badges: Allow professors and teaching assistants to endorse top-rated student revision guides.

📄 License
This project is open-source and available under the MIT License.
