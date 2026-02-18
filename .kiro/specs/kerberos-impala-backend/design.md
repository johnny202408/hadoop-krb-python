# Design Document: kerberos-impala-backend

## Overview

The kerberos-impala-backend is a Python FastAPI service that authenticates with a Kerberos KDC using a keytab file, maintains a pool of GSSAPI-authenticated connections to an Impala cluster via impyla, and exposes a REST API for SQL query execution. A Docker Compose environment provides a local KDC (MIT Kerberos), a HiveServer2-compatible mock (Apache Hive standalone), and the backend service for end-to-end local development.

---

## Architecture

```mermaid
graph TD
    Client -->|HTTP POST /query| API[FastAPI Backend]
    API --> QE[Query Executor]
    QE --> CP[Connection Pool]
    CP -->|GSSAPI / impyla| Impala[Impala / HiveServer2]
    API --> KM[Kerberos Manager]
    KM -->|kinit / GSSAPI| KDC[MIT KDC]
    KM -->|TGT renewal| KDC
    Config[Config / .env] --> API
    Config --> KM
    Config --> CP

    subgraph Docker Compose
        KDC
        Impala
        API
    end
```

**Request flow:**
1. Client sends `POST /query` with a SQL string.
2. FastAPI validates the request body.
3. Query Executor acquires a connection from the Connection Pool.
4. If no valid TGT exists, Kerberos Manager renews it before the connection is used.
5. impyla executes the query over the GSSAPI-authenticated HiveServer2 connection.
6. Results are serialized to JSON and returned to the client.

---

## Components and Interfaces

### 1. Config (`app/config.py`)

Loads all configuration from environment variables using Pydantic `BaseSettings`.

```python
class Settings(BaseSettings):
    # Kerberos
    krb5_realm: str
    krb5_kdc: str
    krb5_principal: str
    krb5_keytab_path: str
    krb5_auth_mode: str = "keytab"          # "keytab" | "kinit"
    krb5_renewal_threshold_seconds: int = 300
    krb5_max_retry: int = 3

    # Impala
    impala_host: str
    impala_port: int = 21050
    impala_database: str = "default"
    impala_use_tls: bool = False
    impala_ca_cert: Optional[str] = None
    impala_pool_min: int = 2
    impala_pool_max: int = 10
    impala_query_timeout: int = 60          # seconds

    class Config:
        env_file = ".env"
```

### 2. Kerberos Manager (`app/kerberos_manager.py`)

Responsible for obtaining and renewing the Kerberos TGT.

```python
class KerberosManager:
    def __init__(self, settings: Settings): ...
    def authenticate(self) -> None:
        """Run kinit with keytab or verify existing TGT."""
    def is_tgt_valid(self) -> bool:
        """Check if TGT exists and is not within renewal threshold."""
    def renew_if_needed(self) -> None:
        """Renew TGT if expiry is within threshold."""
    def start_renewal_loop(self) -> None:
        """Start background asyncio task that calls renew_if_needed periodically."""
```

Authentication modes:
- **keytab**: calls `subprocess.run(["kinit", "-kt", keytab_path, principal])` or uses `gssapi` library directly
- **kinit**: assumes a TGT already exists in the credential cache; only monitors expiry

### 3. Connection Pool (`app/connection_pool.py`)

Wraps impyla connections in a thread-safe pool using `queue.Queue`.

```python
class ImpalaConnectionPool:
    def __init__(self, settings: Settings, krb_manager: KerberosManager): ...
    def acquire(self) -> Connection:
        """Get a connection from the pool, blocking up to timeout."""
    def release(self, conn: Connection) -> None:
        """Return a connection to the pool."""
    def _create_connection(self) -> Connection:
        """Create a new impyla connection with GSSAPI auth."""
    def _validate_connection(self, conn: Connection) -> bool:
        """Ping the connection to check liveness."""
    @contextmanager
    def connection(self) -> Generator[Connection, None, None]:
        """Context manager: acquire → yield → release."""
```

impyla connection parameters:
```python
connect(
    host=settings.impala_host,
    port=settings.impala_port,
    database=settings.impala_database,
    auth_mechanism="GSSAPI",
    kerberos_service_name="impala",
    use_ssl=settings.impala_use_tls,
    ca_cert=settings.impala_ca_cert,
)
```

### 4. Query Executor (`app/query_executor.py`)

Executes SQL against Impala and returns structured results.

```python
class QueryExecutor:
    def __init__(self, pool: ImpalaConnectionPool): ...
    def execute(self, sql: str, timeout: int) -> QueryResult: ...
    def list_databases(self) -> list[str]: ...
    def list_tables(self, database: str) -> list[str]: ...
```

```python
@dataclass
class QueryResult:
    columns: list[ColumnMeta]
    rows: list[dict]
    row_count: int

@dataclass
class ColumnMeta:
    name: str
    type: str
```

### 5. API Layer (`app/api.py`)

FastAPI application with four endpoints.

```python
POST /query
  Body: { "sql": "SELECT ..." }
  Response 200: { "columns": [...], "rows": [...], "row_count": N }
  Response 400: { "detail": "<impala error>" }
  Response 408: { "detail": "Query timed out" }
  Response 422: { "detail": "sql field is required" }
  Response 503: { "detail": "No connections available" }

GET /health
  Response 200: { "status": "ok", "kerberos": "ok"|"error", "impala": "ok"|"error" }

GET /databases
  Response 200: { "databases": ["default", "analytics", ...] }

GET /databases/{database}/tables
  Response 200: { "tables": ["orders", "users", ...] }
```

### 6. Application Entry Point (`app/main.py`)

```python
# Startup: validate config, authenticate Kerberos, warm connection pool, start renewal loop
# Shutdown: drain connection pool
```

---

## Data Models

### Request

```python
class QueryRequest(BaseModel):
    sql: str = Field(..., min_length=1)
```

### Response

```python
class ColumnMeta(BaseModel):
    name: str
    type: str

class QueryResponse(BaseModel):
    columns: list[ColumnMeta]
    rows: list[dict]
    row_count: int

class HealthResponse(BaseModel):
    status: str          # "ok" | "degraded" | "error"
    kerberos: str        # "ok" | "error"
    impala: str          # "ok" | "error"

class DatabasesResponse(BaseModel):
    databases: list[str]

class TablesResponse(BaseModel):
    tables: list[str]
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Property 1: Query result column consistency
*For any* valid SQL query that returns rows, every row in the result must contain exactly the keys listed in the `columns` metadata — no more, no fewer.
**Validates: Requirements 3.1, 3.5**

Property 2: Empty query rejection
*For any* string composed entirely of whitespace or the empty string, submitting it to the query endpoint must be rejected with a 422 error and the task list must be unchanged.
**Validates: Requirements 3.6, 4.3**

Property 3: Config validation completeness
*For any* configuration object missing one or more required fields (`KRB5_REALM`, `KRB5_KDC`, `KRB5_PRINCIPAL`, `KRB5_KEYTAB_PATH`, `IMPALA_HOST`), the startup validation must raise a descriptive error identifying the missing field.
**Validates: Requirements 5.3, 5.4, 5.6**

Property 4: Query response serialization round trip
*For any* `QueryResult` object produced by the executor, serializing it to JSON and deserializing it back must produce an equivalent object with identical column metadata and row data.
**Validates: Requirements 3.1, 3.5**

Property 5: Health endpoint reflects component state
*For any* combination of Kerberos and Impala connectivity states, the `/health` response `status` field must be `"ok"` if and only if both `kerberos` and `impala` fields are `"ok"`.
**Validates: Requirements 4.2**

Property 6: Connection pool bounds
*For any* pool configuration with `min <= max`, the number of active connections in the pool must never exceed `max` and must be at least `min` after warmup.
**Validates: Requirements 2.2**

Property 7: Whitespace-only SQL rejection
*For any* SQL string that is non-empty but consists entirely of whitespace characters, the Backend must reject it with a 422 error without forwarding it to Impala.
**Validates: Requirements 3.6**

Note: Properties 2 and 7 are complementary — Property 2 covers the empty string case and Property 7 covers the whitespace-only case. Together they fully cover the "invalid SQL" input space.

---

## Error Handling

| Scenario | HTTP Status | Behavior |
|---|---|---|
| Missing `sql` field | 422 | FastAPI validation error |
| Empty / whitespace SQL | 422 | Rejected before Impala |
| Impala query error | 400 | Impala error message forwarded |
| Query timeout | 408 | Query cancelled, timeout message |
| No pool connections available | 503 | Queue timeout exceeded |
| Kerberos auth failure | 500 | Logged, retry up to `krb5_max_retry` |
| Missing required config | — | Process exits with code 1 at startup |
| Impala unreachable at startup | — | Retry `krb5_max_retry` times, then exit |

---

## Testing Strategy

### Dual Testing Approach

Both unit tests and property-based tests are used — they are complementary.

- **Unit tests** cover specific examples, integration points, and error conditions.
- **Property tests** verify universal correctness across randomly generated inputs.

### Property-Based Testing

Library: **Hypothesis** (Python)

Each property test runs a minimum of 100 examples. Tests are tagged with:

```
# Feature: kerberos-impala-backend, Property N: <property_text>
```

| Property | Test Description |
|---|---|
| Property 1 | Generate random SELECT results; verify every row has exactly the declared columns |
| Property 2 | Generate empty/whitespace strings; verify 422 is returned |
| Property 3 | Generate Settings objects with random missing required fields; verify startup raises |
| Property 4 | Generate random QueryResult objects; serialize → deserialize → assert equivalence |
| Property 5 | Generate all 4 combinations of kerberos/impala health; verify status logic |
| Property 6 | Generate valid (min, max) pairs; verify pool never exceeds max |
| Property 7 | Generate whitespace-only strings; verify 422 without Impala call |

### Unit Tests

- `test_kerberos_manager.py`: mock `subprocess.run`, test authenticate/renew/retry logic
- `test_connection_pool.py`: mock impyla `connect`, test acquire/release/timeout/stale replacement
- `test_query_executor.py`: mock cursor, test result mapping, timeout cancellation, empty results
- `test_api.py`: FastAPI `TestClient`, test all endpoints with mocked executor and KerberosManager
- `test_config.py`: test required field validation, `.env` loading, defaults

### Integration Tests

- `test_integration.py`: uses Docker Compose services (KDC + Hive) to run a real end-to-end query flow

---

## Docker Compose Architecture

```mermaid
graph LR
    kdc[mit-kdc\n:88 UDP/TCP] -->|issues TGT| backend
    hive[Apache Hive\nHiveServer2\n:10000] -->|SQL results| backend
    backend[Python Backend\n:8000] -->|GSSAPI| hive
    backend -->|kinit| kdc
    keytab_vol[(keytab volume)] --> kdc
    keytab_vol --> backend
```

### Services

| Service | Image | Purpose |
|---|---|---|
| `kdc` | `gcavalcante8808/krb5-server` or custom | MIT KDC for issuing Kerberos tickets |
| `hive` | `apache/hive:3.1.3` or `bde2020/hive` | HiveServer2 as Impala-compatible mock |
| `backend` | Custom `Dockerfile` | The Python FastAPI application |
| `kdc-init` | Init container / entrypoint script | Creates principals and keytabs on first run |

### Volumes

- `keytabs/`: shared between `kdc-init` and `backend` — contains `backend.keytab`
- `krb5/krb5.conf`: mounted into `backend` and `hive` for realm/KDC configuration

### Startup Order

```
kdc → kdc-init (depends_on: kdc) → hive (depends_on: kdc-init) → backend (depends_on: hive, kdc-init)
```

---

## Project Directory Structure

```
kerberos-impala-backend/
├── app/
│   ├── __init__.py
│   ├── main.py               # FastAPI app factory, startup/shutdown hooks
│   ├── api.py                # Route definitions
│   ├── config.py             # Pydantic Settings
│   ├── kerberos_manager.py   # TGT lifecycle management
│   ├── connection_pool.py    # impyla connection pool
│   ├── query_executor.py     # SQL execution and result mapping
│   └── models.py             # Pydantic request/response models
├── tests/
│   ├── unit/
│   │   ├── test_config.py
│   │   ├── test_kerberos_manager.py
│   │   ├── test_connection_pool.py
│   │   ├── test_query_executor.py
│   │   └── test_api.py
│   ├── property/
│   │   └── test_properties.py
│   └── integration/
│       └── test_integration.py
├── docker/
│   ├── Dockerfile            # Backend image
│   ├── kdc-init.sh           # Creates principals + keytabs
│   └── hive-site.xml         # Hive config with Kerberos enabled
├── krb5/
│   └── krb5.conf             # Kerberos realm/KDC config
├── keytabs/                  # Git-ignored; populated at runtime
├── docker-compose.yml
├── .env.example
├── requirements.txt
└── README.md
```
