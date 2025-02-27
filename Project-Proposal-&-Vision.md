# Project Proposal & Vision

## Overview

This page outlines the initial proposal for **Proxy Chain Router**, detailing the gaps it fills in the Node.js/TypeScript ecosystem and the goals it aims to achieve.

## 1. Introduction

Modern web scraping and data-collection pipelines frequently rely on **multiple proxies**, complex **routing rules**, and the need to **anonymize** traffic. Existing Node libraries like [proxy-chain](https://github.com/apify/proxy-chain) and puppeteer-extra plugin [plugin-proxy-router](https://github.com/berstend/puppeteer-extra/tree/master/packages/plugin-proxy-router) solve some of these challenges—but the former provides only minimal building blocks, while the latter is tightly coupled to Puppeteer.

**`proxy-chain-router`** would fill this gap by offering a **framework-agnostic, advanced routing layer** on top of `proxy-chain`. On top of that, **packaging `proxy-chain-router` as a Docker image** makes it easy to integrate into microservices, orchestrators (Docker Compose, Kubernetes), and large-scale scraping platforms.

---

## 2. Why Build `proxy-chain-router`?

1. **Advanced Routing Out of the Box**  
   - Domain-based, region-based, or dynamic routing logic.  
   - Built-in **load balancing**, **proxy rotation**, **concurrency limits**, and **failover** mechanisms.

2. **Framework-Agnostic**  
   - No Puppeteer or Chrome-only assumptions. It works with any HTTP or headless browser client (Node’s HTTP, Axios, Got, Playwright, Selenium, etc.).  
   - A single routing policy can be shared across multiple scraping tools.

3. **Easy Configuration & Observability**  
   - A higher-level API for defining rules and concurrency constraints in one place.  
   - Hooks/events for logging, debugging, and measuring usage across proxies.

4. **Production-Ready & Scalable**  
   - Provide official Docker images for quick deployment and horizontal scaling.  
   - TypeScript + robust test coverage ensures maintainability and reliability.

---

## 3. Proposed Library Features

### A) Declarative Routing Configuration

- **Static routes array**  
  ```ts
  const config = {
    routes: [
      {
        match: { domain: /google\.com$/ },
        upstream: 'http://user:pass@us-proxy.example.com:8000',
      },
      {
        match: { domain: /\.co\.uk$/ },
        upstream: 'http://user:pass@uk-proxy.example.com:8000',
      },
      {
        // fallback rule
        upstream: 'http://user:pass@global-proxy.example.com:8000',
      },
    ],
    concurrencyLimit: 10
  };
  ```
- **Dynamic routing function**  
  ```ts
  const router = createProxyRouter({
    routingFunction: async (requestInfo) => {
      const { domain } = requestInfo;
      // Custom logic, e.g. checking geolocation or load
      return 'http://user:pass@another-proxy.example.com:8000';
    }
  });
  ```

### B) Concurrency & Failover

- **Per-upstream concurrency**: Limit how many requests can go to each upstream proxy simultaneously.  
- **Automatic failover**: If a proxy is unresponsive or fails repeatedly, mark it “down” and either switch to an alternate proxy or queue requests.

### C) Observability & Events

- **Events**: `onRequestStart`, `onRequestEnd`, `onRequestError`, `onProxyDown`, etc.  
- **Metrics**: Optional statistics on request count, response time, error rates per upstream.

### D) Reusable for Any HTTP Client

- Simply point your HTTP or browser traffic at `proxy-chain-router`’s local port. The library does the rest of the mapping to upstream proxies.

---

## 4. Containerized Deployment (Docker)

### A) Motivation for Docker

1. **Environment Consistency**: Scraper teams can run `proxy-chain-router` as a drop-in service without installing Node.js or dependencies on their host systems.  
2. **Service-Oriented Architecture**: In a microservices setup, each scraper can communicate with `proxy-chain-router` via Docker networking.  
3. **Scalability**: Spin up multiple replicas of the routing service behind a load balancer to handle high volumes of requests.

### B) Example Dockerfile

```dockerfile
# Use a lightweight Node base
FROM node:18-alpine

WORKDIR /usr/src/app

# Copy package files
COPY package*.json ./
RUN npm install

# Copy source
COPY . .

# Build TypeScript if needed
RUN npm run build

EXPOSE 8080

CMD [ "node", "dist/main.js" ]
```

In `main.js`, you’d parse a config file or environment variables, create the router, and **listen on port `8080`**. For instance:

```js
import { createProxyRouter } from 'proxy-chain-router';

async function startServer() {
  const config = getConfigFromEnvOrFile(); // parse environment or JSON file
  const router = createProxyRouter(config);
  await router.start({ port: 8080 });
}

startServer();
```

### C) Configuration via Environment Variables or Files

- **Environment-based**:  
  ```yaml
  services:
    proxy-router:
      image: proxy-chain-router:latest
      ports:
        - "8080:8080"
      environment:
        ROUTING_CONFIG: >
          {
            "routes": [
              {
                "match": { "domain": "google.com" },
                "upstream": "http://user:pass@us-proxy:8000"
              }
            ],
            "concurrencyLimit": 10
          }
  ```
- **File-based**: Mount a `config.json` and have the container read it on startup.

### D) Usage with Other Containers

```yaml
version: '3.8'
services:
  proxy-router:
    image: proxy-chain-router:latest
    ports:
      - "8080:8080"
    environment:
      ROUTING_CONFIG_FILE: "/usr/src/app/config.json"
    volumes:
      - ./config.json:/usr/src/app/config.json

  puppeteer-scraper:
    image: puppeteer-scraper:latest
    depends_on:
      - proxy-router
    environment:
      PROXY_URL: http://proxy-router:8080
```

Scrapers reference the `proxy-router` container’s address (e.g. `http://proxy-router:8080`) as their proxy URL.

---

## 5. Value Proposition

1. **One-Stop Advanced Proxy Router**  
   - Developers avoid reinventing concurrency limits, routing logic, or ephemeral proxy setups.  
   - Unified solution for Puppeteer, Playwright, raw HTTP—any environment that can use a proxy.

2. **Streamlined Container Integration**  
   - Drop-in Docker image makes it trivial to embed the router in existing microservice architectures.  
   - Consistent deployments: same image across dev, staging, and production.

3. **Customization & Extensibility**  
   - TypeScript-based code for strong typing and maintainability.  
   - Configurable events and logging for enterprise usage.  
   - Potential to add a CLI or UI for real-time monitoring.

4. **Reduced Setup & Maintenance**  
   - No need to set up or configure multiple ephemeral proxies manually.  
   - Automatic failover and load balancing out of the box.

---

## 6. Implementation Roadmap

1. **MVP**  
   - Basic domain-based routing + concurrency limit.  
   - Docker image with environment-based config.

2. **Phase 2**  
   - Per-upstream concurrency, circuit breakers, fallback strategies.  
   - Detailed logging & metrics + integration with logging frameworks.

3. **Phase 3**  
   - CLI / UI to manage config on the fly.  
   - Kubernetes Helm chart or operator for easy scaling.  
   - Support advanced plugin mechanisms (e.g., geolocation checks, dynamic proxy selection logic).

---

## 7. Conclusion

Building a **`proxy-chain-router`** library (and corresponding Docker image) solves a *real, unfilled need* in the Node.js ecosystem: an advanced, **framework-agnostic** proxy router with ephemeral anonymization, domain-based routing, concurrency/failover, and strong TypeScript support.

By **offering a Docker-based deployment**, developers can seamlessly integrate this service into broader microservices or orchestration environments. This combination drastically **lowers the barrier** to implementing robust, scalable, multi-proxy scraping solutions—freeing developers to focus on extracting value from web data rather than reinventing proxy orchestration.
