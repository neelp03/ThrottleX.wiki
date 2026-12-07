# ThrottleX Wiki

> **NOTE:** The documentation of ThrottleX is now in the repository, in the [`docs`](https://github.com/neelp03/ThrottleX/blob/main/docs) directory. This wiki is not updated. Use the links on this page.

ThrottleX is a rate-limiting library for Go. It has five rate-limiting algorithms and a concurrency limiter, with an in-memory store or a Redis store. It also has middleware for HTTP and gRPC servers.

## Documentation

| Guide | Contents |
|---|---|
| [README](https://github.com/neelp03/ThrottleX/blob/main/README.md) | Overview, installation and a quick start. |
| [Getting Started](https://github.com/neelp03/ThrottleX/blob/main/docs/getting-started.md) | Install ThrottleX and make your first limiter. |
| [Rate-Limiting Algorithms](https://github.com/neelp03/ThrottleX/blob/main/docs/algorithms.md) | How each limiter works and when to use it. |
| [Middleware](https://github.com/neelp03/ThrottleX/blob/main/docs/middleware.md) | HTTP middleware, web frameworks and gRPC interceptors. |
| [Operations](https://github.com/neelp03/ThrottleX/blob/main/docs/operations.md) | Fail open, the deny cache and metrics. |
| [Examples](https://github.com/neelp03/ThrottleX/blob/main/docs/examples.md) | Full programs. |
| [Benchmarks](https://github.com/neelp03/ThrottleX/blob/main/docs/benchmarks.md) | A comparison with other libraries. |
| [Architecture](https://github.com/neelp03/ThrottleX/blob/main/docs/architecture.md) | How the stores keep the limits correct. |
| [Migrate to v2](https://github.com/neelp03/ThrottleX/blob/main/docs/migrating-to-v2.md) | Change your code from v1 to v2. |
| [API Reference](https://pkg.go.dev/github.com/neelp03/throttlex/v2) | The documentation of each type and function. |
