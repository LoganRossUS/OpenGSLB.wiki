# Sprint 3 Planning - OpenGSLB Advanced Features

## Sprint Overview

**Sprint Duration**: 2 weeks  
**Sprint Goal**: Expand routing capabilities and operational features with weighted routing, active/standby failover, TCP health checks, and configuration hot-reload  
**Sprint Dates**: [Add your dates]

## Sprint Context

Sprint 2 delivered a minimal but complete vertical slice. Sprint 3 expands the feature set horizontally—more routing algorithms, more health check types, and the operational capability to reload configuration without downtime.

### What We Have Now

- Working DNS server (A records, UDP/TCP)
- HTTP health checks with threshold-based state transitions
- Round-robin routing excluding unhealthy servers
- Structured logging and Prometheus metrics
- Docker deployment

### What Users Need Next

Based on the roadmap and project goals:

1. **Weighted routing** - proportional traffic distribution
2. **Active/Standby** - predictable failover ordering
3. **TCP health checks** - non-HTTP backend support
4. **Hot reload** - zero-downtime config changes

---

## User Stories

### Story 1: Weighted Routing Algorithm

**Priority**: Critical  
**Estimate**: 5 story points

**Description**:  
As an operator, I need to distribute traffic proportionally based on server weights so that higher-capacity servers receive more traffic.

**Acceptance Criteria**:

- [ ] Weighted round-robin implementation respects server weights
- [ ] Weight of 0 excludes server from rotation
- [ ] Unhealthy servers excluded regardless of weight
- [ ] Distribution approximately matches weight ratios over time
- [ ] Thread-safe for concurrent queries
- [ ] Unit tests verify proportional distribution
- [ ] Configuration documented

**Tasks**:

- Implement `WeightedRouter` in `pkg/routing/weighted.go`
- Register in router factory
- Add integration with health provider
- Write unit tests with statistical distribution verification
- Update configuration documentation
- Add example config

**Algorithm Notes**:

Weighted round-robin using a virtual server approach: server with weight 100 gets 2x the selections of server with weight 50. Track cumulative weights and rotate through expanded list.

```go
// Example: servers with weights [100, 50, 150] 
// Normalized selections per cycle: [2, 1, 3] (GCD-based)
```

**Definition of Done**:

- Weighted routing produces proportional distribution (within 10% over 100 queries)
- Zero-weight servers never selected
- 90%+ test coverage

---

### Story 2: Active/Standby Routing Algorithm

**Priority**: Critical  
**Estimate**: 5 story points

**Description**:  
As an operator, I need traffic to go to a primary server/region until it fails, then failover to secondary, so that I have predictable traffic patterns and clear failover behavior.

**Acceptance Criteria**:

- [ ] Failover router selects first healthy server in priority order
- [ ] When primary recovers, traffic returns to primary (configurable)
- [ ] Supports multiple fallback levels (primary → secondary → tertiary)
- [ ] Clear logging of failover events
- [ ] Metric tracking active server and failover count
- [ ] Configuration via ordered list
- [ ] Unit tests for failover and recovery scenarios

**Tasks**:

- Implement `FailoverRouter` in `pkg/routing/failover.go`
- Add `failover_order` configuration to domains
- Add `return_to_primary` configuration option (default: true)
- Register in router factory
- Add metrics for failover events
- Write unit tests
- Update documentation

**Configuration Example**:

```yaml
domains:
  - name: critical.example.com
    routing_algorithm: failover
    failover_order:
      - us-east-primary
      - us-west-secondary  
      - eu-tertiary
    return_to_primary: true
```

**Definition of Done**:

- Failover works as specified
- Recovery to primary is configurable
- Metrics track failover events
- 90%+ test coverage

---

### Story 3: TCP Health Check Implementation

**Priority**: High  
**Estimate**: 3 story points

**Description**:  
As an operator, I need to health check TCP services (databases, custom protocols) so that I can use OpenGSLB for non-HTTP backends.

**Acceptance Criteria**:

- [ ] TCP health check implementation complete
- [ ] Successful TCP connect within timeout = healthy
- [ ] Connection refused or timeout = unhealthy
- [ ] Configurable timeout
- [ ] Unit tests with mock TCP servers
- [ ] Configuration documented
- [ ] Example configuration provided

**Tasks**:

- Implement `TCPChecker` in `pkg/health/tcp.go`
- Add `type: tcp` support in configuration
- Register TCP checker in health manager
- Write unit tests
- Update configuration documentation

**Package Addition**:

```
pkg/health/
├── ...existing...
└── tcp.go          # TCP health check implementation
```

**Definition of Done**:

- TCP health checks work for connectivity verification
- Proper timeout handling
- 90%+ test coverage

---

### Story 4: Configuration Hot-Reload (SIGHUP)

**Priority**: High  
**Estimate**: 8 story points

**Description**:  
As an operator, I need to reload configuration without restarting the application so that I can add/remove servers and domains without disrupting service.

**Acceptance Criteria**:

- [ ] SIGHUP triggers configuration reload
- [ ] New configuration validated before applying
- [ ] Invalid configuration rejected with error log (old config retained)
- [ ] Domains can be added/removed
- [ ] Servers can be added/removed from regions
- [ ] Health checks start/stop for added/removed servers
- [ ] Reload events logged with before/after summary
- [ ] Metric tracking reload attempts and success/failure
- [ ] In-flight DNS queries not disrupted

**Tasks**:

- Add signal handler for SIGHUP in main.go
- Create `Reload(cfg *Config)` method on Application
- Implement atomic config swap in DNS handler
- Implement health manager reconfiguration
- Add reload metrics
- Write integration test for reload
- Update documentation with reload instructions

**Implementation Notes**:

- Parse and validate new config first
- Swap atomically using sync/atomic or mutex
- Health manager: stop removed servers, start added servers
- Log diff between old and new config

**Definition of Done**:

- SIGHUP reloads configuration
- Invalid configs rejected safely
- No query disruption during reload
- Reload logged and metricsed

---

### Story 5: AAAA Record Support

**Priority**: Medium  
**Estimate**: 3 story points

**Description**:  
As an operator, I need IPv6 support so that clients can resolve domains to IPv6 addresses.

**Acceptance Criteria**:

- [ ] AAAA queries return IPv6 addresses
- [ ] Servers can be configured with IPv6 addresses
- [ ] Mixed IPv4/IPv6 server pools supported
- [ ] A query returns only IPv4, AAAA returns only IPv6
- [ ] Unit tests for AAAA handling

**Tasks**:

- Update DNS handler for AAAA query type
- Update server configuration to detect address type
- Filter servers by address family for query type
- Write unit tests
- Update documentation

**Configuration Example**:

```yaml
servers:
  - address: "10.0.1.10"      # IPv4
    port: 80
  - address: "2001:db8::1"    # IPv6
    port: 80
```

**Definition of Done**:

- AAAA queries work
- IPv4/IPv6 segregation correct
- 90%+ test coverage

---

### Story 6: Health Check Status API Endpoint

**Priority**: Medium  
**Estimate**: 3 story points

**Description**:  
As an operator, I need an HTTP endpoint to view current health status so that I can debug and monitor without parsing logs.

**Acceptance Criteria**:

- [ ] GET /health/servers returns JSON with all server statuses
- [ ] Includes: server address, region, healthy boolean, last check time, consecutive failures
- [ ] Endpoint runs on metrics port (or configurable separate port)
- [ ] Response is machine-parseable JSON
- [ ] Documentation includes endpoint details

**Tasks**:

- Add HTTP handler in `pkg/api/health.go` (new package)
- Wire into application startup
- Create response struct matching health manager data
- Write unit tests
- Document endpoint

**Response Example**:

```json
{
  "servers": [
    {
      "address": "10.0.1.10:80",
      "region": "us-east-1",
      "healthy": true,
      "last_check": "2025-01-15T10:30:00Z",
      "consecutive_failures": 0,
      "consecutive_successes": 5
    }
  ]
}
```

**Definition of Done**:

- Endpoint returns accurate health data
- JSON format documented
- 90%+ test coverage

---

### Story 7: Integration Test Suite Enhancement

**Priority**: Medium  
**Estimate**: 3 story points

**Description**:  
As a developer, I need expanded integration tests covering new Sprint 3 features so that regressions are caught automatically.

**Acceptance Criteria**:

- [ ] Integration test for weighted routing distribution
- [ ] Integration test for failover behavior
- [ ] Integration test for TCP health checks
- [ ] Integration test for configuration reload
- [ ] Tests run in CI pipeline
- [ ] Manual test script updated

**Tasks**:

- Add weighted routing scenario to integration tests
- Add failover scenario to integration tests
- Add TCP health check scenario
- Add reload scenario (send SIGHUP, verify change)
- Update `scripts/manual-integration-test.sh`
- Verify CI runs new tests

**Definition of Done**:

- All new features have integration test coverage
- CI passes with new tests
- Manual test script covers new features

---

### Story 8: Documentation Updates

**Priority**: Medium  
**Estimate**: 2 story points

**Description**:  
As a user, I need documentation for all Sprint 3 features so that I can use them effectively.

**Acceptance Criteria**:

- [ ] Weighted routing documented with examples
- [ ] Active/Standby routing documented with examples
- [ ] TCP health checks documented
- [ ] Hot reload documented with operational guidance
- [ ] AAAA records documented
- [ ] Health status endpoint documented
- [ ] PROGRESS.md updated

**Tasks**:

- Update docs/configuration.md with new options
- Add routing algorithm comparison section
- Document reload behavior and best practices
- Add health endpoint to metrics.md or new api.md
- Update PROGRESS.md
- Review and update README if needed

**Definition of Done**:

- All Sprint 3 features documented
- Examples provided for each feature
- PROGRESS.md reflects Sprint 3 completion

---

## Sprint Backlog Summary

### Committed (32 story points):

| # | Story | Points |
|---|-------|--------|
| 1 | Weighted Routing Algorithm | 5 |
| 2 | Active/Standby Routing Algorithm | 5 |
| 3 | TCP Health Check Implementation | 3 |
| 4 | Configuration Hot-Reload (SIGHUP) | 8 |
| 5 | AAAA Record Support | 3 |
| 6 | Health Check Status API Endpoint | 3 |
| 7 | Integration Test Suite Enhancement | 3 |
| 8 | Documentation Updates | 2 |

**Total Committed**: 32 story points

Reduced from Sprint 2's 42 points to account for increased complexity (hot-reload is non-trivial) and to leave room for addressing any Sprint 2 technical debt that surfaces.

---

## Technical Decisions

### Decision 1: Hot-Reload Scope

**Status**: Needs Discussion  
**Options**:

- Full reload: All configuration can change
- Partial reload: Only servers/regions, not DNS listen address
- Additive only: Can add but not remove

**Recommendation**: Partial reload—servers, regions, domains can change; DNS listen address and metrics port require restart  
**Rationale**: Changing listen addresses mid-flight is complex and rarely needed

### Decision 2: Failover Return-to-Primary Behavior

**Status**: Needs Discussion  
**Options**:

- Always return to primary when healthy (default)
- Sticky to current until it fails
- Configurable per domain

**Recommendation**: Configurable with default return-to-primary  
**Rationale**: Different use cases need different behavior

### Decision 3: Health Status Endpoint Location

**Status**: Needs Discussion  
**Options**:

- Same port as Prometheus metrics
- Separate API port (new config option)
- Both (different paths on metrics port)

**Recommendation**: Same port as metrics, path `/health/servers`  
**Rationale**: Simpler configuration, single port to expose

---

## Package Layout After Sprint 3

```
OpenGSLB/
├── cmd/
│   └── opengslb/
│       └── main.go
├── pkg/
│   ├── api/                  # NEW
│   │   ├── health.go         # Health status endpoint
│   │   └── api_test.go
│   ├── config/
│   │   ├── config.go
│   │   ├── types.go          # Updated for failover config
│   │   ├── validator.go
│   │   └── config_test.go
│   ├── dns/
│   │   ├── server.go
│   │   ├── handler.go        # Updated for AAAA, reload
│   │   ├── registry.go
│   │   └── dns_test.go
│   ├── health/
│   │   ├── checker.go
│   │   ├── http.go
│   │   ├── tcp.go            # NEW
│   │   ├── manager.go        # Updated for reload
│   │   ├── status.go
│   │   └── health_test.go
│   ├── routing/
│   │   ├── router.go
│   │   ├── roundrobin.go
│   │   ├── weighted.go       # NEW
│   │   ├── failover.go       # NEW
│   │   ├── factory.go        # Updated
│   │   └── routing_test.go
│   ├── logging/
│   ├── metrics/
│   └── version/
├── config/
│   ├── example.yaml          # Updated with new features
│   ├── example-weighted.yaml # NEW
│   └── example-failover.yaml # NEW
├── docs/
│   ├── configuration.md      # Updated
│   ├── api.md                # NEW
│   └── ...
└── test/
    └── integration/
        └── integration_test.go  # Updated
```

---

## Dependencies

### New Dependencies

None expected—all features implementable with existing dependencies.

### Internal Dependencies

- Story 4 (hot-reload) should be started after Stories 1-3 are stable
- Story 7 (integration tests) depends on Stories 1-4 completion
- Story 8 (documentation) can parallelize with implementation

---

## Risks & Mitigation

### Risk 1: Hot-Reload Complexity

**Probability**: Medium  
**Impact**: High  
**Mitigation**:

- Start with simpler scope (servers only)
- Extensive unit testing of reload paths
- Manual testing with various config change scenarios

### Risk 2: Weighted Distribution Statistical Testing

**Probability**: Low  
**Impact**: Medium  
**Mitigation**:

- Use large sample sizes (1000+ queries)
- Accept reasonable tolerance (±10%)
- Seed random for reproducible tests

### Risk 3: Integration Test Flakiness

**Probability**: Medium  
**Impact**: Low  
**Mitigation**:

- Adequate sleep/wait times for health check cycles
- Retry logic where appropriate
- Clear test isolation

---

## Sprint Schedule

### Week 1

**Days 1-2**:

- Story 1: Weighted Routing Algorithm
- Story 3: TCP Health Check Implementation
- Decision: Hot-reload scope

**Days 3-5**:

- Story 2: Active/Standby Routing Algorithm
- Story 5: AAAA Record Support
- Begin Story 4: Hot-Reload (design and initial implementation)

### Week 2

**Days 1-3**:

- Story 4: Complete Hot-Reload
- Story 6: Health Check Status API Endpoint

**Days 4-5**:

- Story 7: Integration Test Suite Enhancement
- Story 8: Documentation Updates
- Sprint review preparation

---

## Success Criteria

### Sprint Success

- [ ] All 8 stories completed
- [ ] Three routing algorithms available (round-robin, weighted, failover)
- [ ] Two health check types available (HTTP, TCP)
- [ ] Configuration reloadable without restart
- [ ] IPv6 support functional

### Quality Metrics

- Unit test coverage >85% overall
- All integration tests passing
- No critical bugs in main branch
- Documentation complete for all features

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
- [ ] Code reviewed and approved
- [ ] Unit tests written and passing (>85% coverage for new code)
- [ ] Integration tests updated if applicable
- [ ] Documentation updated
- [ ] Merged to main branch
- [ ] CI pipeline passes

## Definition of Done (for sprint)

Sprint is done when:

- [ ] All committed stories meet DoD
- [ ] Sprint goal achieved
- [ ] End-to-end integration test passes
- [ ] Docker image builds and runs with new features
- [ ] Documentation updated
- [ ] PROGRESS.md reflects current state
- [ ] Retrospective completed

---

## Post-Sprint 3 Preview (Sprint 4)

Based on roadmap, Sprint 4 will likely focus on:

- Geolocation routing (requires GeoIP database decision)
- Latency-based routing
- Grafana dashboard templates
- Operational runbooks
- Configuration includes (multi-file config)

---

## References

- [ARCHITECTURE_DECISIONS.md](./ARCHITECTURE_DECISIONS.md) - Technical decisions
- [CODE_CONVENTIONS.md](./CODE_CONVENTIONS.md) - Coding standards
- [WORKFLOW_GUIDE.md](./WORKFLOW_GUIDE.md) - Development workflow
- [PROGRESS.md](./PROGRESS.md) - Current project status
- [docs/roadmap/future-features.md](./docs/roadmap/future-features.md) - Feature roadmap

---

**Document Version**: 1.0  
**Last Updated**: [Date]  
**Sprint Master**: Logan Ross  
**Product Owner**: Logan Ross
