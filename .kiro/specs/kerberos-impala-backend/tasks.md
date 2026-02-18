# Implementation Plan: kerberos-impala-backend

## Overview

Incrementally build the Python FastAPI backend with Kerberos authentication and Impala connection pooling, then wire up the Docker Compose local development environment. Each task builds on the previous, ending with a fully integrated and tested service.

## Tasks

- [x] 1. Project scaffold and dependency setup
  - Create the directory structure: `app/`, `tests/unit/`, `tests/property/`, `tests/integration/`, `docker/`, `krb5/`, `keytabs/`
  - Create `requirements.txt` with: `fastapi`, `uvicorn`, `pydantic-settings`, `impyla`, `thrift`, `thrift-sasl`, `pure-sasl`, `gssapi`, `hypothesis`, `pytest`, `pytest-asyncio`, `httpx`, `python-dotenv`
  - Create `.env.example` with all documented environment variable names and placeholder values
  - Create `app/__init__.py` and `tests/__init__.py` stubs
  - _Requirements: 5.1, 5.2, 7.1, 7.5_

- [x] 2. Configuration layer
  - [x] 2.1 Implement `app/config.py` with Pydantic `BaseSettings`
    - Define all required fields: `krb5_realm`, `krb5_kdc`, `krb5_principal`, `krb5_keytab_path`, `impala_host`
    - Define all optional fields with defaults as specified in the design
    - Raise `ValidationError` on missing required fields
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

  - [x] 2.2 Write unit tests for `Config`
    - Test that missing required fields raise `ValidationError` with the field name
    - Test that optional fields use correct defaults
    - Test `.env` file loading
    - _Requirements: 5.3, 5.4, 5.6_

  - [x] 2.3 Write property test for config validation completeness
    - **Property 3: Config validation completeness**
    - **Validates: Requirements 5.3, 5.4, 5.6**
    - For any subset of required fields that is omitted, `Settings()` must raise and the error must name the missing field
    - _Feature: kerberos-impala-backend, Property 3_

- [x] 3. Data models
  - [x] 3.1 Implement `app/models.py` with all Pydantic request/response models
    - `QueryRequest`, `QueryResponse`, `ColumnMeta`, `HealthResponse`, `DatabasesResponse`, `TablesResponse`
    - `QueryRequest.sql` must have `min_length=1` to reject empty strings
    - _Requirements: 3.1, 3.5, 3.6, 4.1, 4.2, 4.4_

  - [x] 3.2 Write property test for query response serialization round trip
    - **Property 4: Query response serialization round trip**
    - **Validates: Requirements 3.1, 3.5**
    - Generate random `QueryResponse` objects; serialize to JSON and deserialize back; assert equivalence
    - _Feature: kerberos-impala-backend, Property 4_

- [x] 4. Kerberos Manager
  - [x] 4.1 Implement `app/kerberos_manager.py`
    - `authenticate()`: run `kinit -kt <keytab> <principal>` via `subprocess.run` for keytab mode; verify credential cache for kinit mode
    - `is_tgt_valid()`: parse `klist` output or use `gssapi` to check TGT expiry against `krb5_renewal_threshold_seconds`
    - `renew_if_needed()`: call `authenticate()` if TGT is within threshold; retry up to `krb5_max_retry` on failure
    - `start_renewal_loop()`: asyncio background task that calls `renew_if_needed()` on a configurable interval
    - Raise `FileNotFoundError` with descriptive message if keytab path is missing
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6_

  - [x] 4.2 Write unit tests for `KerberosManager`
    - Mock `subprocess.run`; test authenticate success and failure paths
    - Test retry logic: assert subprocess called exactly `krb5_max_retry` times on repeated failure
    - Test missing keytab raises `FileNotFoundError`
    - Test `is_tgt_valid()` returns False when within threshold
    - _Requirements: 1.1, 1.3, 1.4_

  - [x] 4.3 Write property test for TGT renewal threshold
    - **Property (from Req 1.2): TGT renewal triggers within threshold**
    - For any TGT expiry time and renewal threshold, `renew_if_needed()` must call `authenticate()` if and only if `time_to_expiry <= threshold`
    - _Feature: kerberos-impala-backend, Property (1.2)_

- [x] 5. Connection Pool
  - [x] 5.1 Implement `app/connection_pool.py`
    - Use `queue.Queue` for thread-safe connection management
    - `_create_connection()`: call `impyla.dbapi.connect()` with `auth_mechanism='GSSAPI'` and all configured parameters
    - `acquire()`: block up to `impala_query_timeout` seconds; raise `queue.Empty` → caller returns 503
    - `release()`: validate connection with `_validate_connection()` before returning to pool; replace stale connections
    - Warm pool to `impala_pool_min` connections on init
    - `connection()` context manager: acquire → yield → release
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6_

  - [x] 5.2 Write unit tests for `ImpalaConnectionPool`
    - Mock `impyla.dbapi.connect`; test acquire/release cycle
    - Test that stale connections are replaced on release
    - Test that 503 behavior triggers when pool is exhausted past timeout
    - Test TLS parameters are passed when `impala_use_tls=True`
    - _Requirements: 2.1, 2.3, 2.4, 2.5_

  - [x] 5.3 Write property test for connection pool bounds
    - **Property 6: Connection pool bounds**
    - **Validates: Requirements 2.2**
    - For any valid `(min, max)` pair where `min <= max`, after warmup the active connection count must be `>= min` and never exceed `max`
    - _Feature: kerberos-impala-backend, Property 6_

- [x] 6. Checkpoint — core components
  - Ensure all tests pass, ask the user if questions arise.

- [x] 7. Query Executor
  - [x] 7.1 Implement `app/query_executor.py`
    - `execute(sql, timeout)`: acquire connection, create cursor, execute SQL with timeout, fetch all rows, map to `QueryResult` using cursor description for column metadata
    - `list_databases()`: execute `SHOW DATABASES`, return list of strings
    - `list_tables(database)`: execute `SHOW TABLES IN <database>`, return list of strings
    - Map impyla cursor `description` tuples to `ColumnMeta(name, type)` objects
    - Raise `TimeoutError` if query exceeds timeout; raise `ImpalaError` on Impala-side failures
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 4.5, 4.6_

  - [x] 7.2 Write unit tests for `QueryExecutor`
    - Mock cursor; test result mapping with multiple columns and rows
    - Test empty result set returns empty rows with column metadata (edge case for Req 3.2)
    - Test timeout raises `TimeoutError`
    - Test Impala error is propagated
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [x] 7.3 Write property test for query result column consistency
    - **Property 1: Query result column consistency**
    - **Validates: Requirements 3.1, 3.5**
    - For any randomly generated cursor description and row data, every row in the resulting `QueryResult` must contain exactly the keys listed in `columns` — no more, no fewer
    - _Feature: kerberos-impala-backend, Property 1_

- [x] 8. API Layer
  - [x] 8.1 Implement `app/api.py` with all four endpoints
    - `POST /query`: validate `QueryRequest`, call `executor.execute()`, return `QueryResponse`; map `TimeoutError` → 408, `ImpalaError` → 400, pool exhaustion → 503
    - `GET /health`: call `krb_manager.is_tgt_valid()` and attempt a lightweight Impala ping; return `HealthResponse`
    - `GET /databases`: call `executor.list_databases()`, return `DatabasesResponse`
    - `GET /databases/{database}/tables`: call `executor.list_tables(database)`, return `TablesResponse`
    - _Requirements: 3.3, 3.4, 3.6, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_

  - [x] 8.2 Write unit tests for API endpoints
    - Use FastAPI `TestClient` with mocked `QueryExecutor` and `KerberosManager`
    - Test `POST /query` with valid SQL → 200
    - Test `POST /query` with missing `sql` field → 422
    - Test `POST /query` with whitespace-only SQL → 422
    - Test `POST /query` on timeout → 408
    - Test `POST /query` on Impala error → 400
    - Test `GET /health` for all component state combinations
    - Test `GET /databases` and `GET /databases/{db}/tables`
    - _Requirements: 3.3, 3.4, 3.6, 4.1, 4.2, 4.3, 4.5, 4.6_

  - [x] 8.3 Write property test for empty/whitespace SQL rejection
    - **Property 2 + 7: Empty and whitespace SQL rejection**
    - **Validates: Requirements 3.6, 4.3**
    - For any string that is empty or composed entirely of whitespace, `POST /query` must return 422 without calling the executor
    - _Feature: kerberos-impala-backend, Property 2 and 7_

  - [x] 8.4 Write property test for health status logic
    - **Property 5: Health endpoint reflects component state**
    - **Validates: Requirements 4.2**
    - For all 4 combinations of `(kerberos_ok, impala_ok)`, the `status` field must be `"ok"` iff both are `"ok"`
    - _Feature: kerberos-impala-backend, Property 5_

- [ ] 9. Application entry point and wiring
  - [ ] 9.1 Implement `app/main.py`
    - Create FastAPI app instance and include router from `api.py`
    - `startup` lifespan event: load `Settings`, instantiate `KerberosManager`, call `authenticate()`, instantiate `ImpalaConnectionPool`, warm pool, start `renewal_loop`
    - `shutdown` lifespan event: drain connection pool
    - Exit with code 1 on `ValidationError` (missing config) or `FileNotFoundError` (missing keytab)
    - _Requirements: 1.1, 1.3, 2.6, 5.6_

- [ ] 10. Checkpoint — full application
  - Ensure all unit and property tests pass, ask the user if questions arise.

- [ ] 11. Docker infrastructure
  - [ ] 11.1 Write `docker/Dockerfile` for the backend
    - Base image: `python:3.11-slim`
    - Install `krb5-user` and `libkrb5-dev` system packages for `kinit` and GSSAPI
    - Copy `requirements.txt`, run `pip install`, copy `app/`
    - Set `KRB5_CONFIG=/etc/krb5/krb5.conf` env var
    - Entrypoint: `uvicorn app.main:app --host 0.0.0.0 --port 8000`
    - _Requirements: 6.3, 7.2_

  - [ ] 11.2 Write `krb5/krb5.conf`
    - Template with `[libdefaults]`, `[realms]`, and `[domain_realm]` sections
    - Use environment-substitutable values for `KRB5_REALM` and `KRB5_KDC`
    - _Requirements: 5.3, 6.1, 7.3_

  - [ ] 11.3 Write `docker/kdc-init.sh`
    - Wait for KDC to be ready (poll `kadmin.local` until success)
    - Create Kerberos principals: `backend@REALM` and `impala/hive@REALM`
    - Export keytab for `backend@REALM` to the shared `keytabs/` volume
    - _Requirements: 6.1, 6.5, 6.6_

  - [ ] 11.4 Write `docker/hive-site.xml`
    - Configure HiveServer2 with Kerberos authentication enabled
    - Set `hive.server2.authentication=KERBEROS`
    - Set `hive.server2.authentication.kerberos.principal=impala/hive@REALM`
    - Set `hive.server2.authentication.kerberos.keytab` to the shared keytab path
    - _Requirements: 6.2_

  - [ ] 11.5 Write `docker-compose.yml`
    - Define services: `kdc`, `kdc-init`, `hive`, `backend`
    - `kdc`: MIT KDC image, exposes port 88
    - `kdc-init`: runs `kdc-init.sh`, `depends_on: kdc`, mounts `keytabs/` volume
    - `hive`: HiveServer2 image, `depends_on: kdc-init`, mounts `keytabs/` and `krb5.conf`
    - `backend`: built from `docker/Dockerfile`, `depends_on: hive`, mounts `keytabs/` and `krb5.conf`, exposes port 8000, sets all env vars
    - Define named volume `keytabs`
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7_

- [ ] 12. README and final wiring
  - Write `README.md` with: prerequisites, `docker-compose up` quickstart, environment variable reference, example `curl` commands for each endpoint
  - Add `keytabs/` to `.gitignore`
  - _Requirements: 7.6_

- [ ] 13. Final checkpoint — full stack
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Property tests use **Hypothesis** with `@settings(max_examples=100)`
- Each property test references its design document property number in a comment
- Integration tests in `tests/integration/` require the Docker Compose stack to be running
