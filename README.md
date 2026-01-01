# AI E-commerce Chatbot Frontend

A simple and responsive frontend for an AI-powered e-commerce customer support chatbot.
The application provides a real-time chat experience and communicates with a backend service to handle conversations and message history.

## Features
- Real-time chat interface
- Session-based conversations
- Automatic chat history restoration
- Typing indicator for AI responses
- Responsive and mobile-friendly UI

## Tech Stack
- Svelte
- TypeScript
- Vite
- Fetch API

## How It Works
- User messages are sent to backend REST APIs
- A session ID is stored in localStorage to maintain conversation context
- Chat history is fetched automatically on page reload
- UI updates dynamically with user and AI messages

## Environment Setup
Create a `.env` file in the project root:
```env
PUBLIC_API_BASE_URL=http://localhost:3001
