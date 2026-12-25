# Smedje development guide

This guide is the authoritative source for development and review practices across Smedje projects. It governs how work is scoped, implemented, reviewed and accepted. Each project retains its own technology stack, architecture and release cycle.

## Design and working principles

- **Start simple (KISS).** Choose the simplest design that meets the requirements. Separate concerns so that behavior can be tested and maintained in isolation. Apply YAGNI (“you aren't going to need it”): wait for a concrete need before adding an abstraction or a feature.
- **Design for security.** Consider what data the change handles, who can access it and how failures affect users. Use those risks to guide the design and tests.
- **Manage technical debt deliberately.** If the team accepts a shortcut, record the trade-off and what might justify revisiting it. A possible future improvement is not part of the current scope by default.
- **Make work reproducible and resumable.** Someone returning to an iteration should be able to identify the starting point, repeat the relevant checks and continue without reconstructing the conversation. The process must work independently of the repository host.
- **Match effort to need.** Scale the process to complexity and risk, and the documentation to the product's complexity, risk and lifecycle. Write what helps someone act, verify or decide. Avoid empty documents, duplicate information and administrative work with no practical benefit.

## 1. Roles and responsibilities

| Role | Responsibility |
| --- | --- |
| Product owner | Defines product direction and requirements, prioritizes work, approves scope and architectural decisions, and makes the final acceptance decision. |
| ChatGPT | Acts as a technical sparring partner and architecture advisor, helps plan iterations and write implementation prompts, and provides independent review and critical quality assessment. |
| Implementation assistant (e.g., Junie, GitHub Copilot or OpenCode) | Implements and refactors code, writes automated tests and technical documentation, and prepares review artifacts. It may raise questions or propose changes; it may neither expand scope independently nor approve its own work. |

## 2. Iterations and process levels

Select a level based on the complexity and risk of the change. Reassess it if the work reveals new risks or dependencies.

| Level | When to use it | What the iteration includes |
| --- | --- | --- |
| Lightweight | Small, low-risk work such as a documentation correction, simple bug fix or maintenance change | Minimal process: identify the intended change, run relevant checks and use proportionate review. A short note may suffice. |
| Standard | Default for development work | An objective, requirements, scope, acceptance criteria and an implementation prompt; automated tests and relevant manual tests; review artifacts and independent review. |
| Extended | Complex or high-risk work | Everything in Standard, plus activities justified by the risks: for example, risk or architectural analysis, extended testing, additional security assessment or an architecture decision record (ADR). |

## 3. Continuity and resumability

At a stopping point, leave enough information for the next person or assistant to answer: What was agreed? Which changes and checks are finished? What remains uncertain? What is the next action? Identify the working revision or uncommitted changes when that matters. Point to existing results and decisions rather than copying them. Use the iteration note or, when work spans iterations, a project status document.

## 4. Requirements, scope and acceptance criteria

State the outcome the product owner wants and the requirements the change must satisfy. Identify what is in scope, what is excluded and what constraints apply. Express acceptance criteria as observable results: a reviewer should be able to identify evidence for each one.

Keep the status of an idea clear:

- A **decision** records what has been agreed and guides implementation.
- A **proposal** is a candidate for approval, not an instruction to implement.
- An **open question** identifies a missing answer; flag it if it blocks progress.
- A **deferred idea** preserves an improvement for later consideration. A backlog entry is not a commitment.

Record derived ideas and out-of-scope findings rather than implementing them. Bring material scope changes to the product owner for approval before acting on them.

## 5. Implementation prompts

Write prompts in English. Make each one self-contained: include the context, approved decisions and constraints needed to start without access to earlier conversations. Use the [implementation prompt template](templates/implementation-prompt.md) to describe:

1. The objective, context and requirements.
2. The boundaries of the work, implementation constraints and observable acceptance criteria.
3. The testing to perform, documentation to update and review deliverables to prepare.
4. The conditions for ending implementation and handing the results to the reviewer.

The implementation assistant must report deviations, limitations, unresolved questions and new backlog items. After review, use a [focused remediation prompt](templates/review-remediation.md) that identifies the findings to address, preserves the original scope and requests evidence for re-review.

## 6. Review artifacts

The default handoff is a ZIP containing a complete, cleaned snapshot of the relevant project source, the Git diff, iteration specification, implementation summary, test results, relevant documentation and relevant analysis reports. The diff shows what changed; the snapshot lets the reviewer inspect the change in context. Record the baseline commit SHA and implementation state where available, including whether the snapshot includes uncommitted work.

Inspect the entire package, including the diff and reports. Exclude credentials, private keys, unnecessary personal information, production data, unnecessary IDE configuration, build artifacts and caches. For larger projects the format may be adapted. Each revision must still stand on its own as a complete review package; do not send only the fixes since the last review.

## 7. Independent review

An independent reviewer compares the implementation and evidence with the agreed scope and acceptance criteria. Inspect the diff in context. Assess functional requirements, architecture and code quality, automated tests, security, documentation, installation and distribution as relevant. Check what the test results actually demonstrate. If evidence is missing, identify the gap rather than assuming success or failure.

For each finding, identify the affected behavior or location, explain the impact and cite the evidence. Classify impact separately from confidence:

| Severity | Meaning |
| --- | --- |
| Critical | Blocking issue. |
| Major | Significant problem. |
| Minor | Minor issue with limited impact. |
| Suggestion | Improvement proposal. |

Use **Verified** when direct inspection or an executed check supports the finding, **Suspected** when there are indications but no confirmation, and **Not verified** when the reviewer could not check the point. Keep out-of-scope findings visible without making them part of remediation by default.

Conclude with a recommendation and the reasons for it:

- **Approved:** the evidence supports acceptance.
- **Approved with observations:** the evidence supports acceptance, with observations for the owner to consider.
- **Changes requested:** identify the corrections needed and review the revised package against them.
- **Inconclusive:** identify what prevents a judgment and what evidence is missing.

The recommendation is the reviewer's; final approval belongs to the product owner.

## 8. Testing strategy

Choose tests for the behavior and risks they cover. Automated checks may include unit, integration, end-to-end, regression and security tests, as well as static analysis. Prioritize meaningful coverage over arbitrary coverage percentages.

For Standard and Extended iterations, relevant manual test scenarios are mandatory. Consider the happy path, negative and boundary cases, exploratory and usability testing, error handling, installation and supported platforms. For each selected scenario, specify concrete steps and the expected result. When executed, add the observed result so a reviewer can compare the two.

Distinguish executed checks (with their results), checks planned for later and checks left unexecuted (with the gap identified). A scenario description is not evidence that the test passed. Include the commands or setup details needed to reproduce relevant results.

## 9. Definition of Done

| State | Meaning |
| --- | --- |
| Implemented | The implementation assistant has made the changes and reported results and outstanding gaps. The work is ready for review. |
| Reviewed | Review has taken place and a conclusion is available. That conclusion may request changes or be inconclusive. |
| Completed | The product owner has accepted the iteration. For Standard and Extended work, independent review and product owner approval are required before completion. |
| Released | A version has been published through the project's release process. Completion alone does not publish a release. |

Critical and Major findings must normally be resolved before approval. Explicitly document any accepted deviation, including what the product owner accepted and why.

### Development Practices Feedback

At iteration close, consider what worked, what caused avoidable work and what other Smedje projects could learn. Check the [shared improvement backlog](planning/IMPROVEMENT_BACKLOG.md) for a related proposal. Add evidence to an existing entry or record a new proposal when a lesson applies across projects. Keep product fixes in their project. A brief note or an existing ID is enough for the iteration record. No separate report is needed when there is nothing to share.

## 10. Git and release practices

Use Git. Keep the branching strategy simple and proportionate to risk: work on the main line can suffice for a small change; a separate branch can isolate work that needs it. Topic branches, CI/CD and release automation are optional. No hosting platform or platform-specific workflow is required.

Use Conventional Commits: write an English summary in the form `type: description`, with a scope when useful (for example, `docs: clarify installation steps`). Use Semantic Versioning (`MAJOR.MINOR.PATCH`) to communicate compatibility: major for incompatible public API changes, minor for backward-compatible functionality and patch for backward-compatible fixes. The `0.y.z` series denotes initial development.

Use `CHANGELOG.md` to describe notable changes and distinguish pending changes from published versions. For a release, document the version, source revision and steps needed to reproduce the build and distribution, including relevant tools and checks. Keep credentials and private keys out of Git, logs and distributed artifacts; supply secrets through the project's secure credential mechanism when needed.

## 11. Documentation and decision history

Give each type of information one authoritative home and link to it from elsewhere. Choose documents for their practical value; this list is not a mandatory file structure for every project.

| Document | What belongs there |
| --- | --- |
| `README.md` | Project introduction and entry points for using the project and finding its documentation. |
| `AGENTS.md` | Operational instructions for implementation assistants working in the repository. |
| `STATUS.md` | A resumable handoff: current state, blockers and next action. |
| `BACKLOG.md` | Deferred ideas, improvements and out-of-scope findings for later prioritization. |
| `CHANGELOG.md` | Notable changes by version and changes awaiting release. |
| Iteration documentation | Agreed scope and criteria, implementation results, review conclusion and acceptance decision for a particular change. |
| Architecture decision record (ADR) | Context, decision, rationale and consequences of a significant architectural choice. Reserve ADRs for choices worth preserving beyond an iteration. |

### Language policy

| Area | Default language |
| --- | --- |
| Source code | English |
| Code comments | English |
| Commit messages | English |
| Automated tests | English |
| Technical documentation | English |
| AI implementation prompts | English |
| README and AGENTS | English |
| User guides | Danish |
| User interface | Danish |
| CLI help text | Danish |
| User-facing error messages | Danish |
| Developer logs | English |

CLI commands, arguments and configuration keys remain in English. Keep user-facing text separate from application logic where practical so products can support future internationalization without unnecessary complexity.

## 12. Maintenance and evolution

Maintain shared practices in `smedje-online/development-practices`. Use practical experience to propose improvements: describe the problem encountered and the effect of the proposed change. Once a change is agreed, keep the guide, affected supporting material and change history consistent.

### Versioning the shared standards

Use the [improvement backlog](planning/IMPROVEMENT_BACKLOG.md) to track observations, evaluation and decisions. A backlog entry alone creates no requirement. Apply the approval and version rules below when incorporating a proposal into this guide.

The standards follow Semantic Versioning. The initial documentation version is `0.1.0`, in the pre-1.0.0 development phase. Version `1.0.0` marks the first stable release of the standards.

| Change category | Version level | Handling |
| --- | --- | --- |
| Editorial: wording or corrections that preserve the meaning of existing practices | Patch | May be corrected directly. |
| Minor: limited changes to existing practices or additions to the standards | Minor | Requires discussion and explicit product owner approval. |
| Major: changes to fundamental principles or compatibility expectations | Major | Requires discussion, impact analysis and explicit product owner approval. |

Implementation assistants must not change approved practices independently. An edit that changes what a practice means is substantive and must not be treated as editorial.

Changes accumulate in the Unreleased section of `CHANGELOG.md`. A version is released only when the product owner explicitly approves and publishes it.

## 13. Adoption in existing projects

Adopt the standards progressively. Start with the next piece of work, select a suitable process level and use the parts of the documentation that make the work easier to implement, review or resume. Do not refactor working software or rewrite documentation solely for formal compliance. Assignment-Inator is the suggested initial pilot; that suggestion does not schedule an iteration or commit the product to a release.
