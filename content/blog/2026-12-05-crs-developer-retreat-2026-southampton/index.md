---
author: fzipi
categories:
  - Blog
date: '2026-12-05T09:00:00+01:00'
draft: true
tags:
  - CRS-News
  - Dev-Retreat
  - CRSLang
title: 'Mist, Pies and Parsers: The CRS Developer Retreat 2026 in Southampton'
slug: 'crs-developer-retreat-2026-southampton'
---

{{< figure src="/images/2026/11/dev-retreat-2026-group.jpg" caption="The CRS core team in Southampton, in matching shirts for once" >}}

Every year, the CRS core team gets together in one place for a week and writes an agenda that would keep a much larger team busy for a year. Every year we get through part of it. This year was no exception.

From 8 to 15 November, the team met for the [CRS Developer Retreat 2026](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026) at the Leonardo Hotel in Southampton, on the south coast of England. The [agenda](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-Topics) had eleven weeklong projects and nine discussions. We didn't finish all of it. We did spend a lot of the week on architecture decision records (ADRs): 37 SecLang specification ADRs were accepted, and by Friday the 13th our new rule language had a parser.

### The setting: mist, rain, and one surprise

The wiki promised "daytime temperatures of around 10-15 °C and expect some rain 🌧️". The forecast table was more honest: *MIST* on Sunday, *MIST* on Monday, and rain or cloud on most days after that, Thursday included. On the bright side, nobody wanted to skip a work session to sit outside, so the weather helped the productivity numbers. The one surprise came on Thursday afternoon, but we'll get to that.

Andrew Howe organised the retreat, and the people in the room were Andrew, Ervin Hegedüs, Franziska Bühler (from Tuesday), Matteo Pace, Max Leske, Christian Folini (from Wednesday night to Saturday morning) and me.

### A new way of working

This retreat was organised in a new way. The rule was **humans decide, AI executes**. Each project had a small committee that made its decisions and reviewed what the AI agents produced. The agents did the slow work: analysis, drafts, regex-assembly changes, tests, corpus runs and PR preparation. Every morning started with a standup where the humans answered the agents' open questions, so the agents had direction for the rest of the day.

Two rules made this work. Nothing AI-generated gets merged without review by a human who didn't write the prompt. And every project ends the week with merged PRs, or an issue with an owner. "To be continued" without an owner doesn't count.

{{< figure src="/images/2026/11/dev-retreat-2026-working.jpg" caption="Humans deciding, agents executing: a typical working session in the meeting room" >}}

### Sunday: arrivals and the vote

Everyone arrived on Sunday afternoon, had dinner at the hotel and then voted on the projects. A full list of proposals, a room of opinionated people and a limited number of days is a familiar mix at these retreats.

### Monday: deciding things, fast

Monday morning was the first decision session. A few things moved quickly:

- **Release signing.** We decided to give [cosign](https://github.com/sigstore/cosign) a try 🔏. Keyless Sigstore signing ([#4751](https://github.com/coreruleset/coreruleset/pull/4751)) might replace GPG one day. Build-provenance attestations for release artifacts ([#4750](https://github.com/coreruleset/coreruleset/pull/4750)) were merged before the end of the week.
- **`(?i)` versus `t:lowercase`.** CRS used both, without a written rule for choosing, and contributors got contradictory review comments. Ervin proposed moving every case-insensitive regex rule to `(?i)`. The migration ([#4943](https://github.com/coreruleset/coreruleset/pull/4943)) was merged the same day. It changes 34 `@rx` statements and adds the guideline to CONTRIBUTING.md. A related fix to 920520 ([#4942](https://github.com/coreruleset/coreruleset/pull/4942)) went in with it. The [project page](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-Case-Insensitive-Matching) explains when `t:lowercase` must stay: non-regex operators, stored values that are compared later, and transformations that depend on case, such as `t:jsDecode`.
- **RCE hardening.** The 932 revamp proposal was added to the [project page](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-2026-RCE-Hardening), and the first "phase 0" fixes were opened that day. 932200's positional-parameter branch moved to a new PL3 rule 932400 ([#4950](https://github.com/coreruleset/coreruleset/pull/4950)), bare tilde-digit expansion in 932271 moved to PL3 ([#4947](https://github.com/coreruleset/coreruleset/pull/4947)), and 932239 lost a target that didn't belong there ([#4945](https://github.com/coreruleset/coreruleset/pull/4945)).

The CRSLang kickoff was also scheduled for Monday. It didn't happen. More about that on Friday.

Dinner was at 7Bone Burger Co. We can confirm that the burgers have nothing to do with RCE.

### Tuesday: the Titanic, and Franziska

On Tuesday afternoon we went to the SeaCity Museum, which tells Southampton's maritime history and the story of the Titanic, which sailed from here in 1912. For a team that spends its time on things that go wrong at scale, it was a sobering visit. Afterwards we went to the city art gallery.

Franziska joined on Tuesday afternoon, just in time for dinner at Mamacitas.

{{< figure src="/images/2026/11/dev-retreat-2026-mamacitas.jpg" caption="Drinks menus first, rule reviews later: dinner at Mamacitas" >}}

### Wednesday: the visitors who weren't

Wednesday was supposed to be visitors' day. We invited sponsor companies, OWASP HQ and the Coraza and ModSecurity maintainers, prepared a shortlist of results to show them, and booked lunch for everyone.

Nobody came. 🦗

We took it well. A lunch for guests who don't show up is still a lunch, and an afternoon set aside for visitors is a free afternoon. We spent it on the item that was waiting for the engine teams: the [SecLang specification](https://github.com/seclang-org/seclang-spec) ADRs.

SecLang is the rule language that ModSecurity v2, libmodsecurity3 and Coraza all implement, each a little differently. CRS runs into those differences all the time. The specification records each difference as an ADR and decides how the engines should behave. By the end of the week, **37 SecLang ADRs had moved from *proposed* to *accepted***: 27 on Monday, 9 on Wednesday and one more on Saturday. A few examples:

- **Core regular expressions are the RE2-compatible subset** ([ADR-0018](https://github.com/seclang-org/seclang-spec/blob/main/adr/0018-regex-dialect.md)), so a rule that works on one engine doesn't silently fail to compile on another.
- **`skipAfter` scope ends with the phase** ([ADR-0016](https://github.com/seclang-org/seclang-spec/blob/main/adr/0016-skipafter-scope.md)), and its label is always a `SecMarker`, never a rule ID ([ADR-0028](https://github.com/seclang-org/seclang-spec/blob/main/adr/0028-skipafter-label-is-a-marker.md)).
- **The default phase is 2 and is never inherited** ([ADR-0017](https://github.com/seclang-org/seclang-spec/blob/main/adr/0017-default-phase.md)).
- **`DURATION` is measured in microseconds** ([ADR-0019](https://github.com/seclang-org/seclang-spec/blob/main/adr/0019-duration-units.md)). The three engines had three incompatible meanings for it.
- **`ctl:ruleEngine=Off` is final for the transaction** ([ADR-0034](https://github.com/seclang-org/seclang-spec/blob/main/adr/0034-ruleengine-off-is-final.md)).
- **JSON argument names are unspecified** ([ADR-0020](https://github.com/seclang-org/seclang-spec/blob/main/adr/0020-json-argument-names.md)). This is the root cause of the 930120 false positives from JSON keys ([#4810](https://github.com/coreruleset/coreruleset/issues/4810)). Instead of forcing one naming scheme on everyone, the spec points JSON access to a future `JSON` collection selected with JSONPath ([ADR-0044](https://github.com/seclang-org/seclang-spec/blob/main/adr/0044-json-collection.md), still proposed).

Seven newer ADRs are still proposed, so the [full list](https://github.com/seclang-org/seclang-spec/tree/main/adr) is worth a look if you maintain an engine. We'd still love to hear from the engine teams. The invitation is open, and lunch is on us next time.

<!-- TODO: outcome of the HTTP/3 Host header discussion, if it happened -->

Dinner was at Piecaramba!, a pie restaurant. Christian arrived late at night and missed the pies, which we told him about in some detail.

### Thursday: governance and the roadmap

Thursday was for big-picture discussions. In the morning we went through **GOVERNANCE.md** role by role, with all the leaders in the room. The draft shows a risk we have known about for a while: several important roles, including security response and release management, are held by a single person.

The result is now a pull request: [GOVERNANCE.md](https://github.com/coreruleset/coreruleset/pull/4994) lists the roles needed to run CRS (rules and research, security, tooling, releases, community, infrastructure and documentation), who holds each one, and roughly how much time each takes. Some roles are still marked `TBD`. If you want to help, the PR is a good place to volunteer for one.

In the afternoon, the forecast said rain, and Southampton gave us a perfectly blue sky for our guided tour of the Old Town. We walked past the medieval walls, the Westgate and the Bargate, past timber-framed houses that were old long before anyone wrote a regular expression. Our guide had stories for every corner, and for once nobody asked about false positives.

{{< figure src="/images/2026/11/dev-retreat-2026-old-town-tour.jpg" caption="Listening to our guide in Southampton's Old Town" >}}

{{< gallery title="Southampton Old Town" >}}

Back at the hotel, we discussed the **[Roadmap 2026-2027](https://github.com/coreruleset/coreruleset/wiki/Dev-Retreat-Roadmap-2026%E2%80%902027)**. The main proposal is simple to state and big in scope: **v5 is the move to CRSLang**. CRSLang becomes the source of the rule set and SecLang becomes a generated output. The major version marks the change of format, not a batch of rule changes. The promise is behavioural equivalence: same rule IDs, same detections and same anomaly scores as the last v4 release, so your rule exclusions keep working.

<!-- TODO: roadmap decisions as recorded by the room -->

The evening was dinner at Kohinoor of Kerala and then drinks at The Hobbit Pub. Any discussion about which rule is "the one rule to rule them all" was off the record.

### Friday the 13th: CRSLang day

Doing language design on a Friday the 13th felt like tempting fate. We did it anyway.

The CRSLang discussion postponed from Monday finally happened on Friday morning. Some context first: [CRSLang](https://github.com/coreruleset/crslang) is our new rule language, a modern and portable replacement for hand-edited SecLang. Its design is written down in sixteen ADRs, which were merged in April as a plan but were all still marked *Proposed*. Merged is not the same as decided.

The biggest open question was [ADR-0009](https://github.com/coreruleset/crslang/blob/main/docs/adr/0009-language-base-evaluation.md), the language base. Should CRSLang be built on HCL, CEL or Expr, or should it have its own parser? Most of the later design depends on that answer.

The answer is a **custom parser**. ADR-0009 is now *Accepted*, together with ADR-0008, which keeps engine configuration out of the rule language ([crslang#76](https://github.com/coreruleset/crslang/pull/76)). The week produced a lot of other ADR work:

- **Making the ADRs agree with each other** ([crslang#73](https://github.com/coreruleset/crslang/pull/73), [#74](https://github.com/coreruleset/crslang/pull/74)). A cross-ADR review found examples in one record that contradicted another. One example: a rule now runs in the latest phase of the fields it reads, instead of being an error.
- **Adopting community ideas** from Agustín de Leon's proposal ([crslang#72](https://github.com/coreruleset/crslang/pull/72), adopted in [#75](https://github.com/coreruleset/crslang/pull/75)): `let` to name conditions, `multi_match` as rule metadata, and no more ambiguous `request` / `response` phase names.
- **Paranoia level as a first-class rule property** ([crslang#78](https://github.com/coreruleset/crslang/pull/78)). This also keeps CRS 4's separate blocking and detection paranoia levels.
- **Naming arguments by where they come from** ([crslang#80](https://github.com/coreruleset/crslang/pull/80)). `request.args.get` becomes `request.query.args`, because a POST request can carry query arguments too. Unnormalised values get a `.raw` field.
- **Open questions about comments** in the documentation model ([crslang#77](https://github.com/coreruleset/crslang/pull/77)).

On Saturday, two more proposals were opened. One replaces chain side effects with pure conditions ([crslang#82](https://github.com/coreruleset/crslang/pull/82)), based on an audit of all 54 chained rules in CRS and the chained rules in 11 plugins. The other moves rule properties into arguments after the rule ID ([crslang#83](https://github.com/coreruleset/crslang/pull/83)):

```
rule 942100 (
  severity:   critical,
  paranoia:   1,
  references: ["CWE-89"],
) { ... }
```

Meanwhile, in the main repository, Coraza (on Caddy) joined the regression workflow and is no longer marked experimental ([#4964](https://github.com/coreruleset/coreruleset/pull/4964), [#4965](https://github.com/coreruleset/coreruleset/pull/4965)). Every PR is now tested against ModSecurity v2, libmodsecurity3 and Coraza.

In the afternoon we went to an escape room. It seemed right for a team that spends its days helping requests get *in* to try getting *out* of somewhere for a change.

The room was "Legend of the Cursed Waters", a pirate adventure, and we escaped with the treasure and 53:28 on the clock. The chest was guarded by a chain of puzzles, and chains are something we know a thing or two about. We have the photo to prove it.

{{< figure src="/images/2026/11/escape-room.jpg" caption="Treasure found, curse lifted: the CRS core team after escaping the Legend of the Cursed Waters" >}}

Dinner was at Hokkaido, Christian's last evening with us.

{{< figure src="/images/2026/11/dev-retreat-2026-hokkaido.jpg" caption="Paper umbrellas, golden koi and an early Christmas tree at Hokkaido" >}}

### Saturday: review, merge, wrap-up

Saturday was for the last reviews and merges. [AGENTS.md](https://github.com/coreruleset/coreruleset/pull/4956), the repository guidance for AI coding agents, was merged, which suits a retreat run on the AI-assisted model. The release-provenance attestations from Monday's decision were merged too.

The week also produced a few smaller changes: `.lock` files are now blocked ([#4962](https://github.com/coreruleset/coreruleset/pull/4962)), the output of PHP's `phpinfo()` is detected ([#4902](https://github.com/coreruleset/coreruleset/pull/4902)), the redirect `SecDefaultAction` example was removed from `crs-setup.conf` ([#4959](https://github.com/coreruleset/coreruleset/pull/4959)), and the backport labels are now documented ([#4957](https://github.com/coreruleset/coreruleset/pull/4957)).

The wrap-up went through the results project by project. Christian left on Saturday morning and Ervin in the late afternoon, and the rest of us had one last dinner at the hotel.

### What we didn't get to (as usual)

Here's the honest list. These projects are still waiting for their turn:

- **SQL injection evasion.** How far PL1 regexes should go beyond libinjection.
- **JSON argument name handling** ([#4810](https://github.com/coreruleset/coreruleset/issues/4810)). The spec side is settled (ADR-0020), but the CRS fix still needs to be written.
- **False-positive measurement, round 2** ([#4354](https://github.com/coreruleset/coreruleset/issues/4354), [#4391](https://github.com/coreruleset/coreruleset/pull/4391)).
- **Transformation and target audit.** A systematic pass over every rule's `t:` chain.
- **Engine error checks** and how much of the engine configuration CRS should own.
- **Website and documentation review.** Yes, this website. We're aware of the irony of writing that sentence here.
- **Data type prediction for lazy rule execution.** This is the third retreat in a row where it's on the list. It's now a retreat tradition, and we'd hate to break with tradition.

Some work started but isn't finished, for example the PHP error data file cleanup ([#4952](https://github.com/coreruleset/coreruleset/pull/4952)) and more RCE fixes ([#4948](https://github.com/coreruleset/coreruleset/pull/4948), [#4944](https://github.com/coreruleset/coreruleset/pull/4944)). Following our own rule, each of these has an issue or PR with an owner.

### Next year: across the Atlantic

The wrap-up also settled where we meet next. The plan for the Dev Retreat 2027 is **Montevideo, Uruguay** 🇺🇾. Expect mate instead of tea, and asado instead of pies. In case the plan doesn't work out, **Budapest, Hungary** is the backup. We were there in 2023, so the team already knows the way.

### Thanks

Thank you to Andrew for organising everything, from the venue to the restaurant bookings. Thanks to our sponsors, who make it possible for a volunteer team to meet in person once a year. And thanks to Southampton for the pies, the burgers, the curry and the very consistent weather.

See you in Montevideo. Same agenda, probably.

