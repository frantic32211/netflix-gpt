# NetflixGPT 🎥🔍

NetflixGPT is an intelligent movie discovery platform built with React, inspired by Netflix’s user interface. It integrates Firebase for user authentication, TMDB API for movie data, and OpenAI’s GPT for AI-powered, multilingual movie recommendations.

## Features

- 🔐 User Authentication (Firebase)
- 🎞️ Netflix-style UI with Dynamic Routing
- 🧠 AI-Powered Recommendations (OpenAI GPT)
- 🌐 Multilingual Support for Natural Language Queries
- 🎬 Real-time Movie Discovery using TMDB API
- ⚡ Optimized API Calls for Fast Movie Retrieval
- 🧰 State Management using Redux Toolkit
- 🚀 Custom Hooks for Reusable Logic
- 📱 Fully Responsive Design using Tailwind

## Tech Stack

- **Frontend**: React (CRA), JavaScript
- **Routing**: React Router DOM v6
- **Authentication**: Firebase Auth
- **Movie Data**: TMDB API
- **AI Integration**: OpenAI GPT API
- **State Management**: Redux Toolkit
- **Styling**: Tailwind CSS, Netflix-inspired components
- **Utilities**: Custom Hooks, Environment Variables

## Prerequisites

- Node.js (Latest LTS version)
- Firebase Project Setup
- TMDB API Key
- OpenAI API Key

## Getting Started

1. **Clone the repository:**
```bash
git clone <repository-url>
cd netflix-gpt
```

2. **Install dependencies:**
```bash
npm install
```

3. **Configure environment variables:**

   Create a `.env` file at the root with the following keys:

   ```env
   REACT_APP_TMDB_TOKEN=
   REACT_APP_FIREBASE_API_KEY=
   REACT_APP_AUTH_DOMAIN=
   REACT_APP_PROJECT_ID=
   REACT_APP_STORAGE_BUCKET=
   REACT_APP_MESSAGING_SENDER_ID=
   REACT_APP_APP_ID=
   REACT_APP_MEASUREMENT_ID=
   REACT_APP_OPENAI_KEY=
   ```

4. **Run the development server:**
```bash
npm start
```

5. **Open in your browser:**

```
http://localhost:3000
```

## Project Structure

```
├── public/                    # Static files and assets
├── src/
│   ├── components/            # UI components (Header, MovieRow, etc.)
│   ├── firebase/              # Firebase config
│   ├── hooks/                 # Custom React hooks
│   ├── pages/
│   │   ├── Login/             # Login & Sign up forms
│   │   └── Browse/            # Authenticated home screen with trailer, lists
│   ├── redux/                 # Redux Toolkit store & slices
│   ├── utils/                 # Helper functions (e.g., API services)
│   ├── App.js                 # Main app entry
│   └── index.js               # ReactDOM entry
└── .env                       # Environment configuration
```

### Page Flow

#### Login / Sign Up

- 🔑 Firebase Authentication
- 🔄 Redirects to `/browse` after successful login

#### Browse

- 🎬 Movie Trailer Background (Hero)
- 📝 Title & Description
- 📂 Multiple Dynamic Movie Lists via TMDB
- 🔍 NetflixGPT Search (GPT-powered)

#### NetflixGPT

- 💬 Natural Language Search Bar
- 🎯 GPT AI Responses with Relevant Movie Suggestions

## Available Scripts

- `npm start` - Start development server
- `npm run build` - Build production version
- `npm test` - Run tests
- `npm run eject` - Eject from CRA setup (optional)

## Contributing

Contributions are welcome! Feel free to fork this repo, submit issues, or open pull requests.

## License

This project is licensed under the MIT License.

---

Built with ❤️ using React, TMDB, Firebase, and OpenAI GPT.
