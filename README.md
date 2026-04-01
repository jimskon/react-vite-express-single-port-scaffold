# React + Vite + Express Full-Stack Scaffold

This is a simple starter project for students.

It has:
- a React frontend in `client/`
- a Node.js + Express backend in `server/`
- two sample API routes:
  - `GET /api/hello`
  - `GET /api/status`

## Project structure

```text
/client   React app built with Vite
/server   Express server and API
```

## Basic idea

During development:
- you can run the React frontend with Vite
- you can run the Express backend separately
- Vite proxies `/api` requests to the backend

For deployment / production:
- build the React frontend once
- run only the Express server
- the Express server serves both the frontend and the API from one port

That means students only need to keep **one server process** running in production.

## 1. Install dependencies

Open two terminal windows.

### Install client dependencies

```bash
cd client
npm install
```

### Install server dependencies

```bash
cd server
npm install
```

## 2. Set the server port

Copy the example environment file.

```bash
cd server
cp .env.example .env
```

Edit `.env` and set the port.

Example:
- if the last two digits of the student ID are `01`
- then use port `4101`

Example `.env`:

```env
PORT=4101
```

## 3. Run locally in development

In one terminal, start the backend:

```bash
cd server
npm run dev
```

In another terminal, start the frontend:

```bash
cd client
npm run dev
```

Then open the Vite URL shown in the terminal, usually:

```text
http://localhost:5173
```

The frontend will call `/api/hello` and `/api/status`, and Vite will proxy those requests to the backend.

## 4. Build for production

Build the frontend:

```bash
cd client
npm run build
```

This creates the production frontend in:

```text
client/dist
```

## 5. Run in production

After the frontend is built, run **only the Express server**:

```bash
cd server
npm start
```

The Express server will:
- serve the API routes
- serve the built React frontend from `client/dist`

So in production, you do **not** run Vite.
You only run the Node/Express server.

## 6. Run on a remote Ubuntu server at 10.192.145.179

### Copy the project to the server

You might use `scp`, `git clone`, or upload the zip file.

Example with `scp` from your local machine:

```bash
scp -r react-vite-express-single-port-scaffold yourusername@10.192.145.179:~
```

### Log into the server

```bash
ssh yourusername@10.192.145.179
```

### Install Node.js if needed

On Ubuntu, one common approach is:

```bash
sudo apt update
sudo apt install -y nodejs npm
```

### Install dependencies

```bash
cd ~/react-vite-express-single-port-scaffold/client
npm install

cd ../server
npm install
```

### Create the server environment file

```bash
cd ~/react-vite-express-single-port-scaffold/server
cp .env.example .env
nano .env
```

Set a port such as:

```env
PORT=4101
```

### Build the frontend

```bash
cd ~/react-vite-express-single-port-scaffold/client
npm run build
```

### Run the server

```bash
cd ~/react-vite-express-single-port-scaffold/server
npm start
```

Then visit:

```text
http://10.192.145.179:4101
```

Replace `4101` with the correct student port.

## Summary

- `client/` contains the React code
- `server/` contains the Express code
- in development, frontend and backend can run separately
- in production, build the frontend first, then run only the backend server
