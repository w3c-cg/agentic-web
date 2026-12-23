# Agentic Web Community Group

**Draft operating guidance — for discussion**

The Agentic Web Community Group incubates Web platform technologies that enable agents to interact with the Web on behalf of users. See the [charter](CGCharter.md) for the group's scope, deliverables, decision process, and transition requirements.

This README describes working practices, not additional charter requirements. The group may revise these practices using its ordinary decision process. The charter and applicable W3C policies take precedence.

## Status

The group launched on 8 December 2026 and is in its formation stage. The [charter](CGCharter.md) and this operating guidance are drafts under review by the group. Chairs: Heather Flanagan, Yoav Weiss, and Liad Yosef.

## Participate

- **Join the group:** https://www.w3.org/community/awcg/join
- **Mailing list:** public-awcg@w3.org ([archive](https://lists.w3.org/Archives/Public/public-awcg/))
- **Meetings:** see [meetings/](meetings/) and the [W3C group calendar](https://www.w3.org/groups/cg/awcg/calendar/)
- **IRC:** [#awcg on irc.w3.org](irc://irc.w3.org/#awcg)
- The [W3C Code of Conduct](https://www.w3.org/policies/code-of-conduct/) applies to all participation.

Technical discussion takes place in public GitHub issues and pull requests. Join the Community Group and agree to the applicable [Community Contributor License Agreement](https://www.w3.org/community/about/process/cla/) before making substantive specification contributions. Each repository's CONTRIBUTING and LICENSE files provide further instructions.

## Repository structure

| File / Folder | Contents |
|---|---|
| [`CGCharter.md`](CGCharter.md) | Community Group charter |
| `README.md` | This file: the group's operating guidance |
| [`meetings/`](meetings/) | Meeting schedule, agendas, minutes, and templates |
| [`CONTRIBUTING.md`](CONTRIBUTING.md), [`LICENSE.md`](LICENSE.md) | W3C CG contribution and licensing terms required by the charter |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | W3C Code of Conduct |

## Propose an incubation topic

Open an issue in the group's main repository. A short description is enough to start discussion; a complete specification is not expected.

Include:

- The problem, who experiences it, and one or two representative use cases.
- The Web platform gap and why existing mechanisms are insufficient.
- Related standards, proposals, and groups, including any existing incubation venue.
- The proposed direction, if one exists, and known risks or open questions.
- People interested in contributing or experimenting, if known.

The chairs and participants should first consider scope and venue. If an existing group is already addressing the problem, work should normally continue there. If a proposal concerns a specification already owned by a Working Group, coordinate with that group before starting related work. Exploration outside the charter's four specification areas may produce requirements and analyses, but additional specification areas require a charter amendment.

Record the outcome in the issue: proceed with exploration, refer elsewhere, consolidate with related work, or defer. There is no separate formal admission vote or maturity-stage requirement. If scope or venue is disputed, use the charter's decision process.

## Develop an explainer

As an idea develops, maintain an explainer appropriate to its complexity. The [TAG explainer guidance](https://tag.w3.org/explainers/) is a useful starting point. The following outline can be adapted rather than treated as a required form:

```markdown
# Proposal title

## Problem and motivation
## Use cases and intended beneficiaries
## Goals and non-goals
## Existing mechanisms and related work
## Proposed approach and examples
## Alternatives considered
## Architectural, accessibility, internationalization, privacy, security, and user agency considerations
## Adoption incentives and fallback considerations
## Implementation and testing considerations
## Open questions and dependencies
```

Explain the observable Web platform behavior and affected parties. Where relevant, distinguish the agent, user agent, Web application, and user; identify trust boundaries and authority to act. Document alternatives and trade-offs, including the option of not introducing a new Web platform capability.

Address implementation and adoption incentives across affected parties, noting where their interests differ. Describe how the proposal behaves under partial adoption or nonparticipation, including where alternative interaction mechanisms are available and the implications when no equivalent fallback exists.

## Incubate and experiment

Incubation can include requirements, explainers, experimental specifications, prototypes, tests, and implementation feedback. Proposals may evolve in parallel, merge, or be abandoned. There is no expectation that every proposal will become a standard.

Use the smallest practical process for each proposal. Keep technical decisions and substantive feedback in the public repository. Seek input from affected users, Web developers, browser and agent implementers, and relevant standards communities as appropriate. Engage horizontal review groups and the TAG early when significant questions arise; early input does not substitute for applicable Working Group reviews.

Tests and prototypes should help resolve technical questions, not simply demonstrate a preferred solution. Where practical, document reproducible experiments, limitations, and negative results. Coordinate Web platform tests with relevant maintainers where appropriate.

## Proposal tracking

Maintain a public index of proposals, using a GitHub issue, project, or simple table. One possible format is:

| Proposal | Contact or editor | Current activity | Related work / venue | Links |
|---|---|---|---|---|
| Example title | TBD | Exploring | Relevant group | Issue, explainer, prototype |

Useful labels include `exploring`, `incubating`, `transfer-proposed`, `transferred`, `referred`, and `inactive`. These are descriptive tracking labels, not maturity levels, gates, or prerequisites. Proposals need not use every label or follow a fixed sequence.

## Editors and repositories

Each active proposal should have a named contact or editor willing to maintain its materials and summarize significant open questions. Editors facilitate technical work; they do not have authority to declare group consensus or commit a Working Group to adoption.

Start in the main repository unless a separate repository would materially help collaboration. Use public issue tracking and pull requests. Every CG repository must contain the W3C CG CONTRIBUTING and LICENSE files required by the charter. Identify experimental documents clearly as CG work, not W3C Recommendations. Maintain links between related proposals to avoid fragmented discussion.

Community Group repositories will be maintained within the w3c-cg GitHub organization, separately from Working Group repositories. When work is transferred to a Working Group, the authoritative specification will be maintained in a repository under the responsibility of that Working Group.

## Recommend work for standardization

Any participant may propose that the CG recommend transfer to an appropriate Working Group. Discuss readiness using the considerations in the charter. The purpose of incubation is to establish a sound basis for standards development, not to produce a finished specification for Working Group approval. Significant technical questions may remain unresolved at the time of transfer.

Prepare a short handoff issue, using the following outline as appropriate:

```markdown
# Proposed transfer: [proposal]

- Receiving Working Group:
- Relevant charter scope and deliverable(s):
- Explainer, specification, and repository links:
- Use cases and requirements:
- Implementer and stakeholder interest:
- Experimentation and implementation experience:
- Architectural and horizontal review considerations:
- Dependencies, unresolved issues, and objections:
- Proposed IPR and repository arrangements (if known):
```

Record evidence rather than counting endorsements as implementation commitments. Identify missing evidence and explain why it does or does not prevent useful Working Group development. Two interoperable implementations, completed horizontal reviews, and a final CG report are not universal prerequisites imposed by this README.

The chairs issue a public Call for Consensus of at least 14 calendar days, as required by the charter. Record its outcome, including significant unresolved objections. A CG recommendation is not WG adoption. The receiving WG makes its own decision under its charter and applicable W3C policies.

If the work is outside the receiving WG's charter, discuss referral, continued incubation, or possible future rechartering. Do not treat a transfer recommendation as permission for out-of-scope WG specification development.

## Complete the handoff

After the receiving WG agrees to adopt work, coordinate with its chairs, editors, and the W3C Team. Follow the [W3C CG-to-WG transition guidance](https://www.w3.org/guide/process/cg-transition.html), including appropriate intellectual property arrangements. Publication of a Final Community Group Report and commitments under the [Final Specification Agreement](https://www.w3.org/community/about/process/final/) may be appropriate; the W3C Team should advise on the specific transition.

A practical transition checklist:

- Link the public CG recommendation and independent WG adoption decision.
- Identify the snapshot or materials being transferred and the applicable licensing arrangements with the W3C Team.
- Agree on the authoritative repository and editorial responsibility.
- Carry forward relevant issues, decisions, tests, implementation feedback, and outstanding objections.
- Update CG documents and repositories to identify the new venue; close, redirect, or archive specification-development activity as appropriate.
- Identify any related experimentation or new requirements that will continue in the CG without duplicating WG specification development.

Mark the proposal as transferred once the transition is complete. Contributors continuing specification work should follow the receiving WG's participation and contribution procedures.

## WG Responsibility following transfer

Once a Working Group adopts a proposal and the transition is complete, the Working Group assumes responsibility for its further technical development, editorial direction, and standardization.

The materials developed by the Community Group serve as input to the Working Group. The Working Group may revisit technical decisions, consider alternative approaches, modify or remove features, and otherwise revise the specification in accordance with its charter and decision process. These changes do not require approval from the Community Group.

Community Group consensus on an incubated proposal does not supersede or constrain the Working Group's decision-making authority.

The Community Group may continue to explore related requirements, extensions, and experimental approaches, but further development of the transferred specification takes place within the Working Group.

## Meetings and coordination

Work should be asynchronous by default, with meetings scheduled as needed to discuss proposals, resolve issues, or coordinate transitions. Publish agendas in advance where practical and make minutes or summaries public as required by the charter. Record significant decisions in the relevant issues, allowing participants seven days to challenge tentative meeting decisions.

The Community Group and Working Group conduct their technical work independently, maintaining separate meetings, agendas, minutes, and repositories. Joint informational or coordination sessions may be held where useful, but each group retains its own decision-making authority.

Coordination with other groups should occur primarily at the proposal level, linking to relevant work and seeking focused input rather than establishing standing liaison meetings. Keep the Agentic Web Working Group informed of significant incubation developments and potential transfers of work.

## Maintain the incubation portfolio

Periodically review active proposals for contributor engagement, technical progress, overlap with other groups, and changes to the Agentic Web WG's charter or deliverables. Inactive work may be marked as such and revisited when interest returns. Preserve public records of discontinued or referred work.

Within 12 months of formation, as required by the charter, assess whether the dedicated CG continues to provide value. Consider whether there is a sustained community of contributors, a coherent portfolio of Web platform work, useful experimentation, and evidence that this venue adds value beyond existing CGs. Publish the outcome and consider consolidation or closure if the case for a separate group no longer holds.

## References

- [Community and Business Group Process](https://www.w3.org/community/about/process/)
- [W3C Process Document](https://www.w3.org/policies/process/)
- [W3C Patent Policy](https://www.w3.org/policies/patent-policy/)
- [CG-to-WG transition guidance](https://www.w3.org/guide/process/cg-transition.html)
- [W3C CG charter template](https://github.com/w3c/cg-charter/blob/gh-pages/CGCharter.md)
