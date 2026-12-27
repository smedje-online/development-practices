# Independent review of the Smedje Development Practices v0.1.0 candidate

## Objective and authority

Assess whether [PR #2](https://github.com/smedje-online/development-practices/pull/2) is ready for Product Owner acceptance as the first pre-1.0 release. Use a fresh independent reviewer session. Disclose any involvement in producing the candidate or limitations on independence.

The Product Owner approved DP-05.1 on 27 December 2026. Include the accepted iteration 1A baseline, hosting migration and iteration feedback mechanism in 0.1.0 because the original baseline was never published. Publication still requires separate approval.

## Fixed inputs

- Repository: smedje-online/development-practices
- Baseline (main): `68850588e4bb997d3f83dec5dff989e15e476246`
- Candidate (release/v0.1.0): `3aadb24957f5fe313fd362f5c50e138099c1e59d`
- Governing documents at the baseline: AGENTS.md and DEVELOPMENT-GUIDE.md, particularly sections 6–12.

Fetch the required objects from the verified remote. Record the assignment commit separately. Inspect both fixed revisions using Git without disturbing local changes. The assignment branch contains later instructions and is outside the review diff. Report revision drift. If either object is unavailable or the PR now targets a different candidate, stop and identify the missing or changed input.

## Approved pilot boundaries

The Product Owner authorised DP-02 and DP-03 for this review. Use this committed assignment and direct Git access in place of the default ZIP handoff. No duplicate snapshots, historical reconstruction or packaging scripts are required. The existing guide otherwise governs. The proposed DP-02 through DP-04 standards changes remain outside the release. Do not assume access to prior chats.

## Scope and acceptance criteria

1. Independently enumerate the complete baseline-to-candidate diff. Expect only README.md, CHANGELOG.md and planning/IMPROVEMENT_BACKLOG.md. Investigate unexpected changes.
2. Check that the README and changelog consistently prepare 0.1.0, retain a separate Unreleased section for future changes and accurately describe the included work. Distinguish readiness from actual publication.
3. Verify that DP-IMP-000 records the resolution of FIND-01 consistently with DP-05.1 and preserves the earlier decision history. Check that other findings and proposals retain their status.
4. Check the guide, templates and affected references in context. Verify relevant relative links, whitespace and unchanged normative meaning. Assess any additional release risk independently. Distinguish existing unrelated issues from regressions.

## Deliverable and limits

Return a concise English report in the session with the exact revisions, checks and observed results, limitations, and a reasoned recommendation under section 7. For each finding include ID, location, impact, severity, evidence confidence and suggested disposition. Separate blockers from follow-up work. Report whether repository access sufficed and any avoidable manual steps for the pilot.

If useful, keep generated evidence only in the ignored review/DP-05/ directory. Do not edit tracked files, commit, push, post to GitHub, merge, tag or publish. Stop at handoff. The Product Owner decides acceptance and publication.
