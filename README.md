# Express Health Check App

A simple Node.js Express application with one health-check endpoint.

## Route

- `GET /health` → returns JSON:

```json
{ "status": "ok" }
```

## Run the app

1. Install dependencies:

```bash
npm install
```

2. Start the server:

```bash
npm start
```

3. Test the endpoint:

```bash
curl http://localhost:3000/health
```
