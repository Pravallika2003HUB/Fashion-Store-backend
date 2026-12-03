# Fashion Store Backend (JSON Server)

This backend uses JSON Server and stores data in `db.json`. It does not use MongoDB.

## Requirements
- Install Node.js (LTS) from https://nodejs.org/
- Open this folder in VS Code.

## Install and run (Windows)
Open VS Code Terminal in this folder and run:

```bash
npm install
npm start
```

Keep this terminal open. The API runs at `http://localhost:5000`.

Useful endpoints:
- `GET http://localhost:5000/users`
- `POST http://localhost:5000/users`
- `GET http://localhost:5000/products`
- `POST http://localhost:5000/products`

## Connect the React frontend
The Fashion Store frontend's `src/services/api.js` should use:

```js
import axios from "axios";

const api = axios.create({
  baseURL: "http://localhost:5000"
});

export default api;
```

Run the frontend in a second VS Code terminal from the frontend project folder:

```bash
npm install
npm run dev
```

Open the Vite URL shown in the terminal (usually http://localhost:5173).

## Important
- Start the backend before registering or logging in.
- `db.json` starts with an empty `users` array. New registrations are saved there.
- This is a learning/demo backend. JSON Server does not provide secure password hashing, authentication tokens, or production-grade security. Do not use real passwords.
