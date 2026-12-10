# gUFO-RFC 3339 Timestamps

A gUFO specification ontology of RFC 3339, July 2002, "Date and Time on the Internet: Timestamps". Namespace `https://hiltonroscoe.com/ns/gufo/datetime#`. Turtle prefix `datetime`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode).

## Edition

The pinned text is `references/rfc3339.txt`, the RFC Editor plain-text edition of July 2002. The family record names the same memo and no other member. RFC 9557 updates the memo and is a citation, not a second edition in this repository.

Verified errata 4110, 293, 1584, and 3710, and held errata 5783, 5624, and 6533, do not change the profile syntax checked by `datetime:DateTimeShape`. Hour 24 stays outside the profile. A space between the date and the time is `datetime:SpaceSeparatorExpression`, not a second production.

## Reference rows

| Document | Decision |
|---|---|
| gUFO and markup | Imported by the spine |
| BCP 14 requirement levels | Imported by `ontology/profile.ttl` from `https://hiltonroscoe.com/ns/gufo/markup#requirement-levels`. Not redeclared |
| RFC 2234 (ABNF) | Citation. `https://hiltonroscoe.com/ns/gufo/abnf#` models RFC 5234, so this repository does not import it |
| ISO 8601:1988, its 1991 corrigendum, and ISO 8601:2000 | Citation. No repository and no classes in this namespace |
| RFC 2822, RFC 822, RFC 1123, RFC 1305, ITU-R time signals, IERS, Zeller, RFC 9557 | Citation |

The citation individuals are `ontology/references.ttl`. That file is not a reasoned module.

## What the profile states

`ontology/profile.ttl` is the Internet date/time profile: a full date, the separator `T` or `t`, and a time with an offset. Unknown local offset (`-00:00`) and a UTC-preferred offset (`Z`, `z`, or `+00:00`) are disjoint. Two-digit years, hour 24, a missing offset, a space separator, and a day-of-week field are excluded expressions.

The lexical shape is `ontology/profile-shapes.ttl`. Month lengths and the open list of leap-second instants are recorded in `docs/clause-map.md`. The shape allows second 60 and does not decide which instants may use it.

## Gate

```powershell
./ci/gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalogs, and a coverage entry for every leaf. `cq/foundational-cq.ttl` and `cq/profile-cq.ttl` are the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies markup and the requirement-level module. `ci/upstream.lock` names each upstream by its default branch.

Definitions in the Turtle are original wording. `datetime:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/rfc3339.txt          pinned July 2002 text
ontology/foundational.ttl       spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl  empty spine A-box
ontology/profile.ttl            Internet timestamp profile
ontology/profile-abox.ttl       examples
ontology/profile-shapes.ttl     lexical shapes
ontology/references.ttl         citation records, not reasoned
ontology/clauses.ttl            leaf manifest
ontology/coverage.ttl           one Coverage- entry per leaf
ontology/extracted-manifest.txt re-extraction of references/
ontology/provisions.tsv         requirement rows from that extraction
cq/                             competency-question catalogs
docs/clause-map.md              clause to phase map
```
