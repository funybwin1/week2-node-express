# week2-node-express

A small Express API built for the Week 2 backend assignment.

## Endpoints

| Method | Route | Response |
| --- | --- | --- |
| GET | `/` | "My Week 2 API!" (plain text), or a static HTML page when opened in a browser |
| POST | `/user` | Accepts JSON `{ "name", "email" }` and responds "Hello, [name]!" (400 if either is missing) |
| GET | `/user/:id` | "User [id] profile" |

Extras: JSON parsing, error handling (400 for missing data or invalid JSON, 404 for unknown routes), `.env` for the port, and a custom middleware that logs every request.

## Run it

```bash
npm install
cp .env.example .env
npm start
```

The server runs on `http://localhost:3000` (or the `PORT` in your `.env`).

## Test with curl

```bash
curl http://localhost:3000/

curl -X POST http://localhost:3000/user \
  -H "Content-Type: application/json" \
  -d '{"name":"Chikezie","email":"me@example.com"}'

# should return 400
curl -X POST http://localhost:3000/user \
  -H "Content-Type: application/json" \
  -d '{"name":"Chikezie"}'

curl http://localhost:3000/user/42
```

## Tech

Node.js, Express, dotenv
