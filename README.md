# Full Stack AI Chatbot

A full-stack AI chatbot application that allows users to interact with an AI assistant and receive intelligent responses powered by Groq API. Built with React, Node.js, Express, and MongoDB.

## Features

- **AI-Powered Conversations:** Generate intelligent responses using Groq API.
- **Interactive Chat Interface:** React-based frontend for user interaction.
- **REST API:** Express.js backend to handle chat requests.
- **Database Integration:** MongoDB stores user messages and AI responses.
- **Error Handling:** Handles missing messages and API errors.

## Tech Stack

**Frontend**
- React.js
- JavaScript
- HTML & CSS

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose

**AI Integration**
- Groq API
- OpenAI SDK
- GPT-OSS-120B

## Project Structure

```text
fullstackChatbot/
│
├── chatbot/                  # Backend
│   ├── controllers/
│   │   └── chatController.js
│   ├── models/
│   │   └── chatModel.js
│   ├── routes/
│   │   └── chatRoutes.js
│   ├── services/
│   │   └── chatbotService.js
│   ├── app.js
│   ├── db.js
│   ├── server.js
│   └── package.json
│
├── chatbot-frontend/         # React frontend
│   ├── public/
│   ├── src/
│   └── package.json
│
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB database
- Groq API key

### 1. Clone the Repository

```bash
git clone https://github.com/Aftab-0480/fullstackChatbot.git

cd fullstackChatbot
```

### 2. Configure the Backend

```bash
cd chatbot
npm install
```

Create a `.env` file inside the `chatbot` directory:

```env
API_KEY=your_groq_api_key
MONGODB_URL=your_mongodb_connection_string
```

### 3. Start the Backend

```bash
npm start
```

The backend runs on:

```text
http://localhost:5071
```

### 4. Configure and Start the Frontend

Open another terminal:

```bash
cd chatbot-frontend
npm install
npm start
```

The React development server will start. Open the local URL displayed in your terminal.

Make sure the frontend API request points to the running backend.

## API Endpoint

| Method | Endpoint | Description |
|---|---|---|
| POST | `/chat` | Sends a message and receives an AI-generated response |

**Request Body:**

```json
{
  "message": "Hello, how are you?"
}
```

**Response:**

```json
{
  "user": "Hello, how are you?",
  "bot": "Hello! I'm doing well. How can I help you?"
}
```

## Environment Variables

| Variable | Description |
|---|---|
| `API_KEY` | Groq API key |
| `MONGODB_URL` | MongoDB connection string |

## Author

**Aftab Alam**

GitHub: [@Aftab-0480](https://github.com/Aftab-0480)
