---
name: sd-hjernen
description: Bakgrunn om SD-hjernen, Samferdselsdata-teamets kunnskapsbase i Confluence, som er søkbar gjennom Entur Kompass. Forklarer hva kunnskapsbasen inneholder og hvor den ligger. Søk i SD-hjernen kan gi relevant informasjon om prioriteringene til parnerne i Samferdselsdata-samarbeidet og til hele sektoren. Den har også informasjon om hvilke datakilder som deles i samferdselssektoren. Den har ikke møtenotater, intern dokumentasjon og andre interne dokumenter fra Samferdselsdata.
---

# SD-hjernen

SD-hjernen is the knowledge base of the Samferdselsdata team at Entur.
The team's users also call it «kunnskapsbasen». This skill describes
the knowledge base. It is background, not a procedure: the knowledge
base is one source among the others that Entur Kompass and Claude can
reach.

## What it is

Scheduled jobs write the pages from source documents and write them
again when the sources change. The sources are the partners' mandates,
assignment letters, and strategy documents, national guidelines such as
Nasjonal transportplan (NTP), other documents the team has collected,
and the team's data catalogue. A language model writes the pages, so a
page can contain errors. Each page lists its sources.

## Where it is

The knowledge base is the Confluence space `KI1`. Page URLs contain
`/wiki/spaces/KI1/`. The Entur Kompass connector reaches it with the
same tools as other internal content: `search_entur_internal` finds
pages and `get_entur_internal_document` reads a whole page. Kompass has
no space filter. A query that starts with `space KI1` returns mostly
pages from the knowledge base. A query without it searches all internal
content.

The pages are in Norwegian and are classified «Intern».

## What it doesn't contain

Meeting notes, internal documentation and information about the workflows and organization of Samferdselsdata is not found in SD-hjernen. This information is found in the regular Confluence spaces and on Sharepoint.

## What it holds

| Page type | Title | Holds |
|---|---|---|
| Partner page | The partner's name, for example «Bane NOR» | The partner's role and mandate, its goals and priorities for the year, and what is relevant for data sharing |
| Problem page | The problem, for example «Varierende kvalitet og manglende standardisering av sanntidsdata» | One problem in the transport sector, the partners it concerns after «Gjelder:», and the evidence with sources |
| Source summary | «Oppsummering: <document>», for example «Oppsummering: NTP» | The purpose, goals, and priorities of one national guideline or strategy document |
| Data page | «Data fra <publisher>», for example «Data fra Kystverket» | The datasets that one publisher shares, each with its access and format where the catalogue states them |

The space also holds short section pages, such as «Problemstillinger»
and «Partnere», that only introduce the pages under them.
