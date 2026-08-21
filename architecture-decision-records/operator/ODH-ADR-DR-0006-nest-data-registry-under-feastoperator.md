# ODH-ADR-DR-0006: Add `data` DSC component with Data Registry, deprecate `feastoperator`

|                |            |
| -------------- | ---------- |
| Date           | 2026-08-21 |
| Scope          | Data Registry, Feature Store, DSC API, feast-module-operator |
| Status         | Draft |
| Authors        | Michal Stokluska |
| Supersedes     | N/A |
| Superseded by: | N/A |
| Tickets        | TBD |
| Other docs:    | [ODH-ADR-MS-0005](https://github.com/opendatahub-io/architecture-decision-records/pull/155) (MaaS precedent), [opendatahub-operator PR #3723](https://github.com/opendatahub-io/opendatahub-operator/pull/3723) |

## What

Add a new top-level `data` component to the DataScienceCluster (DSC) spec with two sub-components: `featureStore` and `dataRegistry`. Retain the existing `feastoperator` field as deprecated with default `Removed` and one-directional `Managed → Removed` transition. This follows the same pattern established by [ODH-ADR-MS-0005](https://github.com/opendatahub-io/architecture-decision-records/pull/155) when MaaS moved from `kserve.modelsAsService` to `aigateway.modelsAsAService`.

The `data` component is served by the existing feast-module-operator. A future rename to data-module-operator is deferred until Data Connect Hub (DCH) exits Dev Preview and joins as a third sub-component.

## Why

The Feast operator will serve two distinct capabilities:

1. **Feature Store** — the original Feast function (feature management for ML training/serving).
2. **Data Registry** — a new Iceberg REST Catalog-compatible metadata server for registering, discovering, and governing data assets.

Platform admins need independent control over these capabilities. The current `feastoperator` field is a single on/off switch — and its name ("feastoperator") doesn't communicate the broader data platform scope.

Additionally, `feastoperator` as a name is operator-centric (describes *what runs*) rather than capability-centric (describes *what it does*). Other DSC components follow the capability pattern: `aigateway`, `dashboard`, `aipipelines`. A `data` component fits this convention and provides a natural home for data-related sub-components as the platform grows.

DSC v2 is a GA API, so we cannot remove or rename `feastoperator` — but we can add a new field alongside it, exactly as MaaS did.

## Goals

- Add `data` as a new top-level DSC component with `featureStore` and `dataRegistry` sub-components.
- Retain `feastoperator` as deprecated, default `Removed`, one-directional CEL (`Managed → Removed` allowed, `Removed → Managed` blocked).
- Provide fallback: `feastoperator: Managed` (without `data` set) continues to work, deploying Feature Store as today.
- `data` takes precedence when both are set.
- feast-module-operator translates `data.dataRegistry.managementState` to the `FeatureStore` CR annotation.
- Prepare the path for DCH to join as `data.dataConnectHub` in a future release.

## Non-Goals

- Adding `dataConnectHub` sub-component — DCH remains Dev Preview with its own deployment mechanism.
- Renaming feast-module-operator to data-module-operator — deferred until DCH joins.
- Changing how the upstream Feast operator works — it already reacts to the data-registry annotation.

## How

### Phase 1: DSC API change (opendatahub-operator)

Add `data` as a new top-level component:

```go
// api/components/v1alpha1/data_types.go (new file)

type DSCData struct {
    common.ManagementSpec `json:",inline"`
    DataCommonSpec        `json:",inline"`
}

type DataCommonSpec struct {
    // FeatureStore controls the Feast Feature Store capability.
    // +optional
    FeatureStore DSCFeatureStoreSpec `json:"featureStore,omitempty"`

    // DataRegistry controls the Data Registry server (Iceberg REST Catalog).
    // +optional
    DataRegistry DSCDataRegistrySpec `json:"dataRegistry,omitempty"`
}

type DSCFeatureStoreSpec struct {
    common.ManagementSpec `json:",inline"`
}

type DSCDataRegistrySpec struct {
    common.ManagementSpec `json:",inline"`
}
```

Update DSC v2 spec:

```go
// datasciencecluster_types.go

// Existing — retained, deprecated:
FeastOperator componentApi.DSCFeastOperator `json:"feastoperator,omitempty"`

// New:
Data componentApi.DSCData `json:"data,omitempty"`
```

DSC spec becomes:

```yaml
spec:
  components:
    # New (canonical):
    data:
      managementState: Managed          # master switch
      featureStore:
        managementState: Managed        # Feast Feature Store
      dataRegistry:
        managementState: Managed        # Data Registry server

    # Deprecated (retained for backward compat):
    feastoperator:
      managementState: Removed          # default Removed
```

### Phase 2: Deprecation of `feastoperator`

Following the MaaS ADR pattern exactly:

- `feastoperator.managementState` defaults to `Removed`.
- CEL validation: `Managed → Removed` allowed, `Removed → Managed` blocked.
- Setting `feastoperator: Managed` produces a deprecation `Warning` pointing at `data`.
- `data` takes precedence when set. `feastoperator` is only consulted as fallback when `data` is not present.

Fallback logic in the module handler:

```go
func resolveDataState(dsc *dscv2.DataScienceCluster) (featureStore, dataRegistry ManagementState) {
    if dsc.Spec.Components.Data.ManagementState != "" {
        // New field takes precedence
        featureStore = dsc.Spec.Components.Data.FeatureStore.ManagementState
        dataRegistry = dsc.Spec.Components.Data.DataRegistry.ManagementState
        return
    }
    // Fallback: legacy feastoperator field
    if dsc.Spec.Components.FeastOperator.ManagementState == "Managed" {
        featureStore = "Managed"
        dataRegistry = "Removed"  // legacy didn't have data registry
    }
    return
}
```

### Phase 3: Module handler propagation (opendatahub-operator)

The module handler reads the resolved states and passes them to feast-module-operator:

```go
func (h *Handler) PopulatePlatformModule(dsc *dscv2.DataScienceCluster, pm *v1.PlatformModules) {
    fs, dr := resolveDataState(dsc)
    pm.DataFeatureStore = fs
    pm.DataDataRegistry = dr
}
```

### Phase 4: feast-module-operator changes

The feast-module-operator receives the management states and translates them:

1. **`featureStore: Managed`** — deploy upstream Feast operator manifests (existing behavior, no change).
2. **`featureStore: Removed`** — do not deploy Feast operator (or clean up).
3. **`dataRegistry: Managed`** — deploy upstream Feast operator manifests (same as featureStore). The Feast operator is a single operator instance per cluster that watches all `FeatureStore` CRs. The Data Registry `FeatureStore` CR is **not created by the operator** — it is created by the user (or admin) in the applications namespace, with the `opendatahub.io/data-registry-enabled: "true"` annotation. The Feast operator then provisions the Data Registry deployment (two-container pod with kube-rbac-proxy, Route, RBAC, auth config — as per [PR #188](https://github.com/opendatahub-io/feast/pull/188)). This follows the MLflow pattern where the operator is deployed by the module handler, but the CR is user-managed.
4. **`dataRegistry: Removed`** — Feast operator is not deployed (or cleaned up if no other reason to keep it). Existing Data Registry `FeatureStore` CRs are not reconciled.
5. **`data` master switch `Removed`** — feast-module-operator is not deployed at all.

#### Feast operator: one operator, two CR modes

A single Feast operator instance on the cluster reconciles two kinds of `FeatureStore` CRs:

- **Standard FeatureStore** — user-created CR without the annotation. Deploys Feast Feature Store (feature serving, materialization, etc.). Created by users in their project namespaces.
- **Data Registry FeatureStore** — user-created CR with `opendatahub.io/data-registry-enabled: "true"` annotation. Deploys the Data Registry server (Iceberg REST catalog + kube-rbac-proxy). Typically created in the applications namespace (`redhat-ods-applications`).

Both are `FeatureStore` CRs managed by the same operator binary — the annotation controls which provisioning path the operator follows. The module-operator's role is only to ensure the Feast operator itself is deployed; it does **not** create or manage individual `FeatureStore` CRs.

#### Singleton constraint: one Data Registry per cluster

Only **one** `FeatureStore` CR with the `data-registry-enabled` annotation should exist on the cluster. The Data Registry is a shared platform service (like MLflow or the Dashboard) — not a per-project resource. The Feast operator should enforce this:

- On reconcile, if a second annotated CR is detected, reject it with a status condition (`DataRegistryAlreadyExists`) and do not provision a second instance.
- The first annotated CR wins. Admins must delete the existing one before creating a replacement.

Standard (non-annotated) `FeatureStore` CRs have no such constraint — users can create as many Feature Stores as they need in their project namespaces.

#### DSC state transitions and operator lifecycle

The Feast operator stays deployed as long as **either** `featureStore` or `dataRegistry` is `Managed`. State changes:

| `featureStore` | `dataRegistry` | Feast operator | Behavior |
|---|---|---|---|
| Managed | Managed | Deployed | Reconciles both standard and annotated CRs |
| Managed | Removed | Deployed | Reconciles standard CRs only. Annotated CRs are ignored (Data Registry resources cleaned up by Feast operator when annotation is removed from CR, or left orphaned if CR still carries annotation — admin responsibility). |
| Removed | Managed | Deployed | Reconciles annotated CRs only. Standard CRs are not reconciled — existing Feature Store deployments remain but are not managed (no updates, no healing). |
| Removed | Removed | Not deployed | feast-module-operator cleans up Feast operator. All CRs stop being reconciled. |

When a user disables `featureStore` but keeps `dataRegistry`:
- The Feast operator **stays running** (because `dataRegistry: Managed`).
- It continues to reconcile annotated `FeatureStore` CRs (Data Registry).
- It **stops reconciling** standard `FeatureStore` CRs — but does **not** delete them or their deployments. Existing Feature Store pods keep running unmanaged until the user deletes the CR.

This is consistent with how other operators handle partial disable — the operator doesn't destructively clean up user resources when a capability is turned off. The user owns the CR lifecycle.

### Phase 5 (future): DCH joins

When DCH exits Dev Preview:

1. Add `dataConnectHub` sub-component under `data`.
2. Rename feast-module-operator to data-module-operator.
3. No DSC API change needed — `data` component already exists.

```yaml
spec:
  components:
    data:
      managementState: Managed
      featureStore:
        managementState: Managed
      dataRegistry:
        managementState: Managed
      dataConnectHub:
        managementState: Managed    # added when DCH is ready
```

### Deployment chain

```
DSC:
  data:
    managementState: Managed
    featureStore:
      managementState: Managed
    dataRegistry:
      managementState: Managed
        |
        v
opendatahub-operator module handler
  - resolves: featureStore=Managed and/or dataRegistry=Managed
  - deploys feast-module-operator
        |
        v
feast-module-operator
  - deploys Feast operator (single instance per cluster)
        |
        v
Feast operator (upstream, no changes)
  - watches ALL FeatureStore CRs across namespaces
  - Standard CR (no annotation) -> deploys Feature Store
  - Registry CR (annotation: data-registry-enabled=true) -> deploys Data Registry:
      Deployment (feast-server + kube-rbac-proxy)
      Service, Route, ClusterRoles, auth config

User / Admin (separate from operator chain):
  - Creates FeatureStore CR in their namespace (standard Feature Store)
  - Creates FeatureStore CR in applications namespace with annotation (Data Registry)
```

### Migration scenarios

| Before (3.x) | After (3.x+1) | Behavior |
|---|---|---|
| `feastoperator: Managed` | No change by user | Fallback: Feature Store deployed, Data Registry not deployed. Deprecation warning on `oc apply`. |
| `feastoperator: Managed` | User adds `data: ...` | `data` takes precedence. User can now control Feature Store and Data Registry independently. |
| `feastoperator: Managed` | User sets `feastoperator: Removed`, adds `data: Managed` | Clean migration. No fallback needed. |
| No `feastoperator` set | User adds `data: Managed, dataRegistry: Managed` | Fresh install. Data Registry deployed. |

## Alternatives

### Alternative 1: Nest `dataRegistry` under existing `feastoperator` (no new top-level)

```yaml
feastoperator:
  managementState: Managed
  dataRegistry:
    managementState: Managed
```

**Pros**: No deprecation path needed, minimal API change.
**Cons**: `feastoperator.dataRegistry` is an awkward name. When DCH joins, we'd need to rename anyway — paying the deprecation cost later. Two renames total (add nesting now, rename later) vs one (add `data` now).

### Alternative 2: Add `dataregistry` as separate top-level DSC component

```yaml
feastoperator:
  managementState: Managed
dataregistry:
  managementState: Managed
```

**Pros**: Independent lifecycle.
**Cons**: Data Registry is deployed by the Feast operator via annotation — a separate DSC component controlling an annotation on another component's CR is architecturally awkward. Proliferates top-level components.

### Alternative 3: Keep annotation-only approach (no DSC change)

**Pros**: Zero API change, zero operator change.
**Cons**: Not discoverable. Admins must know to set an annotation on a FeatureStore CR. Inconsistent with how other capabilities (NIM, MaaS, ModelCache) are exposed in DSC.

### Alternative 4 (chosen): New `data` top-level component, deprecate `feastoperator`

**Pros**: Clean naming. Follows established MaaS pattern. One-time deprecation cost. Natural home for future sub-components (DCH). Independent control over Feature Store and Data Registry.
**Cons**: Requires deprecation path for `feastoperator` (CEL, fallback, warning, migration tooling). More work than Alternative 1 — but avoids doing it twice.

## Risks

- **Backward compatibility**: Mitigated by retaining `feastoperator` with fallback logic (same approach as MaaS). No silent data loss — structural schema keeps the deprecated field.
- **feast-module-operator scope**: Module operator deploys the Feast operator binary — it does not create FeatureStore CRs. Whether the DSC says `featureStore: Managed` or `dataRegistry: Managed`, the module operator's job is the same: ensure the Feast operator is running. The CRs are user-managed (following the MLflow pattern).
- **Warning fatigue**: Clusters with `feastoperator: Managed` see deprecation warning on every `oc apply` until migrated. Same risk as MaaS — accepted trade-off.
- **Future DCH integration**: DCH may have different deployment needs than Feast. The `data` component assumes all sub-components are managed by the same module operator — this may not hold for DCH. If not, DCH gets its own module handler under `data`, which is still cleaner than a separate top-level component.

## Stakeholder Impacts

| Group                         | Key Contacts     | Date       | Impacted? |
| ----------------------------- | ---------------- | ---------- | --------- |
| ODH Operator team             |                  |            | Yes       |
| Feast / Data Registry team    |                  |            | Yes       |
| feast-module-operator owner   |                  |            | Yes       |
| Documentation team            |                  |            | Yes       |
| odh-cli / tooling team        |                  |            | Yes       |
| DCH team                      |                  |            | No (future) |

## References

- [ODH-ADR-MS-0005](https://github.com/opendatahub-io/architecture-decision-records/pull/155) — MaaS deprecation pattern (direct precedent)
- [opendatahub-operator PR #3723](https://github.com/opendatahub-io/opendatahub-operator/pull/3723) — AIGateway nesting implementation (pattern reference)
- [opendatahub-operator api/components/v1alpha1/aigateway_types.go](https://github.com/opendatahub-io/opendatahub-operator/blob/main/api/components/v1alpha1/aigateway_types.go) — AIGateway sub-component pattern
- [Feast operator PR #188](https://github.com/opendatahub-io/feast/pull/188) — Data Registry operator provisioning
- [Feast operator PR #180](https://github.com/opendatahub-io/feast/pull/180) — SavedDataset columns + SQL hierarchy filters

## Reviews

| Reviewed by                   | Date       | Notes |
| ----------------------------- | ---------  | ------|
|                               |            |       |
