# Clause-to-phase map

RFC 3339, July 2002, "Date and Time on the Internet: Timestamps". Proposed Standard. The pinned text is `references/rfc3339.txt`.

Errata that do not change the profile syntax of section 5.6:

- Verified 4110 names ISO 8601:1988/Cor.1:1991 in the informational appendix. The profile grammar already matches that correction.
- Verified 293 is editorial. The appendix notes about hour 24 do not put hour 24 into the profile. Hours stay 00 through 23.
- Verified 1584 discusses mixtures in the informational appendix. The profile is the extended format only.
- Verified 3710 corrects an IERS bibliographic URL.
- Held 5783: a note that an application might use a space is not a second production. A space-separated string is `datetime:SpaceSeparatorExpression`, disjoint from a timestamp.
- Held 5624 is an editorial note that the productions are already separate.
- Held 6533 is a contents typo.

RFC 9557 updates this memo and is not a recorded member of this edition. This ontology does not axiomatize its suffix.

## How this ontology refers to others

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine and the profile module |
| markup | Import | The spine. Publication, formal language, constraint, violation, amends, and alignsWith |
| BCP 14 requirement levels (RFC 2119, March 1997; RFC 8174 clarification) | Import of the same construct | `ontology/profile.ttl` imports `https://hiltonroscoe.com/ns/gufo/markup#requirement-levels`. The spine does not. The five levels are not redeclared. The citation individual is in `ontology/references.ttl` |
| ABNF, cited as RFC 2234, November 1997 | Citation | `https://hiltonroscoe.com/ns/gufo/abnf#` models RFC 5234, STD 68, January 2008. The edition strings differ, so nothing in this repository imports that ontology. `ontology/references.ttl` records `cit:citedEdition`, `cit:modeledBy`, and `cit:modeledEdition`. The family catalog edge to `gufo-rfc5234-abnf` is that citation |
| ISO 8601:1988(E), ISO 8601:1988/Cor.1:1991, ISO 8601:2000 | Citation | No repository. No class of those standards in this namespace. Cited-edition individuals only |
| RFC 2822, RFC 822, RFC 1123, RFC 1305, ITU-R time signals, IERS bulletins, Zeller 1886, RFC 9557 | Citation | Cited-edition individuals only |

How a class uses gUFO is recorded in `gufo-harness/docs/gufo-use-rules.md`. The spine declares no domain class. No class is a `gufo:Kind` of `gufo:Object`.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | Spine only. Imports gUFO and markup. No leaf class |
| P2 | `ontology/profile.ttl` | Every leaf below |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. Section 4 has an empty opening and children, so it is not a leaf. Section 5's opening defines the profile and is a leaf beside 5.1 through 5.8. Appendices A through D and the unnumbered end matter are leaves the plain-text extractor does not number.

## Leaves

| Leaf | Status | What carries it |
|---|---|---|
| 1 Introduction | recorded | Era, offset, and the exclusion of intervals are the four-digit timestamp syntax |
| 2 Definitions | recorded | BCP 14 levels are the imported module. UTC, the second, and the leap year are the background of the profile |
| 3 Two Digit Years | encoded | `datetime:FourDigitYearRule`, `datetime:FullyQualifiedRule` |
| 4.1 UTC | recorded | Civil daylight-saving zones are not a class |
| 4.2 Local Offsets | encoded | `datetime:NumericOffset` |
| 4.3 Unknown Local Offset | encoded | `datetime:UnknownLocalOffset` |
| 4.4 Unqualified Local Time | encoded | `datetime:UnqualifiedTransmissionRule` |
| 5 Date and Time format | encoded | `datetime:InternetDateTimeFormat` |
| 5.1 Ordering | recorded | Equal-width sorting is not an OWL order. Punctuation is the section 5.6 shape |
| 5.2 Human Readability | recorded | A display locale is not a grammar field |
| 5.3 Rarely Used Options | encoded | `datetime:SecondFraction` |
| 5.4 Redundant Information | encoded | `datetime:ExcludedDayOfWeek` |
| 5.5 Simplicity | recorded | The full ISO 8601 grammar is the informational appendix and has no ontology |
| 5.6 Internet Date/Time Format | shacl-encoded | `datetime:DateTimeShape` |
| 5.7 Restrictions | recorded | Month lengths and leap-second instants are a calculation plus an open IERS list. Hour 24 is `datetime:Hour24Expression` and is outside `datetime:DateTimeShape` |
| 5.8 Examples | encoded | `datetime:exampleUtc1985` |
| 6 References | recorded | Bibliographic individuals in `ontology/references.ttl` |
| 7 Security Considerations | recorded | Emitting UTC only is a site choice |
| A ISO 8601 Collected ABNF | recorded | Informational grammar. Errata 4110, 1584, and 293 do not change section 5.6 |
| B Day of the Week | recorded | The sample calculation is not computed |
| C Leap Years | recorded | The sample calculation is not computed |
| D Leap Seconds | recorded | The table is an excerpt. Second 60 stays in the lexical shape |
| acknowledgements | recorded | No timestamp constraint |
| authors | recorded | No timestamp constraint |
| copyright | recorded | No timestamp constraint. This ontology is CC BY 4.0 |

## Type / token

A timestamp string is an abstract individual. The Internet date/time format is the rule-set, a different abstract individual, and the memo is the publication that defines it. Requirement levels are the five imported individuals. A two-digit year offered where a four-digit year is required is a situation, `datetime:AmbiguousYearViolation`.
