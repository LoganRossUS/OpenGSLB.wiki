Sprint 3 Planning - OpenGSLB Advanced Features
Sprint Overview
Sprint Duration: 2 weeks
Sprint Goal: Expand routing capabilities and operational features with weighted routing, active/standby failover, TCP health checks, and configuration hot-reload
Sprint Dates: [Add your dates]
Sprint Context
Sprint 2 delivered a minimal but complete vertical slice. Sprint 3 expands the feature set horizontally - more routing algorithms, more health check types, and the operational capability to reload configuration without downtime.
What We Have Now

Working DNS server (A records, UDP/TCP)
HTTP health checks with threshold-based state transitions
Round-robin routing excluding unhealthy servers
Structured logging and Prometheus metrics
Docker deployment

What Users Are Asking For
Based on the roadmap and project goals:

Weighted routing - proportional traffic distribution
Active/Standby - predictable failover ordering
TCP health checks - non-HTTP backend support
Hot reload - zero-downtime config changes

User Stories
Story 1: Weighted Routing Algorithm
Priority: Critical
Estimate: 5 story points
Description:
As an operator, I need to distribute traffic proportionally based on server weights so that higher-capacity servers receive more traffic.
Acceptance Criteria:

 Weighted round-robin implementation respects server weights
 Weight of 0 excludes server from rotation
 Unhealthy servers excluded regardless of weight
 Distribution approximately matches weight ratios over time
 Thread-safe for concurrent queries
 Unit tests verify proportional distribution
 Configuration documented

Tasks:

Implement WeightedRouter in pkg/routing/weighted.go
Register in router factory
Add integration with health provider
Write unit tests with statistical distribution verification
Update configuration documentation
Add example config

Algorithm Notes:
Weighted round-robin using a virtual server approach: server with weight 100 gets 2x the selections of server with weight 50. Track cumulative weights and rotate through expanded list.
