# Bay Area Rail Link · 湾区接轨

**What changes when a transit line becomes a rule that people can manipulate?** In this browser prototype, a player connects station cards using shared services. A service change can remove a connection even though both printed cards stay the same. That gap between what a person sees and what the engine permits is an interaction design problem.

**Urban computing · Human–computer interaction · Web systems**

![Practice table with Songgang as the current station and three eligible choices highlighted](assets/practice.png)

*Local practice, Shenzhen–Hong Kong 2035 scenario. Songgang shows lines 6, 11 and 12. The first three visible cards can connect through 11 or 12. Other choices are dimmed. The interface uses Chinese labels.*

## From station records to an action

| Layer | Implemented behavior |
| --- | --- |
| Geographic scope | Nine regional tabs organize 25 network options, including four regional combinations. Switching city or region changes the available catalog. Year labels distinguish scenarios. |
| Data model | Stable identifiers separate station identity from display names. Records carry city and service tags, optional activities and hub information. Source references and review status distinguish curated records from candidates. |
| Topology | Model a station as a set of services. A pair can share a line without being consecutive stops. Apply closures, service equivalences and local restrictions before testing a match. Activities can supply a separate connection. |
| Interaction | Select a station for details or drag it onto the current station. The interface highlights eligible choices and shows the active events. Practice uses local bots. Network rooms support human and bot seats. |
| Consistency | The room server checks seat credentials and command revisions, validates transitions and saves against the previous revision. Views expose the requesting hand, shared state and other hand sizes. |

![Network picker with a regional catalog and separate city scenarios](assets/networks.png)

*The selected catalog has 184 entries. The combined regional option has 316. These counts describe catalogs before per-round filtering. The 2035 setting includes planning assumptions, and the Guangzhou–Foshan material remains provisional.*

The spatial interaction here is **region selection and topology-based manipulation**. Screen distance, proximity and line crossings do not establish a transfer. The system does not provide geographic routing, live service predictions or an interactive GIS map.

## System architecture

![Curated station data and scenario rules feed the same TypeScript engine in local practice and server rooms. A seat view drives the React table.](assets/architecture.svg)

**Stack** — React, TypeScript and Vite in the browser. Node.js 24, HTTP and SQLite in the local room implementation. The diagram covers the locally checked paths. It makes no claim about a live deployment.

## What the checks show

Across the 184-entry Shenzhen–Hong Kong catalog, **2,021 unordered station pairs** share at least one effective service in the baseline. An express-service restriction removes 63 pairs. Treating a branch as through service adds 36 pairs relative to baseline. Each comparison changes one rule, with the station set held fixed.

That connectivity measure alone says little about how quickly a game finishes. In a separate 96-run bot check, 12 games finished within 600 actions, 84 reached the observation limit and none entered the engine's stalled state. Long runs remain an open design problem.

[Measurement protocol, counts and limitations](METHODS.md)

## Try a small example

Download this repository and open [explorer.html](explorer.html) in a browser. Switch service rules and inspect the shared lines behind each pair. The example uses five fictional stations and works offline without installation.

The original application, source catalogs and services are private. The explorer is a separate teaching example. With an authorized application checkout, the local sequence is `npm ci`, `npm run build`, then `npm start` on Node.js 24. Open the local server on port 4173 and select practice. Those application commands require the private checkout.

## Research questions

- **Interface explanations.** Does naming the service that changed reduce invalid attempts compared with dimming alone? Counterbalance condition order and measure the first attempted action and time to a valid choice.
- **Network structure.** Under matched deals and bot policies, does the number of reachable station pairs predict forced draws? Report unfinished runs alongside the time distribution.

These are proposed studies. No participant study or causal result is reported.

## Scope and attribution

This independent project draws on transit reference materials and scenario-specific design decisions. Station counts describe the prototype. They do not certify an operator's network. This case study includes new diagrams, a standalone example and local interface captures. It omits underlying maps, station tables, fonts, deployment files and user records. Development included AI-assisted iteration. No exclusive authorship of the underlying data or design assets is claimed.
