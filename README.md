# Vitalis: Elderly Wellness Agentic AI Solution

Vitalis is a comprehensive healthcare management platform for seniors, combining intelligent automation, voice interaction, and emergency response capabilities. It features a Next.js frontend, Express.js backend, and PostgreSQL database, with agentic workflows powered by n8n.

## Features

- AI-powered health monitoring and personalized care
- Medication management and adherence tracking
- Appointment scheduling and auto-booking
- Emergency response coordination
- Integration with healthcare providers and pharmacies
- Secure, HIPAA-compliant data handling

## Project Structure

```
apps/
  client/   # Next.js frontend
  server/   # Express.js backend
```

## Getting Started

### Prerequisites

- Node.js 18+
- pnpm (recommended)
- Docker (for containerized development/production)

### Local Development

1. **Install dependencies:**
   ```sh
   pnpm install
   ```

2. **Start the development server:**
   ```sh
   pnpm dev:client
   pnpm dev:server
   ```
   Or use Docker Compose:
   ```sh
   docker compose --profile dev up
   ```

3. **Access the app:**
   - Frontend: [http://localhost:3000](http://localhost:3000)
   - Backend: [http://localhost:4000](http://localhost:4000) (default ports, check `.env` files)

### Production Deployment

- Build and run containers:
  ```sh
  docker compose --profile prod up --build --detach
  ```

- See [apps/client/README.md](apps/client/README.md) for Vercel deployment instructions.

## Environment Variables

- Configure `.env.dev` and `.env.prod` files in `apps/client` and `apps/server` for local and production environments.

## Testing

- Run backend tests:
  ```sh
  pnpm test:server
  ```

## Documentation

- See [GEMINI.md](GEMINI.md) for architecture, agent workflows, and technical details.