# Pizza Palace

Full-stack MERN online pizza ordering platform based on the supplied SRS.

## Live demo

The Vercel build runs as a complete browser demo using local storage. Register any customer account or use `admin@pizzapalace.com` with any six-character password to view the admin dashboard.

## Local setup

```bash
npm run install:all
copy server\.env.example server\.env
npm run server
npm run dev
```

Set `MONGO_URI`, `JWT_SECRET`, and `CLIENT_URL` in `server/.env`. For production, deploy the included `render.yaml` Blueprint to Render and set `MONGO_URI` to a MongoDB Atlas connection URI.
