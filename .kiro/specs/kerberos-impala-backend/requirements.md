# Requirements Document

## Introduction

A Python backend service that connects to a Kerberos-authenticated Hadoop/Impala cluster, exposes a REST API for executing queries, and is fully containerized for local development using Docker Compose. The system handles Kerberos authentication (keytab or kinit), manages connections to Impala via the impyla driver, and provides a FastAPI-based HTTP interface for query execution and result retrieval.

## Glossary

- **Backend**: The Python FastAPI application that exposes query endpoints
- **KDC**: Kerberos Key Distribution Center — the authentication server
- **Keytab**: A file containing Kerberos principal credentials used for non-interactive authentication
- **Kinit**: The Kerberos command-line tool used to obtain a Ticket Granting Ticket (TGT)
- **TGT**: Ticket Granting Ticket — a Kerberos credential that allows obtaining service tickets
- **Principal**: A unique Kerberos identity (e.g., `user@REALM` or `impala/host@REALM`)
- **Realm**: The Kerberos administrative domain (e.g., `EXAMPLE.COM`)
- **Impala**: The distributed SQL query engine running on Hadoop
- **impyla**: The Python DB-API 2.0 driver for Impala and Hive
- **GSSAPI**: Generic Security Services API — the interface used by impyla for Kerberos auth
- **HiveServer2**: The Thrift-based server interface that Impala exposes for JDBC/ODBC/impyla connections
- **Connection_Pool**: A managed set of reusable Impala connections
- **Query_Result**: The structured response containing rows, column names, and metadata from a query
- **Config**: The configuration object loaded from environment variables or a config file

---

## Requirements

### Requirement 1: Kerberos Authentication

**User Story:** As a backend developer, I want the service to authenticate with Kerberos using a keytab file or an existing TGT, so that it can securely connect to the Impala cluster without storing plaintext passwords.

#### Acceptance Criteria

1. WHEN the Backend starts, THE Backend SHALL authenticate with the KDC using the configured keytab file and principal
2. WHEN the TGT is within a configurable threshold of expiry, THE Backend SHALL automatically renew the TGT using the keytab
3. IF the keytab file is missing or unreadable at startup, THEN THE Backend SHALL log a descriptive error and exit with a non-zero status code
4. IF Kerberos authentication fails during TGT renewal, THEN THE Backend SHALL log the error and retry up to a configurable number of times before marking the service unhealthy
5. THE Backend SHALL support both keytab-based authentication and pre-existing TGT (kinit) authentication, selectable via configuration
6. WHEN using keytab authentication, THE Backend SHALL run `kinit -kt <keytab> <principal>` or equivalent GSSAPI call to obtain the TGT

---

### Requirement 2: Impala Connection Management

**User Story:** As a backend developer, I want the service to maintain a pool of authenticated Impala connections, so that queries can be executed efficiently without re-authenticating on every request.

#### Acceptance Criteria

1. THE Backend SHALL establish connections to Impala using the impyla library with `auth_mechanism='GSSAPI'`
2. THE Connection_Pool SHALL maintain a configurable minimum and maximum number of connections
3. WHEN a connection in the pool becomes stale or invalid, THE Connection_Pool SHALL replace it with a new authenticated connection
4. WHEN all connections in the pool are in use, THE Backend SHALL queue incoming requests up to a configurable timeout before returning a 503 error
5. THE Backend SHALL support TLS-encrypted connections to Impala when configured with a CA certificate path
6. WHEN the Impala host or port is unreachable at startup, THE Backend SHALL log the error and retry connection establishment up to a configurable number of times

---

### Requirement 3: Query Execution

**User Story:** As an API consumer, I want to submit SQL queries and receive structured results, so that I can retrieve data from the Impala cluster through the backend service.

#### Acceptance Criteria

1. WHEN a valid SQL query is submitted to the query endpoint, THE Backend SHALL execute it against Impala and return the results as a JSON array of objects
2. WHEN a query returns no rows, THE Backend SHALL return an empty array with column metadata
3. WHEN a query exceeds the configurable execution timeout, THE Backend SHALL cancel the query and return a 408 error with a descriptive message
4. IF Impala returns a query execution error, THEN THE Backend SHALL return a 400 error with the Impala error message
5. THE Backend SHALL include column names and data types in the query response metadata
6. WHEN a query is submitted, THE Backend SHALL validate that the SQL string is non-empty before forwarding to Impala

---

### Requirement 4: REST API Layer

**User Story:** As an API consumer, I want a well-defined HTTP API to submit queries and check service health, so that I can integrate the backend into other systems.

#### Acceptance Criteria

1. THE Backend SHALL expose a `POST /query` endpoint that accepts a JSON body with a `sql` field
2. THE Backend SHALL expose a `GET /health` endpoint that returns the current health status of the service including Kerberos and Impala connectivity
3. WHEN the `POST /query` endpoint receives a request without a `sql` field, THE Backend SHALL return a 422 error with a descriptive validation message
4. THE Backend SHALL return all responses in JSON format with consistent structure
5. THE Backend SHALL expose a `GET /databases` endpoint that lists available Impala databases
6. THE Backend SHALL expose a `GET /databases/{database}/tables` endpoint that lists tables in a given database

---

### Requirement 5: Configuration Management

**User Story:** As a DevOps engineer, I want all Kerberos and Impala connection parameters to be configurable via environment variables, so that the service can be deployed across different environments without code changes.

#### Acceptance Criteria

1. THE Config SHALL be loadable from environment variables with documented names
2. THE Config SHALL support a `.env` file for local development
3. THE Config SHALL require the following Kerberos parameters: `KRB5_REALM`, `KRB5_KDC`, `KRB5_PRINCIPAL`, `KRB5_KEYTAB_PATH`
4. THE Config SHALL require the following Impala parameters: `IMPALA_HOST`, `IMPALA_PORT`, `IMPALA_DATABASE`
5. THE Config SHALL support optional parameters: `IMPALA_USE_TLS`, `IMPALA_CA_CERT`, `IMPALA_POOL_MIN`, `IMPALA_POOL_MAX`, `IMPALA_QUERY_TIMEOUT`, `KRB5_RENEWAL_THRESHOLD`, `KRB5_AUTH_MODE`
6. IF a required configuration parameter is missing at startup, THEN THE Backend SHALL log which parameter is missing and exit with a non-zero status code

---

### Requirement 6: Docker Compose Local Development Environment

**User Story:** As a developer, I want a Docker Compose setup that runs a local KDC, a mock Impala/HiveServer2, and the Python backend, so that I can develop and test the full authentication and query flow locally without a real cluster.

#### Acceptance Criteria

1. THE Docker_Compose setup SHALL include a KDC service using the `mit-kdc` or equivalent image
2. THE Docker_Compose setup SHALL include an Impala/HiveServer2 mock service (e.g., Apache Hive in standalone mode or a compatible mock)
3. THE Docker_Compose setup SHALL include the Python Backend service with all required environment variables configured
4. WHEN `docker-compose up` is executed, THE Docker_Compose setup SHALL start all services in dependency order (KDC first, then Impala, then Backend)
5. THE Docker_Compose setup SHALL mount a shared volume for keytab files accessible to both the KDC provisioning script and the Backend
6. THE Docker_Compose setup SHALL include an initialization script that creates Kerberos principals and generates keytab files on first startup
7. THE Docker_Compose setup SHALL expose the Backend API on a configurable host port (default 8000)

---

### Requirement 7: Project Directory Structure

**User Story:** As a developer, I want a well-organized project directory structure, so that the codebase is easy to navigate and maintain.

#### Acceptance Criteria

1. THE project SHALL separate application source code into a dedicated `app/` directory
2. THE project SHALL place all Docker and Docker Compose configuration in the project root or a dedicated `docker/` directory
3. THE project SHALL include a `krb5/` or `kerberos/` directory for Kerberos configuration files (`krb5.conf`) and initialization scripts
4. THE project SHALL include a `tests/` directory for unit and integration tests
5. THE project SHALL include a `requirements.txt` or `pyproject.toml` for Python dependency management
6. THE project SHALL include a `README.md` with setup and usage instructions
