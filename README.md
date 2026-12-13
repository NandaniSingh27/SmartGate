# SmartGate: Distributed API Gateway

A distributed API gateway built with Java and Spring Boot, designed to adjust rate limits based on live backend health.

> **Status:** In progress. Items below are planned until ticked in the roadmap.

## Why SmartGate?

Static rate limits do not react when a backend slows down or starts failing. SmartGate aims to lower limits when services are under stress and raise them as they recover.

## Planned Features

- Request routing by path and host, with a pluggable filter chain
- API key and JWT authentication
- Redis-based distributed rate limiting
- Adaptive throttling based on latency, error rate and CPU
- Circuit breaker and retries with backoff and jitter
- Load balancing and service discovery
- Response caching with per-route TTL
- Structured logs, correlation IDs and Prometheus metrics
- Traffic anomaly detection
- Real-time monitoring dashboard

## Architecture

```
Client
  |
  v
Load Balancer
  |
  v
SmartGate nodes (auth -> rate limit -> cache -> circuit breaker -> routing)
  |                     |
  v                     v
Backend services      Redis (shared state), PostgreSQL (config, analytics)
```

The dashboard receives live data from the gateway over WebSockets or SSE.

## Tech Stack

| Area | Technology |
|---|---|
| Gateway | Java, Spring Boot |
| Rate limiting and cache | Redis |
| Configuration and analytics | PostgreSQL |
| Event pipeline | Kafka or Redis Streams |
| Resilience | Resilience4j |
| Dashboard | Next.js, TypeScript |
| Deployment | Docker, Docker Compose |
