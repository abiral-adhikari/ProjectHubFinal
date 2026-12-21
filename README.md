# ProjectHub

ProjectHub is a project management prototype for teams. You can explore deadlines, task boards and member progress in the browser, or use the REST API to store projects, assign tasks, share links and discuss work.

| Directory | What it runs |
| --- | --- |
| [project-hub-frontend](project-hub-frontend/README.md) | React, TypeScript and Tailwind CSS on Vite |
| [project-hub-backend](project-hub-backend/README.md) | Node.js and Express with Mongoose, MongoDB and JWT authentication |

**The browser demo and API work independently.** The dashboard calls `GET /api/data` to check connectivity. The cards, board and members use sample data. Reloading resets board changes, and projects created through the API do not appear in the UI.

## Run the browser demo

Use **Node.js 24** with npm and Git. The demo works without a database or account.

```sh
git clone https://github.com/abiral-adhikari/ProjectHubFinal.git
cd ProjectHubFinal/project-hub-frontend
npm install
npm run dev
```

Open [localhost:5173](http://localhost:5173) or the URL Vite prints.

1. Select **UI/UX Review Check** on the dashboard. All cards open the same sample **Mobile App** board.
2. Drag a task between **To Dos**, **In Progress** and **Done**. Try checking **Install VS Code** under **Set up development environment**, or expand **Resources**.
3. Select **Members** in the sidebar to see assigned task counts and progress.

The sign-up and login forms log input to the browser console. Use dummy data only. See the [frontend guide](project-hub-frontend/README.md) for routes and development commands.

## Run the API

Use a running MongoDB instance for development. If you have MongoDB installed locally and need to start it, run these commands in a separate terminal and leave it open.

```sh
mkdir -p "$HOME/.projecthub/db"
mongod --dbpath "$HOME/.projecthub/db" --bind_ip 127.0.0.1
```

In a new terminal, start from the repository root. Install the API dependencies and generate a signing secret.

```sh
cd project-hub-backend
npm ci
node -p "require('node:crypto').randomBytes(32).toString('hex')"
```

Create `project-hub-backend/.env` with the following values. Replace the `SECRET` placeholder with the random value printed above. Use your own `DATABASE` URI if MongoDB runs elsewhere. Git ignores this file.

```dotenv
DATABASE=mongodb://127.0.0.1:27017/projecthub
SECRET=replace_with_the_generated_value
PORT=8000
```

Run `npm start` in `project-hub-backend`, or `npm run dev` for automatic restarts. Wait for both `Listening on Port 8000` and `Database connection established`. From another terminal, check the HTTP response.

```sh
curl http://localhost:8000/api/data
```

Expect `{"message":"Hello from Express!"}`. This endpoint works even while MongoDB is connecting. Follow the [API walkthrough](project-hub-backend/README.md) to register a user, create a profile and save a project with a task.

## Troubleshooting

- **Dashboard request fails** — The UI calls `http://localhost:8000/api/data`. The API defaults to port `5000`, so set `PORT=8000` and restart it. If you only want the demo, you can ignore this request failure.
- **Database connection fails** — Check that MongoDB is running, `DATABASE` points to a reachable database and you started the API from `project-hub-backend`.
- **Startup fails with `SlowBuffer`** — Use Node.js 24. The installed JWT dependency chain fails to load on Node.js 26.
