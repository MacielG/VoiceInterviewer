# VoiceInterviewer

An automated **voice interviewer**: an Express + Twilio back end that runs a phone interview (asking questions with text-to-speech and recording the answers), a questions/responses API, and a React front end.

## What is in this repository

| Path | Contents |
|---|---|
| `backend/server.js` | Express server: `POST /interview` returns TwiML that greets the caller, asks each stored question and records the answers; `GET/POST /api/questions` manages the question list; `GET /api/responses` lists stored interviews |
| `backend/interviewModel.js` | Mongoose schema `Interview`: a phone number and an array of responses |
| `backend/questionsModel.js` | Mongoose schema `Questions`: the interview questions (text) |
| `backend/package.json` | Back-end dependencies and start script |
| `frontend/` | React 17 app (Create React App 4) — the interviewer's web interface (`src/App.js`, `src/components/`) |
| `package.json` | Front-end dependencies and scripts (react-scripts) |

## Running the back end

```bash
cd backend
npm install
# create a .env based on .env.example (MongoDB URI, Twilio credentials, port)
npm start
```

The server connects to MongoDB through Mongoose and listens on `PORT` (default 3000). Point a Twilio voice webhook to `POST /interview` to run a call.

## Honest status

**Working prototype.** The back end boots and serves its routes (verified locally: it starts, and `/api/questions` answers with a handled error when MongoDB is offline). What is *not* finished: the React front end is not wired to the API yet, and a real phone call needs a Twilio account with a configured number/webhook. Security note: an old `.env` with real-looking credentials was once committed here — it was removed from the current tree, and **those credentials must be considered exposed and rotated** (git history still contains them).

## Stack

React 17 · Node.js · Express 4 · Mongoose 6 · MongoDB · Twilio (TwiML Voice)

## License

Free for study purposes. Please keep the credits if you reuse it.
