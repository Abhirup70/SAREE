# Saree Marketplace Deployment Guide

This guide will help you deploy the Saree Marketplace website to a production environment.

## Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher)
- A web server (Apache, Nginx, etc.) or cloud platform (Heroku, AWS, etc.)

## Deployment Steps

### 1. Clone the Repository

```bash
git clone https://github.com/Abhirup70/SAREE.git
cd SAREE
```

### 2. Install Dependencies

#### Backend (Server)
```bash
cd server
npm install
```

#### Frontend (Client)
```bash
cd client
npm install
```

### 3. Build the Frontend

```bash
cd client
npm run build
```

This will create a `dist` folder with the production-ready frontend files.

### 4. Configure Environment Variables

Create a `.env` file in the `server` directory with the following content:

```env
PORT=5000
NODE_ENV=production
```

### 5. Deploy the Application

#### Option 1: Using a Cloud Platform (Heroku, AWS, etc.)

1. Create an account on your preferred cloud platform.
2. Follow the platform's instructions for deploying a Node.js application.
3. Make sure to set the environment variables as specified in step 4.

#### Option 2: Using a Traditional Web Server (Apache, Nginx, etc.)

1. Copy the `server` directory to your web server.
2. Copy the contents of the `client/dist` directory to your web server's public directory.
3. Configure your web server to serve the frontend files and proxy API requests to the Node.js server.

### 6. Start the Server

```bash
cd server
npm start
```

### 7. Access the Application

Open your web browser and navigate to `http://your-domain.com` to access the application.

## Troubleshooting

- If the frontend is not loading, make sure the API endpoints are correctly configured in the frontend code.
- If the backend is not responding, check the server logs for any errors.
- Make sure all dependencies are installed correctly.

## Additional Notes

- For production use, consider using a process manager like PM2 to keep the server running.
- Set up SSL/TLS certificates for secure HTTPS connections.
- Configure a reverse proxy (like Nginx) to serve the frontend and proxy API requests.
- Set up a database for persistent storage of products, sellers, and orders.