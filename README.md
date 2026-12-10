# Speech-to-Text Administration and Statistics API

**Backend engineering | Java | Spring Boot | Concurrent systems**

An undergraduate Cloud and Concurrent Programming project exploring how a speech-to-text web application can handle concurrent requests, track shared usage statistics and manage its server lifecycle reliably. This showcase focuses on the original Assignment 1 implementation, which later formed the foundation of my AI-powered concurrent video player project.

## Key results

| Verification | Documented result |
|---|---:|
| Concurrent HTTP transcription requests completed | 250/250 (HTTP 200) |
| Peak simultaneously blocked requests | 220 |
| Concurrent statistics workers | 100 |
| Shared-counter updates | 100,000 |
| TITAN functional verification | 11/11 checks |

The concurrent HTTP stress test used a deliberately blocking test transcription service, not live OpenAI requests. The separate TITAN functional checks used the real transcription service. These are historical Assignment 1 results recorded in the project documentation, not new benchmark runs.

## Application architecture

```mermaid
flowchart TD
    A[Browser microphone recorder] -->|Multipart audio upload| B[Transcription controller]
    B --> C[Transcription service interface]
    C --> D[OpenAI transcription service]
    C --> E[Local test stub]
    D -->|Transcription| B
    E -->|Test transcription| B
    B -->|JSON response| A
    D --> F[Statistics service]
    G[Global statistics controller] --> F
    H[Administration controller] --> I[Server lifecycle service]
```

The controller/service/model separation allows the application to swap the real transcription service for a deterministic local stub during development and testing.

## REST API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/transcribe` | Accept recorded audio and return transcription |
| GET | `/api/v1/global/stats` | Report cumulative input and output token usage |
| GET | `/api/v1/admin/uptime` | Return server start time and elapsed uptime |
| POST | `/api/v1/admin/shutdown` | Request graceful shutdown; reject repeated requests while shutdown is in progress |

## Engineering decisions

- **Java virtual threads:** support a large number of simultaneous blocking operations without requiring a dedicated platform thread for every request.
- **Thread-safe statistics:** `AtomicLong` counters prevent lost token increments when many requests update shared state concurrently.
- **Graceful shutdown:** an `AtomicBoolean` guards the transition so only one caller can initiate shutdown; Spring Boot allows active requests time to finish.
- **Testability:** a transcription interface separates the external API from the local test stub, enabling repeatable regression tests without cloud usage.
- **Error handling:** structured HTTP error responses and logging support diagnosis of failed requests.
- **Credential management:** the API key is supplied through an environment variable rather than being embedded in the browser or application source.

## Validation

The HTTP concurrency test launched 250 requests and documented a peak of 220 simultaneously blocked requests. All completed successfully. A separate race-condition test used 100 workers, each making 1,000 updates to shared counters. The resulting totals matched the expected 100,000 input tokens and 200,000 output tokens.

The original TITAN functional verification covered browser recording, transcription, usage statistics, uptime and graceful shutdown. Automated regression tests also exercised the local transcription profile and REST endpoints.

## Technologies

Java 21+ · Spring Boot · Spring Web · Maven · JUnit · Java virtual threads · Atomic variables · REST APIs · HTML/CSS/JavaScript · MediaRecorder API · OpenAI Speech-to-Text API

## Scope and limitations

This is an academic prototype, not a production deployment. Usage statistics are process-local; the two atomic counters protect individual increments, not a transactional snapshot of both totals. The stress-test results do not establish production throughput or live transcription capacity. Production authentication, deployment security and operational requirements are outside the scope of this showcase.

## Development and AI assistance

This project was completed as university coursework with substantial assistance from ChatGPT (OpenAI), including architecture, implementation, debugging, automated tests and documentation. The development process involved incremental local testing, endpoint verification, concurrency experiments and review of results. Original coursework and attribution remain preserved privately.

This repository is a documentation-only portfolio showcase. Full coursework source, test harness and private configuration are not included while publication permissions are being clarified. No API credentials or personal data are included.
