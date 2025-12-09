# Sprint 5 Planning - OpenGSLB Intelligence

## Sprint Overview

**Sprint Duration**: 2 weeks  
**Sprint Goal**: Add intelligent routing capabilities with geolocation and latency-based algorithms, operational tooling, and observability improvements  
**Sprint Dates**: [Add your dates]

## Sprint Context

Sprint 4 delivered the distributed architecture foundation—Raft consensus, gossip protocol, predictive health monitoring, and leader-only DNS serving. Sprint 5 builds on this foundation to add intelligent routing algorithms that leverage the distributed health data, along with operational tooling to manage and monitor the system.

### What We Have Now (Post-Sprint 4)

**Deployment Modes:**
- Standalone mode (single node, backward compatible)
- Cluster mode (3/5-node Raft consensus)

**Routing Algorithms:**
- Round-robin
- Weighted
- Active/Standby (Failover)

**Health Checking:**
- HTTP/HTTPS checks
- TCP checks
- Predictive health monitoring (agent-side)
- External veto (overwatch validation)
- Gossip-based health propagation

**Infrastructure:**
- Leader-only DNS serving
- Embedded KV store (bbolt standalone, Raft-replicated cluster)
- Configuration hot-reload (SIGHUP)
- Prometheus metrics
- Health status REST API

### What Users Need Next

1. **Geolocation routing** - Route clients to nearest datacenter
2. **Latency-based routing** - Route to fastest responding server
3. **Grafana dashboards** - Pre-built monitoring dashboards
4. **CLI management tool** - Operational command-line interface
5. **Configuration includes** - Multi-file configuration support

---

## User Stories

### Story 1: Geolocation Routing Algorithm

**Priority**: Critical  
**Estimate**: 8 story points

**Description**:  
As an operator, I need to route clients to the nearest datacenter based on their IP address so that latency is minimized for global users.

**Acceptance Criteria**:

- [ ] GeoIP database integration (MaxMind GeoLite2-Country)
- [ ] Geolocation router implementation in `pkg/routing/geo.go`
- [ ] Region-to-country/continent mapping configuration
- [ ] Fallback to default region when geo lookup fails
- [ ] Graceful handling of private/unroutable IPs
- [ ] Database loading with file watching for updates
- [ ] Unit tests with mock geo lookups
- [ ] Integration test verifying geo-based routing
- [ ] Documentation for GeoIP database setup

**Tasks**:

- Add `oschwald/geoip2-golang` dependency
- Implement `GeoRouter` in `pkg/routing/geo.go`
- Create region-to-location mapping in configuration
- Add `routing_algorithm: geolocation` support in factory
- Implement database loading and caching
- Add configuration validation for geo settings
- Write unit tests with mock database
- Write integration test
- Document GeoIP database setup and update process
- Add example configuration

**Configuration Example**:

```yaml
geolocation:
  database_path: "/var/lib/opengslb/GeoLite2-Country.mmdb"
  default_region: us-east-1  # Fallback when lookup fails

regions:
  - name: us-east-1
    countries: ["US", "CA", "MX"]
    continents: ["NA"]
    servers:
      - address: "10.0.1.10"
        port: 80
    health_check:
      type: http
      interval: 30s
      path: /health

  - name: eu-west-1
    countries: ["GB", "DE", "FR", "ES", "IT", "NL", "BE"]
    continents: ["EU"]
    servers:
      - address: "10.0.2.10"
        port: 80
    health_check:
      type: http
      interval: 30s
      path: /health

  - name: ap-southeast-1
    continents: ["AS", "OC"]
    servers:
      - address: "10.0.3.10"
        port: 80
    health_check:
      type: http
      interval: 30s
      path: /health

domains:
  - name: global.example.com
    routing_algorithm: geolocation
    regions: [us-east-1, eu-west-1, ap-southeast-1]
```

**Technical Notes**:

- GeoLite2-Country is free with MaxMind registration
- Database updates monthly; document update process
- Cache database in memory for performance
- In cluster mode, all nodes need the database file
- Consider EDNS Client Subnet for future enhancement (not this sprint)

**Definition of Done**:

- Geolocation routing correctly routes based on client IP
- Unknown/private IPs fall back to default region
- Database loading and error handling robust
- 85%+ test coverage

---

### Story 2: Latency-Based Routing Algorithm

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
As an operator, I need to route traffic to the server with the lowest measured latency so that users get optimal performance.

**Acceptance Criteria**:

- [ ] Latency router uses health check latency data
- [ ] Exponential moving average smoothing to prevent flapping
- [ ] Configurable smoothing factor
- [ ] Fallback to round-robin when latency data unavailable
- [ ] Maximum latency threshold (exclude slow servers)
- [ ] Works in both standalone and cluster modes
- [ ] Unit tests for latency-based selection
- [ ] Documentation with use cases

**Tasks**:

- Expose latency data from health manager via interface
- Implement `LatencyRouter` in `pkg/routing/latency.go`
- Add exponential moving average smoothing
- Add `routing_algorithm: latency` support in factory
- Handle edge cases (no data, all servers slow)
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
      smoothing_factor: 0.3    # EMA alpha (0-1), higher = more responsive
      max_latency_ms: 500      # Exclude servers above this threshold
      min_samples: 3           # Require N samples before using latency data
```

**Algorithm**:

```
1. Get latency for all healthy servers (from health checks)
2. Apply exponential moving average: EMA = α * current + (1-α) * previous
3. Filter out servers exceeding max_latency_ms
4. Select server with lowest smoothed latency
5. If insufficient data, fall back to round-robin
```

**Cluster Mode Considerations**:

- Each node measures latency from its own perspective
- Gossip propagates latency data across cluster
- Leader uses aggregated latency (average or minimum from all nodes)

**Definition of Done**:

- Latency routing selects lowest-latency healthy server
- Smoothing prevents excessive flapping
- Graceful fallback when data unavailable
- 85%+ test coverage

---

### Story 3: Grafana Dashboard Templates

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
As an operator, I need pre-built Grafana dashboards so that I can quickly visualize OpenGSLB health and performance.

**Acceptance Criteria**:

- [ ] Overview dashboard (query rate, error rate, latency, healthy servers)
- [ ] Health check dashboard (per-region, per-server status)
- [ ] Routing decisions dashboard (algorithm distribution, failover events)
- [ ] Cluster dashboard (leader status, Raft health, gossip metrics)
- [ ] Dashboards exported as JSON for easy import
- [ ] Dashboard variables for filtering (domain, region, server)
- [ ] Documentation with screenshots
- [ ] Provisioning configuration example

**Tasks**:

- Create overview dashboard in Grafana
- Create health check detail dashboard
- Create routing analysis dashboard
- Create cluster status dashboard
- Export dashboards as JSON to `grafana/dashboards/`
- Add provisioning configuration example
- Document dashboard installation
- Add screenshots to documentation
- Test dashboards with live metrics

**Dashboard Panels - Overview**:

| Panel | Type | Metrics |
|-------|------|---------|
| DNS Queries/sec | Graph | `rate(opengslb_dns_queries_total[5m])` |
| Query Latency | Heatmap | `opengslb_dns_query_duration_seconds` |
| Error Rate | Gauge | `rate(opengslb_dns_queries_total{status="error"}[5m])` |
| Healthy Servers | Stat | `opengslb_health_servers_healthy` |
| Config Reloads | Annotation | `opengslb_config_reload_total` |
| Top Domains | Table | `topk(10, sum by (domain) (rate(opengslb_dns_queries_total[5m])))` |

**Dashboard Panels - Health**:

| Panel | Type | Metrics |
|-------|------|---------|
| Server Health Map | Status map | `opengslb_health_check_up` |
| Health Check Duration | Graph | `opengslb_health_check_duration_seconds` |
| Consecutive Failures | Heatmap | `opengslb_health_consecutive_failures` |
| State Transitions | Timeline | Based on health change events |

**Dashboard Panels - Cluster**:

| Panel | Type | Metrics |
|-------|------|---------|
| Leader Status | Stat | `opengslb_cluster_is_leader` |
| Cluster Members | Table | `opengslb_cluster_members` |
| Raft Term | Stat | `opengslb_raft_term` |
| Gossip Members | Stat | `opengslb_gossip_members` |
| Predictive Signals | Graph | `opengslb_predictive_signals_total` |

**File Structure**:

```
grafana/
├── dashboards/
│   ├── opengslb-overview.json
│   ├── opengslb-health.json
│   ├── opengslb-routing.json
│   └── opengslb-cluster.json
├── provisioning/
│   └── dashboards.yaml
├── alerts/
│   └── opengslb-alerts.yaml
└── README.md
```

**Definition of Done**:

- Four dashboards importable into Grafana 9.x+
- Dashboards work with default Prometheus metric names
- Documentation with installation steps and screenshots
- Alert rules for critical conditions

---

### Story 4: CLI Management Tool

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
As an operator, I need a CLI tool to query OpenGSLB status and perform management tasks so that I can debug issues and manage the system without parsing JSON manually.

**Acceptance Criteria**:

- [ ] `opengslb-cli status` shows overall health
- [ ] `opengslb-cli servers` lists servers with health status
- [ ] `opengslb-cli domains` lists configured domains
- [ ] `opengslb-cli cluster` shows cluster status (cluster mode)
- [ ] `opengslb-cli config validate` validates configuration file
- [ ] Human-readable and JSON output formats (`--json` flag)
- [ ] Configurable API endpoint (`--api` flag)
- [ ] Shell completion support (bash, zsh, fish)
- [ ] Documentation for CLI usage

**Tasks**:

- Create `cmd/opengslb-cli/` directory structure
- Add `spf13/cobra` dependency for CLI framework
- Implement `status` command
- Implement `servers` command
- Implement `domains` command
- Implement `cluster` command
- Implement `config validate` command
- Add `--json` flag for machine-readable output
- Add `--api` flag for API endpoint configuration
- Generate shell completion scripts
- Write usage documentation
- Add to Makefile build targets
- Add to release artifacts

**Command Structure**:

```
opengslb-cli
├── status          # Overall system status
├── servers         # List servers with health
│   └── --region    # Filter by region
├── domains         # List configured domains
│   └── --verbose   # Show detailed routing info
├── cluster         # Cluster status (cluster mode only)
│   ├── members     # List cluster members
│   └── leader      # Show current leader
├── config
│   └── validate    # Validate configuration file
└── completion      # Generate shell completions
    ├── bash
    ├── zsh
    └── fish
```

**Usage Examples**:

```bash
# Overall status
$ opengslb-cli status
OpenGSLB Status: Healthy
  Mode:      cluster
  Role:      leader
  Domains:   5 configured
  Servers:   12 total, 11 healthy
  Uptime:    3d 4h 12m

# List servers
$ opengslb-cli servers
REGION       SERVER          STATUS    LATENCY  FAILURES
us-east-1    10.0.1.10:80    healthy   45ms     0
us-east-1    10.0.1.11:80    healthy   52ms     0
us-west-2    10.0.2.10:80    unhealthy -        3
eu-west-1    10.0.3.10:80    healthy   120ms    0

# List servers (JSON output)
$ opengslb-cli servers --json
{"servers":[{"address":"10.0.1.10:80","region":"us-east-1","healthy":true,...}]}

# Cluster status
$ opengslb-cli cluster
Cluster Status: Healthy
  Mode:       cluster
  This Node:  node-1 (leader)
  Members:    3
  Raft Term:  42

  NODE     ADDRESS           STATE     LAST CONTACT
  node-1   192.168.1.10:7000 leader    -
  node-2   192.168.1.11:7000 follower  125ms
  node-3   192.168.1.12:7000 follower  130ms

# Validate config
$ opengslb-cli config validate --config /etc/opengslb/config.yaml
Configuration valid.

# With errors
$ opengslb-cli config validate --config /etc/opengslb/config.yaml
Configuration invalid:
  - regions[0].servers[0].address: invalid IP address
  - domains[2].routing_algorithm: unknown algorithm "random"
```

**Definition of Done**:

- CLI tool builds as separate binary
- All commands functional
- JSON output parseable by jq
- Documentation complete
- Added to release artifacts

---

### Story 5: Configuration File Includes

**Priority**: Medium  
**Estimate**: 5 story points

**Description**:  
As an operator with many domains, I need to split configuration across multiple files so that different teams can manage their own domains independently.

**Acceptance Criteria**:

- [ ] `includes` directive in main configuration
- [ ] Glob pattern support (`regions/*.yaml`, `domains/**/*.yaml`)
- [ ] Included files merged into main config
- [ ] Validation of merged configuration
- [ ] Same permission checks on included files
- [ ] Circular include detection
- [ ] Clear error messages with file:line context
- [ ] Hot-reload works with includes (re-reads all files)
- [ ] Unit tests for include functionality
- [ ] Documentation with examples

**Tasks**:

- Add `Includes []string` to config types
- Implement glob expansion in config loader
- Implement file merging logic
- Add circular include detection
- Enhance error messages with source file context
- Update validation to work on merged config
- Ensure hot-reload re-reads all included files
- Write comprehensive unit tests
- Update configuration documentation
- Add example multi-file configuration

**Configuration Example**:

```yaml
# /etc/opengslb/config.yaml (main)
dns:
  listen_address: ":53"
  default_ttl: 60

logging:
  level: info
  format: json

metrics:
  enabled: true
  address: ":9090"

api:
  enabled: true
  address: ":8080"

# Include additional configuration files
includes:
  - regions/*.yaml
  - domains/**/*.yaml
```

```yaml
# /etc/opengslb/regions/us-east.yaml
regions:
  - name: us-east-1
    countries: ["US", "CA"]
    servers:
      - address: "10.0.1.10"
        port: 80
      - address: "10.0.1.11"
        port: 80
    health_check:
      type: http
      interval: 30s
      path: /health
```

```yaml
# /etc/opengslb/domains/team-a/app.yaml
domains:
  - name: app.example.com
    routing_algorithm: weighted
    regions: [us-east-1, us-west-2]
    ttl: 30
```

**Merge Semantics**:

- `regions` arrays are concatenated
- `domains` arrays are concatenated
- Top-level scalars (dns, logging, metrics, api, cluster, geolocation) use main file only
- Duplicate region/domain names cause validation error
- Include order determines merge order (first file wins for duplicates)

**Definition of Done**:

- Multi-file configuration works correctly
- Hot-reload handles all included files
- Error messages show source file and line
- Circular includes detected and reported
- 90%+ test coverage on include logic

---

### Story 6: Operational Runbooks

**Priority**: Medium  
**Estimate**: 3 story points

**Description**:  
As an operator, I need runbooks documenting common operational procedures so that I can deploy and maintain OpenGSLB in production.

**Acceptance Criteria**:

- [ ] Standalone deployment runbook
- [ ] Cluster deployment runbook (3-node, 5-node)
- [ ] Upgrade/rollback procedures
- [ ] Backup and restore procedures
- [ ] Incident response playbook
- [ ] Capacity planning guidelines
- [ ] GeoIP database update procedure
- [ ] All procedures tested

**Tasks**:

- Create `docs/operations/` directory structure
- Write standalone deployment runbook
- Write cluster deployment runbook
- Write upgrade procedures
- Write incident response playbook
- Write capacity planning guide
- Write GeoIP database maintenance guide
- Review and test all procedures
- Add runbook links to main documentation

**Document Structure**:

```
docs/operations/
├── deployment-standalone.md   # Single-node deployment
├── deployment-cluster.md      # Multi-node cluster deployment
├── upgrades.md                # Version upgrades and rollbacks
├── backup-restore.md          # Configuration backup/restore
├── incident-response.md       # Troubleshooting playbook
├── capacity-planning.md       # Sizing and scaling guidance
├── geoip-maintenance.md       # GeoIP database updates
└── monitoring-setup.md        # Prometheus/Grafana setup
```

**Incident Response Topics**:

| Scenario | Symptoms | Investigation | Resolution |
|----------|----------|---------------|------------|
| All servers unhealthy | SERVFAIL responses | Check health logs, verify backends | Fix backends or adjust thresholds |
| High query latency | Slow DNS responses | Check metrics, CPU usage | Scale or optimize |
| Leader election loop | Frequent leader changes | Check network, Raft logs | Fix network issues |
| Split brain | Inconsistent responses | Check cluster connectivity | Restore quorum |
| Config reload failure | Old config still active | Check logs for validation errors | Fix config, retry |
| GeoIP lookup failures | Wrong region routing | Check database file, logs | Update/fix database |

**Definition of Done**:

- All runbooks complete and reviewed
- Procedures tested on fresh environment
- Links added to main documentation

---

### Story 7: Enhanced Cluster Metrics

**Priority**: Medium  
**Estimate**: 3 story points

**Description**:  
As an operator, I need comprehensive cluster metrics so that I can monitor the health of the distributed system.

**Acceptance Criteria**:

- [ ] Raft metrics (term, commit index, last contact)
- [ ] Gossip metrics (members, messages sent/received)
- [ ] Predictive health metrics (bleed/clear signals)
- [ ] Leader election metrics (elections, transitions)
- [ ] KV store metrics (operations, latency)
- [ ] All metrics documented

**Tasks**:

- Add Raft metrics to `pkg/metrics/`
- Add gossip metrics
- Add predictive health metrics
- Add KV store metrics
- Update metrics documentation
- Add to Grafana cluster dashboard

**New Metrics**:

```
# Raft metrics
opengslb_raft_state{node_id}                    # 0=follower, 1=candidate, 2=leader
opengslb_raft_term{node_id}                     # Current Raft term
opengslb_raft_commit_index{node_id}             # Commit index
opengslb_raft_applied_index{node_id}            # Applied index
opengslb_raft_last_contact_seconds{node_id}     # Time since last leader contact
opengslb_raft_elections_total{node_id}          # Total elections participated in

# Gossip metrics
opengslb_gossip_members{node_id}                # Number of gossip members
opengslb_gossip_health_updates_total{node_id}   # Health updates sent/received
opengslb_gossip_predictive_signals_total{node_id,signal_type}  # bleed/clear signals

# KV store metrics
opengslb_kv_operations_total{operation}         # get/set/delete operations
opengslb_kv_operation_duration_seconds{operation}  # Operation latency
```

**Definition of Done**:

- All cluster metrics exposed
- Metrics documented in docs/metrics.md
- Grafana dashboard updated

---

### Story 8: Integration Testing & Documentation Polish

**Priority**: Medium  
**Estimate**: 2 story points

**Description**:  
As a developer, I need comprehensive integration tests for Sprint 5 features and polished documentation for release.

**Acceptance Criteria**:

- [ ] Integration test for geolocation routing
- [ ] Integration test for latency-based routing
- [ ] Integration test for config includes
- [ ] All documentation reviewed and updated
- [ ] CHANGELOG updated
- [ ] README updated with new features
- [ ] PROGRESS.md updated

**Tasks**:

- Write geolocation routing integration test
- Write latency routing integration test
- Write config includes integration test
- Review all documentation for accuracy
- Update CHANGELOG.md
- Update README with Sprint 5 features
- Update PROGRESS.md
- Verify all example configurations work

**Definition of Done**:

- All Sprint 5 features have integration tests
- Documentation current and accurate
- Ready for release tagging

---

## Sprint Backlog Summary

### Committed (36 story points):

| # | Story | Points | Priority |
|---|-------|--------|----------|
| 1 | Geolocation Routing Algorithm | 8 | Critical |
| 2 | Latency-Based Routing Algorithm | 5 | High |
| 3 | Grafana Dashboard Templates | 5 | High |
| 4 | CLI Management Tool | 5 | High |
| 5 | Configuration File Includes | 5 | Medium |
| 6 | Operational Runbooks | 3 | Medium |
| 7 | Enhanced Cluster Metrics | 3 | Medium |
| 8 | Integration Testing & Documentation | 2 | Medium |

**Total Committed**: 36 story points

---

## Technical Decisions

### Decision 1: GeoIP Database Selection

**Status**: Recommended  
**Decision**: MaxMind GeoLite2-Country

**Rationale**:
- Industry standard, widely used
- Excellent Go library (`oschwald/geoip2-golang`)
- Country-level sufficient for region routing
- Smaller database (~5MB vs ~70MB for City)
- Free tier available with registration

**Alternatives Considered**:
- GeoLite2-City: More detailed but larger, unnecessary for region routing
- IP2Location: Different format, less Go ecosystem support
- DB-IP: Less commonly used

### Decision 2: CLI Framework

**Status**: Recommended  
**Decision**: spf13/cobra

**Rationale**:
- Industry standard for Go CLIs
- Built-in shell completion
- Excellent subcommand support
- Used by kubectl, docker, gh, etc.

### Decision 3: Latency Aggregation in Cluster Mode

**Status**: Needs Discussion  
**Options**:
- Use leader's latency measurements only
- Average latency from all nodes
- Minimum latency from all nodes
- Weighted average by node proximity

**Recommendation**: Average latency from all nodes  
**Rationale**: Provides balanced view, reduces impact of single node's network issues

---

## Dependencies

### New Dependencies

```go
// go.mod additions
require (
    github.com/oschwald/geoip2-golang v1.9.0  // GeoIP database reader
    github.com/spf13/cobra v1.8.0              // CLI framework
)
```

### External Dependencies

- MaxMind GeoLite2 database (requires free registration at maxmind.com)
- Grafana 9.x+ for dashboard import

---

## Package Layout After Sprint 5

```
OpenGSLB/
├── cmd/
│   ├── opengslb/
│   │   └── main.go
│   └── opengslb-cli/              # NEW
│       ├── main.go
│       └── cmd/
│           ├── root.go
│           ├── status.go
│           ├── servers.go
│           ├── domains.go
│           ├── cluster.go
│           ├── config.go
│           └── completion.go
├── pkg/
│   ├── config/
│   │   ├── config.go
│   │   ├── includes.go            # NEW
│   │   ├── types.go
│   │   ├── validator.go
│   │   └── config_test.go
│   ├── routing/
│   │   ├── router.go
│   │   ├── roundrobin.go
│   │   ├── weighted.go
│   │   ├── failover.go
│   │   ├── geo.go                 # NEW
│   │   ├── latency.go             # NEW
│   │   ├── factory.go
│   │   └── routing_test.go
│   ├── geo/                        # NEW
│   │   ├── database.go
│   │   ├── lookup.go
│   │   └── geo_test.go
│   └── ...
├── grafana/                        # NEW
│   ├── dashboards/
│   │   ├── opengslb-overview.json
│   │   ├── opengslb-health.json
│   │   ├── opengslb-routing.json
│   │   └── opengslb-cluster.json
│   ├── provisioning/
│   │   └── dashboards.yaml
│   ├── alerts/
│   │   └── opengslb-alerts.yaml
│   └── README.md
├── docs/
│   ├── operations/                 # NEW/EXPANDED
│   │   ├── deployment-standalone.md
│   │   ├── deployment-cluster.md
│   │   ├── upgrades.md
│   │   ├── incident-response.md
│   │   ├── capacity-planning.md
│   │   └── geoip-maintenance.md
│   └── ...
└── config/
    ├── example.yaml
    ├── example-geolocation.yaml   # NEW
    ├── example-latency.yaml       # NEW
    └── example-multifile/         # NEW
        ├── config.yaml
        ├── regions/
        │   ├── us-east.yaml
        │   └── eu-west.yaml
        └── domains/
            └── app.yaml
```

---

## Sprint Schedule

### Week 1

**Days 1-2**:
- Story 1: Geolocation Routing (start)
- Decision: Latency aggregation strategy
- Set up MaxMind account and download database

**Days 3-5**:
- Story 1: Geolocation Routing (complete)
- Story 2: Latency-Based Routing
- Story 5: Configuration File Includes (start)

### Week 2

**Days 1-2**:
- Story 5: Configuration File Includes (complete)
- Story 3: Grafana Dashboard Templates
- Story 7: Enhanced Cluster Metrics

**Days 3-4**:
- Story 4: CLI Management Tool
- Story 6: Operational Runbooks

**Day 5**:
- Story 8: Integration Testing & Documentation
- Sprint review preparation
- Release preparation

---

## Risks & Mitigation

### Risk 1: GeoIP Database Licensing

**Probability**: Low  
**Impact**: Medium  
**Mitigation**:
- Use GeoLite2 free tier
- Document license requirements clearly
- Provide instructions for commercial license users

### Risk 2: Latency Measurement Accuracy

**Probability**: Medium  
**Impact**: Medium  
**Mitigation**:
- Use exponential moving average for smoothing
- Require minimum samples before trusting data
- Fallback to round-robin when uncertain

### Risk 3: CLI Scope Creep

**Probability**: Medium  
**Impact**: Low  
**Mitigation**:
- Focus on read-only operations first
- Defer write operations (drain, override) to Sprint 6
- Keep command set minimal but useful

### Risk 4: Grafana Version Compatibility

**Probability**: Low  
**Impact**: Low  
**Mitigation**:
- Target Grafana 9.x+ (current stable)
- Test on multiple versions
- Document minimum version requirements

---

## Success Criteria

### Sprint Success

- [ ] All 8 stories completed
- [ ] Geolocation routing functional with GeoIP
- [ ] Latency-based routing functional
- [ ] Grafana dashboards importable and working
- [ ] CLI tool builds and runs
- [ ] Multi-file configuration works
- [ ] Runbooks complete and tested

### Quality Metrics

- Unit test coverage >85% overall
- All integration tests passing
- No critical bugs in main branch
- Documentation complete for all features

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

## Post-Sprint 5 Preview (Sprint 6: Enterprise)

Based on roadmap, Sprint 6 will likely focus on:

- EDNS Client Subnet (ECS) for accurate geo behind resolvers
- Dynamic service registration API
- Rate limiting and DDoS protection
- Web UI dashboard
- Operational runbooks expansion

---

## References

- [ARCHITECTURE_DECISIONS.md](./docs/ARCHITECTURE_DECISIONS.md) - Technical decisions
- [CODE_CONVENTIONS.md](./CODE_CONVENTIONS.md) - Coding standards
- [WORKFLOW_GUIDE.md](./WORKFLOW_GUIDE.md) - Development workflow
- [PROGRESS.md](./docs/PROGRESS.md) - Current project status
- [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) - GeoIP database
- [Grafana Dashboard JSON Model](https://grafana.com/docs/grafana/latest/dashboards/json-model/) - Dashboard format
- [spf13/cobra](https://github.com