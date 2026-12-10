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

## Event-B

Read with `skills/eventb-spec-reading/SKILL.md` against RFC 3339, July 2002, in `references/rfc3339.txt`. gUFO-markup keeps the middle ontology in OWL. The profile imports markup and `https://hiltonroscoe.com/ns/gufo/markup#requirement-levels` and imports no markup theory.

The closure document is the `owl:Ontology` that declares the leaf's term. `ontology/profile-abox.ttl`, `ontology/profile-shapes.ttl`, `ontology/references.ttl`, `ontology/clauses.ttl`, and `ontology/coverage.ttl` are not closure documents. The profile document is `https://hiltonroscoe.com/ns/gufo/datetime#profile`. It imports gUFO, `https://hiltonroscoe.com/ns/gufo/markup#`, and the requirement-level module. It does not import the spine `https://hiltonroscoe.com/ns/gufo/datetime#`. The spine declares no domain class. ISO 8601, RFC 2234, RFC 2822, RFC 1305, and the IERS bulletins are citations.

Leaves 3, 4.2, 4.3, 4.4, 5, 5.3, and 5.4 are addressed by classes declared in the profile document. Leaves 2, 5.6, and 5.7 name no `cov:addressedBy` term; every class with that clause number is declared in the profile document, so that document is the closure. Leaves 1, 4.1, 5.1, 5.2, 5.5, 6, 7, A, B, C, D, acknowledgements, authors, and copyright match no class. Each of those sentences is recorded against `https://hiltonroscoe.com/ns/gufo/datetime#` and `https://hiltonroscoe.com/ns/gufo/datetime#profile`. The procedure stops there. It does not pick the profile in order to name `datetime:DateTime`. Leaf 5.8 is addressed by `datetime:exampleUtc1985`, a named individual declared only in the A-box.

No passage whose closure is the profile is a transition. A grammar field, a constraint, and a disjoint expression are present together. A receipt, a repair, a zone conversion, a synchronization mechanism, and an unannounced leap second each have no single after-state. There is no `eventb/` directory, no Camille text, and no coverage registry. The OWL modules and the SHACL shapes are the whole formalization, so this repository generates no proof obligations.

| Clause | Reading |
|---|---|
| 1 | Recorded against both module IRIs. The introduction limits the profile to instants in the years 0000 through 9999, each with a stated offset, and leaves periods and intervals out. Those bounds are the timestamp syntax of clause 5.6. A duration is not a class of this profile. |
| 2, levels | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/markup#RequirementLevel; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/markup#RequirementLevel.` Clause 2 adopts the BCP 14 key words. The five levels are the imported requirement-level module. This ontology does not declare a second set. |
| 2, timestamp | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#TimestampExpression; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/datetime#CharacterExpression.` A timestamp is an unambiguous instant with an offset. The suffix Z denotes a zero offset, which is the UTC-preferred form read under clause 4.3. |
| 2, leap year and units | `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` The leap-year rule is a determined criterion on a year: divisible by four, and a centennial year only when also divisible by four hundred. A year is not a class in this closure. The second, the minute, the hour, and the day are quantities this closure does not declare. ISO 8601, which supplies the calendar, is a citation and has no ontology here. |
| 2, ABNF | `event: none; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/abnf#.` The edition defines the syntax notation by citing RFC 2234. `https://hiltonroscoe.com/ns/gufo/abnf#` models RFC 5234, so this closure does not import it. |
| 2, email format | `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` The email date format is the cited RFC 2822. No ontology of that memo is imported. |
| 3, four-digit rule | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#FourDigitYearRule; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/datetime#ProfileConstraint.` Internet protocols generate four-digit years. The rule carries the imported absolute-requirement level. |
| 3, two-digit form | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#TwoDigitYearExpression; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/datetime#ExcludedExpression.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#TwoDigitYearExpression; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/datetime#TimestampExpression.` A two-digit year is an excluded expression. |
| 3, receipt | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#TwoDigitYearExpression; class: Undetermined; claim: unresolved.` A received two-digit year is deprecated, and it is acceptable only when a wrong reading will not cause a protocol or processing failure. The edition illustrates that case with logging and tracing and does not choose accept or reject for every receipt. |
| 3, three-digit repair | `event: none; carrier: none; class: Undetermined; claim: unresolved.` A program may add 1900 to a three-digit year left by subtracting 1900. The edition does not require that repair. |
| 3, non-numeric decade | `event: none; carrier: none; class: Undetermined; claim: unresolved.` A program should detect a non-numeric decade produced by adding a decade to the character zero, and should interpret it appropriately. The edition names no resulting year. |
| 3, fully qualified | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#FullyQualifiedRule; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/datetime#ProfileConstraint.` A timestamp used by an Internet protocol states a full date, a time, and an offset. |
| 3, violation | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#AmbiguousYearViolation; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/markup#Violation.` Offering a two-digit year where four digits are required is a situation. The class stays a situation type. |
| 4.1 | Recorded against both module IRIs. Daylight-saving rules change by local law and stay outside this profile. The profile does not classify civil time zones. |
| 4.2, offset | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#NumericOffset; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/datetime#CharacterExpression.` A numeric offset is a sign, an hour, a colon, and a minute, calculated as local time minus UTC. Alphabetic zone labels are outside that class. Two writings that the subtraction relates are one instant. The hour and the minute are not classes, and the identity is not a phase. |
| 4.2, historical | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#NumericOffset; class: Undetermined; claim: unresolved.` A historical zone that differs from UTC by a non-integral number of minutes has to be written as a representable zone. The edition does not choose which representable zone. One example uses the nearest minute; that example does not fix every historical offset. |
| 4.3 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#UnknownLocalOffset; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/datetime#UtcPreferredOffset.` An offset of minus zero hours means UTC is known and the local offset is not. `Z`, `z`, and plus zero hours mean UTC is the preferred reference. The two classes are disjoint subclasses of `datetime:DateTime`. |
| 4.4, excluded | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#UnqualifiedLocalTime; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/datetime#ExcludedExpression.` A date and a time with no offset are excluded. |
| 4.4, transmission | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#UnqualifiedTransmissionRule; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/datetime#ProfileConstraint.` A host that transmits a time and does not know the UTC offset does not send an unqualified local time. The rule carries the imported absolute-requirement level. |
| 4.4, synchronization | `event: none; carrier: none; class: Undetermined; claim: unresolved.` A host that is unaware of its offset and depends on synchronization with other Internet systems uses a mechanism that keeps the clock aligned with UTC. The edition lists a time protocol, a gateway host in the same zone, and a prompt to the user, and it does not choose one. The time protocol is the cited RFC 1305, which this closure does not import. |
| 5, rule-set | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#InternetDateTimeFormat; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/markup#FormalLanguage.` The profile is the rule-set, a subset of the ISO 8601 extended format in which the fields and the punctuation of a complete timestamp are mandatory. ISO 8601 has no ontology in this closure. The qualities named in the opening are clauses 5.1 through 5.5. |
| 5, constraint | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#ProfileConstraint; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/markup#Constraint.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#ProfileConstraint; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/datetime#CharacterExpression.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#ProfileConstraint; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/datetime#InternetDateTimeFormat.` A profile constraint is a rule. It is disjoint from a character expression and from the rule-set. |
| 5.1 | Recorded against both module IRIs. When the zone text matches and the fraction width matches, string order follows time order, which is why the profile makes the punctuation mandatory. No class carries this clause, so the comparison is not given a closure document. |
| 5.2 | Recorded against both module IRIs. A client should be prepared to present a date in a form suitable for the locality, which may include a translation from UTC to local time. The edition lists no localities and names no single display form. |
| 5.3 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#SecondFraction; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/datetime#CharacterExpression.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#SecondFraction; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/datetime#DateTime.` The fraction of a second is the one optional field of the profile. |
| 5.4 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#ExcludedDayOfWeek; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/datetime#ExcludedExpression.` A day-of-week field can disagree with the date, and the date determines the weekday. The profile does not carry the field. The sample calculation is appendix B. |
| 5.5 | Recorded against both module IRIs. The complete ISO 8601 grammar, including partial dates, durations, and periods, is the informational appendix and has no ontology here. The profile is the clause 5 rule-set. This leaf declares no class. |
| 5.6, shape | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#DateTime; class: Shape; claim: order https://hiltonroscoe.com/ns/gufo/datetime#FullDate, separator, https://hiltonroscoe.com/ns/gufo/datetime#FullTime.` A timestamp is a full date, the separator `T` or `t`, and a full time. A full time is a partial time and an offset. Those parts are present together. The shape is not a phase. |
| 5.6, parts | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#FullDate; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/datetime#DateTime.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#PartialTime; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/datetime#DateTime.` `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#FullTime; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/datetime#DateTime.` A full date, a partial time, and a full time are pairwise disjoint, and each is disjoint from a timestamp. |
| 5.6, lexical form | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#CharacterExpression; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/datetime#lexicalForm.` The character string is a functional value of the expression. The SHACL shapes check the lexical pattern. They declare no OWL class. |
| 5.6, uppercase | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#UpperCaseGeneration; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/markup#hasRequirementLevel https://hiltonroscoe.com/ns/gufo/markup#shouldLevel.` An application that generates a timestamp uses uppercase `T` and `Z`. Lowercase `t` and `z` remain in the syntax. |
| 5.6, adoption | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#ProfileAdoption; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/markup#hasRequirementLevel https://hiltonroscoe.com/ns/gufo/markup#shouldLevel.` A new Internet protocol uses this profile when it needs a timestamp. The rule carries the imported recommended level. |
| 5.6, case limit | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#CaseLimitation; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/markup#hasRequirementLevel https://hiltonroscoe.com/ns/gufo/markup#mayLevel.` A specification that uses the profile in a case-sensitive context may require uppercase `T` and `Z`. |
| 5.6, space | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#SpaceSeparatorExpression; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/datetime#ExcludedExpression.` The profile production separates the date and the time with `T` or `t`. A space-separated string is an excluded expression. A note that an application might specify a space does not add a production. |
| 5.7, month lengths | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#FullDate; class: Classification; claim: functional.` The day-of-month maximum is fixed by the month and by whether the year is a leap year. That restriction is state-independent. It is not a phase. The OWL coverage records it because the modulus is not computed there. |
| 5.7, leap second | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#DateTime; class: Undetermined; claim: unresolved.` The second field may be 60 at an inserted leap second, 58 when a leap second is subtracted, and 59 otherwise. Which instants those are cannot be predicted, and applications should not generate an inserted leap second until it has been announced. The edition gives no closed set of instants. The announcements are the cited IERS bulletins, which have no ontology here. |
| 5.7, hour 24 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/datetime#Hour24Expression; class: Classification; claim: subclass https://hiltonroscoe.com/ns/gufo/datetime#ExcludedExpression.` The profile allows hours 00 through 23. An expression that uses 24 as the hour is excluded. |
| 5.8 | The addressed individual is declared only in `ontology/profile-abox.ttl`, which is not a closure document. The examples restate a UTC timestamp, a numeric offset, a leap second, and a historical offset. They add no enabling condition and no after-state. |
| 6 | Recorded against both module IRIs. The bibliography names the cited standards. The individuals are in `ontology/references.ttl`. RFC 2119 names the requirement words already read under clause 2. |
| 7 | Recorded against both module IRIs. Emitting UTC only is a site choice about monitoring. The edition does not choose it. The offset remains part of a timestamp. |
| A | Recorded against both module IRIs. The collected grammar is informational, may contain errors, and is not the profile. ISO 8601 remains the cited standard. |
| B | Recorded against both module IRIs. The weekday sample restates the clause 5.4 fact that a date determines the weekday. This leaf declares no class. |
| C | Recorded against both module IRIs. The leap-year sample restates the clause 2 definition. This leaf declares no class. |
| D | Recorded against both module IRIs. The table is an excerpt of announced leap seconds, not a closed list. Insertion of a leap second is an extra second at the end of a UTC day. The same open list is the undetermined sentence of clause 5.7. This leaf declares no class. |
| acknowledgements | Recorded against both module IRIs. Acknowledgements name people. They state no timestamp constraint. |
| authors | Recorded against both module IRIs. The authors' addresses state no timestamp constraint. |
| copyright | Recorded against both module IRIs. The copyright statement of the memo states no timestamp constraint. The ontology itself is licensed under CC BY 4.0. |

The profile closure has no event class. Every passage is a classification, a shape, an unresolved choice, a missing import, or a leaf with no closure document. There is no abstract machine and no refinement.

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
