<!--
  VISS CONFIGURATION PROFILE TEMPLATE - VISS 4.0.0
  ------------------------------------------------
  Instructions (delete this comment block when the template is instantiated):
  - Replace every {{PLACEHOLDER}}.
  - For every feature, pick exactly one status from the legend in section 4.
  - A configuration profile may only RESTRICT what the base specification allows.
    It must not add, change, or contradict normative requirements of the base
    specification. If it does, it is an extension, not a configuration profile
    (see section 3).
  - This template contains the feature set of VISS 4.0.0 (Core, Transport,
    Payload Encoding and Services). Use the template for the VISS version that the
    configuration profile is based on.
  - The feature identifiers used in section 4 are the "Server Feature Naming"
    identifiers from the VISS 4.0.0 Core appendix "Server Capabilities". From VISS
    4.0.0 the Server.Support branch of the Server tree mirrors the feature lists in
    this template: one string array per section, in the same order, and the array
    members are the identifiers in the tables. A configuration profile can therefore
    be mapped directly to, and compared with, a server's Server.Support.*
    declaration. Features that are mandatory in the base specification have no
    identifier (marked "none defined") and are not listed in the Server tree.
    The headings of sections 4.2 - 4.12 state which Server tree node each section
    corresponds to.
  - Terminology: the word "profile" is also used by the base specification for
    the HIM information profiles (VehicleData profile and Data profile from VISS
    3.3, Service profile from VISS 4.0.0). A "configuration profile" in this
    document is something different, see the terminology note below the header table.
  - VISS 4.0.0 is a draft at the time of writing. This template was written against
    the v4.0.0 branch of https://github.com/UlfBj/vehicle-information-service-specification.
    Re-check it against the final 4.0.0 release.
-->

# {{CONFIGURATION_PROFILE_NAME}} - A VISS Configuration Profile (based on VISS 4.0.0)

| Field                                  | Value                                              |
|----------------------------------------|----------------------------------------------------|
| Configuration profile name             | {{CONFIGURATION_PROFILE_NAME}}                     |
| Configuration profile identifier       | {{config-profile-id}} (short, lowercase, no spaces) |
| Configuration profile version          | {{X.Y.Z}} (see section 9 for versioning rules)     |
| Short tag (optional)                   | `4.0.0+{{config-profile-id}}.{{N}}` - Optional short label for use in file names, logs and server capability data. It uses SemVer build metadata: the base specification version, followed by `+`, the configuration profile identifier and a revision number. Build metadata is ignored when SemVer determines precedence, so the tag does not imply that the configuration is newer or older than the base specification. The tag is informative only. The configuration profile version above is the authoritative version. |
| Status                                 | Draft / Candidate / Final / Deprecated             |
| Base specification                     | COVESA VISS 4.0.0 (Core, Transport, Payload Encoding, Services) |
| Compatible base range                  | >= 4.0.0, < 4.1.0                                  |
| Date                                   | {{YYYY-MM-DD}}                                     |
| Owner / Editor(s)                      | {{Organization, name, contact}}                    |
| Location                               | {{URL of this document}}                           |
| License                                | {{license}}                                        |

> VISS 4.0.0 is a draft at the time of writing. Set the upper bound of the compatible base range to the next minor version, and widen it only after validation.

> **Terminology: "configuration profile" and "profile".** In this document a *configuration profile* is a
> selection of the optional features of VISS, defined by the owner of this document. VISS also uses the
> word *profile* for the HIM information profiles that a tree can be based on (the *VehicleData profile*, the
> *Data profile* and the *Service profile*, see section 4.9). These are two unrelated concepts. A configuration profile can
> restrict which HIM profiles are used, but it is not a HIM profile.

---

## 1. Purpose and Scope

{{One or two paragraphs. Why does this configuration profile exist, which use cases and
deployments does it target (in-vehicle server, off-vehicle/cloud server, client
types), and what is explicitly out of scope.}}

## 2. Base Specification and Normative References

This configuration profile is based on, and shall be read together with, the following documents.
The base specification is normative. Where this configuration profile is silent, the base specification applies.

| Document                    | Version | Reference (URL / tag) |
|-----------------------------|---------|-----------------------|
| VISS Core                   | 4.0.0 | https://github.com/UlfBj/vehicle-information-service-specification/tree/v4.0.0 (draft) |
| VISS Transport              | 4.0.0 | same release |
| VISS Payload Encoding       | 4.0.0 | same release |
| VISS Services               | 4.0.0 | same release |
| VISS Implementation Guidelines (informative) | {{version/commit}} | {{URL}} |
| HIM (Hierarchical Information Model), VehicleData profile | {{version}} | {{URL}} |
| HIM (Hierarchical Information Model), Data profile (if used) | {{version}} | {{URL}} |
| HIM (Hierarchical Information Model), Service profile (if used) | {{version}} | {{URL}} |
| VSS (if used)               | {{version}} | {{URL}}               |
| {{Other, e.g. RFCs, customer documents}} | {{}} | {{}}     |

Key words "MUST", "MUST NOT", "SHALL", "SHOULD", "MAY" are used as defined in
RFC 2119 / RFC 8174 when, and only when, they appear in capitals.

## 3. Conformance

### 3.1 Relationship to the base specification

- A server or client that conforms to this configuration profile **MUST** also conform to the base
  specification version stated above.
- This configuration profile **only restricts** optional features, and may narrow parameter ranges
  and set limits. It **does not** add features, change message formats, or alter the
  semantics of any base specification element.
- Any deviation from the above is not permitted in a configuration profile. It requires either a
  contribution to the base specification or a separately declared extension, which
  must be declared in the Server tree as required by the base specification.

### 3.2 Conformance targets

This configuration profile defines requirements for:

- **Server**: {{yes/no}}
- **Client**: {{yes/no}}
- **Other (e.g. gateway, access control servers)**: {{yes/no, specify}}

### 3.3 Conformance claims

An implementation claiming conformance to this configuration profile **MUST** state:
configuration profile identifier and version, base specification version, conformance target
(server/client), and the transport protocol(s) and payload encoding(s) covered.

### 3.4 Declaring the configuration profile in the Server tree (servers)

{{Optional. Describe how a server announces conformance, e.g. an additional
attribute in the Server capability tree. Note that adding a node to the Server
tree is an extension per the base specification, and that the base specification
requires such extensions to be declared in that tree. Alternatively state that
no in-band declaration is required and conformance is declared out of band.
Do not use the existing Server.Support.* nodes for this, they are reserved for the VISS feature identifiers.}}

## 4. Feature Selection

### 4.1 Status legend

| Status | Meaning for a server                                        | Meaning for a client                                   |
|--------|-------------------------------------------------------------|--------------------------------------------------------|
| **R**  | Required: MUST be supported.                                | MAY rely on it being available.                        |
| **O**  | Optional: MAY be supported. Must be declared if supported.  | MUST NOT rely on it. Must handle absence gracefully.   |
| **X**  | Excluded: MUST NOT be offered when operating under this configuration profile. | MUST NOT use it.                    |
| **M**  | Mandatory in base spec (cannot be changed). Listed for completeness. | Same.                                      |

Rule: a feature that is *optional* in the base specification may be R, O or X here.
A feature that is *mandatory* in the base specification must be M here.

### 4.2 Methods (identifier = Server.Support.Method value)

The Core text states that transport protocols MUST support the Read and Update
methods, and MAY support the Subscribe, Unsubscribe and Subscription methods.
The methods of the Service profile are in section 4.10.

| Identifier           | Feature                         | Base status | Configuration profile status | Constraints / notes |
|----------------------|---------------------------------|-------------|------------------------------|---------------------|
| (none defined)       | Read, single tree addressability   | Mandatory (Read) | M | Supports wildcards via filters, cannot address signals in multiple trees. {{}} |
| `read_multiple_tree` | Read, multiple tree addressability | Optional (variant of Read) | {{R/O/X}} | No wildcards, can address signals in multiple trees. Supported over HTTP from VISS 3.3 (POST to the root path). {{}} |
| (none defined)       | Update, single data             | Mandatory (Update)  | M | Only read-write nodes can be updated (node type actuator in the VehicleData profile, rw in the Data profile). {{}} |
| `update_multiple`    | Update, multiple data           | Optional (variant of Update) | {{R/O/X}} | Supported over HTTP from VISS 3.3 (POST to the root path). {{}} |
| `subscribe`          | Subscribe                       | Optional    | {{R/O/X}} | Not supported over HTTP. {{}} |
| `unsubscribe`        | Unsubscribe                     | Optional    | {{R/O/X}} | Must follow Subscribe. |
| `subscription`       | Subscription (event messages)   | Optional    | {{R/O/X}} | Must follow Subscribe. |
| `signal_discovery`   | Signal Discovery                | Optional    | {{R/O/X}} | Separate request method (alternative to the `metadata` filter). |
| `forest_discovery`   | Forest Discovery                | Optional    | {{R/O/X}} | Separate request method (alternative to forest discovery with the `metadata` filter). |

> The Core text states that Read and Update MUST be supported and that each has two variants. It does not
> explicitly state whether both variants are mandatory, and does not list the discovery methods as mandatory
> or optional. The table above treats the first variant as mandatory and the others as optional.
> Confirm this reading with the specification editors before the configuration profile is published.

### 4.3 Filters (identifier = Server.Support.Filter value)

| Identifier  | Feature                                     | Base status | Configuration profile status | Constraints / notes |
|-------------|---------------------------------------------|-------------|------------------------------|---------------------|
| `paths`     | Multiple signal paths                       | Optional | {{R/O/X}} | {{e.g. max number of paths}} |
| `history`   | Historic data access                        | Optional | {{R/O/X}} | {{e.g. max time window}} |
| `timebased` | Time-based event trigger                    | Optional | {{R/O/X}} | {{e.g. min period}} |
| `range`     | Range-based event trigger                   | Optional | {{R/O/X}} | {{single/multi boundary}} |
| `change`    | Change-based event trigger                  | Optional | {{R/O/X}} | {{allowed logic-ops}} |
| `curvelog`  | Curve-logging-based event trigger           | Optional | {{R/O/X}} | {{}} |
| `metadata`  | Metadata access via filter                  | Optional | {{R/O/X}} | Also used for forest discovery (see below). Expected to be deprecated in a coming major version of the base specification (the Signal Discovery and Forest Discovery methods in 4.2 are the alternative). |
| `metadata_forest` | Forest discovery with the filter (a `metadata` request with a path starting with the root node name "HIM") | Optional (part of `metadata`) | {{R/O/X}} | Depends on `metadata`. Same information as the Forest Discovery method in 4.2. |

Filters can be used in Read and Subscribe requests. Subscribe is not supported by the HTTP transport.
The event trigger filters (`timebased`, `range`, `change`, `curvelog`) are used with Subscribe.

Filter combinations that the base specification does not make mandatory are declared in the same list
as the filter identifiers joined with `+`, e.g. `timebased+change`. A configuration profile that requires or
excludes such a combination states it here: {{combinations, or "none"}}

The service filter variants of the Service profile are in section 4.10.

### 4.4 Transport protocols (identifier = Server.Support.Protocol value)

| Identifier | Transport              | Base status | Configuration profile status | Constraints / notes |
|------------|------------------------|-------------|------------------------------|---------------------|
| `ws`       | Secure WebSocket       | Optional | {{R/O/X}} | {{port, sub-protocol}} |
| `http`     | HTTPS                  | Optional | {{R/O/X}} | {{port}}. Subscription methods are not supported over HTTP. |
| `mqtt`     | MQTT                   | Optional | {{R/O/X}} | {{topics, QoS}} |
| `grpc`     | gRPC                   | Optional | {{R/O/X}} | {{port}}. Uses Protobuf encoding. |
| `uds`      | Unix Domain Sockets    | Optional | {{R/O/X}} | Socket file named `udsMgr.sock`. The full path is declared in the Server tree. {{}} |

The Transport specification does not mandate a specific transport protocol, but
at least one of the listed transport protocols MUST be supported. The
configuration profile must therefore have at least one of the transports above as R,
or all as O with the requirement that at least one is supported.

### 4.5 Payload encoding (identifier = Server.Support.Encoding value)

| Identifier       | Encoding                    | Base status | Configuration profile status | Constraints / notes |
|------------------|-----------------------------|-------------|------------------------------|---------------------|
| (none defined)   | JSON (primary payload format) | Mandatory (a client MUST be able to access the payload in JSON format) | M | |
| `protobuf`       | Protobuf                    | Optional (defined for gRPC, WebSocket and MQTT) | {{R/O/X}} | gRPC always uses Protobuf. {{}} |

### 4.6 Security and access control (identifier = Server.Support.Security value)

| Identifier       | Feature                      | Base status | Configuration profile status | Constraints / notes |
|------------------|------------------------------|-------------|------------------------------|---------------------|
| (none defined)   | Transport security (TLS 1.2) | Mandatory   | M | {{e.g. require TLS 1.3, cipher suites, mutual TLS}} |
| `accesscontrol`  | Access control model         | Optional    | {{R/O/X}} | {{}} |
| `consent`        | Consent support (ECF)        | Optional    | {{R/O/X}} | {{}} |

Access control flows (identifier = Server.Config.AccessControl.Flow value, a string array), relevant only if `accesscontrol` is R or O:

| Identifier        | Feature              | Configuration profile status | Constraints / notes |
|-------------------|----------------------|------------------------------|---------------------|
| `short_term`      | Short term flow      | {{R/O/X}} | {{}} |
| `long_term`       | Long term flow       | {{R/O/X}} | {{}} |
| `signalset_claim` | Signal set claim     | {{R/O/X}} | {{}} |

Additional access control constraints (e.g. proof of possession, token lifetimes, purposes and scopes):
{{}}

### 4.7 File transfer (identifier = Server.Support.Filetransfer value)

| Identifier | Feature                     | Base status | Configuration profile status | Constraints / notes |
|------------|-----------------------------|-------------|------------------------------|---------------------|
| `download` | File download (to vehicle)  | Optional | {{R/O/X}} | {{max size, formats}} |
| `upload`   | File upload (from vehicle)  | Optional | {{R/O/X}} | {{max size, formats}} |

### 4.8 Data compression (identifier = Server.Support.DataCompression value)

| Identifier       | Feature                          | Base status | Configuration profile status | Constraints / notes |
|------------------|----------------------------------|-------------|------------------------------|---------------------|
| `pathuid`        | Static UID path compression      | Optional | {{R/O/X}} | {{}} |
| `pathlocal`      | Request local path compression   | Optional | {{R/O/X}} | {{}} |
| `timestamplocal` | Response local timestamp compression | Optional | {{R/O/X}} | {{}} |

### 4.9 Profiles (identifier = Server.Support.Profile value)

The HIM profile that a tree is based on determines the rule set for the tree content and the
node type names. A tree uses exactly one HIM profile. A server may manage a set of trees with mixed HIM profiles.
The `vehicledata` and `data` profiles are for signals. The `service` profile is new in VISS 4.0.0, see section 4.10.

| Identifier    | HIM profile        | Base status | Configuration profile status | Constraints / notes |
|---------------|--------------------|-------------|------------------------------|---------------------|
| `vehicledata` | VehicleData profile (plugin-compatible with the VSS rule set). Node types: branch, attribute, sensor, actuator. | Optional | {{R/O/X}} | {{}} |
| `data`        | Data profile (from VISS 3.3). Node types: branch, ro (read-only), rw (read-write). | Optional | {{R/O/X}} | {{}} |
| `service`     | Service profile (from VISS 4.0.0). Node types include procedure, iostruct, property and symlink. Accessed with the methods in section 4.10. | Optional | {{R/O/X}} | {{}} |

Rules from the base specification that apply:
- A server MUST support at least one HIM profile. Therefore at least one of the rows above must be R, or all O with the requirement that at least one is supported.
- The `Server.Support.Profile` node is mandatory in the Server tree.
- A server that supports both the `vehicledata` and the `data` profile MUST support the same set of capabilities for both. This does not apply to the `service` profile.
- The `vehicledata` and `data` profiles are identical except for the node type naming. The VISS documents describe the Data profile
  with the following mapping:

| VehicleData profile | Data profile |
|---------------------|--------------|
| attribute           | ro           |
| sensor              | ro           |
| actuator            | rw           |

### 4.10 Services (identifier = Server.Support.Service.* value)

New in VISS 4.0.0. Relevant only if `service` is R or O in section 4.9, otherwise set every row below to X.
A service is a procedure with input and output parameters, described by a tree based on the HIM Service profile.
It is accessed with the service methods below, which are defined in the VISS Services document.

Service methods (identifier = Server.Support.Service.Method value):

| Identifier | Feature  | Base status | Configuration profile status | Constraints / notes |
|------------|----------|-------------|------------------------------|---------------------|
| `invoke`   | Invoke   | Optional (see the note below) | {{R/O/X}} | Executes a service. Rejected with 503/service_unavailable if the service status is ONGOING. {{}} |
| `monitor`  | Monitor  | Optional (see the note below) | {{R/O/X}} | Starts a monitoring session of a service. {{}} |
| `cancel`   | Cancel   | Optional (see the note below) | {{R/O/X}} | Cancels a service, or a monitoring session. Needed to end an ONGOING service. {{}} |
| `discover` | Service Discovery | Optional (see the note below) | {{R/O/X}} | Returns service metadata. The only service method supported over HTTP (POST with the `depth` parameter in the body). {{}} |

Service filter variants (identifier = Server.Support.Service.Filter value). These are separate from the signal filters in
section 4.3, even where the names are the same:

| Identifier  | Feature                          | Base status | Configuration profile status | Constraints / notes |
|-------------|----------------------------------|-------------|------------------------------|---------------------|
| `timebased` | Events with a fixed period       | Optional (see the note below) | {{R/O/X}} | {{e.g. min period}} |
| `status`    | Events when the service Status changes | Optional (see the note below) | {{R/O/X}} | |
| `all`       | Events when the Status or any output parameter changes | Optional (see the note below) | {{R/O/X}} | |
| `none`      | No events                        | Optional (see the note below) | {{R/O/X}} | |
| `resource`  | Selects the resources addressed by a request, for services that manage multiple resources | Optional (see the note below) | {{R/O/X}} | Can be combined with exactly one of the other variants, which is declared as `resource+<variant>`, e.g. `resource+timebased`. |

Combinations of `resource` with another variant that the configuration profile requires or excludes: {{combinations, or "none"}}

Transport protocols over which service requests are accepted (Server.Config.Service.Protocol, values from section 4.4): {{e.g. ws, mqtt; or "all supported"}}.
The Services document currently only defines HTTP support for `discover`.

> The Services document does not state which of the service methods and filter variants a server must
> support when it supports the `service` profile. It does state that the `filter` argument is mandatory
> in Invoke and Monitor requests, and that a Cancel is the only way to end an ONGOING service invoked by a client.
> The tables above therefore list everything as optional in the base specification.
> Confirm this reading with the specification editors before the configuration profile is published.

### 4.11 Data model and trees

VISS 4.0.0 uses the rule sets of the HIM profiles (see 4.9) for the content of the trees. A server may manage a set of trees (a forest).

| Item                                    | Configuration profile requirement |
|-----------------------------------------|-----------------------------------|
| HIM profile(s) used by the trees        | {{vehicledata / data / service, any combination}} (see 4.9) |
| Mixed-profile forest                    | {{allowed / not allowed}} (base: allowed, each tree uses exactly one HIM profile) |
| Service trees                           | {{allowed / not allowed / not applicable}} (base: the service interface is only used on trees that have a `domain` metadata value with the right-most segment `Service`) |
| Vehicle tree root node name             | {{e.g. "Vehicle"}} (base: should be "Vehicle", required for VSS compatibility) |
| Signal catalogue / signal subset        | {{Reference to VSS version (or other tree definition, e.g. the COVESA CVED tree) and list/file of included signals, or "all"}} |
| Datatype definition tree                | {{required / not applicable}} (base: mandatory if the vehicle tree contains struct definitions or references to allowed definitions; root node name starts with "Types") |
| Struct datatypes allowed                | {{yes/no, which}} |
| Multiple vehicle trees (forest)         | {{allowed / not allowed}} |
| Path delimiter                          | {{"." only / "/" allowed (HTTP)}} (base: "." recommended, "/" supported) |
| Server capabilities tree (Server)       | M (as defined in the base specification, exactly one tree, root node name "Server") |

Signal-level access rules that the configuration profile imposes (e.g. read-only signals,
signals requiring access control):
{{}}

### 4.12 Other optional behaviors (identifier = Server.Support.Behavior value)

| Identifier     | Feature                                                             | Base status | Configuration profile status | Constraints / notes |
|----------------|---------------------------------------------------------------------|-------------|------------------------------|---------------------|
| `inline_error` | In-line error reporting (`viss-inline:Data-not-available`) for multiple-signal requests, instead of a 404 error | Optional (server MAY) | {{R/O/X}} | {{}} |
| `out_of_order` | Timestamp-based discarding of out-of-order Update requests | Optional (server MAY) | {{R/O/X}} | {{e.g. sliding window size}} |

## 5. Parameter Constraints and Limits

Restrictions on values that the base specification leaves open.
All of these must be a subset of what the base specification permits.

| Parameter                                   | Constraint |
|---------------------------------------------|------------|
| Max concurrent subscriptions per client     | {{}} |
| Min `timebased` period (ms)                 | {{}} |
| Max number of paths in a request            | {{}} |
| Max history time window                     | {{}} |
| Max message / payload size                  | {{}} |
| Timestamp resolution                        | {{e.g. at least milliseconds (base: at least seconds)}} |
| Request timeout / response time target      | {{}} |
| `requestId` format                          | {{integer / UUID / either}} (base allows both) |
| Port numbers                                | {{or "as recommended in base specification"}} (HTTP 443, WebSocket 6443, MQTT 8883, gRPC 5443, AGT server 7443, AT server 8443; non-normative in the base specification) |
| {{Other}}                                   | {{}} |

## 6. Error Handling

The base specification requires a server to support the status codes, reasons and
descriptions listed in the Transport specification, section "Status Codes" (400 bad_request,
400 invalid_data, 401 invalid_token, 403 forbidden_request, 404 unavailable_data, 408 request_timeout,
429 too_many_requests, 502 bad_gateway, 503 service_unavailable, 504 gateway_timeout), across all
supported transport protocols.

{{State any restrictions on which error numbers/reasons from the base
specification the configuration profile uses or requires in specific situations. Do not
define new status codes here. If the configuration profile needs a new code, it is an
extension.}}

## 7. Implementation Requirements (Optional)

{{Non-VISS requirements that the configuration profile owner wants to attach, kept clearly
separate from the conformance rules above. For example: performance targets,
deployment topology, logging, certification process. Mark as informative if not
testable against the VISS messages.}}

## 8. Conformance Test Plan (Optional)

| Test ID | Feature / requirement | Description | Expected result | Applies to (server/client) |
|---------|-----------------------|-------------|-----------------|----------------------------|
| {{T-001}} | {{}} | {{}} | {{}} | {{}} |

{{Reference to test suite / tool, if any.}}

## 9. Versioning and Maintenance

### 9.1 Configuration profile version

The configuration profile uses Semantic Versioning 2.0.0 (MAJOR.MINOR.PATCH) for **its own** version,
independent of the base specification version.

| Change                                                                                   | Version increment |
|------------------------------------------------------------------------------------------|-------------------|
| Editorial fixes, clarifications that do not change conformance                           | PATCH |
| Relaxing a restriction (e.g. X -> O, or a looser limit), such that every previously conformant implementation stays conformant | MINOR |
| Tightening a requirement (O -> R, O -> X, R -> X, stricter limits), such that a previously conformant implementation may no longer be conformant | MAJOR |
| Moving to a new base specification MINOR version, with no change to the feature selection | MINOR |
| Moving to a new base specification MAJOR version                                          | MAJOR |

> Note on the MINOR/MAJOR rule: decide and state precisely whether the compatibility
> viewpoint is the server's or the client's. Relaxing a restriction for servers (X -> O)
> is backward compatible for existing servers but may break clients that relied on the
> feature being absent, and tightening (O -> R) breaks existing servers. Adjust the
> table above to the compatibility guarantee the configuration profile owner wants to give.

### 9.2 Relationship between configuration profile version and base version

- The "Compatible base range" in the header states which base versions the configuration profile has been
  validated against.
- A new patch release of the base specification within the compatible range does not
  require a new configuration profile version.
- Support of a newer base version requires a configuration profile release that states it.

### 9.3 Change process and deprecation

{{How changes are proposed and approved, the notice period for MAJOR changes, how long
a superseded configuration profile version stays supported.}}

## 10. Revision History

| Configuration profile version | Date | Base version | Summary of changes | Author |
|-------------------------------|------|--------------|--------------------|--------|
| {{1.0.0}}       | {{YYYY-MM-DD}} | 4.0.0 | Initial version | {{}} |

## Appendix A. Configuration Profile Summary (Quick Reference)

| Area                | Required (R)          | Optional (O) | Excluded (X) |
|---------------------|-----------------------|--------------|--------------|
| Methods             | {{}}                  | {{}}         | {{}}         |
| Filters             | {{}}                  | {{}}         | {{}}         |
| Transports          | {{}}                  | {{}}         | {{}}         |
| Payload encodings   | {{}}                  | {{}}         | {{}}         |
| Security            | {{}}                  | {{}}         | {{}}         |
| File transfer       | {{}}                  | {{}}         | {{}}         |
| Data compression    | {{}}                  | {{}}         | {{}}         |
| Profiles            | {{}}                  | {{}}         | {{}}         |
| Services            | {{}}                  | {{}}         | {{}}         |
| Other behaviors     | {{}}                  | {{}}         | {{}}         |

## Appendix B. Machine-readable Configuration Profile (Optional)

Optional YAML form of section 4, useful for tooling and for comparing against a
server's `Server.Support.*` data.

```yaml
configuration_profile:
  id: {{config-profile-id}}
  version: {{1.0.0}}
  short_tag: "4.0.0+{{config-profile-id}}.{{N}}"
  base: { name: VISS, version: "4.0.0", compatible: ">=4.0.0 <4.1.0" }
  # The keys below are the Server tree nodes under Server.Support (lower case), in the order of section 4.
  # A status is given for every identifier. Combinations are written as in the Server tree, e.g. "timebased+change".
  features:
    method:                       # Server.Support.Method (4.2)
      read_multiple_tree: {{R|O|X}}
      update_multiple:    {{R|O|X}}
      subscribe:          {{R|O|X}}
      unsubscribe:        {{R|O|X}}
      subscription:       {{R|O|X}}
      signal_discovery:   {{R|O|X}}
      forest_discovery:   {{R|O|X}}
    filter:                       # Server.Support.Filter (4.3)
      paths:           {{R|O|X}}
      history:         {{R|O|X}}
      timebased:       {{R|O|X}}
      range:           {{R|O|X}}
      change:          {{R|O|X}}
      curvelog:        {{R|O|X}}
      metadata:        {{R|O|X}}
      metadata_forest: {{R|O|X}}
    protocol:                     # Server.Support.Protocol (4.4)
      ws:   {{R|O|X}}
      http: {{R|O|X}}
      mqtt: {{R|O|X}}
      grpc: {{R|O|X}}
      uds:  {{R|O|X}}
    encoding:                     # Server.Support.Encoding (4.5)
      protobuf: {{R|O|X}}
    security:                     # Server.Support.Security (4.6)
      accesscontrol: {{R|O|X}}
      consent:       {{R|O|X}}
    accesscontrol_flow:           # Server.Config.AccessControl.Flow (4.6)
      short_term:      {{R|O|X}}
      long_term:       {{R|O|X}}
      signalset_claim: {{R|O|X}}
    filetransfer:                 # Server.Support.Filetransfer (4.7)
      download: {{R|O|X}}
      upload:   {{R|O|X}}
    datacompression:              # Server.Support.DataCompression (4.8)
      pathuid:        {{R|O|X}}
      pathlocal:      {{R|O|X}}
      timestamplocal: {{R|O|X}}
    profile:                      # Server.Support.Profile (4.9)
      vehicledata: {{R|O|X}}
      data:        {{R|O|X}}
      service:     {{R|O|X}}
    service:                      # Server.Support.Service (4.10)
      method:                     # Server.Support.Service.Method
        invoke:   {{R|O|X}}
        monitor:  {{R|O|X}}
        cancel:   {{R|O|X}}
        discover: {{R|O|X}}
      filter:                     # Server.Support.Service.Filter
        timebased: {{R|O|X}}
        status:    {{R|O|X}}
        all:       {{R|O|X}}
        none:      {{R|O|X}}
        resource:  {{R|O|X}}
    behavior:                     # Server.Support.Behavior (4.12)
      inline_error: {{R|O|X}}
      out_of_order: {{R|O|X}}
  limits:
    max_subscriptions: {{}}
    min_timebased_period_ms: {{}}
```
