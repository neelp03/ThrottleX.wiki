A detailed overview of the architecture, flow, and components of ThrottleX. Below are the key diagrams that show the system's design, interactions, and technologies used.

> fyi I made diagrams using mermaid.js. check it out, its pretty cool.

## 1. System Architecture

The overall architecture of ThrottleX, which shows how it interacts with clients, Redis, PostgreSQL, and monitoring tools like Prometheus and Grafana.

```mermaid
graph TD;
    Client -->|Sends API Request| ThrottleX
    ThrottleX -->|Check Rate Limit| Redis[(Redis Database)]
    ThrottleX -->|Authenticate API Key| Postgres[(PostgreSQL Database)]
    ThrottleX -->|Forward Valid Request| Backend[(Backend API)]
    ThrottleX -->|Log Request| Prometheus[(Prometheus Monitoring)]
    Prometheus -->|Visualize Metrics| Grafana[(Grafana Dashboard)]
```

**Description**:  
This diagram shows the flow of a client request through the ThrottleX system. The request is rate-limited by Redis, authenticated using PostgreSQL, and then passed to the backend service. Prometheus logs all relevant performance metrics, which can be visualized via Grafana.

---

## 2. Request Flow

The step-by-step flow of a single API request as it passes through ThrottleX, showing how rate limits are checked and how API key validation works.

```mermaid
sequenceDiagram
    participant C as Client
    participant T as ThrottleX
    participant R as Redis
    participant P as Postgres
    participant B as Backend API

    C->>T: API Request
    T->>R: Check Rate Limit
    alt Limit Exceeded
        R-->>T: Rate Limit Exceeded
        T-->>C: 429 Too Many Requests
    else Within Limit
        R-->>T: Request Allowed
        T->>P: Authenticate API Key
        alt Auth Failed
            P-->>T: Invalid API Key
            T-->>C: 401 Unauthorized
        else Auth Successful
            P-->>T: API Key Valid
            T->>B: Forward Request to Backend
            B-->>T: Response
            T-->>C: Forward Response
        end
    end
```

**Description**:  
This flow diagram details the interactions for each request. First, ThrottleX checks if the request exceeds rate limits using Redis. If the request is allowed, ThrottleX authenticates the API key with PostgreSQL. Upon successful authentication, the request is forwarded to the backend API, and the response is sent back to the client.

---

## 3. Data Storage and Rate Limiting Policy

This diagram illustrates how Redis and PostgreSQL are used to store rate limits and API keys, and the relationship between them.

```mermaid
erDiagram
    Redis {
        string key PK
        int request_count
        timestamp expiration_time
    }
    
    Postgres {
        string api_key PK
        string user_id
        string rate_limit_policy
        string scopes
    }
    
    Postgres ||--|| Redis : Manages
```

**Description**:  
- **Redis**: Stores rate-limiting data, such as the current request count and expiration time for each API key.
- **PostgreSQL**: Manages user API keys, rate limit policies, and user authentication scopes. PostgreSQL manages the assignment of rate limits which are enforced by Redis.

---

## 4. Component Interaction

This diagram highlights the interaction between ThrottleX and the various system components, providing a high-level view of the data and request flow.

```mermaid
flowchart LR
    Client --> ThrottleX
    ThrottleX --> Redis
    ThrottleX --> Postgres
    ThrottleX --> Prometheus
    ThrottleX --> Backend
    Prometheus --> Grafana
```

**Description**:  
This component interaction diagram shows how the different components of the ThrottleX system interact:
- **Client** sends requests to **ThrottleX**.
- **ThrottleX** queries **Redis** for rate-limiting data, **Postgres** for authentication, and **Prometheus** for logging and monitoring.
- **Backend** API handles the business logic, and **Grafana** visualizes the monitoring data.

---

## 5. Rate Limiting Algorithm Design (Planned)

This section will be updated with detailed designs for the rate-limiting algorithms, including the **fixed window**, **sliding window**, and **token bucket** implementations.

---

### Future Updates:
- Detailed designs for rate-limiting policies and caching mechanisms.
- Performance metrics monitoring setup and integration with Prometheus/Grafana.
- gRPC and WebSocket support diagrams (future extensions).

---

### Final Notes:
These diagrams and descriptions provide an overview of ThrottleX’s system architecture. Project is still in design stages and very very early development. As the project evolves, this documentation will be updated to reflect new features and enhancements.
