# Polling System API

A REST API for creating polls and collecting votes, built with Node.js, Express and MongoDB.

**Live API:** https://polling-system-api-50ap.onrender.com<br>
**Video demo:** https://youtu.be/7m4eu4MtjRQ

## Features

- Create questions with as many options as you like
- Vote for an option with a link
- See a question with all its options and vote counts
- Options and questions that already have votes can't be deleted

## Tech Stack

| Part | Technology |
| --- | --- |
| Server | Node.js, Express |
| Database | MongoDB, Mongoose |

## Getting Started

You need [Node.js](https://nodejs.org) and a MongoDB database (local or Atlas).

```bash
git clone https://github.com/ParmodKumar28/Polling-System-API.git
cd Polling-System-API
npm install
```

Create a `.env` file in the main folder:

```env
PORT=8000
MONGO_DB=mongodb://127.0.0.1:27017/polling-system
```

Start the server:

```bash
npm start
```

The API runs at `http://localhost:8000`.

## API Endpoints

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/api/questions/create` | Create a question (`title`) |
| POST | `/api/questions/:id/options/create` | Add an option (`text`) |
| GET | `/api/questions/:id` | See a question, its options and votes |
| DELETE | `/api/questions/:id/delete` | Delete a question |
| GET | `/api/options/:id/add_vote` | Vote for an option |
| DELETE | `/api/options/:id/delete` | Delete an option |

## Example

`GET /api/questions/:id` returns:

```json
{
  "success": true,
  "msg": "Question found successfully.",
  "question": {
    "_id": "6b2e6fd8f6ed26eb816b73bb",
    "title": "Which bike would you ride to Ladakh?",
    "options": [
      {
        "_id": "6b2e6fd8f6ed26eb816b73be",
        "text": "Adventure tourer",
        "question": "6b2e6fd8f6ed26eb816b73bb",
        "votes": 1,
        "link_to_vote": "http://localhost:8000/api/options/6b2e6fd8f6ed26eb816b73be/add_vote"
      }
    ]
  }
}
```

## Project Structure

```
Polling-System-API/
├── config/            # MongoDB connection
├── src/
│   ├── Middlewares/   # Error class
│   └── features/
│       ├── question/  # Routes, controller and model
│       └── option/    # Routes, controller and model
└── index.js           # App entry point
```

## Author

**Parmod Kumar** – [@ParmodKumar28](https://github.com/ParmodKumar28)
