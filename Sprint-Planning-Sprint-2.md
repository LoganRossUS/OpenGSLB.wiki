# Sprint 2 Planning - OpenGSLB Core Features

## Sprint Overview

**Sprint Duration**: 2 weeks  
**Sprint Goal**: Implement core GSLB functionality including DNS server, configuration system, health checks, and basic routing  
**Sprint Dates**: [Add your dates]

## Sprint Context

With Sprint 1's infrastructure foundation complete (CI/CD pipelines, Docker builds, integration test environment, developer tooling), we now pivot to building the actual GSLB functionality. This sprint delivers a minimal but functional vertical slice: a DNS server that can load configuration, health check backends, and route requests using round-robin.

### Sprint 1 Accomplishments
- GitHub repository with branch protection and CI/CD
- Automated testing pipeline (Go 1.21/1.22 matrix, golangci-lint)
- Docker image builds pushing to ghcr.io
- Integration test environment with docker-compose
- Development environment setup on Linux laptop
- Makefile, pre-commit hooks, and developer documentation

### Current Codebase
```
cmd/opengslb/main.go      # Entry point (minimal)
pkg/version/              # Version package with tests
test/integration/         # Integration test framework
config/                   # Empty - ready for configuration
```

## Sprint Objectives

1. Implement YAML-based configuration system with validation
2. Build DNS server using miekg/dns library
3. Create health check framework with HTTP health checker
4. Implement round-robin routing algorithm
5. Wire components together into working system
6. Achieve comprehensive test coverage

## User Stories

### Story 1: Configuration Schema & Loader
**Priority**: Critical  
**Estimate**: 5 story points

**Description**:  
As an operator, I need to define GSLB configuration in YAML files so that I can specify regions, servers, health checks, and routing policies.

**Acceptance Criteria**:
- [ ] Configuration schema defined for regions, servers, and health checks
- [ ] YAML configuration file parser implemented
- [ ] Configuration validation with clear error messages
- [ ] Default values applied for optional fields
- [ ] Example configuration file created
- [ ] Unit tests for parsing and validation
- [ ] Configuration errors prevent startup with meaningful messages

**Tasks**:
- Define Go structs for configuration in `pkg/config/types.go`
- Implement YAML parser using `gopkg.in/yaml.v3`
- Create validation logic in `pkg/config/validator.go`
- Write comprehensive unit tests
- Create `config/example.yaml` with documented options
- Integrate configuration loading into main.go

**Configuration Schema**:
```yaml
# config/example.yaml
dns:
  listen_address: ":53"
  default_ttl: 60

regions:
  - name: us-east-1
    servers:
      - address: 10.0.1.10
        port: 80
        weight: 100
      - address: 10.0.1.11
        port: 80
        weight: 100
    health_check:
      type: http
      interval: 30s
      timeout: 5s
      path: /health

domains:
  - name: app.example.com
    routing_algorithm: round-robin
    regions:
      - us-east-1
```

**Package Structure**:
```
pkg/config/
├── config.go       # Main loader function
├── types.go        # Configuration structs
├── validator.go    # Validation logic
└── config_test.go  # Unit tests
```

**Definition of Done**:
- Configuration loads from YAML file
- Invalid configuration rejected with clear errors
- 90%+ test coverage on config package
- Example configuration documented

---

### Story 2: DNS Server Foundation
**Priority**: Critical  
**Estimate**: 8 story points

**Description**:  
As a GSLB system, I need to serve DNS queries so that clients can resolve domain names to appropriate backend server IPs.

**Acceptance Criteria**:
- [ ] DNS server listens on UDP and TCP port 53
- [ ] Server handles A record queries
- [ ] Server returns NXDOMAIN for unknown domains
- [ ] Server responds with configured TTL
- [ ] Graceful shutdown on SIGTERM/SIGINT
- [ ] Configurable listen address
- [ ] Unit tests with mock DNS queries
- [ ] Integration test for end-to-end DNS resolution

**Tasks**:
- Add `github.com/miekg/dns` dependency
- Create DNS server in `pkg/dns/server.go`
- Implement DNS handler in `pkg/dns/handler.go`
- Create domain registry for configured domains
- Implement A record response logic
- Add graceful shutdown handling
- Write unit tests with DNS query mocking
- Update integration tests

**Package Structure**:
```
pkg/dns/
├── server.go       # DNS server setup and lifecycle
├── handler.go      # Query handling logic
├── registry.go     # Domain -> backend mapping
└── dns_test.go     # Unit tests
```

**Technical Notes**:
- Use miekg/dns for DNS protocol handling
- Support both UDP and TCP (TCP for large responses)
- Log queries for debugging (configurable verbosity)
- Handle concurrent queries efficiently

**Definition of Done**:
- DNS server starts and responds to queries
- Configured domains return A records
- Unknown domains return NXDOMAIN
- Integration test passes with real DNS queries

---

### Story 3: Health Check Framework
**Priority**: Critical  
**Estimate**: 8 story points

**Description**:  
As a GSLB system, I need to monitor backend server health so that I only route traffic to healthy servers.

**Acceptance Criteria**:
- [ ] Health checker interface defined for pluggable implementations
- [ ] HTTP health check implementation complete
- [ ] Health checks run on configurable intervals
- [ ] Health status tracked per server
- [ ] Configurable timeout and failure thresholds
- [ ] Health check results available to routing layer
- [ ] Graceful shutdown stops health check goroutines
- [ ] Unit tests with mock HTTP servers

**Tasks**:
- Define `HealthChecker` interface in `pkg/health/checker.go`
- Implement HTTP checker in `pkg/health/http.go`
- Create health status manager in `pkg/health/manager.go`
- Implement configurable failure thresholds (e.g., 3 failures = unhealthy)
- Add recovery detection (healthy after N successes)
- Wire health status to server registry
- Write comprehensive unit tests

**Package Structure**:
```
pkg/health/
├── checker.go      # HealthChecker interface
├── http.go         # HTTP health check implementation
├── manager.go      # Manages all health checks, tracks status
├── status.go       # Health status types and tracking
└── health_test.go  # Unit tests
```

**Health Check Interface**:
```go
type HealthChecker interface {
    Check(ctx context.Context, target Target) Result
    Type() string
}

type Result struct {
    Healthy   bool
    Latency   time.Duration
    Error     error
    Timestamp time.Time
}

type Target struct {
    Address string
    Port    int
    Path    string  // For HTTP checks
}
```

**Technical Notes**:
- Use context for timeout and cancellation
- Health checks run in separate goroutines per server
- Consider circuit breaker pattern for rapid failure detection
- Log health transitions (healthy→unhealthy, unhealthy→healthy)

**Definition of Done**:
- Health checks run at configured intervals
- HTTP health check validates response status code
- Health status correctly reflects server availability
- Goroutines properly cleaned up on shutdown

---

### Story 4: Round-Robin Routing Algorithm
**Priority**: Critical  
**Estimate**: 5 story points

**Description**:  
As a GSLB system, I need to distribute traffic across healthy servers using round-robin so that load is balanced evenly.

**Acceptance Criteria**:
- [ ] Router interface defined for pluggable algorithms
- [ ] Round-robin implementation rotates through healthy servers
- [ ] Unhealthy servers excluded from rotation
- [ ] Thread-safe for concurrent DNS queries
- [ ] Returns error when no healthy servers available
- [ ] Unit tests verify even distribution
- [ ] Unit tests verify unhealthy server exclusion

**Tasks**:
- Define `Router` interface in `pkg/routing/router.go`
- Implement round-robin in `pkg/routing/roundrobin.go`
- Create router factory for algorithm selection
- Integrate with health status manager
- Write unit tests for distribution and edge cases
- Benchmark for performance validation

**Package Structure**:
```
pkg/routing/
├── router.go       # Router interface
├── roundrobin.go   # Round-robin implementation
├── factory.go      # Creates routers by algorithm name
└── routing_test.go # Unit tests
```

**Router Interface**:
```go
type Router interface {
    // Route selects a server from the pool for the given query
    Route(ctx context.Context, pool ServerPool) (*Server, error)
    
    // Algorithm returns the name of the routing algorithm
    Algorithm() string
}

type ServerPool interface {
    // HealthyServers returns only servers currently marked healthy
    HealthyServers() []*Server
    
    // AllServers returns all configured servers
    AllServers() []*Server
}
```

**Technical Notes**:
- Use atomic operations or mutex for thread-safe rotation
- Consider per-domain round-robin state
- Log routing decisions at debug level

**Definition of Done**:
- Round-robin evenly distributes across healthy servers
- Unhealthy servers never selected
- No healthy servers returns appropriate error
- Thread-safe under concurrent load

---

### Story 5: Component Integration
**Priority**: Critical  
**Estimate**: 8 story points

**Description**:  
As a developer, I need all components wired together so that the GSLB system functions end-to-end.

**Acceptance Criteria**:
- [ ] Main function loads configuration and starts all components
- [ ] DNS handler queries router for server selection
- [ ] Router uses health manager for server status
- [ ] Graceful shutdown stops all components cleanly
- [ ] Startup logs show component initialization
- [ ] End-to-end integration test passes
- [ ] Docker image runs complete system

**Tasks**:
- Refactor main.go to initialize all components
- Create application struct to manage component lifecycle
- Wire DNS handler → Router → Health Manager
- Implement graceful shutdown sequence
- Update Dockerfile if needed
- Write end-to-end integration test
- Test Docker image manually
- Update README with usage instructions

**Application Structure**:
```go
// cmd/opengslb/main.go
type Application struct {
    config        *config.Config
    dnsServer     *dns.Server
    healthManager *health.Manager
    router        routing.Router
}

func (a *Application) Start(ctx context.Context) error
func (a *Application) Shutdown(ctx context.Context) error
```

**Integration Test Scenario**:
1. Start OpenGSLB with test configuration
2. Start mock backend servers
3. Send DNS query for configured domain
4. Verify response contains healthy server IP
5. Mark one server unhealthy
6. Send more queries, verify unhealthy server excluded
7. Shutdown cleanly

**Definition of Done**:
- System starts with single command
- DNS queries routed to healthy backends
- Health checks running and updating status
- Clean shutdown with no goroutine leaks
- Integration test validates full flow

---

### Story 6: Observability Foundation
**Priority**: High  
**Estimate**: 5 story points

**Description**:  
As an operator, I need logging and basic metrics so that I can understand system behavior and troubleshoot issues.

**Acceptance Criteria**:
- [ ] Structured logging implemented throughout
- [ ] Log levels configurable (debug, info, warn, error)
- [ ] Key events logged (startup, shutdown, health changes, routing decisions)
- [ ] Prometheus metrics endpoint exposed
- [ ] Basic metrics: queries total, health check results, routing decisions
- [ ] Metrics documented

**Tasks**:
- Add structured logging library (zerolog or zap)
- Add logging to all components
- Create `pkg/metrics/metrics.go` with Prometheus metrics
- Add `/metrics` HTTP endpoint
- Define initial metric set
- Document metrics in docs/metrics.md
- Add log level to configuration

**Initial Metrics**:
```go
// pkg/metrics/metrics.go
var (
    DNSQueriesTotal = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "opengslb_dns_queries_total",
            Help: "Total DNS queries received",
        },
        []string{"domain", "type", "status"},
    )
    
    HealthCheckResults = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "opengslb_health_check_results_total", 
            Help: "Health check results by server and status",
        },
        []string{"region", "server", "result"},
    )
    
    RoutingDecisions = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "opengslb_routing_decisions_total",
            Help: "Routing decisions by algorithm and server",
        },
        []string{"domain", "algorithm", "server"},
    )
)
```

**Definition of Done**:
- Logs are structured and configurable
- Prometheus metrics exposed on configured port
- Key operational events captured
- Documentation explains available metrics

---

### Story 7: Documentation & Examples
**Priority**: High  
**Estimate**: 3 story points

**Description**:  
As a user, I need documentation so that I can configure and run OpenGSLB effectively.

**Acceptance Criteria**:
- [ ] README updated with quick start guide
- [ ] Configuration reference documentation complete
- [ ] Example configurations for common scenarios
- [ ] Architecture documentation updated
- [ ] Troubleshooting guide started
- [ ] API/interface documentation in code

**Tasks**:
- Update README.md with quick start
- Create docs/configuration.md with full reference
- Create example configs: single-region, multi-region, weighted
- Update ARCHITECTURE_DECISIONS.md if needed
- Create docs/troubleshooting.md
- Ensure GoDoc comments on public interfaces
- Update PROGRESS.md

**Documentation Structure**:
```
docs/
├── configuration.md    # Full configuration reference
├── docker.md          # Docker deployment (existing)
├── testing.md         # Testing guide (existing)
├── metrics.md         # Metrics reference (new)
└── troubleshooting.md # Common issues and solutions
```

**Definition of Done**:
- New user can get started with README
- All configuration options documented
- Example configs cover common use cases

---

### Story 8: TCP Health Check Implementation
**Priority**: Medium  
**Estimate**: 3 story points

**Description**:  
As an operator, I need TCP health checks so that I can monitor services that don't expose HTTP endpoints.

**Acceptance Criteria**:
- [ ] TCP health check implementation complete
- [ ] Configurable connection timeout
- [ ] Health check type selectable in configuration
- [ ] Unit tests with mock TCP servers
- [ ] Documentation updated

**Tasks**:
- Implement TCP checker in `pkg/health/tcp.go`
- Add TCP check type to configuration schema
- Register TCP checker in health manager
- Write unit tests
- Update configuration documentation
- Add example configuration with TCP checks

**Package Addition**:
```
pkg/health/
├── ...
└── tcp.go          # TCP health check implementation
```

**Definition of Done**:
- TCP health checks working for basic connectivity
- Configuration supports TCP check type
- Tests validate TCP check behavior

---

## Sprint Backlog Summary

### Committed (42 story points):
1. Configuration Schema & Loader - 5 pts
2. DNS Server Foundation - 8 pts
3. Health Check Framework - 8 pts
4. Round-Robin Routing Algorithm - 5 pts
5. Component Integration - 8 pts
6. Observability Foundation - 5 pts
7. Documentation & Examples - 3 pts

### Stretch Goals (3 story points):
8. TCP Health Check Implementation - 3 pts

**Total Committed**: 42 story points  
**Total with Stretch**: 45 story points

---

## Technical Decisions

### Decision 1: Logging Library
**Status**: Pending  
**Options**:
- `zerolog` - Zero allocation JSON logger, very fast
- `zap` - Uber's structured logger, widely used
- `slog` - Go 1.21+ standard library structured logging

**Recommendation**: `zerolog` for performance in high-query scenarios  
**Decision Date**: Sprint Day 1

### Decision 2: Configuration Hot-Reload
**Status**: Deferred to Sprint 3  
**Notes**: Initial implementation requires restart for config changes. Hot-reload adds complexity better addressed after core functionality is stable.

### Decision 3: Health Check Failure Threshold
**Status**: Pending  
**Options**:
- 2 consecutive failures = unhealthy
- 3 consecutive failures = unhealthy
- Configurable threshold

**Recommendation**: Configurable with default of 3  
**Decision Date**: Sprint Day 2

### Decision 4: Per-Domain vs Global Round-Robin State
**Status**: Pending  
**Options**:
- Global rotation (simpler, but domains affect each other)
- Per-domain rotation (isolated, slightly more memory)

**Recommendation**: Per-domain for isolation  
**Decision Date**: Sprint Day 3

---

## Dependencies & External Libraries

### New Dependencies for Sprint 2:
```go
// go.mod additions
require (
    github.com/miekg/dns v1.1.58        // DNS protocol
    gopkg.in/yaml.v3 v3.0.1             // YAML parsing
    github.com/rs/zerolog v1.32.0       // Structured logging
    github.com/prometheus/client_golang v1.19.0  // Metrics
)
```

### Dependency Rationale:
- **miekg/dns**: Industry standard Go DNS library, used by CoreDNS
- **yaml.v3**: Standard YAML parsing, good error messages
- **zerolog**: High performance structured logging
- **prometheus/client_golang**: Standard Prometheus client

---

## Package Layout After Sprint 2

```
OpenGSLB/
├── cmd/
│   └── opengslb/
│       └── main.go           # Application entry point
├── pkg/
│   ├── config/
│   │   ├── config.go         # Configuration loader
│   │   ├── types.go          # Configuration structs
│   │   ├── validator.go      # Validation logic
│   │   └── config_test.go
│   ├── dns/
│   │   ├── server.go         # DNS server
│   │   ├── handler.go        # Query handler
│   │   ├── registry.go       # Domain registry
│   │   └── dns_test.go
│   ├── health/
│   │   ├── checker.go        # HealthChecker interface
│   │   ├── http.go           # HTTP health check
│   │   ├── tcp.go            # TCP health check (stretch)
│   │   ├── manager.go        # Health check manager
│   │   ├── status.go         # Status tracking
│   │   └── health_test.go
│   ├── routing/
│   │   ├── router.go         # Router interface
│   │   ├── roundrobin.go     # Round-robin implementation
│   │   ├── factory.go        # Router factory
│   │   └── routing_test.go
│   ├── metrics/
│   │   └── metrics.go        # Prometheus metrics
│   └── version/
│       ├── version.go        # (existing)
│       └── version_test.go
├── config/
│   ├── example.yaml          # Documented example config
│   └── testing.yaml          # Integration test config
├── docs/
│   ├── configuration.md      # Config reference
│   ├── docker.md             # (existing)
│   ├── metrics.md            # Metrics reference
│   ├── testing.md            # (existing)
│   └── troubleshooting.md    # Troubleshooting guide
└── test/
    └── integration/
        └── integration_test.go  # Updated E2E tests
```

---

## Sprint Schedule

### Week 1:
**Days 1-2**: 
- Story 1: Configuration Schema & Loader
- Decision: Logging library
- Decision: Health check failure threshold
- Set up new package structure

**Days 3-5**:
- Story 2: DNS Server Foundation
- Story 3: Health Check Framework (begin)
- Decision: Per-domain vs global round-robin

### Week 2:
**Days 1-2**:
- Story 3: Health Check Framework (complete)
- Story 4: Round-Robin Routing Algorithm

**Days 3-4**:
- Story 5: Component Integration
- Story 6: Observability Foundation

**Day 5**:
- Story 7: Documentation & Examples
- Stretch: Story 8 if time permits
- Sprint review preparation

---

## Integration Test Scenarios

### Scenario 1: Basic DNS Resolution
```
Given: OpenGSLB running with 2 healthy servers
When: Client sends DNS A query for configured domain
Then: Response contains one server IP with configured TTL
```

### Scenario 2: Round-Robin Distribution
```
Given: OpenGSLB running with 2 healthy servers
When: Client sends 10 DNS queries for same domain
Then: Responses alternate between server IPs (approximately 5 each)
```

### Scenario 3: Unhealthy Server Exclusion
```
Given: OpenGSLB running with 2 servers, 1 becomes unhealthy
When: Client sends DNS queries
Then: All responses contain only the healthy server IP
```

### Scenario 4: All Servers Unhealthy
```
Given: OpenGSLB running with all servers unhealthy
When: Client sends DNS query
Then: Response is SERVFAIL or empty (TBD based on decision)
```

### Scenario 5: Graceful Shutdown
```
Given: OpenGSLB running and handling queries
When: SIGTERM received
Then: In-flight queries complete, health checks stop, clean exit
```

---

## Definition of Ready (for stories)

Stories are ready for development when:
- [ ] Acceptance criteria clearly defined
- [ ] Package structure identified
- [ ] Interface contracts documented (where applicable)
- [ ] Dependencies identified
- [ ] No blocking questions

## Definition of Done (for stories)

Stories are done when:
- [ ] All acceptance criteria met
- [ ] Code reviewed and approved (self-review with CODEOWNERS)
- [ ] Unit tests written and passing (>80% coverage for new code)
- [ ] Integration tests updated if applicable
- [ ] Documentation updated
- [ ] Merged to main branch
- [ ] CI pipeline passes

## Definition of Done (for sprint)

Sprint is done when:
- [ ] All committed stories meet DoD
- [ ] Sprint goal achieved (working minimal GSLB)
- [ ] End-to-end integration test passes
- [ ] Docker image builds and runs complete system
- [ ] Documentation updated
- [ ] PROGRESS.md reflects current state
- [ ] Retrospective completed

---

## Risks & Mitigation

### Risk 1: DNS Protocol Complexity
**Probability**: Medium  
**Impact**: Medium  
**Mitigation**:
- Start with A records only
- Use miekg/dns examples as reference
- Add AAAA, CNAME in future sprints

### Risk 2: Health Check Timing Issues
**Probability**: Medium  
**Impact**: Medium  
**Mitigation**:
- Start with simple threshold logic
- Use channels for clean goroutine coordination
- Add comprehensive logging for debugging

### Risk 3: Integration Complexity
**Probability**: Medium  
**Impact**: High  
**Mitigation**:
- Define interfaces early (Stories 1-4)
- Integration story (5) has buffer time
- Can simplify integration if needed

### Risk 4: Scope Creep
**Probability**: Low  
**Impact**: Medium  
**Mitigation**:
- Defer weighted routing to Sprint 3
- Defer geolocation to Sprint 3
- Keep focus on minimal working system

---

## Success Metrics

### Sprint Success Criteria:
- [ ] All committed stories completed
- [ ] Working GSLB binary that answers DNS queries
- [ ] Health checks detecting server status
- [ ] Round-robin distributing load
- [ ] Docker image runs complete system

### Quality Metrics:
- Unit test coverage >80% for new packages
- Zero critical bugs in main branch
- All PRs pass CI before merge

### Performance Targets (baseline):
- DNS query response <10ms (excluding network)
- Health check overhead <1% CPU per server
- Memory usage <50MB for 10 servers

---

## Sprint Ceremonies

### Daily Standup:
**Format**: Quick async update or sync call  
- What I completed
- What I'm working on
- Any blockers

### Sprint Review:
**Date**: End of Week 2  
**Demo**:
- Show configuration loading
- Demo DNS queries being answered
- Show health check logs
- Demonstrate failover when server unhealthy
- Show metrics endpoint

### Sprint Retrospective:
**Focus Areas**:
- Infrastructure → Feature development transition
- Single developer workflow efficiency
- Documentation practices
- CI/CD pipeline performance

---

## Next Sprint Preview (Sprint 3)

Based on Sprint 2 completion, Sprint 3 will likely include:
- Weighted routing algorithm
- Configuration hot-reload
- AAAA record support
- Multiple regions support
- Latency-based routing (stretch)
- Grafana dashboard templates

---

## References

- [[ARCHITECTURE_DECISIONS.md](https://claude.ai/chat/ARCHITECTURE_DECISIONS.md)](./ARCHITECTURE_DECISIONS.md) - Technical decisions
- [[CODE_CONVENTIONS.md](https://claude.ai/chat/CODE_CONVENTIONS.md)](./CODE_CONVENTIONS.md) - Coding standards
- [[WORKFLOW_GUIDE.md](https://claude.ai/chat/WORKFLOW_GUIDE.md)](./WORKFLOW_GUIDE.md) - Development workflow
- [[PROGRESS.md](https://claude.ai/chat/PROGRESS.md)](./PROGRESS.md) - Current project status
- [[PROJECT_SUMMARY.md](https://claude.ai/chat/PROJECT_SUMMARY.md)](./PROJECT_SUMMARY.md) - Project overview
- [[miekg/dns documentation](https://pkg.go.dev/github.com/miekg/dns)](https://pkg.go.dev/github.com/miekg/dns)
- [[Prometheus Go client](https://pkg.go.dev/github.com/prometheus/client_golang)](https://pkg.go.dev/github.com/prometheus/client_golang)

---

**Document Version**: 1.0  
**Last Updated**: [Date]  
**Sprint Master**: Logan Ross  
**Product Owner**: Logan Ross