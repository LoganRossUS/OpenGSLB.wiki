# Sprint 5 Planning - Agent-Overwatch Architecture

## Sprint Overview

**Sprint Duration**: 2 weeks  
**Sprint Goal**: Re-architect OpenGSLB to the simplified agent-overwatch model, removing Raft/cluster complexity while maintaining enterprise-grade reliability  
**Sprint Dates**: [Add your dates]

## Sprint Context

### The Pivot

Sprint 4 implemented a Raft-based cluster architecture. After operational analysis, we've identified that this added complexity without proportional benefit:

- **Raft consensus**: Required odd-numbered clusters, added leader election latency, didn't solve VIP failover
- **VRRP/Anycast**: Would require network team involvement for every deployment
- **Cluster coordination**: Created operational overhead

### The Insight

**DNS clients already have built-in redundancy.** When configured with multiple nameservers (`resolv.conf`), clients automatically retry on failure (~2s timeout). This eliminates the need for complex VIP failover mechanisms.

### What We're Removing

| Component | Status | Rationale |
|-----------|--------|-----------|
| Raft consensus (hashicorp/raft) | **Remove** | Unnecessary complexity |
| Leader election | **Remove** | No leader needed—all Overwatches independent |
| `--mode=cluster` | **Remove** | Replaced by multiple independent Overwatches |
| Leader-only DNS serving | **Remove** | All Overwatches serve DNS |
| VRRP/VIP management | **Never added** | DNS client retry is sufficient |
| Cluster state replication | **Remove** | Each Overwatch maintains own state |

### What We're Keeping/Refining

| Component | Status | Changes |
|-----------|--------|---------|
| Gossip protocol (memberlist) | **Keep** | Agent → Overwatch only (no Overwatch ↔ Overwatch) |
| Predictive health | **Keep** | Agent-side, unchanged |
| External validation | **Keep** | Now called "Overwatch validation" |
| bbolt KV store | **Keep** | Per-Overwatch, independent |
| Health check framework | **Keep** | Used by both agents and Overwatches |
| DNS server | **Keep** | All Overwatches serve authoritatively |
| Routing algorithms | **Keep** | All existing algorithms |

### What We're Adding

| Component | Description |
|-----------|-------------|
| Agent mode refactor | Cleaner separation, multi-backend support |
| Overwatch mode | Replaces standalone + cluster, serves DNS + validates |
| Agent identity (TOFU) | Certificate pinning with service tokens |
| Mandatory gossip encryption | No opt-out for security |
| DNSSEC (default enabled) | With key sync between Overwatches |
| External override API | For CloudWatch/Watcher integration |
| Heartbeat mechanism | Explicit agent keepalive |

---

## User Stories

### Story 1: Remove Raft and Cluster Infrastructure

**Priority**: Critical  
**Estimate**: 5 story points

**Description**:  
Remove all Raft consensus code and cluster coordination to simplify the codebase.

**Acceptance Criteria**:

- [ ] Remove `pkg/cluster/raft.go` and related files
- [ ] Remove `--mode=cluster` flag
- [ ] Remove leader election logic
- [ ] Remove leader-only DNS check in handler
- [ ] Remove Raft-replicated store implementation
- [ ] Update `--mode` flag to accept only `agent` or `overwatch`
- [ ] Remove `hashicorp/raft` dependency from go.mod
- [ ] All existing standalone tests still pass
- [ ] CI pipeline passes

**Tasks**:

- Delete `pkg/cluster/` directory (Raft implementation)
- Update `cmd/opengslb/main.go` to remove cluster init path
- Update DNS handler to remove `LeaderChecker` interface
- Update configuration types to remove cluster settings
- Update go.mod to remove hashicorp/raft
- Run `go mod tidy`
- Update/remove affected unit tests
- Verify build succeeds

**Files to Remove**:
```
pkg/cluster/
├── raft.go           # DELETE
├── raft_fsm.go       # DELETE
├── raft_transport.go # DELETE
├── leader.go         # DELETE
└── cluster_test.go   # DELETE
```

**Definition of Done**:
- No Raft code remains
- `--mode=cluster` rejected with clear error
- Codebase compiles and tests pass

---

### Story 2: Refactor Agent Mode

**Priority**: Critical  
**Estimate**: 8 story points

**Description**:  
Refactor agent mode to support multiple backends per agent, explicit heartbeats, and improved identity management.

**Acceptance Criteria**:

- [ ] Agent can register multiple backends (services) per instance
- [ ] Each backend has independent health check configuration
- [ ] Heartbeat mechanism with configurable interval
- [ ] Service token authentication (pre-shared)
- [ ] Self-signed certificate generation for TOFU
- [ ] Gossip publishes to ALL configured Overwatch nodes
- [ ] Predictive health signals per backend
- [ ] Agent does NOT serve DNS (enforced)
- [ ] Graceful shutdown deregisters all backends
- [ ] Unit tests for new agent functionality

**Tasks**:

- Refactor `pkg/agent/` to support multi-backend
- Create `pkg/agent/identity.go` for TOFU cert generation
- Create `pkg/agent/heartbeat.go` for keepalive
- Update gossip message format for multi-backend
- Update configuration schema for new agent format
- Implement graceful deregistration on shutdown
- Write unit tests
- Update agent documentation

**Configuration Schema**:

```yaml
mode: agent

identity:
  service_token: "pre-shared-secret-token"
  region: us-east
  # cert_path: auto-generated if not specified

backends:
  - service: myapp
    address: 10.0.2.100
    port: 8080
    weight: 100
    health_check:
      type: http
      path: /health
      interval: 5s
      timeout: 2s
      failure_threshold: 3
      success_threshold: 2
      
  - service: otherapp
    address: 10.0.2.100
    port: 9090
    weight: 50
    health_check:
      type: tcp
      interval: 10s
      timeout: 3s

predictive:
  enabled: true
  cpu_threshold: 85
  memory_threshold: 90
  error_rate_threshold: 5
  check_interval: 10s

gossip:
  encryption_key: "base64-encoded-32-byte-key"  # REQUIRED
  overwatch_nodes:
    - overwatch-1.internal:7946
    - overwatch-2.internal:7946

heartbeat:
  interval: 10s
  missed_threshold: 3  # Deregister after 3 missed

logging:
  level: info
  format: json

metrics:
  enabled: true
  address: ":9100"
```

**Gossip Message Format**:

```go
type AgentHealthMessage struct {
    AgentID     string            `json:"agent_id"`
    Region      string            `json:"region"`
    Timestamp   time.Time         `json:"timestamp"`
    Backends    []BackendHealth   `json:"backends"`
    Predictive  *PredictiveState  `json:"predictive,omitempty"`
    Heartbeat   bool              `json:"heartbeat"`
}

type BackendHealth struct {
    Service         string        `json:"service"`
    Address         string        `json:"address"`
    Port            int           `json:"port"`
    Weight          int           `json:"weight"`
    Healthy         bool          `json:"healthy"`
    LastCheck       time.Time     `json:"last_check"`
    ConsecFailures  int           `json:"consec_failures"`
    Latency         time.Duration `json:"latency_ns"`
}
```

**Definition of Done**:
- Multi-backend registration works
- Heartbeat mechanism functional
- Service token authentication working
- 85%+ test coverage on agent package

---

### Story 3: Implement Overwatch Mode

**Priority**: Critical  
**Estimate**: 8 story points

**Description**:  
Create the Overwatch mode that serves authoritative DNS, receives agent gossip, performs external validation, and operates independently.

**Acceptance Criteria**:

- [ ] `--mode=overwatch` starts DNS server on configured address
- [ ] Receives and processes agent gossip messages
- [ ] Maintains backend registry from agent registrations
- [ ] Performs external health validation (configurable interval)
- [ ] Overwatch validation ALWAYS wins over agent claims
- [ ] Independent operation (no Overwatch-to-Overwatch coordination for health)
- [ ] Serves all configured zones authoritatively
- [ ] KV store for state persistence (bbolt)
- [ ] Health status API with current backend states
- [ ] Metrics endpoint with Overwatch-specific metrics
- [ ] Unit tests for Overwatch functionality

**Tasks**:

- Create `pkg/overwatch/` package
- Implement `pkg/overwatch/server.go` (main orchestration)
- Implement `pkg/overwatch/registry.go` (backend registration)
- Implement `pkg/overwatch/validator.go` (external health checks)
- Implement `pkg/overwatch/gossip_handler.go` (process agent messages)
- Wire DNS server to Overwatch registry
- Implement health authority hierarchy
- Update main.go for Overwatch init path
- Write unit tests
- Write integration tests

**Package Structure**:

```
pkg/overwatch/
├── server.go          # Main Overwatch orchestration
├── registry.go        # Backend registration and state
├── validator.go       # External health validation
├── gossip_handler.go  # Process incoming gossip
├── authority.go       # Health authority hierarchy
└── overwatch_test.go  # Unit tests
```

**Health Authority Implementation**:

```go
type HealthAuthority int

const (
    AuthorityAgent HealthAuthority = iota + 1  // Lowest
    AuthorityOverwatch                          // Overwatch external check
    AuthorityExternalTool                       // CloudWatch, etc.
    AuthorityHuman                              // Highest
)

type BackendState struct {
    Service          string
    Address          string
    Port             int
    Weight           int
    
    // Health from different sources
    AgentHealthy     bool
    AgentLastSeen    time.Time
    
    OverwatchHealthy bool
    OverwatchLastCheck time.Time
    
    Override         *HealthOverride  // API override if set
    
    // Computed effective health
    EffectiveHealthy bool
    Authority        HealthAuthority
}

func (b *BackendState) ComputeEffectiveHealth() {
    // Override wins if set
    if b.Override != nil {
        b.EffectiveHealthy = b.Override.Healthy
        b.Authority = b.Override.Authority
        return
    }
    
    // Overwatch validation always wins over agent
    b.EffectiveHealthy = b.OverwatchHealthy
    b.Authority = AuthorityOverwatch
}
```

**Definition of Done**:
- Overwatch serves DNS from agent-registered backends
- External validation overrides agent claims
- Independent operation verified
- 85%+ test coverage

---

### Story 4: Mandatory Gossip Security

**Priority**: Critical  
**Estimate**: 3 story points

**Description**:  
Enforce mandatory encryption and authentication for all gossip communication with no opt-out.

**Acceptance Criteria**:

- [ ] Gossip encryption key REQUIRED in configuration
- [ ] Startup fails with clear error if key missing
- [ ] AES-256 encryption via memberlist
- [ ] Key must be exactly 32 bytes (base64 encoded in config)
- [ ] Key validation on startup
- [ ] Documentation for key generation
- [ ] No `encryption_enabled: false` option exists

**Tasks**:

- Update gossip initialization to require key
- Add key validation (length, format)
- Update configuration validation
- Remove any encryption toggle options
- Add key generation documentation
- Write unit tests for key validation
- Update all example configurations

**Key Generation Documentation**:

```bash
# Generate a secure 32-byte key
openssl rand -base64 32

# Or using Go
go run -e 'import "crypto/rand"; import "encoding/base64"; b := make([]byte, 32); rand.Read(b); println(base64.StdEncoding.EncodeToString(b))'
```

**Error Messages**:

```
ERROR: gossip.encryption_key is required. OpenGSLB requires encrypted gossip communication.
       Generate a key with: openssl rand -base64 32

ERROR: gossip.encryption_key must be exactly 32 bytes (got 16). 
       Ensure you're using a 256-bit key.
```

**Definition of Done**:
- Cannot start without encryption key
- Clear error messages guide configuration
- All tests use encrypted gossip

---

### Story 5: Agent Identity and TOFU

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
Implement agent identity using service tokens and Trust-On-First-Use (TOFU) certificate pinning.

**Acceptance Criteria**:

- [ ] Agent generates self-signed certificate on first start
- [ ] Certificate stored locally (configurable path)
- [ ] Service token sent with first connection
- [ ] Overwatch validates token, pins certificate
- [ ] Subsequent connections authenticated by pinned cert
- [ ] Pinned certs stored in Overwatch KV store
- [ ] Certificate rotation mechanism (manual initially)
- [ ] Revocation via API (delete pinned cert)
- [ ] Unit tests for identity flow

**Tasks**:

- Implement `pkg/agent/identity.go`
- Implement `pkg/overwatch/agent_auth.go`
- Add certificate generation using crypto/x509
- Add token validation in Overwatch gossip handler
- Store pinned certs in bbolt
- Add cert revocation API endpoint
- Write unit tests
- Document identity flow

**Identity Flow**:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         AGENT IDENTITY FLOW                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   FIRST CONNECTION:                                                     │
│                                                                          │
│   Agent                                     Overwatch                   │
│     │                                           │                       │
│     │  1. Generate self-signed cert            │                       │
│     │  2. Gossip message with:                 │                       │
│     │     - service_token                      │                       │
│     │     - certificate                        │                       │
│     │     - backends[]                         │                       │
│     │─────────────────────────────────────────►│                       │
│     │                                           │  3. Validate token    │
│     │                                           │  4. Pin certificate   │
│     │                                           │  5. Store in KV       │
│     │                                           │  6. Register backends │
│     │                                           │                       │
│   SUBSEQUENT CONNECTIONS:                                               │
│                                                                          │
│   Agent                                     Overwatch                   │
│     │                                           │                       │
│     │  Gossip message with:                    │                       │
│     │     - certificate (same)                 │                       │
│     │     - backends[]                         │                       │
│     │─────────────────────────────────────────►│                       │
│     │                                           │  Verify cert matches  │
│     │                                           │  pinned cert          │
│     │                                           │  (no token needed)    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

**Certificate Storage**:

```go
// Agent side - stored on filesystem
~/.opengslb/agent.crt
~/.opengslb/agent.key

// Overwatch side - stored in KV
key: "pinned_certs/{agent_id}"
value: PEM-encoded certificate + metadata
```

**Definition of Done**:
- TOFU flow working end-to-end
- Certificates generated and stored
- Token validation functional
- Revocation API working

---

### Story 6: External Override API

**Priority**: High  
**Estimate**: 3 story points

**Description**:  
Implement API endpoints for external tools to override health state.

**Acceptance Criteria**:

- [ ] `PUT /api/v1/overrides/{service}/{address}` sets override
- [ ] `DELETE /api/v1/overrides/{service}/{address}` clears override
- [ ] `GET /api/v1/overrides` lists all active overrides
- [ ] Override includes: healthy (bool), reason (string), source (string)
- [ ] Overrides persist in KV store
- [ ] Overrides cleared on Overwatch restart (intentional)
- [ ] IP allowlist for API access
- [ ] Audit logging for override changes
- [ ] Unit tests for API endpoints

**Tasks**:

- Add override endpoints to `pkg/api/`
- Implement override storage in KV
- Wire overrides into health authority hierarchy
- Add audit logging
- Update API documentation
- Write unit tests

**API Specification**:

```yaml
# Set override
PUT /api/v1/overrides/{service}/{address}
Content-Type: application/json

{
  "healthy": false,
  "reason": "High latency detected by CloudWatch",
  "source": "cloudwatch-alarm-xyz"
}

Response: 200 OK
{
  "service": "myapp",
  "address": "10.0.1.10:8080",
  "healthy": false,
  "reason": "High latency detected by CloudWatch",
  "source": "cloudwatch-alarm-xyz",
  "created_at": "2025-12-10T10:30:00Z",
  "authority": "external_tool"
}

# Clear override
DELETE /api/v1/overrides/{service}/{address}
Response: 204 No Content

# List overrides
GET /api/v1/overrides
Response: 200 OK
{
  "overrides": [
    {
      "service": "myapp",
      "address": "10.0.1.10:8080",
      "healthy": false,
      "reason": "High latency detected by CloudWatch",
      "source": "cloudwatch-alarm-xyz",
      "created_at": "2025-12-10T10:30:00Z"
    }
  ]
}
```

**Definition of Done**:
- Override API functional
- Overrides affect DNS responses
- Audit logging working
- 85%+ test coverage

---

### Story 7: DNSSEC Foundation

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
Implement DNSSEC signing with secure defaults (enabled by default, explicit opt-out).

**Acceptance Criteria**:

- [ ] DNSSEC enabled by default
- [ ] Disabling requires explicit security acknowledgment
- [ ] NSEC3 for authenticated denial (prevents zone enumeration)
- [ ] Key generation on first start
- [ ] DS record exposed via API
- [ ] Key stored in KV store
- [ ] Signing performance acceptable (<10ms overhead)
- [ ] Unit tests for DNSSEC signing

**Tasks**:

- Add DNSSEC signing to DNS server
- Implement key generation
- Implement NSEC3 record generation
- Add DS record API endpoint
- Add configuration for opt-out with acknowledgment
- Write unit tests
- Document DS record publication process

**Configuration**:

```yaml
# Default (DNSSEC enabled)
dnssec:
  enabled: true
  algorithm: ECDSAP256SHA256  # Default
  nsec3:
    iterations: 10
    salt_length: 8

# Explicit opt-out (requires acknowledgment)
dnssec:
  enabled: false
  security_acknowledgment: "I understand that disabling DNSSEC removes cryptographic authentication of DNS responses and allows DNS spoofing attacks against my zones"
```

**DS Record API**:

```yaml
GET /api/v1/dnssec/ds

Response: 200 OK
{
  "zone": "gslb.example.com",
  "ds_records": [
    {
      "key_tag": 12345,
      "algorithm": 13,
      "digest_type": 2,
      "digest": "abc123...",
      "ds_record": "gslb.example.com. IN DS 12345 13 2 abc123..."
    }
  ],
  "created_at": "2025-12-10T10:00:00Z",
  "next_rotation": "2026-03-10T10:00:00Z"
}
```

**Note**: Key sync between Overwatches (Story 8) enables consistent DNSSEC across nodes.

**Definition of Done**:
- DNSSEC signing functional
- Opt-out requires acknowledgment
- DS record API working
- Performance acceptable

---

### Story 8: DNSSEC Key Sync

**Priority**: Medium  
**Estimate**: 3 story points

**Description**:  
Implement minimal Overwatch-to-Overwatch communication for DNSSEC key synchronization.

**Acceptance Criteria**:

- [ ] Overwatches poll peers for DNSSEC keys
- [ ] Configurable poll interval (default: 1 hour)
- [ ] Newest key wins (by timestamp)
- [ ] Key sync is ONLY inter-Overwatch communication
- [ ] Failed sync doesn't prevent DNS serving
- [ ] Sync status visible in metrics/API
- [ ] Unit tests for key sync

**Tasks**:

- Add `GET /api/v1/dnssec/keys` endpoint (internal)
- Implement key polling in Overwatch
- Implement key comparison and update logic
- Add sync status metrics
- Add peer configuration
- Write unit tests

**Configuration**:

```yaml
dnssec:
  enabled: true
  key_sync:
    peers:
      - "https://overwatch-2.internal:9090"
      - "https://overwatch-3.internal:9090"
    poll_interval: "1h"
    timeout: "30s"
```

**Key Sync Logic**:

```go
func (o *Overwatch) syncDNSSECKeys() {
    for _, peer := range o.config.DNSSEC.KeySync.Peers {
        keys, err := o.fetchKeysFromPeer(peer)
        if err != nil {
            o.metrics.KeySyncFailures.Inc()
            continue
        }
        
        for _, key := range keys {
            local := o.getLocalKey(key.Zone)
            if local == nil || key.CreatedAt.After(local.CreatedAt) {
                o.storeKey(key)
                o.metrics.KeysImported.Inc()
            }
        }
    }
}
```

**Definition of Done**:
- Key sync working between Overwatches
- Newest key propagates to all nodes
- Failure doesn't break DNS serving

---

### Story 9: Heartbeat and Stale Backend Detection

**Priority**: Medium  
**Estimate**: 3 story points

**Description**:  
Implement heartbeat mechanism for agents and stale backend detection in Overwatch.

**Acceptance Criteria**:

- [ ] Agents send explicit heartbeat at configurable interval
- [ ] Heartbeat message is lightweight (no full backend state unless changed)
- [ ] Overwatch tracks last heartbeat per agent
- [ ] Backends marked stale after N missed heartbeats
- [ ] Stale backends removed from DNS rotation
- [ ] Overwatch external check can recover stale backend if actually healthy
- [ ] Metrics for heartbeat status
- [ ] Unit tests for heartbeat logic

**Tasks**:

- Add heartbeat message type to gossip
- Implement heartbeat sender in agent
- Implement heartbeat tracker in Overwatch
- Implement stale detection logic
- Add recovery path via external validation
- Add metrics
- Write unit tests

**Heartbeat Logic**:

```go
// Agent side
func (a *Agent) heartbeatLoop() {
    ticker := time.NewTicker(a.config.Heartbeat.Interval)
    for {
        select {
        case <-ticker.C:
            a.sendHeartbeat()
        case <-a.ctx.Done():
            a.sendDeregister()
            return
        }
    }
}

// Overwatch side
func (o *Overwatch) checkStaleAgents() {
    threshold := o.config.Stale.Threshold // e.g., 30s
    
    for agentID, agent := range o.agents {
        if time.Since(agent.LastHeartbeat) > threshold {
            // Mark all backends from this agent as stale
            for _, backend := range agent.Backends {
                backend.Stale = true
                // Trigger external validation
                o.validator.QueueCheck(backend)
            }
        }
    }
}
```

**Definition of Done**:
- Heartbeat mechanism working
- Stale detection functional
- External validation can recover stale backends

---

### Story 10: Integration Testing and Documentation

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
Comprehensive integration tests and documentation updates for the new architecture.

**Acceptance Criteria**:

- [ ] Integration test: Agent → Overwatch registration
- [ ] Integration test: Multi-backend agent
- [ ] Integration test: Overwatch external validation veto
- [ ] Integration test: Override API affects DNS
- [ ] Integration test: Heartbeat and stale detection
- [ ] Integration test: DNSSEC signing
- [ ] Integration test: Multiple independent Overwatches
- [ ] Integration test: Agent failover to different Overwatch
- [ ] Updated ARCHITECTURE_DECISIONS.md
- [ ] Updated configuration documentation
- [ ] New deployment guide for agent-overwatch model
- [ ] Updated troubleshooting guide
- [ ] Migration guide from Sprint 4

**Tasks**:

- Write integration test suite
- Update `scripts/manual-integration-test.sh`
- Update all documentation
- Create migration guide
- Update website/roadmap
- Update PROGRESS.md

**Integration Test Scenarios**:

```go
func TestAgentRegistration(t *testing.T)
func TestMultiBackendAgent(t *testing.T)
func TestOverwatchVeto(t *testing.T)
func TestOverrideAPI(t *testing.T)
func TestHeartbeatStaleDetection(t *testing.T)
func TestDNSSECSigning(t *testing.T)
func TestMultipleOverwatches(t *testing.T)
func TestAgentOverwatchFailover(t *testing.T)
func TestGracefulShutdownDeregistration(t *testing.T)
```

**Documentation Updates**:

```
docs/
├── ARCHITECTURE_DECISIONS.md  # Add ADR-015
├── configuration.md           # Complete rewrite for new schema
├── deployment/
│   ├── agent.md              # NEW: Agent deployment guide
│   ├── overwatch.md          # NEW: Overwatch deployment guide
│   └── migration.md          # NEW: Migration from Sprint 4
├── operations/
│   ├── troubleshooting.md    # Update for new architecture
│   └── runbooks.md           # Update operational procedures
└── security/
    ├── gossip-security.md    # NEW: Gossip encryption guide
    └── dnssec.md             # NEW: DNSSEC configuration guide
```

**Definition of Done**:
- All integration tests passing
- Documentation complete and accurate
- Migration guide tested

---

## Sprint Backlog Summary

### Committed (48 story points):

| # | Story | Points | Priority |
|---|-------|--------|----------|
| 1 | Remove Raft and Cluster Infrastructure | 5 | Critical |
| 2 | Refactor Agent Mode | 8 | Critical |
| 3 | Implement Overwatch Mode | 8 | Critical |
| 4 | Mandatory Gossip Security | 3 | Critical |
| 5 | Agent Identity and TOFU | 5 | High |
| 6 | External Override API | 3 | High |
| 7 | DNSSEC Foundation | 5 | High |
| 8 | DNSSEC Key Sync | 3 | Medium |
| 9 | Heartbeat and Stale Detection | 3 | Medium |
| 10 | Integration Testing and Documentation | 5 | High |

**Total Committed**: 48 story points

This is an aggressive sprint given the architectural changes. Consider extending to 3 weeks or splitting into Sprint 5a/5b if needed.

---

## Technical Decisions

### Decision 1: Gossip Library

**Status**: Keep memberlist  
**Rationale**: Already integrated, well-tested, supports encryption natively.

### Decision 2: DNSSEC Library

**Status**: Needs Research  
**Options**:
- miekg/dns (already using, has DNSSEC support)
- Custom implementation

**Recommendation**: Use miekg/dns DNSSEC features  
**Decision Date**: Sprint Day 1

### Decision 3: Override Persistence

**Status**: Accepted  
**Decision**: Overrides cleared on Overwatch restart  
**Rationale**: 
- Prevents stale overrides from accumulating
- Forces external tools to re-apply on restart
- Simpler than persistent override management

### Decision 4: Certificate Storage Location

**Status**: Needs Discussion  
**Options**:
- `~/.opengslb/` (user home directory)
- `/etc/opengslb/` (system config)
- `/var/lib/opengslb/` (state data)
- Configurable path

**Recommendation**: `/var/lib/opengslb/` default, configurable  
**Decision Date**: Sprint Day 1

---

## Dependencies

### Dependencies to Remove

```go
// Remove from go.mod
- github.com/hashicorp/raft
- github.com/hashicorp/raft-boltdb
```

### Dependencies to Keep

```go
// Keep in go.mod
github.com/hashicorp/memberlist  // Gossip protocol
github.com/miekg/dns             // DNS server + DNSSEC
go.etcd.io/bbolt                 // KV store
gopkg.in/yaml.v3                 // Configuration
github.com/prometheus/client_golang  // Metrics
```

### New Dependencies

```go
// May need for TOFU certificates
// (likely covered by stdlib crypto/x509)
```

---

## Package Layout After Sprint 5

```
OpenGSLB/
├── cmd/
│   └── opengslb/
│       └── main.go              # Updated for agent/overwatch modes
├── pkg/
│   ├── agent/
│   │   ├── agent.go             # Refactored agent orchestration
│   │   ├── backend.go           # Multi-backend management
│   │   ├── identity.go          # NEW: TOFU certificate handling
│   │   ├── heartbeat.go         # NEW: Heartbeat mechanism
│   │   ├── predictive.go        # Keep: Predictive health
│   │   └── agent_test.go
│   ├── overwatch/               # NEW PACKAGE
│   │   ├── server.go            # Main Overwatch orchestration
│   │   ├── registry.go          # Backend registration
│   │   ├── validator.go         # External health validation
│   │   ├── gossip_handler.go    # Process agent messages
│   │   ├── authority.go         # Health authority hierarchy
│   │   ├── agent_auth.go        # TOFU verification
│   │   └── overwatch_test.go
│   ├── api/
│   │   ├── health.go            # Keep: Health status API
│   │   ├── overrides.go         # NEW: Override API
│   │   ├── dnssec.go            # NEW: DNSSEC DS record API
│   │   └── api_test.go
│   ├── config/
│   │   ├── config.go            # Updated for new schema
│   │   ├── types.go             # Updated types
│   │   └── validator.go         # Updated validation
│   ├── dns/
│   │   ├── server.go            # Keep
│   │   ├── handler.go           # Simplified (no leader check)
│   │   ├── dnssec.go            # NEW: DNSSEC signing
│   │   └── dns_test.go
│   ├── gossip/
│   │   ├── gossip.go            # Refactored for mandatory encryption
│   │   ├── messages.go          # Updated message types
│   │   └── gossip_test.go
│   ├── health/                  # Keep: Health check framework
│   ├── routing/                 # Keep: All routing algorithms
│   ├── store/                   # Keep: bbolt KV store
│   ├── logging/                 # Keep
│   ├── metrics/                 # Keep (update for new metrics)
│   └── version/                 # Keep
├── docs/
│   ├── ARCHITECTURE_DECISIONS.md  # Updated with ADR-015
│   ├── configuration.md           # Rewritten
│   ├── deployment/
│   │   ├── agent.md              # NEW
│   │   ├── overwatch.md          # NEW
│   │   └── migration.md          # NEW
│   └── security/
│       ├── gossip-security.md    # NEW
│       └── dnssec.md             # NEW
└── test/
    └── integration/
        └── integration_test.go   # Rewritten for new architecture
```

**Removed Directories**:
```
pkg/cluster/    # DELETE (Raft implementation)
```

---

## Risks & Mitigation

### Risk 1: Sprint Scope Too Large

**Probability**: High  
**Impact**: High  
**Mitigation**:
- Stories 7-8 (DNSSEC) could move to Sprint 6
- Prioritize core agent-overwatch flow (Stories 1-4)
- Consider 3-week sprint if needed

### Risk 2: Breaking Changes for Existing Users

**Probability**: High  
**Impact**: Medium  
**Mitigation**:
- Clear migration guide
- `--mode=standalone` → `--mode=overwatch` documented
- Example configurations for common patterns

### Risk 3: DNSSEC Complexity

**Probability**: Medium  
**Impact**: Medium  
**Mitigation**:
- Start with basic signing, iterate
- NSEC3 can be phase 2 if needed
- Key sync can be simplified initially

### Risk 4: Gossip Security Migration

**Probability**: Low  
**Impact**: Low  
**Mitigation**:
- Clear error messages on startup
- Key generation documented
- Example configs include encryption key placeholder

---

## Sprint Schedule

### Week 1

**Days 1-2**:
- Story 1: Remove Raft and Cluster Infrastructure
- Decision: Certificate storage location
- Decision: DNSSEC library

**Days 3-5**:
- Story 2: Refactor Agent Mode
- Story 4: Mandatory Gossip Security
- Begin Story 3: Implement Overwatch Mode

### Week 2

**Days 1-2**:
- Story 3: Complete Overwatch Mode
- Story 5: Agent Identity and TOFU

**Days 3-4**:
- Story 6: External Override API
- Story 9: Heartbeat and Stale Detection
- Story 7: DNSSEC Foundation (if time)

**Day 5**:
- Story 10: Integration Testing and Documentation
- Story 8: DNSSEC Key Sync (if time)
- Sprint review preparation

---

## Success Criteria

### Sprint Success

- [ ] `--mode=agent` fully functional with multi-backend support
- [ ] `--mode=overwatch` serving DNS from agent registrations
- [ ] Overwatch external validation working
- [ ] Gossip encrypted (mandatory)
- [ ] Agent identity/TOFU working
- [ ] Override API functional
- [ ] No Raft code remaining

### Quality Metrics

- Unit test coverage >85% overall
- All integration tests passing
- No critical bugs in main branch
- Documentation complete for new architecture

### Migration Ready

- [ ] Existing standalone users can migrate
- [ ] Clear upgrade path documented
- [ ] Example configurations provided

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

- [ ] All critical/high stories complete
- [ ] Agent-Overwatch architecture functional
- [ ] Migration path documented
- [ ] PROGRESS.md updated
- [ ] Retrospective completed

---

## Post-Sprint 5 Preview (Sprint 6)

Based on completion of architecture pivot, Sprint 6 will focus on:

- Geolocation routing (GeoIP integration)
- Latency-based routing
- Grafana dashboards for new metrics
- CLI management tool
- Configuration includes
- DNSSEC completion (if deferred from Sprint 5)
- Windows support validation

---

## References

- [ADR-015: Agent-Overwatch Architecture](./docs/ARCHITECTURE_DECISIONS.md)
- [Previous Sprint 4 Planning](./Sprint%204%20Planning.md)
- [hashicorp/memberlist](https://github.com/hashicorp/memberlist)
- [miekg/dns DNSSEC](https://pkg.go.dev/github.com/miekg/dns#section-readme)

---

**Document Version**: 1.0  
**Last Updated**: December 2025  
**Sprint Master**: Logan Ross  
**Product Owner**: Logan Ross
