# Sprint 4 Planning - Distributed Architecture Foundation

## Sprint Overview

**Sprint Duration**: 3 weeks (extended due to foundational nature)  
**Sprint Goal**: Implement the distributed agent architecture foundation enabling high-availability deployments with Raft consensus and gossip-based health propagation  
**Sprint Dates**: [Add your dates]

## Sprint Context

### The Pivot

Sprint 4 was originally planned to focus on operational features (geolocation routing, Grafana dashboards, configuration includes). After architectural review, we've decided to pivot toward building the distributed foundation that will make OpenGSLB truly enterprise-grade.

**Why This Pivot?**

OpenGSLB's differentiator isn't just "another free GSLB"—it's the combination of:
- **Predictive health**: Agents know they're about to fail before external checks detect it
- **Reactive validation**: Overwatch confirms agent self-assessment from outside perspective
- **Zero-downtime failover**: Raft consensus ensures sub-second leader election

Building features like geolocation on a single-node architecture would require rework later. Building the distributed foundation first means all future features are designed correctly from the start.

### What We Have Now (Post-Sprint 3)

- DNS server (A/AAAA records, UDP/TCP)
- Three routing algorithms (round-robin, weighted, failover)
- Two health check types (HTTP/HTTPS, TCP)
- Configuration hot-reload via SIGHUP
- Prometheus metrics endpoint
- Health status REST API
- Structured logging (JSON/text)
- Docker deployment

### What This Sprint Delivers

- `--mode=standalone` / `--mode=cluster` runtime modes
- Raft consensus for leader election
- Leader-only DNS serving (non-leaders return REFUSED)
- Gossip protocol for health event propagation
- Predictive health signals from agents
- External veto/override capability
- Embedded KV store (bbolt, Raft-replicated in cluster mode)

---

## Architecture Reference

See these ADRs for detailed design:
- **ADR-012**: Distributed Agent Architecture & HA Control Plane
- **ADR-013**: Hybrid Configuration & KV Store Strategy
- **ADR-014**: Runtime Mode Semantics

---

## User Stories

### Story 1: Runtime Mode Flag & Startup Refactor

**Priority**: Critical  
**Estimate**: 3 story points

**Description**:  
As a developer, I need the `--mode` flag infrastructure so that OpenGSLB can start in either standalone or cluster mode with appropriate behavior.

**Acceptance Criteria**:

- [ ] `--mode=standalone` flag (default behavior, backward compatible)
- [ ] `--mode=cluster` flag recognized (errors gracefully until Raft implemented)
- [ ] `--bootstrap` flag for initial cluster formation
- [ ] `--join` flag for joining existing cluster
- [ ] Mode selection logged at startup
- [ ] Configuration struct extended for cluster settings
- [ ] Existing functionality unchanged in standalone mode
- [ ] Unit tests for flag parsing and mode selection

**Tasks**:

- Add `--mode`, `--bootstrap`, `--join` flags to main.go
- Extend config types with `ClusterConfig` struct
- Create `pkg/cluster/mode.go` with mode detection logic
- Refactor Application startup for mode-aware initialization
- Add startup logging for mode selection
- Write unit tests for mode selection
- Update configuration documentation

**Definition of Done**:

- Standalone mode works exactly as before
- Cluster mode flags accepted (stub implementation OK)
- 90%+ test coverage on new code

---

### Story 2: Raft Integration & Leader Election

**Priority**: Critical  
**Estimate**: 8 story points

**Description**:  
As a cluster node, I need to participate in Raft consensus so that a single leader is elected and cluster state is consistent.

**Acceptance Criteria**:

- [ ] `hashicorp/raft` integrated with bbolt backend
- [ ] Raft cluster forms successfully with 3 nodes
- [ ] Leader election completes within 2 seconds
- [ ] Leader changes detected and logged
- [ ] Raft data persisted to configured directory
- [ ] Graceful handling of node failures
- [ ] `cluster.IsLeader()` API available to other components
- [ ] Raft metrics exposed to Prometheus
- [ ] Integration test with 3-node cluster

**Tasks**:

- Add `hashicorp/raft` and `raft-boltdb` dependencies
- Create `pkg/cluster/raft.go` with Raft setup
- Create `pkg/cluster/fsm.go` for Raft FSM (finite state machine)
- Implement `ClusterManager` interface
- Add leader change callbacks
- Implement node discovery via `--join` addresses
- Add Raft metrics to Prometheus
- Write integration test for 3-node election
- Document Raft configuration options

**Package Structure**:

```
pkg/cluster/
├── cluster.go      # ClusterManager interface and factory
├── mode.go         # Mode detection and validation
├── raft.go         # Raft setup and management
├── fsm.go          # Raft FSM implementation
├── transport.go    # Raft network transport
└── cluster_test.go # Unit and integration tests
```

**Technical Notes**:

- Use `raft.NewTCPTransport` for Raft communication
- FSM applies KV operations to bbolt
- Leader election timeout: 1s (configurable)
- Heartbeat timeout: 1s (configurable)
- Snapshot every 8192 log entries

**Definition of Done**:

- 3-node cluster elects leader reliably
- Leader failure triggers re-election within 2s
- Raft state persists across restarts
- 85%+ test coverage

---

### Story 3: Leader Guard in DNS Handler

**Priority**: Critical  
**Estimate**: 3 story points

**Description**:  
As a DNS client, I should only receive authoritative answers from the cluster leader so that I get consistent routing decisions.

**Acceptance Criteria**:

- [ ] DNS handler checks `cluster.IsLeader()` before processing
- [ ] Non-leader nodes return REFUSED for all queries
- [ ] Leader transition immediately activates/deactivates DNS
- [ ] No query loss during leader transition (clients retry)
- [ ] Standalone mode always acts as leader
- [ ] Metrics track queries received vs refused (non-leader)
- [ ] Logging indicates leader state changes

**Tasks**:

- Add `ClusterManager` dependency to DNS handler
- Implement leader check in `ServeDNS()`
- Return REFUSED response for non-leaders
- Subscribe to leader change events
- Add metrics for refused queries
- Update DNS handler tests
- Add integration test for leader transition

**Code Example**:

```go
func (h *Handler) ServeDNS(w dns.ResponseWriter, r *dns.Msg) {
    // In cluster mode, only leader serves DNS
    if h.cluster != nil && !h.cluster.IsLeader() {
        h.metrics.RefusedQueries.Inc()
        m := new(dns.Msg)
        m.SetRcode(r, dns.RcodeRefused)
        w.WriteMsg(m)
        return
    }
    
    // Normal query processing...
}
```

**Definition of Done**:

- Non-leaders refuse queries
- Leader serves queries normally
- Transition is seamless (no query loss with client retry)
- Standalone mode unaffected

---

### Story 4: Gossip Protocol Integration

**Priority**: Critical  
**Estimate**: 8 story points

**Description**:  
As a cluster node, I need to participate in gossip protocol so that health events propagate quickly across all nodes.

**Acceptance Criteria**:

- [ ] `hashicorp/memberlist` integrated for gossip
- [ ] Nodes discover each other via gossip
- [ ] Health events broadcast to all nodes within 500ms
- [ ] Node join/leave events detected and logged
- [ ] Gossip encryption supported (optional)
- [ ] Gossip metrics exposed to Prometheus
- [ ] Integration with health manager for event publishing
- [ ] Integration test for health event propagation

**Tasks**:

- Add `hashicorp/memberlist` dependency
- Create `pkg/cluster/gossip.go` with memberlist setup
- Define gossip message types for health events
- Create `pkg/cluster/delegate.go` for memberlist callbacks
- Integrate gossip with health manager
- Add node join/leave handling
- Add gossip metrics
- Write integration test for event propagation
- Document gossip configuration

**Gossip Message Types**:

```go
type GossipMessage struct {
    Type      MessageType
    NodeID    string
    Timestamp time.Time
    Payload   []byte
}

type MessageType uint8

const (
    MsgHealthUpdate MessageType = iota  // Server health changed
    MsgPredictive                       // Agent predicting failure
    MsgOverride                         // Overwatch override
)

type HealthUpdate struct {
    ServerAddr string
    Region     string
    Healthy    bool
    Latency    time.Duration
    Error      string
}

type PredictiveSignal struct {
    NodeID     string
    Signal     string  // "bleed", "drain", "critical"
    Reason     string  // "cpu_high", "memory_pressure", "error_rate"
    Value      float64 // Current metric value
    Threshold  float64 // Threshold that triggered signal
}
```

**Definition of Done**:

- Health events propagate to all nodes within 500ms
- Node membership tracked accurately
- Gossip works alongside Raft
- 85%+ test coverage

---

### Story 5: Predictive Health Signals

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
As an agent node, I need to monitor local system metrics and signal when I'm likely to fail so that traffic can be proactively shifted away.

**Acceptance Criteria**:

- [ ] CPU utilization monitoring with configurable threshold
- [ ] Memory utilization monitoring with configurable threshold
- [ ] Health check error rate monitoring
- [ ] "Bleed me" signal sent via gossip when thresholds exceeded
- [ ] Gradual weight reduction (not instant removal)
- [ ] Signal cleared when metrics return to normal
- [ ] Configurable thresholds per metric
- [ ] Metrics exposed for monitoring
- [ ] Unit tests for threshold detection

**Tasks**:

- Create `pkg/agent/monitor.go` for local metrics collection
- Implement CPU monitoring (via /proc or gopsutil)
- Implement memory monitoring
- Implement health check error rate tracking
- Create `pkg/agent/predictor.go` for threshold evaluation
- Integrate with gossip for signal broadcasting
- Add configuration for thresholds
- Write unit tests
- Document predictive health configuration

**Configuration Example**:

```yaml
cluster:
  predictive_health:
    enabled: true
    cpu:
      threshold: 90      # Percentage
      bleed_duration: 30s
    memory:
      threshold: 85      # Percentage
      bleed_duration: 30s
    error_rate:
      threshold: 10      # Errors per minute
      window: 60s
      bleed_duration: 60s
```

**Bleed Behavior**:

1. Metric exceeds threshold → "bleed" signal emitted
2. Leader receives signal via gossip
3. Leader gradually reduces server weight over `bleed_duration`
4. If metric recovers → weight gradually restored
5. If metric worsens or server fails health check → immediate removal

**Definition of Done**:

- CPU/memory/error rate monitored
- Thresholds trigger bleed signals
- Signals propagate via gossip
- 85%+ test coverage

---

### Story 6: External Veto Logic (Overwatch Validation)

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
As the overwatch (leader), I need to validate agent health claims with external checks so that I can veto false positives and confirm true failures.

**Acceptance Criteria**:

- [ ] Leader performs external health checks on all servers
- [ ] Agent "healthy" claim can be vetoed if external check fails
- [ ] Agent "unhealthy" claim validated before action
- [ ] Veto decisions logged with reasoning
- [ ] Configurable veto behavior (strict vs permissive)
- [ ] Metrics for veto events
- [ ] Integration with routing decisions

**Tasks**:

- Create `pkg/cluster/overwatch.go` for leader-side validation
- Implement external health check scheduling
- Add veto logic comparing agent vs external results
- Integrate with routing weight adjustments
- Add veto metrics and logging
- Write unit tests for veto scenarios
- Document veto behavior

**Veto Scenarios**:

| Agent Says | External Check | Action | Reasoning |
|------------|----------------|--------|-----------|
| Healthy | Passes | Serve traffic | Agreement |
| Healthy | Fails | **VETO** - Mark unhealthy | Agent may be misconfigured |
| Unhealthy | Passes | Investigate | Possible agent issue, serve cautiously |
| Unhealthy | Fails | Mark unhealthy | Agreement |
| Bleed me | Passes | Honor bleed | Trust predictive signal |
| Bleed me | Fails | Immediate removal | Confirmed problem |

**Configuration Example**:

```yaml
cluster:
  overwatch:
    external_check_interval: 10s
    veto_mode: balanced  # strict, balanced, permissive
    # strict: external check always wins
    # balanced: veto only clear disagreements
    # permissive: trust agents unless external clearly fails
```

**Definition of Done**:

- Leader validates agent health claims
- Veto logic implemented for disagreements
- Configurable strictness
- 85%+ test coverage

---

### Story 7: Embedded KV Store

**Priority**: High  
**Estimate**: 5 story points

**Description**:  
As a cluster component, I need an embedded KV store so that runtime state persists and replicates across nodes.

**Acceptance Criteria**:

- [ ] bbolt-based KV store for standalone mode
- [ ] Raft-replicated KV store for cluster mode
- [ ] API for get/set/delete operations
- [ ] Prefix-based listing for namespaced keys
- [ ] TTL support for transient data (optional)
- [ ] Consistent reads in cluster mode (read from leader)
- [ ] Integration with health status storage
- [ ] Backup/snapshot capability
- [ ] Unit tests for KV operations

**Tasks**:

- Create `pkg/store/store.go` with KV interface
- Implement `pkg/store/bbolt.go` for local storage
- Implement `pkg/store/raft.go` for replicated storage
- Integrate with Raft FSM for apply operations
- Add TTL support for health state
- Create store factory based on mode
- Write unit tests
- Document KV store behavior

**KV Interface**:

```go
type Store interface {
    Get(ctx context.Context, key string) ([]byte, error)
    Set(ctx context.Context, key string, value []byte) error
    Delete(ctx context.Context, key string) error
    List(ctx context.Context, prefix string) ([]KVPair, error)
    Watch(ctx context.Context, prefix string) (<-chan WatchEvent, error)
}

type KVPair struct {
    Key   string
    Value []byte
}

type WatchEvent struct {
    Type  EventType  // Set, Delete
    Key   string
    Value []byte
}
```

**Key Namespaces**:

```
health/           # Health state
  {region}/{server} = {healthy, latency, last_check, ...}
  
agents/           # Agent metadata
  {node_id}/cpu = 45.2
  {node_id}/memory = 72.1
  
overrides/        # Runtime overrides (ADR-013)
  {region}/{server}/weight = 50
  
cluster/          # Cluster state
  leader = node-1
  members = [node-1, node-2, node-3]
```

**Definition of Done**:

- KV store works in both modes
- Raft replication consistent
- Watch API functional
- 85%+ test coverage

---

### Story 8: Integration Testing & Documentation

**Priority**: High  
**Estimate**: 3 story points

**Description**:  
As a developer, I need comprehensive integration tests and documentation so that the distributed architecture is validated and understandable.

**Acceptance Criteria**:

- [ ] Integration test: 3-node cluster formation
- [ ] Integration test: leader election and re-election
- [ ] Integration test: DNS serving only on leader
- [ ] Integration test: health event gossip propagation
- [ ] Integration test: predictive health signal flow
- [ ] Integration test: overwatch veto scenario
- [ ] Updated ARCHITECTURE_DECISIONS.md committed
- [ ] Updated configuration documentation
- [ ] Cluster deployment guide
- [ ] Troubleshooting guide for cluster issues

**Tasks**:

- Create `test/integration/cluster_test.go`
- Implement multi-node test harness
- Write election test scenarios
- Write gossip propagation tests
- Write end-to-end cluster test
- Update all architecture documentation
- Create `docs/operations/cluster-deployment.md`
- Update troubleshooting guide
- Update PROGRESS.md

**Test Scenarios**:

1. **Cluster Formation**: Start 3 nodes, verify leader elected
2. **Leader Failure**: Kill leader, verify new election within 2s
3. **DNS Routing**: Query each node, verify only leader responds
4. **Health Gossip**: Update health on one node, verify propagation
5. **Predictive Signal**: Simulate high CPU, verify bleed signal
6. **Overwatch Veto**: Simulate disagreement, verify veto behavior
7. **Graceful Shutdown**: Stop node gracefully, verify cluster stability

**Definition of Done**:

- All integration tests passing
- Documentation complete and reviewed
- Ready for Sprint 5 features

---

## Sprint Backlog Summary

| # | Story | Points | Priority |
|---|-------|--------|----------|
| 1 | Runtime Mode Flag & Startup Refactor | 3 | Critical |
| 2 | Raft Integration & Leader Election | 8 | Critical |
| 3 | Leader Guard in DNS Handler | 3 | Critical |
| 4 | Gossip Protocol Integration | 8 | Critical |
| 5 | Predictive Health Signals | 5 | High |
| 6 | External Veto Logic (Overwatch) | 5 | High |
| 7 | Embedded KV Store | 5 | High |
| 8 | Integration Testing & Documentation | 3 | High |

**Total**: 40 story points over 3 weeks (~13 points/week)

---

## Dependencies

### New Go Dependencies

```go
require (
    github.com/hashicorp/raft v1.6.0
    github.com/hashicorp/raft-boltdb/v2 v2.3.0
    github.com/hashicorp/memberlist v0.5.0
    github.com/shirou/gopsutil/v3 v3.24.0  // For CPU/memory monitoring
    go.etcd.io/bbolt v1.3.8
)
```

### External Dependencies

- None (all embedded, aligns with self-hosted philosophy)

---

## Technical Decisions

### Decision 1: Raft Transport

**Status**: Accepted  
**Decision**: Use TCP transport with TLS optional  
**Rationale**: 
- TCP reliable for leader election
- TLS can be enabled for production
- Simple to configure

### Decision 2: Gossip Encryption

**Status**: Accepted  
**Decision**: Optional encryption with shared key  
**Rationale**:
- Not all deployments need encryption
- Simple symmetric key for those that do
- Same pattern as Consul/Nomad

### Decision 3: Predictive Health Metrics

**Status**: Accepted  
**Decision**: Start with CPU, memory, error rate  
**Rationale**:
- These cover 90% of failure predictions
- gopsutil provides cross-platform support
- Custom hooks can be added later

---

## Sprint Schedule

### Week 1

**Days 1-2**:
- Story 1: Runtime Mode Flag & Startup Refactor
- Begin Story 2: Raft Integration

**Days 3-5**:
- Story 2: Raft Integration & Leader Election (complete)
- Story 3: Leader Guard in DNS Handler

### Week 2

**Days 1-3**:
- Story 4: Gossip Protocol Integration
- Story 7: Embedded KV Store

**Days 4-5**:
- Story 5: Predictive Health Signals
- Begin Story 6: External Veto Logic

### Week 3

**Days 1-2**:
- Story 6: External Veto Logic (complete)
- Integration testing begins

**Days 3-5**:
- Story 8: Integration Testing & Documentation
- Bug fixes and polish
- Sprint review preparation

---

## Risks & Mitigation

### Risk 1: Raft Complexity

**Probability**: Medium  
**Impact**: High  
**Mitigation**:
- hashicorp/raft is battle-tested (Consul, Nomad, Vault)
- Start with basic election, add features incrementally
- Extensive logging for debugging

### Risk 2: Gossip + Raft Interaction

**Probability**: Medium  
**Impact**: Medium  
**Mitigation**:
- Clear separation: Raft for consensus, gossip for events
- Gossip doesn't affect Raft leader election
- Test interaction thoroughly

### Risk 3: Extended Sprint Duration

**Probability**: Low  
**Impact**: Medium  
**Mitigation**:
- 3-week sprint accounts for complexity
- Stories ordered by dependency
- Can defer Story 6 (veto) if needed

### Risk 4: Integration Test Infrastructure

**Probability**: Medium  
**Impact**: Medium  
**Mitigation**:
- Use docker-compose for multi-node tests
- Can run in CI with proper setup
- Local testing with multiple processes

---

## Success Criteria

### Sprint Success

- [ ] 3-node cluster forms and elects leader
- [ ] Leader failure triggers re-election within 2 seconds
- [ ] Only leader serves DNS queries
- [ ] Health events propagate via gossip within 500ms
- [ ] Predictive signals trigger gradual weight reduction
- [ ] Standalone mode works exactly as before

### Quality Metrics

- Unit test coverage >85% for new packages
- All integration tests passing
- No critical bugs in main branch
- Documentation complete for cluster deployment

### Architecture Validation

- [ ] ADR-012 implementation matches design
- [ ] ADR-013 KV store behaves as specified
- [ ] ADR-014 mode semantics correctly implemented

---

## Definition of Done (Sprint)

- [ ] All 8 stories meet individual DoD
- [ ] Sprint goal achieved (distributed foundation working)
- [ ] 3-node integration test passes reliably
- [ ] Standalone mode regression tests pass
- [ ] Docker images build with new functionality
- [ ] Documentation updated (ADRs, config, operations)
- [ ] PROGRESS.md reflects Sprint 4 completion
- [ ] Retrospective completed

---

## Post-Sprint 4 Preview (Sprint 5)

With the distributed foundation in place, Sprint 5 returns to feature work:

- Geolocation routing (designed for distributed architecture)
- Latency-based routing (using gossip-aggregated latency data)