# VISS Configuration Profiles

This folder contains **configuration profiles** for the Vehicle Information Service Specification (VISS).

A configuration profile is a named and versioned selection of the optional features of a specific VISS
version. It lets an organization state "we use VISS 3.1, restricted to this feature set" and refer to
that configuration with a version number, without changing the VISS specification itself.

A configuration profile can only restrict what the base specification allows. It does not add features,
change message formats or alter the semantics of the base specification. A server that conforms to a
configuration profile therefore also conforms to the VISS version it is based on.

> **Terminology.** From VISS 3.3 the base specification also uses the word *profile* for the HIM information
> profiles (VehicleData profile and Data profile, and from VISS 4.0.0 the Service profile).
> These are unrelated to configuration profiles.

## Folder structure

```
specConfigurations/
  README.md
  templates/
    VISSv3.0-Configuration-Profile-Template.md
    VISSv3.1-Configuration-Profile-Template.md
    VISSv3.2-Configuration-Profile-Template.md
    VISSv3.3-Configuration-Profile-Template.md
    VISSv4.0.0-Configuration-Profile-Template.md
  <completed configuration profiles>
```

Completed configuration profiles are stored directly in this folder. The blank templates are stored in
`templates/`.

## Creating a configuration profile

1. **Pick the template for the VISS version you base the configuration profile on.** Each template contains
   the feature set of exactly that version, so the choice determines which features can be selected.

   | Template | Differences compared with the previous version |
   |----------|-----------------------------------------------|
   | v3.0 | Baseline for the templates. Uses the VSS rule set, no forest concept. |
   | v3.1 | HIM vehicle data profile rule set, forests of trees, forest inquiry, Unix Domain Sockets, Update `timestamp`. |
   | v3.2 | Multiple tree Read, multiple data Update, Signal Discovery and Forest Discovery methods. |
   | v3.3 | HIM Data profile support, `Server.Support.Profile` in the Server tree, multiple tree Read and multiple data Update over HTTP. |
| v4.0.0 | Draft. Service profile with the invoke, monitor, cancel and discover methods. The Server tree is restructured and is not backwards compatible. `Server.Support` mirrors the feature lists of the template, so every section 4 identifier is a Server tree value. New identifiers for methods and optional behaviors. The `metadata` filter variant is removed, signal and forest discovery are done with the `signal_discovery` and `forest_discovery` methods. |

2. **Copy the template** to this folder and rename it (see the naming convention below).
3. **Fill in the document.** Replace every `{{PLACEHOLDER}}`, select R (required), O (optional), X (excluded)
   or M (mandatory in the base specification) for every feature, and remove the instruction comment at the top.
4. **Choose the version numbers.** The configuration profile has its own Semantic Versioning 2.0.0 version
   (`MAJOR.MINOR.PATCH`) that is independent of the base specification version. The optional short tag
   `<base version>.0+<config-profile-id>.<N>` is informative only. Section 9 of the template describes when
   each part is incremented.
5. **Check the result** against the Server tree of an implementation. The feature identifiers in section 4 of
   the templates are the same as the `Server.Support.*` values defined by the base specification.
   From VISS 4.0.0 this is a one-to-one mapping: each section 4 table has a heading that names the Server tree
   node it corresponds to (for example `Server.Support.Filter`), and every identifier in the table is a value of
   that node. Earlier versions only define identifiers for some of the areas, and the templates for them mark
   the remaining features "none defined".

## Naming convention

Completed configuration profiles are named

```
<organization>-VISSv<base version>-Configuration-Profile.md
```

for example `Acme-VISSv3.1-Configuration-Profile.md`. If several versions of the same configuration profile
must be kept, either keep them in version control history, or append the configuration profile version:
`Acme-VISSv3.1-Configuration-Profile-1.2.0.md`.

The base version in the file name is the VISS version the configuration profile is based on, not the
version of the configuration profile.

## Maintaining the templates

- A template must follow its base specification. If a VISS version is corrected or re-released, check the
  corresponding template against it.
- The `VISSv3.3` template was written against the `v3.3` branch (identical to the `v3.3rc0` tag) and updated
  for the HTTP multiple tree Read and multiple data Update added in `v3.3rc1`. Check it against the final
  v3.3 release.
- The `VISSv4.0.0` template is written against the `v4.0.0` branch of the draft and must be re-checked against the
  final 4.0.0 release. When the Server tree in the Core appendix "Server Capabilities" changes, change the template
  tables, the YAML in the template's Appendix B, and `spec/resources/server.yml.txt` together.
- When a new VISS minor or major version is released, create a new template for it by comparing the
  Core, Transport and Payload Encoding documents with the previous version, and add its row to the table above.
- Fixes that apply to all versions must be applied to every template.
