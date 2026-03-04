# A Small Rust Server

A lightweight, multi-threaded HTTP web server built from scratch in Rust.

## Features

- Multi-threaded request handling with a custom thread pool
- Basic HTTP/1.1 support
- Static file serving (HTML)
- 404 error handling
- Graceful worker shutdown

## Getting Started

### Prerequisites

- Rust (edition 2024)

### Running

```bash
cargo run
```

The server starts at `http://127.0.0.1:7878`

### Endpoints

| Route | Description |
|-------|-------------|
| `/` | Serves `index.html` |
| `/sleep` | Simulates slow request (5s delay) |
| Other | Returns `404.html` |

## Project Structure

```
├── src/
│   ├── bin/
│   │   └── main.rs    # Server entry point
│   └── lib.rs         # ThreadPool implementation
├── index.html         # Home page
├── 404.html           # Not found page
└── Cargo.toml
```

## How It Works

The server uses a custom `ThreadPool` to handle concurrent connections:

1. Main thread accepts incoming TCP connections
2. Each connection is dispatched to a worker thread via a channel
3. Workers process requests and send HTTP responses
4. When the server shuts down, workers exit gracefully

## License

MIT
