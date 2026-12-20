# VoiceInterviewer

A prototype of an automated **voice interviewer**: a React front end plus a Node/Mongoose data layer designed to run phone interviews (via Twilio) and store each interviewee's answers.

## What is in this repository

| Path | Contents |
|---|---|
| `frontend/` | React 17 app (Create React App 4) — the interviewer's web interface (`src/App.js`, `src/components/`) |
| `backend/interviewModel.js` | Mongoose schema `Interview`: a phone number and an array of responses |
| `backend/questionsModel.js` | Mongoose schema `Questions`: the interview questions (text) |
| `package.json` | Front-end dependencies and scripts (react-scripts) |

## Honest status

**This is an early prototype, not a finished product.** The data models and the front-end shell exist; the server that ties them together (call orchestration with Twilio, question flow, persistence endpoints) was not completed. The repository is kept public as a study/proof-of-concept piece.

## Running the front end

```bash
npm install
npm start
```

The app runs on Create React App's development server. The back end expects a MongoDB connection and Twilio credentials provided through environment variables (see `.env.example`) — never commit real credentials.

## Stack

React 17 · Node.js · Mongoose (MongoDB) · Twilio (planned integration)

## License

Free for study purposes. Please keep the credits if you reuse it.
