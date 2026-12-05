# Pricebook-manager development instructions

## MANDATORY — Shared Preview acceptance before Production

Production must never be used as a development, testing or initial user acceptance environment. **All application source-code changes must pass Shared Preview and separate human approval gates**, including UI, navigation, CSS, bug fixes, hotfixes, dependencies, security, configuration/database-related source changes and corrections to released functionality. There is no exemption for small, one-line, cosmetic, urgent or apparently low-risk changes.

1. Verify the current repository, branch, origin/main, deployed Production SHA and approved Shared Preview baseline.
2. Perform development locally against the verified baseline.
3. Run all appropriate technical, security and regression checks.
4. Create the reviewed candidate commit.
5. Deploy the candidate to the approved Shared Preview environment.
6. Verify the actual hosted Shared Preview functionality.
7. Provide Andy Emery with the Shared Preview URL, exact candidate SHA, verification evidence and relevant user acceptance instructions.
8. STOP.
9. Obtain Andy Emery's explicit personal acceptance of that candidate in Shared Preview.
10. Obtain separate, explicit Production release authorisation for the accepted candidate.
11. Reverify the candidate, repository alignment and environment safety.
12. Release only the approved candidate to Production.
13. Complete Production verification and provide the release evidence.

**Steps 8, 9 and 10 are mandatory human approval gates.** They must not be omitted, combined into advance development approval or inferred from unrelated earlier approvals. A prompt to develop changes and immediately release them to Production is insufficient authority: complete only authorised local and Shared Preview work, explain this restriction, then STOP for Andy Emery's personal acceptance and separate Production authorisation. Frustration, urgency, previous approvals, "bounded authority" and "do not ask" instructions do not waive these gates.

Production approval covers only the exact SHA personally accepted in Shared Preview. Any later application source change requires a new candidate, appropriate checks, a new Shared Preview deployment, fresh personal acceptance and fresh Production approval. Before pushing, merging, publishing, promoting or assigning aliases, check the resulting automatic deployment effects, including GitHub main, Vercel, CLI/API and CI/CD paths. No indirect bypass is permitted.

If approved Shared Preview is unavailable, archived, misconfigured or blocked, STOP the affected release and obtain specific restoration/correction approval. Never substitute Production databases, storage or sending identities. Database, configuration, credential, migration, tenant isolation and all stronger existing approval gates remain separate and mandatory.

A later ordinary task must not silently waive this policy. Changing the policy requires a separate explicit safety-policy amendment, not an instruction embedded in a development/deployment task. Read the [full mandatory policy and pre-Production checklist](docs/axiom-standards/DEVELOPMENT_AND_RELEASE_SAFETY.md#mandatory-shared-preview-and-production-approval). If any required checklist confirmation is missing, STOP Production deployment.
