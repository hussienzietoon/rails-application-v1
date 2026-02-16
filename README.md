# Fullstack App with React Frontend, Ruby Backend & Nginx

This is a simple Dockerized fullstack application that includes:

- ⚛️ React frontend (served via Nginx)
- 💎 Ruby (WEBrick) backend
- 🌐 Nginx reverse proxy for routing frontend and API requests

---

## 📁 Project Structure

```
.
├── frontend/         # React app with Dockerfile + nginx.conf
│   ├── public/
│   ├── src/
│   ├── Dockerfile
│   └── nginx.conf
├── backend/          # Ruby app
│   ├── app.rb
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## 🚀 How to Run

Make sure you have Docker & Docker Compose installed.

Then run:

```bash
docker-compose up --build
```

- The frontend will be available at: `http://localhost:3000`
- The health check API: `http://localhost/health:3000`

---

## 🧐 How It Works

### Frontend

- React app is built using:

  ```bash
  npm run build
  ```

- Build output is copied into the Nginx container at `/usr/share/nginx/html`.

- Nginx serves the React app and handles SPA routing (`/about`, `/dashboard`, etc.).

- In `.env` file of React, we set:

  ```env
  REACT_APP_API_URL=/health
  ```

  So React sends requests to `/health`, which Nginx proxies to backend.

### Backend

- A simple Ruby WEBrick server runs on port `8081` and responds to `/health` with something like:

  ```json
  { "msg": "healthy" }
  ```

### Nginx

Inside `nginx.conf`:

```nginx
server {
  listen 80;

  server_name localhost;

  location / {
    root /usr/share/nginx/html;
    index index.html;
    try_files $uri $uri/ /index.html;
  }

  location /health {
    proxy_pass http://backend:8081;

    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
  }
}
```

- Serves frontend
- Proxies `/health` requests to backend container named `backend` on port `8081`.

---

## 📝 Notes

- Make sure the service name in `docker-compose.yml` matches the proxy hostname in Nginx (`backend`).
- For production, you might want to add SSL (Let's Encrypt) and configure CORS on the backend.

---

## 🧹 To Stop

```bash
docker-compose down
```

---

## 👨‍💻 Author

Hussien Mohamed – DevOps Engineer & Software Engineering Student @ AAST
