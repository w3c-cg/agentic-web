# [DRAFT] Agentic Web Community Group Charter

(Outline based on the W3C CG charter template: https://github.com/w3c/cg-charter)

This charter is a work in progress.

- This Charter: https://github.com/w3c-cg/agentic-web/blob/main/CGCharter.md
- Previous Charter: None
- Start Date: TBD
- Last Modified: 9 December 2026

## Goals

The mission of the Agentic Web Community Group is to provide a complementary incubation forum for the standardization activities anticipated in the planned Agentic Web Working Group.

The group incubates proposals for Web platform capabilities that fall within or are closely related to the Working Group's anticipated scope but require further exploration, technical development, or implementation experience before they can be considered for standardization. Such work may also inform future Working Group charter development.

The group will build on existing work and refer proposals elsewhere when another group provides a more appropriate venue. Incubation does not imply a commitment by any Working Group to adopt the resulting work.

Within 12 months of its formation, the Community Group will assess whether a dedicated incubation venue continues to provide value.

## Scope of Work

The Community Group will incubate Web platform interfaces, data models, semantics, and associated user agent behavior that support agent-mediated interactions with the Web.

The group's initial areas of incubation are:

- **Agent identity and interaction attribution.** Mechanisms for representing and conveying information about the parties involved in an agent-mediated Web interaction, including whether an agent is acting on behalf of a user, attribution of agent-initiated actions, and selective disclosure of identity information.
- **Agent delegation and authorization.** Web platform mechanisms for expressing, constraining, modifying, and revoking an agent's authority to act on behalf of a user, including integration with existing authentication and authorization mechanisms.
- **Agent interaction measurement.** Mechanisms for understanding the performance, reliability, and outcomes of agent-mediated interactions with Web pages and applications, building on existing measurement and reporting capabilities where appropriate, while minimizing unnecessary disclosure of user information and mitigating risks of tracking and fingerprinting.
- **Agentic interaction modes.** Mechanisms supporting different modes of agent-mediated Web interaction and transitions between them, including preservation of relevant interaction state, continuity of authorization and consent, and the ability of users to assume and relinquish control.

The group may explore additional related requirements and technical approaches through non-specification work where participants identify a gap in the Web platform and another group does not provide a more appropriate venue.

Accessibility, internationalization, privacy, security, and user agency are cross-cutting considerations. The group's work should be informed by the W3C [Ethical Web Principles](https://www.w3.org/TR/ethical-web-principles/), [Privacy Principles](https://www.w3.org/TR/privacy-principles/), and [Web Platform Design Principles](https://www.w3.org/TR/design-principles/).

### Out of Scope

- Development of machine learning models, model execution mechanisms, or the internal architecture, reasoning, and decision-making processes of agents.
- Development of underlying identity, authentication, authorization, credential, or cryptographic protocols.
- Development of general-purpose agent communication, discovery, resolution, or multi-agent coordination protocols.
- Development of native application or operating system interfaces outside the Web platform.
- Development of mechanisms for detecting or classifying automated traffic.
- Development of content provenance or AI-generated content disclosure mechanisms.
- Independent development of specifications for which another W3C group has already assumed responsibility.

The group may examine out-of-scope technologies to identify Web platform integration requirements or dependencies. Requirements within another group's scope should be communicated to that group rather than pursued through duplicative specification development.

## Deliverables

### Specifications

The group may develop experimental specifications addressing the four areas of incubation identified in the Scope of Work. Specification development in additional areas requires a charter amendment.

### Non-Normative Reports

The group may produce other Community Group Reports within the scope of this charter that are not Specifications, such as use cases, requirements, explainers, architectural analyses, and implementation reports.

### Test Suites and Other Software

The group may produce prototypes, test suites, and other software to evaluate proposals. Licensing information will be documented in the relevant repositories.

### Incubation and Transition to Standardization

The group may explore competing proposals and technical approaches. Acceptance for incubation does not constitute endorsement or a commitment to standardization.

When considering whether to recommend a proposal for standardization, the group should assess the problem, use cases, and requirements; maturity of the technical proposal and its relationship to existing standards; interest from potential implementers and affected stakeholders; relevant experimentation and implementation experience; and architectural, accessibility, internationalization, privacy, and security considerations. These considerations inform readiness and do not constitute mandatory maturity stages.

A recommendation to transfer work to a Working Group requires Community Group consensus following a public Call for Consensus of at least 14 calendar days. The recommendation will identify the proposed receiving Working Group, relevant technical materials, and significant unresolved issues and objections.

The receiving Working Group independently determines whether to adopt the work in accordance with its charter, decision policy, the [W3C Process Document](https://www.w3.org/policies/process/), and applicable intellectual property policies. Work outside its charter may inform future rechartering but cannot be adopted for standardization without appropriate charter changes. Nothing in this charter restricts a Working Group's ability to consider other inputs consistent with its own charter and applicable policies.

The groups will coordinate with the W3C Team on intellectual property and operational arrangements, following W3C's [guidance on transitioning work from a Community Group to a Working Group](https://www.w3.org/guide/process/cg-transition.html).

Following adoption and completion of the transition, the receiving Working Group assumes responsibility for specification development. The Community Group may continue related incubation and experimentation but will not independently develop the transferred specification.

Community Group deliverables are not W3C Recommendations, and their development or publication does not imply a commitment by any Working Group to adopt them.

## Dependencies or Liaisons

The Agentic Web Working Group is the principal anticipated recipient of incubated proposals. The groups will coordinate on incubation activities and potential transfers of work while maintaining independent decision processes.

The Community Group will coordinate with the Web Platform Incubator Community Group and existing agent-related Community Groups, including the AI Agent Protocol, Autonomous Agents on the Web, Agent Identity, and Web Machine Learning Community Groups, to build on existing work and avoid duplication.

The group will seek input from relevant W3C groups and external organizations as technical dependencies arise, including early architectural, accessibility, internationalization, privacy, and security input.

## Community and Business Group Process

The group operates under the [Community and Business Group Process](https://www.w3.org/community/about/process). Terms in this Charter that conflict with those of the Community and Business Group Process are void.

As with other Community Groups, W3C seeks organizational licensing commitments under the [W3C Community Contributor License Agreement (CLA)](https://www.w3.org/community/about/process/cla/). When people request to participate without representing their organization's legal interests, W3C will in general approve those requests, with the following understanding: W3C will seek and expect an organizational commitment under the CLA starting with the individual's first request to make a contribution to a group Deliverable. The section on Contribution Mechanics describes how W3C expects to monitor these contribution requests.

The [W3C Code of Conduct](https://www.w3.org/policies/code-of-conduct/) and [W3C Antitrust and competition policy](https://www.w3.org/policies/antitrust-2024/) apply to participation in this group.

## Work Limited to Charter Scope

The group will not publish specifications on topics other than those identified under Specifications. See below for how to modify the charter.

## Contribution Mechanics

Substantive contributions to specifications can only be made by Community Group Participants who have agreed to the [W3C Community Contributor License Agreement (CLA)](https://www.w3.org/community/about/process/cla/).

Reports other than Specifications published by this group should use the [W3C Software and Document License](https://www.w3.org/copyright/software-license-2023/) where possible.

Community Group participants agree to make all contributions in the GitHub repository the group is using for the particular document — e.g., via pull requests, issues, or comments on existing issues.

All GitHub repositories attached to the Community Group must contain a copy of the [CONTRIBUTING](https://github.com/w3c/licenses/blob/main/CG-CONTRIBUTING.md) and [LICENSE](https://github.com/w3c/licenses/blob/main/CG-LICENSE.md) files.

## Transparency

The group will conduct all technical work in public. Technical work will occur in its GitHub repositories (and not privately on mailing lists).

Meetings may be restricted to Community Group participants, but a public summary or minutes must be posted to the group's public mailing list or as an issue on GitHub.

## Decision Process

The group will seek to make decisions by consensus. The Chairs are responsible for assessing consensus, ensuring a fair decision process, and publicly recording significant decisions.

Where consensus is unclear, the Chairs may issue a public Call for Consensus. Decisions made during meetings are tentative and may be challenged by participants within seven calendar days of publication. The Chairs will facilitate discussion to resolve objections.

Where technical disagreement persists, participants are encouraged to explore alternative proposals and use implementation experience to inform further discussion.

Recommendations to transfer work to a Working Group are subject to the decision requirements described in Incubation and Transition to Standardization.

Charter amendments and Chair elections are subject to their respective procedures.

## Chair Selection

Participants choose their Chair(s) and can replace them at any time. However, if 5 participants (no two from the same organization) call for an election, the group must use the following process, consulting the Community Development Lead on election operations:

- **Participants announce their candidacies.** Participants have 14 days to announce their candidacies, but this period ends as soon as all participants have announced their intentions. If there is only one candidate, that person becomes the Chair. If there are two or more candidates, there is a vote. Otherwise, nothing changes.
- **Participants vote.** Participants have 21 days to vote for a single candidate, but this period ends as soon as all participants have voted. The individual who receives the most votes, with no two from the same organization, is elected chair. In case of a tie, [RFC 3797](https://datatracker.ietf.org/doc/html/rfc3797) is used to break the tie. An elected Chair may appoint co-Chairs.

Participants dissatisfied with the outcome of an election may ask the Community Development Lead to intervene. The Community Development Lead, after evaluating the election, may take any action, including no action.

## Amendments to This Charter

The group can decide to work on a proposed amended charter, editing the text using the Decision Process described above. The decision on whether to adopt the amended charter is made by conducting a 30-day vote on the proposed new charter. The new charter, if approved, takes effect on either the proposed date in the charter itself, or 7 days after the result of the election is announced, whichever is later. A new charter must receive 2/3 of the votes cast in the approval vote to pass. The group may make simple corrections to the charter such as deliverable dates by the simpler group decision process rather than this charter amendment process. The group will use the amendment process for any substantive changes to the goals, scope, deliverables, decision process or rules for amending the charter.
