# Unclouded

Starter template for deploying a **React (Gatsby) + Express** full-stack application to **Azure Government (Azure Gov)**. Companion repository for the guide *"How to deploy a React app with Express on Azure(Gov)"*.

## Project Structure

```text
unclouded/
├── server/
│   └── index.js      # Express API & static asset server
├── src/              # Gatsby / React frontend
├── gatsby-config.js  # Gatsby configuration
└── package.json      # Scripts & dependencies
```

## Quick Start

### 1. Install Dependencies

```bash
git clone https://github.com/ba5eem/unclouded.git
cd unclouded
yarn install
```

### 2. Development Mode

```bash
yarn start
```

### 3. Production Build & Serve via Express

```bash
cp .env.example .env   # Configure environment variables (if present)
yarn build
yarn start-api
```

Open `http://localhost:8080` in your browser.
