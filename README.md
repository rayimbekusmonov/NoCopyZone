# NoCopyZone — Academic Integrity Monitoring Platform

Monorepo containing both **back-end** (Spring Boot) and **front-end** (React + TypeScript) for the NoCopyZone platform.

## Project Structure

```
NoCopyZone/
├── back-end/          # Spring Boot 3.3, Java 21, PostgreSQL, Redis, RabbitMQ
│   ├── src/
│   ├── pom.xml
│   ├── Dockerfile
│   └── docker-compose.yml
└── front-end/         # React 19, TypeScript, TailwindCSS, Vercel
    ├── src/
    ├── package.json
    └── vercel.json
```

## Getting Started

### Back-end

```bash
cd back-end
docker-compose up -d          # PostgreSQL, Redis, RabbitMQ
./mvnw spring-boot:run
```

> Default port: **8080**

### Front-end

```bash
cd front-end
npm install
npm start
```

> Default port: **3000**

## Deployment

- **Back-end**: Docker → Render (see `back-end/Dockerfile`)
- **Front-end**: Vercel (see `front-end/vercel.json`)
