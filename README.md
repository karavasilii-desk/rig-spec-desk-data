# Rig Spec Desk Open Data

Rig Spec Desk tracks exact-model specifications for 12 V vehicle winches, chassis and bumper fitment, safety recalls, and rigging working load limits. The reference set includes 54 indexed primary PDFs alongside OEM specification sheets, NHTSA Part 573 filings, and guidance from Samson, Crosby, and Factor 55. Use the source URL, revision, and page locator in each row to reproduce a lookup.

The 54 count covers unique local PDF references in the source index. That index also records online-only sources, mirrored copies, and download status. PDF filenames are source identifiers. The original documents are linked at their publishers or mirrors.

## Evidence status

| Status | Meaning |
| --- | --- |
| verified | A published source supports the value for the specific model, configuration, or part in the row. The 12,000 lb comparison uses confirmed for this status. |
| not_published | The reviewed sources lack an exact value for that model or configuration. Treat this as missing data. |
| conflict_retained | Sources disagree. Keep the competing values, revisions, and locators available for comparison. |
| owner_field_report | A documented owner installation or observation, with applicability limited to that vehicle and configuration. |

Some tables preserve more specific evidence labels for properties such as drawing precedence, incompatible variants, and product availability. Units and the distinction between net and package weight follow the cited source.

## Tables

| CSV | Rig Spec Desk reference |
| --- | --- |
| [Winch benchmarks](data/winches-benchmarks.csv) | [WARN VR EVO 10-S vs. Superwinch SX10SR](https://rigspecdesk.com/compare/warn-vr-evo-10-s-vs-superwinch-sx10sr/) |
| [12,000 lb winch comparison](data/winches-12k-comparison.csv) | [Winch selection and model data](https://rigspecdesk.com/#gvwr-calc) |
| [Winch gaps and conflicts](data/winch-gaps-and-conflicts.csv) | [PRO9500S source review](https://rigspecdesk.com/winches/rough-country-pro9500s-review/) |
| [Mount plate engineering](data/plate-engineering-details.csv) | [JL factory steel bumper fitment](https://rigspecdesk.com/fitment/jeep-wrangler-jl-factory-steel-bumper/) |
| [Platform atlas](data/platforms-atlas.csv) | [4x4 winch fitment atlas](https://rigspecdesk.com/fitment/4x4-winch-fitment-atlas/) |
| [Electrical, duty cycle, and spooling](data/electrical-duty-spooling.csv) | [Electrical and spooling guide](https://rigspecdesk.com/guides/winch-duty-cycle-wiring-and-spooling/) |
| [Rigging gear ratings](data/rigging-gear-wll.csv) | [WLL, MBS, and D/d guide](https://rigspecdesk.com/guides/winch-rigging-wll-mbs-and-dd-ratio/) |
| [Serviceability matrix](data/serviceability-matrix.csv) | [WARN ZEON 10-S vs. VR EVO 10-S](https://rigspecdesk.com/compare/warn-zeon-10-s-vs-vr-evo-10-s/) |
| [Primary source index and SHA-256 hashes](data/sources-index.csv) | [Rig Spec Desk source ledger](https://rigspecdesk.com/about/) |

## Research notes

- [WARN 22E101 and Forest River 23V182](docs/warn-22e101-vs-23v182-recall.md) ([site guide](https://rigspecdesk.com/guides/warn-vr-evo-remote-recall-and-wiring/))
- [Working load limits and D/d](docs/rigging-wll-and-dd-physics.md) ([site guide](https://rigspecdesk.com/guides/winch-rigging-wll-mbs-and-dd-ratio/))
- [Winch electrical duty and spooling](docs/electrical-duty-and-spooling-rules.md) ([site guide](https://rigspecdesk.com/guides/winch-duty-cycle-wiring-and-spooling/))

## Reuse

The original compiled datasets and summaries are available under [Creative Commons Attribution 4.0 International](LICENSE). Attribute Kara Vasilii / Rig Spec Desk, link to this repository and the license, and identify changes. Rights in the underlying manuals, photographs, trademarks, and linked materials belong to their respective owners.
