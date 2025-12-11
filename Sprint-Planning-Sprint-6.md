# Sprint 6 Planning - OpenGSLB Intelligence & Routing

## Sprint Overview

**Sprint Duration**: 2 weeks  
**Sprint Goal**: Implement intelligent routing algorithms (geolocation, latency-based), operational tooling (CLI, Grafana dashboards), and multi-file configuration support  
**Sprint Dates**: [Add your dates]

## Sprint Context

### What Sprint 5 Delivered

Sprint 5 completed the architectural pivot to the agent-overwatch model:

| Component | Status |
|-----------|--------|
| Raft/Cluster removal | ✅ Complete |
| Agent mode (multi-backend) | ✅ Complete |
| Overwatch mode | ✅ Complete |
| Mandatory gossip encryption | ✅ Complete |
| Agent identity (TOFU) | ✅ Complete |
| External override API | ✅ Complete |
| DNSSEC foundation | ✅ Complete |
| DNSSEC key sync | ✅ Complete |
| Heartbeat/stale detection | ✅ Complete |

### What We Have Now

- **Two deployment modes**: Agent (health monitoring) and Overwatch (DNS authority)
- **Simplified architecture**: No Raft, no VIPs, DNS client retry for HA
- **Security-first**: Mandatory gossip encryption, TOFU certificates, DNSSEC by default
- **Three routing algorithms**: Round-robin, weighted, failover
- **Two health check types**: HTTP/HTTPS, TCP
- **External integrations**: Override API for CloudWatch/Watcher

### What Users Need Next

Based on roadmap and the now-stable architecture:

1. **Geolocation routing** - Route clients to nearest datacenter
2. **Latency-based routing** - Route to fastest responding server
3. **CLI management tool** - Operational debugging without API calls
4. **Grafana dashboards** - Pre-built monitoring for the new architecture
5. **Multi-file configuration** - Scale config management across teams
6. **Operational runbooks** - Production deployment guides

---

## User Stories

### Story 1: Geolocation Routing Algorithm

**Priority**: Critical  
**Estimate**: 8 story points

**Description**:  
As an operator, I need to route clients to the nearest datacenter based on their IP address so that latency is minimized for global users.

**Acceptance Criteria**:

- [ ] GeoIP database integration (MaxMind GeoLite2-Country)
- [ ] **Custom CIDR-to-region mappings for internal/private IP ranges**
- [ ] Custom mappings evaluated BEFORE GeoIP lookup
- [ ] Longest-prefix matching for overlapping CIDRs
- [ ] `GeoRouter` implementation in `pkg/routing/geo.go`
- [ ] Region-to-country/continent mapping configuration
- [ ] Fallback to default region when geo lookup fails
- [ ] Graceful handling of unmapped private IPs (use default)
- [ ] EDNS Client Subnet (ECS) parsing for accurate geo when behind resolvers
- [ ] GeoIP database hot-reload without restart
- [ ] Custom mappings hot-reload via SIGHUP
- [ ] **API endpoints for runtime custom mapping management**
- [ ] Database update mechanism documented
- [ ] Unit tests with mock geo lookups
- [ ] Unit tests for custom CIDR matching
- [ ] Integration test verifying geo-based routing
- [ ] Integration test for custom mapping precedence

**Tasks**:

- Add `github.com/oschwald/geoip2-golang` dependency
- Add `github.com/yl2chen/cidranger` dependency (radix tree for CIDR matching)
- Implement `pkg/geo/database.go` for GeoIP database loading/caching
- Implement `pkg/geo/custom.go` for custom CIDR mappings with radix tree
- Implement `pkg/geo/lookup.go` for IP-to-location resolution
- Implement `GeoRouter` in `pkg/routing/geo.go`
- Add ECS parsing in DNS handler
- Create region-to-location mapping configuration
- Add `routing_algorithm: geolocation` support
- Implement database file watcher for hot-reload
- **Add API endpoints for custom mapping CRUD**
- Write unit tests with mock database
- Write unit tests for CIDR matching edge cases
- Write integration tests
- Document GeoIP database setup, updates, and licensing
- Document custom mapping configuration and API

**Configuration Example**:

```yaml
# Overwatch configuration
geolocation:
  database_path: "/var/lib/opengslb/GeoLite2-Country.mmdb"
  default_region: us-east-1  # Fallback when lookup fails
  ecs_enabled: true          # Parse EDNS Client Subnet
  
  # Custom IP-to-region mappings (evaluated BEFORE GeoIP lookup)
  # Supports CIDR notation - more specific prefixes take precedence
  custom_mappings:
    # Internal office networks
    - cidr: "10.1.0.0/16"      # Kentucky office
      region: us-chicago
      comment: "KY office - route to Chicago DC"
    - cidr: "10.2.0.0/16"      # Texas office  
      region: us-dallas
      comment: "TX office - route to Dallas DC"
    - cidr: "10.3.0.0/16"      # California office
      region: us-west-2
      comment: "CA office - route to Oregon DC"
    
    # VPN ranges
    - cidr: "172.16.0.0/12"
      region: us-east-1
      comment: "VPN users default to us-east"
    
    # Partner networks (public IPs you want to override)
    - cidr: "203.0.113.0/24"
      region: ap-southeast-1
      comment: "Partner Corp - override GeoIP to APAC"
    
    # Cloud provider internal ranges
    - cidr: "100.64.0.0/10"    # AWS/Azure CGNAT range
      region: us-east-1
      comment: "Cloud CGNAT - default to us-east"

regions:
  - name: us-chicago
    # No countries/continents - only used for custom mappings
    servers:
      - address: "10.100.1.10"
        port: 8080

  - name: us-dallas
    servers:
      - address: "10.100.2.10"
        port: 8080

  - name: us-east-1
    countries: ["US", "CA", "MX", "BR", "AR"]
    continents: ["NA", "SA"]
    servers:
      - address: "10.0.1.10"
        port: 8080

  - name: eu-west-1
    countries: ["GB", "DE", "FR", "ES", "IT", "NL", "BE"]
    continents: ["EU"]
    servers:
      - address: "10.0.2.10"
        port: 8080

  - name: ap-southeast-1
    continents: ["AS", "OC"]
    servers:
      - address: "10.0.3.10"
        port: 8080

domains:
  - name: global.example.com
    routing_algorithm: geolocation
    regions: [us-chicago, us-dallas, us-east-1, eu-west-1, ap-southeast-1]
```

**Custom Mapping Features**:

| Feature | Description |
|---------|-------------|
| CIDR notation | Standard IP/prefix format (IPv4 and IPv6) |
| Precedence | Custom mappings checked BEFORE GeoIP database |
| Specificity | More specific prefixes win (/24 beats /16) |
| Comments | Optional documentation field |
| Hot-reload | SIGHUP reloads custom mappings |
| Override public IPs | Can override GeoIP for specific public ranges |
| API management | Add/remove mappings via API (persisted in KV) |

**GeoIP Resolution Logic**:

```go
func (g *GeoRouter) Route(ctx context.Context, query *DNSQuery, pool ServerPool) (*Server, error) {
    clientIP := g.getClientIP(query)  // Check ECS first, then source IP
    
    // 1. Check custom CIDR mappings FIRST (handles internal IPs)
    if region := g.customMappings.Lookup(clientIP); region != "" {
        g.metrics.CustomMappingHits.WithLabelValues(region).Inc()
        return g.routeToRegion(ctx, region, pool)
    }
    
    // 2. Check GeoIP database for public IPs
    country, continent, err := g.geo.Lookup(clientIP)
    if err != nil {
        // GeoIP lookup failed - use default region
        g.metrics.GeoLookupFailures.Inc()
        return g.routeToRegion(ctx, g.config.DefaultRegion, pool)
    }
    
    // 3. Find matching region (country match takes precedence over continent)
    region := g.findRegionForLocation(country, continent)
    if region == "" {
        region = g.config.DefaultRegion
    }
    
    return g.routeToRegion(ctx, region, pool)
}

// CustomMappings uses a radix tree for efficient longest-prefix matching
type CustomMappings struct {
    tree *cidranger.PCTrieRanger  // github.com/yl2chen/cidranger
}

func (c *CustomMappings) Lookup(ip net.IP) string {
    entries, err := c.tree.ContainingNetworks(ip)
    if err != nil || len(entries) == 0 {
        return ""
    }
    // Return most specific match (longest prefix)
    return entries[len(entries)-1].(regionEntry).region
}
```

**Package Structure**:

```
pkg/geo/
├── database.go      # GeoIP database loading, caching, hot-reload
├── custom.go        # Custom CIDR mappings with radix tree
├── lookup.go        # IP-to-location resolution (custom first, then GeoIP)
├── ecs.go           # EDNS Client Subnet parsing
└── geo_test.go      # Unit tests

pkg/routing/
├── ...existing...
└── geo.go           # GeoRouter implementation
```

**Custom Mapping API Endpoints**:

```yaml
# List all custom mappings
GET /api/v1/geo/mappings
Response: 200 OK
{
  "mappings": [
    {
      "cidr": "10.1.0.0/16",
      "region": "us-chicago",
      "comment": "KY office - route to Chicago DC",
      "source": "config"  # or "api" for runtime additions
    }
  ]
}

# Add/update a custom mapping (persisted in KV store)
PUT /api/v1/geo/mappings
Content-Type: application/json
{
  "cidr": "10.4.0.0/16",
  "region": "us-dallas",
  "comment": "New Denver office - route to Dallas"
}
Response: 201 Created

# Delete a custom mapping
DELETE /api/v1/geo/mappings/10.4.0.0%2F16
Response: 204 No Content

# Test which region an IP would route to
GET /api/v1/geo/test?ip=10.1.50.100
Response: 200 OK
{
  "ip": "10.1.50.100",
  "region": "us-chicago",
  "match_type": "custom_mapping",  # or "geoip", "default"
  "matched_cidr": "10.1.0.0/16",
  "comment": "KY office - route to Chicago DC"
}
```

**Definition of Done**:
- Geolocation routing works for configured regions
- ECS parsing functional
- Unknown/private IPs fall back gracefully
- Database hot-reload works
- 85%+ test coverage on geo packages

---

### Story 2: Latency-Based Routing Algorithm

**Priority**: Critical  
**Estimate**: 5 story points

**Description**:  
As an operator, I need to route traffic to the server with the lowest measured latency so that users get optimal performance.

**Acceptance Criteria**:

- [ ] `LatencyRouter` uses health check latency data from Overwatch validation
- [ ] Exponential moving average (EMA) smoothing to prevent flapping
- [ ] Configurable smoothing factor (alpha)
- [ ] Configurable maximum latency threshold (exclude slow servers)
- [ ] Fallback to round-robin when latency data unavailable
- [ ] Works with both agent-reported and Overwatch-measured latency
- [ ] Prefer Overwatch latency (external perspective) over agent latency
- [ ] Unit tests for latency-based selection
- [ ] Documentation with use cases and tuning guidance

**Tasks**:

- Extend health status to include latency EMA
- Implement `LatencyRouter` in `pkg/routing/latency.go`
- Implement EMA calculation in health status updates
- Add `routing_algorithm: latency` support
- Add latency configuration options
- Write unit tests
- Write integration tests
- Update configuration documentation

**Configuration Example**:

```yaml
domains:
  - name: perf-critical.example.com
    routing_algorithm: latency
    regions: [us-east-1, us-west-2, eu-west-1]
    latency_config:
      smoothing_factor: 0.3    # EMA alpha (0-1), higher = more responsive
      max_latency_ms: 500      # Exclude servers above this threshold
      min_samples: 3           # Require N samples before using latency
```

**Algorithm**:

```go
func (l *LatencyRouter) Route(ctx context.Context, query *DNSQuery, pool ServerPool) (*Server, error) {
    healthy := pool.HealthyServers()
    if len(healthy) == 0 {
        return nil, ErrNoHealthyServers
    }
    
    // Filter servers with valid latency data
    withLatency := l.filterByLatencyData(healthy)
    if len(withLatency) == 0 {
        // Fall back to round-robin
        return l.roundRobin.Route(ctx, query, pool)
    }
    
    // Filter by max latency threshold
    withinThreshold := l.filterByMaxLatency(withLatency)
    if len(withinThreshold) == 0 {
        // All servers above threshold, use lowest anyway
        withinThreshold = withLatency
    }
    
    // Select server with lowest smoothed latency
    return l.selectLowestLatency(withinThreshold), nil
}

// EMA calculation on each health check
func (h *HealthStatus) UpdateLatency(measured time.Duration) {
    if h.LatencySamples == 0 {
        h.SmoothedLatency = measured
    } else {
        alpha := h.config.SmoothingFactor
        h.SmoothedLatency = time.Duration(
            alpha*float64(measured) + (1-alpha)*float64(h.SmoothedLatency),
        )
    }
    h.LatencySamples++
}
```

**Definition of Done**:
- Latency routing selects lowest-latency server
- EMA smoothing prevents flapping
- Threshold filtering works
- Fallback to round-robin when no latency data
- 85%+ test coverage

---

### Story 3: CLI Management Tool

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
As an operator, I need a CLI tool to query Overwatch status and manage backends so that I can debug issues without writing curl commands.

**Acceptance Criteria**:

- [ ] Separate binary: `opengslb-cli`
- [ ] `status` command: overall Overwatch health
- [ ] `servers` command: list backends with health status
- [ ] `domains` command: list configured domains
- [ ] `overrides list` command: show active overrides
- [ ] `overrides set` command: set health override
- [ ] `overrides clear` command: remove override
- [ ] `geo mappings` command: list custom CIDR mappings
- [ ] `geo add` command: add custom CIDR mapping
- [ ] `geo remove` command: remove custom CIDR mapping
- [ ] `geo test` command: test which region an IP routes to
- [ ] `config validate` command: validate configuration file
- [ ] `dnssec ds` command: show DS record for zone
- [ ] Human-readable (default) and JSON output formats
- [ ] `--api` flag for Overwatch API endpoint
- [ ] `--timeout` flag for API requests
- [ ] Shell completion support (bash, zsh, fish)
- [ ] Documentation for CLI usage
- [ ] Added to Makefile build targets and release artifacts

**Tasks**:

- Add `github.com/spf13/cobra` dependency
- Create `cmd/opengslb-cli/` directory structure
- Implement root command with global flags
- Implement each subcommand
- Implement output formatters (table, JSON)
- Add shell completion generation
- Write unit tests for commands
- Document CLI usage
- Update Makefile for CLI build
- Update release workflow to include CLI binary

**Package Structure**:

```
cmd/opengslb-cli/
├── main.go
├── cmd/
│   ├── root.go           # Root command, global flags
│   ├── status.go         # status command
│   ├── servers.go        # servers command
│   ├── domains.go        # domains command
│   ├── overrides.go      # overrides subcommands
│   ├── config.go         # config validate command
│   ├── dnssec.go         # dnssec ds command
│   └── completion.go     # Shell completion
└── output/
    ├── formatter.go      # Output format interface
    ├── table.go          # Human-readable tables
    └── json.go           # JSON output
```

**Usage Examples**:

```bash
# Overall status
$ opengslb-cli status --api http://overwatch:9090
OpenGSLB Overwatch Status: Healthy
  Mode:        Overwatch
  Uptime:      3d 4h 12m
  Agents:      5 connected
  Backends:    12 total, 11 healthy, 1 stale
  Domains:     5 configured
  DNSSEC:      Enabled (zone: gslb.example.com)

# List servers with health
$ opengslb-cli servers --api http://overwatch:9090
SERVICE    ADDRESS          REGION      STATUS     LATENCY   AUTHORITY
myapp      10.0.1.10:8080   us-east-1   healthy    45ms      overwatch
myapp      10.0.1.11:8080   us-east-1   healthy    52ms      agent
myapp      10.0.2.10:8080   us-west-2   unhealthy  -         overwatch (veto)
otherapp   10.0.3.10:9090   eu-west-1   healthy    120ms     overwatch

# List domains
$ opengslb-cli domains
DOMAIN                  ALGORITHM     REGIONS              TTL
global.example.com      geolocation   us-east, eu-west     30
api.example.com         latency       us-east, us-west     15
internal.corp           failover      us-east, dr-site     60

# Set override (mark unhealthy)
$ opengslb-cli overrides set myapp 10.0.1.10:8080 \
    --healthy=false \
    --reason="Maintenance window" \
    --api http://overwatch:9090
Override set for myapp/10.0.1.10:8080

# List overrides
$ opengslb-cli overrides list
SERVICE   ADDRESS          HEALTHY   REASON                 CREATED
myapp     10.0.1.10:8080   false     Maintenance window     2025-12-11T10:00:00Z

# Clear override
$ opengslb-cli overrides clear myapp 10.0.1.10:8080
Override cleared for myapp/10.0.1.10:8080

# List custom geo mappings
$ opengslb-cli geo mappings
CIDR              REGION        SOURCE   COMMENT
10.1.0.0/16       us-chicago    config   KY office - route to Chicago DC
10.2.0.0/16       us-dallas     config   TX office - route to Dallas DC
10.4.0.0/16       us-dallas     api      New Denver office - route to Dallas
172.16.0.0/12     us-east-1     config   VPN users default to us-east

# Add custom geo mapping
$ opengslb-cli geo add 10.5.0.0/16 us-west-2 --comment "Seattle office"
Mapping added: 10.5.0.0/16 -> us-west-2

# Test geo routing for an IP
$ opengslb-cli geo test 10.1.50.100
IP:          10.1.50.100
Region:      us-chicago
Match Type:  custom_mapping
Matched:     10.1.0.0/16
Comment:     KY office - route to Chicago DC

$ opengslb-cli geo test 8.8.8.8
IP:          8.8.8.8
Region:      us-east-1
Match Type:  geoip
Country:     US
Continent:   NA

# Remove custom geo mapping
$ opengslb-cli geo remove 10.5.0.0/16
Mapping removed: 10.5.0.0/16

# Validate configuration
$ opengslb-cli config validate --config /etc/opengslb/overwatch.yaml
Configuration valid.
  Mode: overwatch
  Zones: gslb.example.com
  Regions: 3
  Agent tokens: 2

# Show DNSSEC DS record
$ opengslb-cli dnssec ds --zone gslb.example.com --api http://overwatch:9090
Zone: gslb.example.com
DS Record: gslb.example.com. IN DS 12345 13 2 abc123def456...

Add this to your parent zone.

# JSON output
$ opengslb-cli servers --json
{"servers":[{"service":"myapp","address":"10.0.1.10:8080",...}]}

# Generate shell completion
$ opengslb-cli completion bash > /etc/bash_completion.d/opengslb-cli
```

**Definition of Done**:
- CLI tool builds and runs
- All commands functional
- JSON output works
- Shell completion works
- Documentation complete
- Added to release artifacts

---

### Story 4: Grafana Dashboard Templates

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
As an operator, I need pre-built Grafana dashboards so that I can quickly visualize OpenGSLB health and performance.

**Acceptance Criteria**:

- [ ] Overview dashboard (query rate, error rate, latency, healthy backends)
- [ ] Health check dashboard (per-region, per-service status, agent vs overwatch)
- [ ] Routing decisions dashboard (algorithm distribution, geo routing map)
- [ ] Agent dashboard (connected agents, heartbeat status, predictive signals)
- [ ] Dashboards exported as JSON for easy import
- [ ] Dashboard documentation with screenshots
- [ ] Variables for filtering by domain/region/service
- [ ] Alert rule templates
- [ ] Grafana provisioning configuration example
- [ ] Works with Grafana 9.x and 10.x

**Tasks**:

- Create overview dashboard in Grafana
- Create health check detail dashboard
- Create routing analysis dashboard
- Create agent monitoring dashboard
- Export dashboards as JSON to `grafana/dashboards/`
- Create alert rule templates
- Add provisioning configuration example
- Document dashboard installation
- Add screenshots to documentation
- Test dashboards with sample data

**Dashboard Panels (Overview)**:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     OpenGSLB Overview Dashboard                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐│
│  │ DNS Queries  │  │  Error Rate  │  │   Healthy    │  │   Agents     ││
│  │   1.2K/s     │  │    0.1%      │  │   11/12      │  │    5/5       ││
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘│
│                                                                          │
│  ┌─────────────────────────────────┐  ┌─────────────────────────────────┐│
│  │     Query Rate Over Time        │  │    Response Latency (p50/p95)   ││
│  │         [line chart]            │  │         [line chart]            ││
│  └─────────────────────────────────┘  └─────────────────────────────────┘│
│                                                                          │
│  ┌─────────────────────────────────┐  ┌─────────────────────────────────┐│
│  │   Routing Algorithm Usage       │  │    Backend Health by Region     ││
│  │         [pie chart]             │  │        [stacked bar]            ││
│  └─────────────────────────────────┘  └─────────────────────────────────┘│
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐│
│  │                    Top Queried Domains                               ││
│  │                        [table]                                       ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

**Dashboard Panels (Health)**:

- Server Health Status (status map/grid)
- Health Authority Distribution (agent vs overwatch vs override)
- Health Check Duration by Server (heatmap)
- Consecutive Failures (table)
- Health State Changes (timeline with annotations)
- Overwatch Veto Events (log panel)

**Dashboard Panels (Routing)**:

- Routing Decisions by Algorithm (pie chart)
- Geolocation Routing Map (world map showing query origins)
- Server Selection Distribution (bar chart)
- Latency Distribution by Region (histogram)
- Failover Events (annotations)

**Dashboard Panels (Agents)**:

- Connected Agents (table with status)
- Agent Heartbeat Status (status grid)
- Predictive Signals (CPU, memory, error rate gauges)
- Stale Backend Detection (timeline)
- Agent Message Rate (line chart)

**File Structure**:

```
grafana/
├── dashboards/
│   ├── opengslb-overview.json
│   ├── opengslb-health.json
│   ├── opengslb-routing.json
│   └── opengslb-agents.json
├── alerts/
│   └── opengslb-alerts.yaml
├── provisioning/
│   ├── dashboards.yaml
│   └── datasources.yaml
└── README.md
```

**Definition of Done**:
- Four dashboards importable into Grafana
- Dashboards work with default metric names
- Alert templates provided
- Documentation with screenshots
- Tested on Grafana 9.x and 10.x

---

### Story 5: Configuration File Includes

**Priority**: High  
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
- [ ] Hot-reload (SIGHUP) re-reads all included files
- [ ] Maximum include depth limit (prevent infinite recursion)
- [ ] Unit tests for include functionality
- [ ] Documentation with examples

**Tasks**:

- Add `Includes []string` to config types
- Implement glob expansion in `pkg/config/includes.go`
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
# /etc/opengslb/overwatch.yaml (main config)
mode: overwatch

dns:
  listen_address: ":53"
  zones:
    - gslb.example.com
  default_ttl: 30

logging:
  level: info
  format: json

metrics:
  enabled: true
  address: ":9091"

api:
  address: ":9090"
  allowed_networks:
    - 10.0.0.0/8

includes:
  - regions/*.yaml
  - domains/**/*.yaml
  - tokens.yaml
```

```yaml
# /etc/opengslb/regions/us-east.yaml
regions:
  - name: us-east-1
    countries: ["US", "CA"]
    continents: ["NA"]
```

```yaml
# /etc/opengslb/regions/eu-west.yaml
regions:
  - name: eu-west-1
    countries: ["GB", "DE", "FR"]
    continents: ["EU"]
```

```yaml
# /etc/opengslb/domains/team-a/app.yaml
domains:
  - name: app.example.com
    routing_algorithm: geolocation
    regions: [us-east-1, eu-west-1]
    ttl: 30
```

```yaml
# /etc/opengslb/tokens.yaml
agent_tokens:
  myapp: "secret-token-for-myapp"
  otherapp: "different-token"
```

**Merge Semantics**:

| Field | Merge Behavior |
|-------|----------------|
| `regions` | Concatenate arrays |
| `domains` | Concatenate arrays |
| `agent_tokens` | Merge maps (later overwrites) |
| Top-level scalars | Main file only (dns, logging, etc.) |
| Duplicate names | Validation error |

**Error Message Examples**:

```
ERROR: Configuration validation failed
  regions/us-east.yaml:5: duplicate region name "us-east-1" (also defined in regions/backup.yaml:3)

ERROR: Configuration include error
  config.yaml:15: circular include detected: config.yaml -> regions/all.yaml -> config.yaml

ERROR: Configuration include error
  config.yaml:15: cannot read included file: regions/secret.yaml: permission denied
```

**Definition of Done**:
- Multi-file configuration works
- Hot-reload handles included files
- Error messages show source file
- Circular include detection works
- 90%+ test coverage on include logic

---

### Story 6: Operational Runbooks

**Priority**: High  
**Estimate**: 3 story points

**Description**:  
As an operator, I need runbooks documenting common operational procedures so that I can deploy and maintain OpenGSLB in production.

**Acceptance Criteria**:

- [ ] Agent deployment runbook
- [ ] Overwatch deployment runbook
- [ ] Multi-Overwatch deployment guide (HA setup)
- [ ] Upgrade/rollback procedures
- [ ] Backup and restore procedures (KV store, certs)
- [ ] Incident response playbook
- [ ] Capacity planning guidelines
- [ ] GeoIP database maintenance guide
- [ ] DNSSEC key rotation guide
- [ ] Security hardening checklist

**Tasks**:

- Create `docs/operations/` directory structure
- Write agent deployment runbook
- Write Overwatch deployment runbook
- Write HA deployment guide
- Write upgrade procedures
- Write incident response playbook
- Write capacity planning guide
- Write GeoIP maintenance guide
- Write DNSSEC operations guide
- Create security checklist
- Review and test all procedures
- Add runbook links to main documentation

**Document Structure**:

```
docs/operations/
├── deployment/
│   ├── agent.md              # Agent deployment guide
│   ├── overwatch.md          # Single Overwatch deployment
│   ├── ha-setup.md           # Multi-Overwatch HA setup
│   └── docker.md             # Docker/container deployment
├── maintenance/
│   ├── upgrades.md           # Version upgrades
│   ├── rollback.md           # Rollback procedures
│   ├── backup-restore.md     # Backup/restore procedures
│   └── geoip-updates.md      # GeoIP database maintenance
├── incident-response/
│   ├── playbook.md           # General incident response
│   ├── scenarios/
│   │   ├── all-unhealthy.md  # All backends unhealthy
│   │   ├── agent-disconnect.md # Agent connectivity issues
│   │   ├── overwatch-down.md # Overwatch failure
│   │   └── dnssec-issues.md  # DNSSEC problems
├── security/
│   ├── hardening.md          # Security checklist
│   ├── key-rotation.md       # DNSSEC key rotation
│   └── certificate-rotation.md # Agent cert rotation
└── capacity/
    ├── planning.md           # Sizing guidelines
    └── benchmarks.md         # Performance benchmarks
```

**Agent Deployment Runbook Topics**:

- Prerequisites (Go runtime not needed, just binary)
- Installation methods (binary, systemd, Docker)
- Configuration file creation
- Service token setup with Overwatch
- First start and TOFU certificate generation
- Verifying registration
- Multi-backend configuration
- Predictive health tuning
- Log rotation setup
- Troubleshooting first connection

**Overwatch Deployment Runbook Topics**:

- Prerequisites and system requirements
- Installation methods (binary, systemd, Docker)
- DNS integration patterns (conditional forwarding, direct)
- Agent token configuration
- GeoIP database setup
- DNSSEC initialization
- API security configuration
- Metrics endpoint setup
- Verifying DNS responses
- Smoke tests

**Definition of Done**:
- All runbooks complete and reviewed
- Procedures tested on fresh environment
- Links added to main documentation
- Runbooks cover both agent and overwatch

---

### Story 7: Enhanced Observability Metrics

**Priority**: Medium  
**Estimate**: 3 story points

**Description**:  
As an operator, I need additional metrics to monitor the new agent-overwatch architecture and routing algorithms.

**Acceptance Criteria**:

- [ ] Geolocation routing metrics (decisions by country/continent/region)
- [ ] Latency routing metrics (selected latency, rejected high-latency)
- [ ] Agent connectivity metrics (connected, heartbeat age, stale)
- [ ] TOFU certificate metrics (pinned certs, rejections)
- [ ] Override metrics (active overrides, changes)
- [ ] DNSSEC metrics (signatures, key age)
- [ ] All new metrics documented in metrics.md
- [ ] Cardinality limits considered

**Tasks**:

- Add geolocation routing metrics
- Add latency routing metrics
- Add agent connectivity metrics
- Add TOFU/security metrics
- Add override metrics
- Add DNSSEC metrics
- Update metrics documentation
- Review cardinality implications
- Add metrics to Grafana dashboards

**New Metrics**:

```go
// Geolocation routing
opengslb_routing_geo_decisions_total{domain, country, continent, region}
opengslb_routing_geo_fallback_total{domain, reason}  // reason: lookup_failed, no_match
opengslb_routing_geo_custom_hits_total{domain, region, cidr}  // Custom mapping matches

// Latency routing
opengslb_routing_latency_selected_ms{domain, server}
opengslb_routing_latency_rejected_total{domain, server, reason}  // reason: above_threshold, no_data

// Agent connectivity
opengslb_agent_connected{agent_id, region}  // gauge: 1 = connected
opengslb_agent_heartbeat_age_seconds{agent_id}
opengslb_agent_stale_total{agent_id}
opengslb_agent_backends_registered{agent_id}

// TOFU/Security
opengslb_tofu_certificates_pinned
opengslb_tofu_authentication_failures_total{reason}  // reason: invalid_token, cert_mismatch
opengslb_gossip_messages_received_total{type}
opengslb_gossip_messages_decryption_failures_total

// Overrides
opengslb_overrides_active{service}
opengslb_overrides_changes_total{service, action}  // action: set, clear

// DNSSEC
opengslb_dnssec_signatures_total{zone}
opengslb_dnssec_key_age_seconds{zone, key_tag}
opengslb_dnssec_key_sync_failures_total{peer}
```

**Definition of Done**:
- All new metrics implemented
- Metrics documented
- Grafana dashboards updated
- Cardinality under control

---

### Story 8: Integration Testing & Documentation Polish

**Priority**: Medium  
**Estimate**: 3 story points

**Description**:  
As a developer and user, I need comprehensive integration tests and polished documentation for Sprint 6 features.

**Acceptance Criteria**:

- [ ] Integration test: Geolocation routing with mock GeoIP
- [ ] Integration test: Latency-based routing
- [ ] Integration test: CLI tool commands
- [ ] Integration test: Multi-file configuration
- [ ] Integration test: Hot-reload with includes
- [ ] Manual test script updated for new features
- [ ] README reviewed and updated
- [ ] All docs reviewed for accuracy
- [ ] CHANGELOG updated for v0.6.0
- [ ] Version bumped
- [ ] Release notes drafted
- [ ] Website/landing page updated with new features

**Tasks**:

- Write integration tests for geolocation routing
- Write integration tests for latency routing
- Write integration tests for CLI commands
- Write integration tests for config includes
- Update manual test script
- Review all documentation
- Create CHANGELOG entry
- Draft release notes
- Update website roadmap
- Update PROGRESS.md

**Integration Test Scenarios**:

```go
func TestGeolocationRouting(t *testing.T)
func TestGeolocationFallback(t *testing.T)
func TestGeolocationECS(t *testing.T)
func TestLatencyRouting(t *testing.T)
func TestLatencyFallback(t *testing.T)
func TestCLIStatus(t *testing.T)
func TestCLIServers(t *testing.T)
func TestCLIOverrides(t *testing.T)
func TestConfigIncludes(t *testing.T)
func TestConfigIncludesHotReload(t *testing.T)
func TestConfigIncludesCircularDetection(t *testing.T)
```

**Definition of Done**:
- All integration tests passing
- Documentation complete and accurate
- CHANGELOG updated
- Website updated
- Ready for v0.6.0 release

---

## Sprint Backlog Summary

### Committed (37 story points):

| # | Story | Points | Priority |
|---|-------|--------|----------|
| 1 | Geolocation Routing Algorithm | 8 | Critical |
| 2 | Latency-Based Routing Algorithm | 5 | Critical |
| 3 | CLI Management Tool | 5 | High |
| 4 | Grafana Dashboard Templates | 5 | High |
| 5 | Configuration File Includes | 5 | High |
| 6 | Operational Runbooks | 3 | High |
| 7 | Enhanced Observability Metrics | 3 | Medium |
| 8 | Integration Testing & Documentation | 3 | Medium |

**Total Committed**: 37 story points

This is a more balanced sprint after the intensive Sprint 5 architecture work. The focus is on usability and operational tooling.

---

## Technical Decisions

### Decision 1: GeoIP Database Selection

**Status**: Accepted  
**Decision**: MaxMind GeoLite2-Country

**Rationale**:
- Industry standard, widely used
- Excellent Go library (`oschwald/geoip2-golang`)
- Country-level sufficient for region routing
- Smaller database (~5MB vs ~70MB for City)
- Free tier available (requires registration)
- Monthly updates available

**Licensing Note**: GeoLite2 requires attribution. Document in README and binary output.

### Decision 2: Configuration Include Merge Semantics

**Status**: Accepted  
**Decision**: Append-only for arrays, merge for maps

**Rationale**:
- Predictable behavior
- Prevents accidental overrides
- Duplicate detection catches mistakes
- Simple to understand and document

### Decision 3: CLI Tool Packaging

**Status**: Accepted  
**Decision**: Separate binary (`opengslb-cli`)

**Rationale**:
- Smaller deployment for servers (don't need CLI)
- Cleaner separation of concerns
- Can install CLI on operator workstations only
- Different release cadence possible

### Decision 4: Latency Data Source Priority

**Status**: Needs Discussion  
**Options**:

- Overwatch-measured latency only (external perspective)
- Agent-reported latency only (local perspective)
- Prefer Overwatch, fall back to agent
- Average of both

**Recommendation**: Prefer Overwatch, fall back to agent  
**Rationale**: Overwatch perspective matches what clients experience; agent data useful when Overwatch hasn't validated yet

**Decision Date**: Sprint Day 1

### Decision 5: ECS Privacy Handling

**Status**: Needs Discussion  
**Options**:

- Always use ECS if present
- Configurable: use ECS or not
- Strip ECS from cache keys (privacy mode)

**Recommendation**: Configurable with default enabled  
**Rationale**: ECS improves accuracy for public resolver users; some deployments may have privacy requirements

**Decision Date**: Sprint Day 2

---

## Dependencies

### New Dependencies

```go
// go.mod additions
require (
    github.com/oschwald/geoip2-golang v1.9.0  // GeoIP database reader
    github.com/yl2chen/cidranger v1.0.2       // Radix tree for CIDR matching
    github.com/spf13/cobra v1.8.0              // CLI framework
)
```

### External Dependencies

- MaxMind GeoLite2 database (free registration at maxmind.com)
- Grafana 9.x+ for dashboard testing

---

## Package Layout After Sprint 6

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
│           ├── overrides.go
│           ├── config.go
│           ├── dnssec.go
│           └── completion.go
├── pkg/
│   ├── config/
│   │   ├── config.go
│   │   ├── includes.go            # NEW
│   │   ├── types.go
│   │   └── config_test.go
│   ├── geo/                        # NEW
│   │   ├── database.go
│   │   ├── custom.go              # Custom CIDR mappings
│   │   ├── lookup.go
│   │   ├── ecs.go
│   │   └── geo_test.go
│   ├── routing/
│   │   ├── router.go
│   │   ├── roundrobin.go
│   │   ├── weighted.go
│   │   ├── failover.go
│   │   ├── geo.go                 # NEW
│   │   ├── latency.go             # NEW
│   │   ├── factory.go
│   │   └── routing_test.go
│   ├── agent/                     # From Sprint 5
│   ├── overwatch/                 # From Sprint 5
│   ├── dns/
│   ├── health/
│   ├── api/
│   ├── gossip/
│   ├── store/
│   ├── logging/
│   ├── metrics/                   # Updated
│   └── version/
├── grafana/                        # NEW
│   ├── dashboards/
│   │   ├── opengslb-overview.json
│   │   ├── opengslb-health.json
│   │   ├── opengslb-routing.json
│   │   └── opengslb-agents.json
│   ├── alerts/
│   │   └── opengslb-alerts.yaml
│   ├── provisioning/
│   │   ├── dashboards.yaml
│   │   └── datasources.yaml
│   └── README.md
├── docs/
│   ├── operations/                 # NEW/EXPANDED
│   │   ├── deployment/
│   │   ├── maintenance/
│   │   ├── incident-response/
│   │   ├── security/
│   │   └── capacity/
│   └── ...existing...
├── config/
│   ├── example.yaml
│   ├── example-geolocation.yaml   # NEW
│   ├── example-latency.yaml       # NEW
│   └── example-multifile/         # NEW
│       ├── config.yaml
│       ├── regions/
│       └── domains/
└── test/
    └── integration/
```

---

## Sprint Schedule

### Week 1

**Days 1-2**:
- Story 1: Geolocation Routing (start)
- Decision: Latency data source priority
- Decision: ECS privacy handling
- Set up MaxMind account and download GeoLite2 database

**Days 3-5**:
- Story 1: Geolocation Routing (complete)
- Story 2: Latency-Based Routing
- Story 5: Configuration File Includes (start)

### Week 2

**Days 1-2**:
- Story 5: Configuration File Includes (complete)
- Story 3: CLI Management Tool
- Story 7: Enhanced Observability Metrics

**Days 3-4**:
- Story 4: Grafana Dashboard Templates
- Story 6: Operational Runbooks

**Day 5**:
- Story 8: Integration Testing & Documentation
- Sprint review preparation
- Release preparation (v0.6.0)

---

## Risks & Mitigation

### Risk 1: GeoIP Database Licensing Complexity

**Probability**: Low  
**Impact**: Medium  
**Mitigation**:
- Use GeoLite2 free tier
- Document license requirements clearly
- Add attribution to README and CLI output
- Provide instructions for commercial license users

### Risk 2: ECS Implementation Complexity

**Probability**: Medium  
**Impact**: Medium  
**Mitigation**:
- ECS parsing is optional (enabled by default)
- Start with basic ECS support, enhance later
- Fall back gracefully if ECS parsing fails

### Risk 3: CLI Scope Creep

**Probability**: Medium  
**Impact**: Low  
**Mitigation**:
- Focus on essential commands first
- Defer advanced features (interactive mode, etc.) to future sprints
- Keep command surface small

### Risk 4: Dashboard Grafana Version Compatibility

**Probability**: Low  
**Impact**: Low  
**Mitigation**:
- Target Grafana 9.x+ (widely deployed)
- Test on 9.x and 10.x
- Document minimum version requirements
- Use stable panel types only

---

## Success Criteria

### Sprint Success

- [ ] Geolocation routing functional with GeoIP database
- [ ] Latency-based routing functional with EMA smoothing
- [ ] CLI tool builds and all commands work
- [ ] Four Grafana dashboards importable
- [ ] Multi-file configuration works with hot-reload
- [ ] Operational runbooks complete

### Quality Metrics

- Unit test coverage >85% overall
- All integration tests passing
- No critical bugs in main branch
- Documentation complete for all features

### Release Ready

- [ ] v0.6.0 release artifacts built
- [ ] CHANGELOG updated
- [ ] Release notes drafted
- [ ] Website updated

---

## Definition of Ready

Stories are ready for development when:

- [ ] Acceptance criteria clearly defined
- [ ] Technical approach discussed
- [ ] Dependencies identified
- [ ] No blocking questions

## Definition of Done

Stories are done when:

- [ ] All acceptance criteria met
- [ ] Unit tests written and passing (>85% coverage)
- [ ] Integration tests updated if applicable
- [ ] Documentation updated
- [ ] Merged to main branch
- [ ] CI pipeline passes

## Definition of Done (Sprint)

Sprint is done when:

- [ ] All committed stories meet DoD
- [ ] Sprint goal achieved
- [ ] End-to-end testing complete
- [ ] Docker images build with new features
- [ ] CLI binary in release artifacts
- [ ] Documentation updated
- [ ] PROGRESS.md reflects current state
- [ ] Retrospective completed

---

## Post-Sprint 6 Preview (Sprint 7: Production Hardening)

Based on roadmap, Sprint 7 will likely focus on:

- Rate limiting and DDoS protection
- DNS-over-HTTPS (DoH) / DNS-over-TLS (DoT)
- Performance benchmarking and optimization
- Security audit and penetration testing
- Windows platform validation
- Kubernetes operator (stretch)

---

## Feature Summary After Sprint 6

### Routing Algorithms

| Algorithm | Description | Status |
|-----------|-------------|--------|
| Round-Robin | Equal distribution | ✅ Sprint 2 |
| Weighted | Proportional by weight | ✅ Sprint 3 |
| Failover | Priority-based active/standby | ✅ Sprint 3 |
| **Geolocation** | Route by client IP location | 🎯 Sprint 6 |
| **Latency-Based** | Route to lowest latency | 🎯 Sprint 6 |

### Operational Tooling

| Tool | Description | Status |
|------|-------------|--------|
| Prometheus metrics | Observability | ✅ Sprint 2 |
| Health status API | REST API | ✅ Sprint 3 |
| Override API | External tool integration | ✅ Sprint 5 |
| **CLI tool** | `opengslb-cli` | 🎯 Sprint 6 |
| **Grafana dashboards** | Pre-built monitoring | 🎯 Sprint 6 |

### Configuration

| Feature | Description | Status |
|---------|-------------|--------|
| YAML configuration | Main config format | ✅ Sprint 2 |
| Hot-reload (SIGHUP) | Zero-downtime changes | ✅ Sprint 3 |
| **Multi-file includes** | Team-based config | 🎯 Sprint 6 |

---

## References

- [ADR-015: Agent-Overwatch Architecture](./docs/ARCHITECTURE_DECISIONS.md)
- [Sprint 5 Planning](./Sprint%205%20Planning.md)
- [Future Features Roadmap](./docs/roadmap/future-features.md)
- [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data)
- [oschwald/geoip2-golang](https://github.com/oschwald/geoip2-golang)
- [spf13/cobra](https://github.com/spf13/cobra)
- [Grafana Dashboard JSON Model](https://grafana.com/docs/grafana/latest/dashboards/json-model/)

---

**Document Version**: 1.0  
**Last Updated**: December 2025  
**Sprint Master**: Logan Ross  
**Product Owner**: Logan Ross
