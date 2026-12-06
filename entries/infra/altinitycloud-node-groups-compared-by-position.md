---
title: altinitycloud provider compares node_groups by position, so an inserted node group rewrites the plan
summary: Adding a type inside an existing node group shifts every later group in the plan diff; add it as its own group last
tags: [terraform, hcl, config]
date: 2026-12-06
confidence: confirmed
symptoms:
  - "node_type = \"m7g.xlarge\" -> \"r6g.large\""
  - "reservations - \"CLICKHOUSE\" + \"SYSTEM\" + \"ZOOKEEPER\""
  - "node_groups = ["
  - "altinitycloud_env_k8s"
---

**Problem:** A config change that only adds one instance type to one Altinity
node group produces a plan where existing groups appear to change into other
groups. For example, a CLICKHOUSE group shows
`node_type = "m7g.xlarge" -> "r6g.large"` and
`reservations: -"CLICKHOUSE" +"SYSTEM" +"ZOOKEEPER"`, and its tolerations are
removed. It reads as if the ClickHouse node group becomes a ZooKeeper group.

**Cause:** The module expands a `node_types` list into one node group per type,
so inserting a type early in the list shifts every later group one position
down. The `altinity/altinitycloud` provider (0.7.5) compares `node_groups` as an
ordered list and does not reorder it before diffing: `nodeGroupsToModel` in
`internal/provider/env/k8s/model.go` keeps the API order, and unlike
`custom_node_types` and `storage_classes` there is no `ReorderByKey` for node
groups. The plan is positional, not a set comparison. The applied end state is
correct; only the diff is confusing.

**Fix:** Give the new type its own node group and put it last in the list. Then
the existing groups show no change and the plan has one added group. Do this
even when the types share `reservations`, `zones` and
`capacity_per_zone`.

**Applies to:** `altinity/altinitycloud` provider (confirmed on 0.7.5), any
Terraform/OpenTofu module that builds `altinitycloud_env_k8s.node_groups` from
a list of node types.
