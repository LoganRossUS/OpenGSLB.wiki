# Sprint 4 Planning - OpenGSLB Monitoring & Operations

## Sprint Overview

**Sprint Duration**: 2 weeks  
**Sprint Goal**: Enhance operational capabilities with geolocation routing, observability tooling, and production-readiness features  
**Sprint Dates**: [Add your dates]

## Sprint Context

Sprint 3 delivered a feature-complete GSLB system with three routing algorithms, multiple health check types, configuration hot-reload, and a health status API. Sprint 4 focuses on operational maturity—making OpenGSLB easier to monitor, debug, and deploy in production environments.

### What We Have Now

- DNS server (A/AAAA records, UDP/TCP)
- Three routing algorithms (round-robin, weighted, failover)
- Two health check types (HTTP/HTTPS, TCP)
- Configuration hot-reload via SIGHUP
- Prometheus metrics endpoint
- Health status REST API
- Structured logging (JSON/text)
- Docker deployment

### What Users Need Next

Based on roadmap and user feedback:

1. **Geolocation routing** - Route to nearest datacenter
2. **Grafana dashboards** - Pre-built monitoring dashboards
3. **Configuration includes** - Multi-file configuration support
4. **Operational runbooks** - Production deployment guidance
5. **Enhanced observability** - Better debugging and monitoring tools

---

## User Stories

### Story 1: Geolocation Routing Algorithm

**Priority**: Critical  
**Estimate**: 8 story points

**Description**:  
As an operator, I need to route clients to the nearest datacenter based on their IP address so that latency is minimized for global users.

**Acceptance Criteria**:

- [ ] GeoIP database integration (MaxMind GeoLite2 or similar)
- [ ] Geolocation router implementation
- [ ] Region-to-country/continent mapping configuration
- [ ] Fallback to round-robin when geo lookup fails
- [ ] Graceful handling of private/unroutable IPs
- [ ] GeoIP database update mechanism documented
- [ ] Unit tests with mock geo lookups
- [ ] Integration test verifying geo-based routing

**Tasks**:

- Research and select GeoIP database (MaxMind GeoLite2-Country recommended)
- Add `oschwald/geoip2-golang` dependency
- Implement `GeoRouter` in `pkg/routing/geo.go`
- Create region-to-location mapping configuration
- Add `routing_algorithm: geolocation` support
- Implement database loading and caching
- Write unit tests with mock database
- Document GeoIP database setup and updates
- Add example configuration

**Configuration Example**:

```yaml
geolocation:
  database_path: "/var/lib/opengslb/GeoLite2-Country.mmdb"
  default_region: us-east-1  # Fallback when lookup fails

regions:
  - name: us-east-1
    countries: ["US", "CA", "MX"]  # North America
    continents: ["NA"]
  - name: eu-west-1
    countries: ["GB", "DE", "FR", "ES", "IT"]
    continents: ["EU"]
  - name: ap-southeast-1
    continents: ["AS", "OC"]  # Asia-Pacific

domains:
  - name: global.example.com
    routing_algorithm: geolocation
    regions: [us-east-1, eu-west-1, ap-southeast-1]
```

**Technical Notes**:

- GeoLite2-Country is free with registration (MaxMind license)
- Database updates monthly; document update process
- Cache database in memory for performance
- Consider EDNS Client Subnet for future (not this sprint)

**Definition of Done**:

- Geolocation routing works for configured regions
- Unknown locations fall back gracefully
- Database loading documented
- 85%+ test coverage

---

### Story 2: Grafana Dashboard Templates

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
As an operator, I need pre-built Grafana dashboards so that I can quickly visualize OpenGSLB health and performance.

**Acceptance Criteria**:

- [ ] Overview dashboard (query rate, error rate, latency, healthy servers)
- [ ] Health check dashboard (per-region, per-server status)
- [ ] Routing decisions dashboard (algorithm distribution, failover events)
- [ ] Dashboards exported as JSON for easy import
- [ ] Dashboard documentation with screenshots
- [ ] Variables for filtering by domain/region
- [ ] Alert annotations integrated

**Tasks**:

- Create overview dashboard in Grafana
- Create health check detail dashboard
- Create routing analysis dashboard
- Export dashboards as JSON to `grafana/dashboards/`
- Add provisioning configuration example
- Document dashboard installation
- Add screenshots to documentation
- Test dashboards with sample data

**Dashboard Panels (Overview)**:

- DNS Queries per Second (rate)
- Query Latency (p50, p95, p99)
- Error Rate (%)
- Healthy Servers by Region (gauge)
- Recent Config Reloads (annotations)
- Top Queried Domains (table)

**Dashboard Panels (Health)**:

- Server Health Status (status map)
- Health Check Duration by Server
- Consecutive Failures (heatmap)
- Health State Changes (timeline)

**Dashboard Panels (Routing)**:

- Routing Decisions by Algorithm (pie)
- Server Selection Distribution (bar)
- Failover Events (annotations)
- Weighted Distribution Accuracy

**File Structure**:

```
grafana/
├── dashboards/
│   ├── opengslb-overview.json
│   ├── opengslb-health.json
│   └── opengslb-routing.json
├── provisioning/
│   └── dashboards.yaml
└── README.md
```

**Definition of Done**:

- Three dashboards importable into Grafana
- Dashboards work with default metric names
- Documentation with installation steps
- Screenshots in documentation

---

### Story 3: Configuration File Includes

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
As an operator with many domains, I need to split configuration across multiple files so that different teams can manage their own domains independently.

**Acceptance Criteria**:

- [ ] `includes` directive in main configuration
- [ ] Glob pattern support (`regions/*.yaml`)
- [ ] Included files merged into main config
- [ ] Validation of merged configuration
- [ ] Same security checks on included files
- [ ] Circular include detection
- [ ] Clear error messages with file:line context
- [ ] Hot-reload works with includes
- [ ] Unit tests for include functionality
- [ ] Documentation with examples

**Tasks**:

- Add `Includes []string` to config types
- Implement glob expansion in config loader
- Implement file merging logic (append to slices)
- Add circular include detection
- Enhance error messages with source file context
- Update validation to work on merged config
- Ensure hot-reload re-reads all included files
- Write unit tests
- Update configuration documentation
- Add example multi-file configuration

**Configuration Example**:

```yaml
# /etc/opengslb/config.yaml
dns:
  listen_address: ":53"
  default_ttl: 60

logging:
  level: info
  format: json

metrics:
  enabled: true
  address: ":9090"

includes:
  - regions/*.yaml
  - domains/*.yaml
```

```yaml
# /etc/opengslb/regions/us-east.yaml
regions:
  - name: us-east-1
    servers:
      - address: "10.0.1.10"
        port: 80
    health_check:
      type: http
      interval: 30s
      timeout: 5s
      path: /health
```

```yaml
# /etc/opengslb/domains/app.yaml
domains:
  - name: app.example.com
    routing_algorithm: weighted
    regions: [us-east-1, us-west-2]
```

**Merge Semantics**:

- `regions` arrays are concatenated
- `domains` arrays are concatenated
- Top-level scalars (dns, logging, metrics) use main file only
- Duplicate region/domain names cause validation error

**Definition of Done**:

- Multi-file configuration works
- Hot-reload handles included files
- Error messages show source file
- 90%+ test coverage on include logic

---

### Story 4: Operational Runbooks

**Priority**: High  
**Estimate**: 3 story points

**Description**:  
As an operator, I need runbooks documenting common operational procedures so that I can deploy and maintain OpenGSLB in production.

**Acceptance Criteria**:

- [ ] Deployment runbook (bare metal, Docker, systemd)
- [ ] Upgrade/rollback procedures
- [ ] Backup and restore procedures
- [ ] Incident response playbook
- [ ] Capacity planning guidelines
- [ ] Security hardening checklist
- [ ] Monitoring and alerting setup guide

**Tasks**:

- Create `docs/operations/` directory
- Write deployment runbook
- Write upgrade procedures
- Write incident response playbook
- Write capacity planning guide
- Consolidate security guidance
- Review and test all procedures
- Add runbook links to main documentation

**Document Structure**:

```
docs/operations/
├── deployment.md        # Installation and deployment
├── upgrades.md          # Version upgrades and rollbacks
├── backup-restore.md    # Configuration backup/restore
├── incident-response.md # Troubleshooting playbook
├── capacity-planning.md # Sizing and scaling guidance
├── security-checklist.md # Production hardening
└── monitoring-setup.md  # Prometheus/Grafana setup
```

**Deployment Runbook Topics**:

- Prerequisites and system requirements
- Installation methods (binary, Docker, package)
- systemd service configuration
- Log rotation setup
- Firewall configuration
- Health check verification
- Initial smoke tests

**Incident Response Topics**:

- All servers unhealthy
- High query latency
- Configuration reload failures
- Memory/CPU issues
- DNS resolution failures
- Failover not triggering

**Definition of Done**:

- All runbooks complete and reviewed
- Procedures tested on fresh environment
- Links added to main documentation

---

### Story 5: Latency-Based Routing Algorithm

**Priority**: Medium  
**Estimate**: 5 story points

**Description**:  
As an operator, I need to route traffic to the server with the lowest measured latency so that users get optimal performance.

**Acceptance Criteria**:

- [ ] Latency router uses health check latency data
- [ ] Configurable latency threshold for selection
- [ ] Fallback when latency data unavailable
- [ ] Latency smoothing (exponential moving average)
- [ ] Unit tests for latency-based selection
- [ ] Documentation with use cases

**Tasks**:

- Expose latency data from health manager
- Implement `LatencyRouter` in `pkg/routing/latency.go`
- Add latency smoothing to reduce flapping
- Add `routing_algorithm: latency` support
- Write unit tests
- Update configuration documentation
- Add example configuration

**Configuration Example**:

```yaml
domains:
  - name: perf-critical.example.com
    routing_algorithm: latency
    regions: [us-east-1, us-west-2, eu-west-1]
    latency_config:
      smoothing_factor: 0.3  # EMA alpha (0-1)
      max_latency_ms: 500    # Exclude servers above this
```

**Algorithm**:

1. Get latency for all healthy servers (from health checks)
2. Apply exponential moving average smoothing
3. Select server with lowest smoothed latency
4. If no latency data, fall back to round-robin

**Definition of Done**:

- Latency routing selects lowest-latency server
- Smoothing prevents excessive flapping
- 85%+ test coverage

---

### Story 6: CLI Health Check Tool

**Priority**: Medium  
**Estimate**: 3 story points

**Description**:  
As an operator, I need a CLI tool to query OpenGSLB status so that I can debug issues without parsing JSON manually.

**Acceptance Criteria**:

- [ ] `opengslb-cli status` shows overall health
- [ ] `opengslb-cli servers` lists servers with health
- [ ] `opengslb-cli domains` lists configured domains
- [ ] `opengslb-cli config validate` validates config file
- [ ] Human-readable and JSON output formats
- [ ] Connects to API endpoint
- [ ] Documentation for CLI usage

**Tasks**:

- Create `cmd/opengslb-cli/` directory
- Implement `status` command
- Implement `servers` command
- Implement `domains` command
- Implement `config validate` command
- Add `--json` flag for machine-readable output
- Add `--api` flag for API endpoint configuration
- Write usage documentation
- Add to Makefile build targets

**Usage Examples**:

```bash
# Overall status
$ opengslb-cli status
OpenGSLB Status: Healthy
  Domains: 5 configured
  Servers: 12 total, 11 healthy
  Uptime: 3d 4h 12m

# List servers
$ opengslb-cli servers
REGION       SERVER          STATUS    LATENCY  FAILURES
us-east-1    10.0.1.10:80    healthy   45ms     0
us-east-1    10.0.1.11:80    healthy   52ms     0
us-west-2    10.0.2.10:80    unhealthy -        3

# Validate config
$ opengslb-cli config validate --config /etc/opengslb/config.yaml
Configuration valid.

# JSON output
$ opengslb-cli servers --json
{"servers":[...]}
```

**Definition of Done**:

- CLI tool builds and runs
- All commands functional
- Documentation complete
- Added to release artifacts

---

### Story 7: Enhanced Health Check Logging

**Priority**: Medium  
**Estimate**: 2 story points

**Description**:  
As an operator debugging health issues, I need detailed health check logs so that I can understand why servers are marked unhealthy.

**Acceptance Criteria**:

- [ ] Health state transitions logged (healthy→unhealthy, unhealthy→healthy)
- [ ] Failed health check details logged (error message, response code)
- [ ] Configurable health check log level
- [ ] Log includes server, region, check type, duration
- [ ] Excessive logging avoided (not every successful check)

**Tasks**:

- Add transition logging to health manager
- Add failure detail logging to checkers
- Add `health_check_log_level` configuration option
- Review and adjust log levels
- Update logging documentation

**Log Examples**:

```
level=WARN msg="server health changed" server="10.0.1.10:80" region="us-east-1" old_status="healthy" new_status="unhealthy" consecutive_failures=3 last_error="connection refused"

level=INFO msg="server health changed" server="10.0.1.10:80" region="us-east-1" old_status="unhealthy" new_status="healthy" consecutive_successes=2

level=DEBUG msg="health check failed" server="10.0.1.10:80" check_type="http" duration_ms=5023 error="timeout"
```

**Definition of Done**:

- State transitions logged at WARN/INFO
- Failure details available at DEBUG
- No log spam during normal operation

---

### Story 8: Documentation Polish & Release Prep

**Priority**: Medium  
**Estimate**: 2 story points

**Description**:  
As a user evaluating OpenGSLB, I need polished documentation so that I can understand capabilities and get started quickly.

**Acceptance Criteria**:

- [ ] README reviewed and updated
- [ ] All docs reviewed for accuracy
- [ ] Changelog created/updated
- [ ] Version bumped appropriately
- [ ] Release notes drafted
- [ ] Example configurations reviewed
- [ ] Screenshots/diagrams updated
- [ ] Broken links fixed

**Tasks**:

- Review all documentation for Sprint 4 features
- Create/update CHANGELOG.md
- Review README for completeness
- Add architecture diagram if missing
- Verify all example configurations work
- Check all internal links
- Draft release notes for v0.3.0 (or appropriate version)
- Update version in code

**Definition of Done**:

- All documentation current and accurate
- CHANGELOG updated
- Ready for release tagging

---

## Sprint Backlog Summary

### Committed (33 story points):

| # | Story | Points | Priority |
|---|-------|--------|----------|
| 1 | Geolocation Routing Algorithm | 8 | Critical |
| 2 | Grafana Dashboard Templates | 5 | High |
| 3 | Configuration File Includes | 5 | High |
| 4 | Operational Runbooks | 3 | High |
| 5 | Latency-Based Routing Algorithm | 5 | Medium |
| 6 | CLI Health Check Tool | 3 | Medium |
| 7 | Enhanced Health Check Logging | 2 | Medium |
| 8 | Documentation Polish & Release Prep | 2 | Medium |

**Total Committed**: 33 story points

---

## Technical Decisions

### Decision 1: GeoIP Database Selection

**Status**: Needs Discussion  
**Options**:

- MaxMind GeoLite2-Country (free, requires registration, monthly updates)
- MaxMind GeoLite2-City (free, more detailed, larger file)
- IP2Location LITE (free, different format)
- DB-IP Lite (free, CC-BY license)

**Recommendation**: MaxMind GeoLite2-Country  
**Rationale**: 
- Industry standard
- Excellent Go library (`oschwald/geoip2-golang`)
- Country-level sufficient for region routing
- Smaller database size (~5MB vs ~70MB for City)

**Decision Date**: Sprint Day 1

### Decision 2: Include Merge Semantics

**Status**: Needs Discussion  
**Options**:

- Append only (arrays concatenated, no overrides)
- Last-wins (later includes override earlier)
- Explicit merge keys

**Recommendation**: Append only  
**Rationale**: Simpler, predictable, prevents accidental overrides

**Decision Date**: Sprint Day 2

### Decision 3: CLI Tool Packaging

**Status**: Needs Discussion  
**Options**:

- Separate binary (`opengslb-cli`)
- Subcommand of main binary (`opengslb cli status`)
- Both

**Recommendation**: Separate binary  
**Rationale**: 
- Smaller deployment for servers (don't need CLI)
- Cleaner separation of concerns
- Can install CLI on operator workstations only

**Decision Date**: Sprint Day 3

---

## Dependencies

### New Dependencies

```go
// go.mod additions
require (
    github.com/oschwald/geoip2-golang v1.9.0  // GeoIP database reader
    github.com/spf13/cobra v1.8.0              // CLI framework (for opengslb-cli)
)
```

### External Dependencies

- MaxMind GeoLite2 database (requires free registration)
- Grafana instance for dashboard testing

---

## Package Layout After Sprint 4

```
OpenGSLB/
├── cmd/
│   ├── opengslb/
│   │   └── main.go
│   └── opengslb-cli/          # NEW
│       ├── main.go
│       ├── cmd/
│       │   ├── root.go
│       │   ├── status.go
│       │   ├── servers.go
│       │   ├── domains.go
│       │   └── config.go
│       └── output/
│           └── formatter.go
├── pkg/
│   ├── config/
│   │   ├── config.go
│   │   ├── includes.go        # NEW
│   │   └── ...
│   ├── routing/
│   │   ├── geo.go             # NEW
│   │   ├── latency.go         # NEW
│   │   └── ...
│   └── ...
├── grafana/                    # NEW
│   ├── dashboards/
│   │   ├── opengslb-overview.json
│   │   ├── opengslb-health.json
│   │   └── opengslb-routing.json
│   ├── provisioning/
│   │   └── dashboards.yaml
│   └── README.md
├── docs/
│   ├── operations/             # NEW
│   │   ├── deployment.md
│   │   ├── upgrades.md
│   │   ├── incident-response.md
│   │   └── ...
│   └── ...
└── ...
```

---

## Sprint Schedule

### Week 1

**Days 1-2**:
- Story 1: Geolocation Routing (start)
- Decision: GeoIP database selection
- Decision: Include merge semantics

**Days 3-5**:
- Story 1: Geolocation Routing (complete)
- Story 3: Configuration File Includes
- Decision: CLI tool packaging

### Week 2

**Days 1-2**:
- Story 2: Grafana Dashboard Templates
- Story 5: Latency-Based Routing

**Days 3-4**:
- Story 4: Operational Runbooks
- Story 6: CLI Health Check Tool
- Story 7: Enhanced Health Check Logging

**Day 5**:
- Story 8: Documentation Polish
- Integration testing
- Sprint review preparation

---

## Risks & Mitigation

### Risk 1: GeoIP Database Licensing

**Probability**: Low  
**Impact**: Medium  
**Mitigation**:
- Use GeoLite2 (free tier)
- Document license requirements clearly
- Provide instructions for users with commercial license

### Risk 2: Grafana Version Compatibility

**Probability**: Medium  
**Impact**: Low  
**Mitigation**:
- Target Grafana 9.x+ (current stable)
- Test on multiple versions
- Document minimum version requirements

### Risk 3: Configuration Includes Complexity

**Probability**: Medium  
**Impact**: Medium  
**Mitigation**:
- Start with simple append semantics
- Comprehensive error messages
- Extensive testing of edge cases

### Risk 4: Scope Creep

**Probability**: Medium  
**Impact**: Medium  
**Mitigation**:
- Strict story acceptance criteria
- Defer enhancements to Sprint 5
- Focus on operational value over features

---

## Success Criteria

### Sprint Success

- [ ] All 8 stories completed
- [ ] Geolocation routing functional
- [ ] Grafana dashboards importable
- [ ] Multi-file configuration works
- [ ] Runbooks reviewed and tested
- [ ] CLI tool functional

### Quality Metrics

- Unit test coverage >85% overall
- All integration tests passing
- No critical bugs in main branch
- Documentation complete for all features

### Operational Readiness

- [ ] Can deploy OpenGSLB using runbooks
- [ ] Can monitor using Grafana dashboards
- [ ] Can debug using CLI tool
- [ ] Can manage config across teams with includes

---

## Definition of Ready (for stories)

Stories are ready for development when:

- [ ] Acceptance criteria clearly defined
- [ ] Technical approach discussed
- [ ] Dependencies identified
- [ ] No blocking questions
- [ ] Estimated by team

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
- [ ] End-to-end testing complete
- [ ] Docker image builds with new features
- [ ] Documentation updated
- [ ] PROGRESS.md reflects current state
- [ ] Retrospective completed

---

## Post-Sprint 4 Preview (Sprint 5: Production Readiness)

Based on roadmap, Sprint 5 will likely focus on:

- EDNS Client Subnet (ECS) support for accurate geolocation
- High availability clustering (keepalived/VIP)
- Rate limiting and DDoS protection
- Security audit and penetration testing
- Performance benchmarking and optimization
- Kubernetes operator (stretch)

---

## References

- [ARCHITECTURE_DECISIONS.md](./docs/ARCHITECTURE_DECISIONS.md) - Technical decisions
- [CODE_CONVENTIONS.md](./CODE_CONVENTIONS.md) - Coding standards
- [WORKFLOW_GUIDE.md](./WORKFLOW_GUIDE.md) - Development workflow
- [PROGRESS.md](./docs/PROGRESS.md) - Current project status
- [docs/roadmap/future-features.md](./docs/roadmap/future-features.md) - Feature roadmap
- [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) - GeoIP database
- [Grafana Dashboard JSON Model](https://grafana.com/docs/grafana/latest/dashboards/json-model/) - Dashboard format

---

**Document Version**: 1.0  
**Last Updated**: December 2025  
**Sprint Master**: Logan Ross  
**Product Owner**: Logan Ross
