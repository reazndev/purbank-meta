<img src="https://raw.githubusercontent.com/reazndev/purbank-meta/main/.github/purbank.png" alt="" height="18" align="absmiddle"> **Purbank** was our final school project, built by [Lukas](https://github.com/lhilfiker), [David](https://github.com/seakyy), [Milan](https://github.com/bettercallmilan) and [Florian (Reazn)](https://github.com/reazndev).

Watch the showcase at [purbank.ch/showcase](https://purbank.ch/showcase). If that link is broken, try [purbank.ruu.by](https://purbank.ruu.by).

This repo is archived. We finished school, got a good grade and had a truly fun time, but all good things must come to an end.

<details>
<summary>What is Purbank?</summary>

Purbank is an e-banking app we built as a school project. Customers hold accounts, send payments and exchange currencies in the web app, and approve logins and payments in the mobile app. Admins manage users, accounts and payments and read an audit log.

Purbank was never a real bank. We had no banking license and no real customers, and no transaction ever moved real money.

It's split across four repos:

- [purbank-meta](https://github.com/reazndev/purbank-meta): setup with Docker Compose, Caddy and PostgreSQL
- [purbank-backend](https://github.com/reazndev/purbank-backend): the Spring Boot API
- [purbank-web-frontend](https://github.com/reazndev/purbank-web-frontend): the Angular web app
- [purbank-mobile-app](https://github.com/reazndev/purbank-mobile-app): the React Native app for approvals

</details>

<details>
<summary>Original README</summary>

# Purbank - Getting Started

## Prerequisites

- Docker and Docker Compose installed
- Ports 80, 443

## Quick Start

### 1. Clone or Download the Project Files

Make sure you have the following files in your project directory:
- `docker-compose.yml`
- `Caddyfile`
- `.env.example`

### 2. Configure Environment Variables

Copy the example environment file:

```bash
cp .env.example .env
```

Edit the `.env` file and configure the required variables:

```bash
# Required - Generate a secure random string for JWT
JWT_SECRET_KEY=your-super-secret-key-here

# Required - Your email password for sending verification emails
MAIL_PASSWORD=your-email-password-here
```

### 3. Start the Application

Run the following command:

```bash
docker-compose up -d
```

This will:
- Download all required Docker images
- Start PostgreSQL database
- Start the backend API
- Start the frontend web app
- Configure Caddy as the reverse proxy

### 4. Access the Application

Once all services are running:

- **Frontend**: http://localhost
- **Backend API**: http://localhost/api/v1
- **Swagger Documentation**: http://localhost/swagger-ui/index.html

A default admin user will be created:
Email: admin@purbank.ch
Password: admin123

### 5. Check Service Status

View running containers:

```bash
docker-compose ps
```

View logs:

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f caddy
```

## Stopping the Application

```bash
docker-compose down
```

To also remove volumes (database data):

```bash
docker-compose down -v
```

</details>

If you have any questions, feel free to [contact me](mailto:hi@ruu.by).
