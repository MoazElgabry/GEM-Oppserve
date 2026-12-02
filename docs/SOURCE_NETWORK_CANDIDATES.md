# Source network candidates

**Status:** Advisory planning inventory, based on the source-network notes shared on 2026-12-02. Names, canonical domains, current activity, access terms, and suitability have not been independently verified. This is not an active registry, seed list, or authorization to fetch these sites.

## Operating model

Use aggregators and newsletters to discover announcements, then follow each announcement to the original organizer, publisher, or funder. Decision-critical details—especially dates, eligibility, fees, and financial support—should cite the original authority whenever available. Keep both links when the discovery source provides useful context. Attribute concise excerpts and do not mirror whole newsletters.

Keep three concepts separate in the source workflow:

- **Coverage category:** what kind of organization or service a source is, such as an aggregator, association, funder, or metadata service.
- **Trust state:** whether an administrator has approved the source for a specific use.
- **Evidence role:** whether a particular citation is an original authority or a discovery/reference source for a claim.

The current implementation stores source category, trust state, and a per-citation evidence role independently. The role helps editors and readers tell a discovery reference from an original authority; it does not itself verify a claim or grant a source trust.

An approved aggregator can be useful for discovery without becoming authoritative evidence for the organizer's dates, eligibility, fees, or funding. A newly discovered organization remains a suggestion until an administrator verifies its official identity and approves its source policy. Do not automatically add or fetch a host found in a candidate announcement.

## Suggested discovery channels

These are candidates to review for discovery value, coverage, attribution expectations, and a suitable public monitoring method.

| Candidate | Main coverage suggested by the notes | Review priority |
| --- | --- | --- |
| Egyptologists' Electronic Forum (EEF NEWS) | Egyptology; events, publications, jobs, grants, fellowships, courses | High; review newsletter/list redistribution terms and retain original links |
| Heritage Research Hub | Heritage research, projects, events, funding, training, infrastructure | High |
| E-RIHS newsroom | Heritage science, infrastructure access, mobility, fellowships, laboratories and workshops | High |
| AHA Calls for Opportunities | History calls, conferences, fellowships and academic activity | High |
| Mary Jaharis Center | Byzantine, Mediterranean, material culture, publications, funding and events | High |
| H-Net networks | Discipline-specific history, archaeology, art history, museum studies and related notices | High; assess individual networks rather than treating H-Net as one feed |
| Restitution Matters | Provenance, restitution, cultural property, collections and heritage ethics | High |

## Suggested primary organizations and specialist networks

Review these as possible origin sources. Each still needs its official domain, relevant announcement pages, publication terms, and monitoring policy confirmed.

| Coverage area | Candidates from the advisory notes |
| --- | --- |
| Egyptology and archaeology | International Association of Egyptologists; Current Research in Egyptology; American Research Center in Egypt; Egypt Exploration Society; Institut français d'archéologie orientale; International Congress of Egyptologists; Archaeological Institute of America; European Association of Archaeologists; World Archaeological Congress |
| Conservation and heritage science | International Institute for Conservation; American Institute for Conservation; ICOM-CC; ICCROM; Getty Conservation Institute; International Society for Archaeological Sciences; International Conference on Heritage Science |
| Museums and collections | ICOM; ICOM-CIDOC; ICOM-ICMS; ICOM-CECA; ICOM-ICOFOM; ICOM-DEMHIST; ICOM-ICEX; ICOM-ICMAH |
| Digital heritage and imaging | Computer Applications and Quantitative Methods in Archaeology; Digital Heritage International Congress; iPRES; IS&T Archiving Conference; Europeana; DARIAH |

## Suggested funding and publication-discovery services

Treat these as discovery leads. Confirm a funding offer, open call, or publication policy at its current official page before creating an opportunity or describing support as available to Egyptian applicants or institutions.

| Service or organization | Potential use |
| --- | --- |
| Getty Foundation | Grants and research support |
| Gerda Henkel Foundation | Research funding |
| DAAD | Fellowships, mobility, and academic exchange |
| British Academy | Fellowships and research funding |
| European Research Council and Horizon Europe | Research programmes and calls; check country and consortium eligibility carefully |
| UNESCO | Heritage and research programmes |
| ICCROM and ICOM | Heritage, museum, training, and participation support |
| ARCE | Egypt-related research and travel support |
| Wenner-Gren Foundation | Anthropology-related funding |
| National Geographic Society | Research and exploration grants |
| Prince Claus Fund and ALIPH Foundation | Cultural heritage support |
| Dumbarton Oaks | Fellowships and research opportunities |
| OpenAlex | Scholarly metadata and journal/topic discovery |
| Crossref | DOI, publication, journal, and publisher metadata |
| DOAJ | Open-access journal discovery and journal information |
| Open Policy Finder | Publisher and open-access policy discovery |

Metadata and policy services can help find or check publication venues, but they do not replace current calls for papers, publisher instructions, or direct journal verification.

## Review sequence

1. Start with a small, diverse review batch: a few cross-disciplinary aggregators, the current high-priority professional organizations, and a small number of funders and metadata services.
2. Resolve ambiguous labels before creating records. The advisory notes list both a CRE Bonn Annual Meeting and a CRE Annual Meeting; verify whether these refer to the same organization or distinct events.
3. For each proposed source, record its official organization name, verified homepage, category, relevant specialties, evidence role, public announcement page, available feed/API or manual method, terms and robots review, cadence, size/timeout/redirect bounds, last review date, and administrator decision.
4. Prefer feeds or APIs where permitted. For newsletters or pages without a permitted structured feed, use an editor-assisted workflow until a bounded parser and source policy are reviewed.
5. Verify every funding opportunity's applicant and institutional eligibility, support type, covered costs, amount/currency when stated, and application deadline. Preserve “unknown” when the source does not establish a detail.
6. Review source freshness, candidate quality, specialist coverage, and source-scan use before expanding the monitored set. The suggested 30–50 sources are a longer-term discovery target, not a pilot launch requirement.

## Implementation boundary

The active registry and collection policy remain administrator-managed. A candidate list or AI extraction cannot create a trusted source, enable collection, or publish an opportunity. Before any candidate is activated, verify the current source directly and document its allowed collection method. Keep the catalogue useful when a source has no feed or automated access is unsuitable by allowing a human editor to add and verify an announcement.
