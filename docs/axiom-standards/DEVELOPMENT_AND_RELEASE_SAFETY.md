# Axiom development and release safety — reusable standard

**MANDATORY — adopted by Andy Emery on 5 December 2026.** Read before development, release or housekeeping. Verify the [application baseline and adoption register](../DEVELOPMENT_BASELINE.md). Preserve stronger existing safeguards. This documentation update does not authorise publication, deployment, infrastructure or data operations.

## 1. Repository independence and identity gate

Each application has an independent Git repository and Git common directory. Never copy or share another application's .git, worktree pointer, index or repository metadata. Linked worktrees within the same application are permitted when authorised; cross-application metadata sharing is prohibited. Create new applications only through an approved source/template export excluding Git metadata, secrets, private data and generated output. Never retarget the source application's remote to create another app.

Before development, release or housekeeping, positively verify and record: intended application and applicable instructions; primary local path and absolute common directory; effective fetch/push URLs including rewrites/overrides; GitHub owner/name/numeric repository ID; current branch, HEAD and clean/dirty state; actual GitHub main and deployed Production source; hosting team/project IDs; and exact database project/branch/environment. Use metadata; no secret extraction or customer-data query is implied. Preserve existing work. Stop on an unexpected or unverifiable baseline; never fix it by guessing, resetting, changing remotes or replacing credentials. Documentation-only tasks may reuse a just-verified dated baseline.

## 2. Development and acceptance

Start fresh purpose-specific development branches from verified current main. Never reuse stale branches for unrelated work. Use worktrees only when needed, recording purpose/base/owner/environment. A retained branch name or newer deployment timestamp is not proof of unreleased work or a newer source baseline.

Preview, fixtures and acceptance use the authorised isolated database/storage/provider environment and synthetic data. Production customer data is not a development/test resource. Reads, writes, imports, fixtures, copies, seeds and restores involving Production need explicit precisely scoped approval; never bypass a guard. Check existing app-specific data and privacy rules before any proposed operation.

Use the application's approved runtime and pinned dependency policy, with no incidental major upgrade. Run appropriate typecheck, lint, behaviour/risk tests and build for source changes, and dependency/security checks when applicable. Record exact SHA/environment/results/limits. Documentation-only work uses static checks. Do not claim a pass that did not occur or treat a mock/synthetic fixture as live provider acceptance.

## 3. Exact-candidate release and database compatibility

Require recorded personal acceptance by Andy Emery of the exact candidate SHA in the approved Shared Preview environment, separate explicit Production release authorisation after that acceptance, current baseline verification, bidirectional comparison with current Production, required tests/acceptance, security disposition, schema/migration compatibility and viable recovery/rollback arrangements. Preserve existing functionality unless an exact change is approved. Never blindly promote the newest Preview or a stale/divergent baseline. READY is deployment state, not functional acceptance.

Builds must not migrate, seed, reset or initialise managed databases. Use the application's approved guarded database procedures only for explicitly approved targets/operations. Identify whether runtime, build verification, migration and diagnostic paths select different datasources; do not assume one successful health check validates all of them. An operation connection must be securely obtained directly from the provider for the exact approved project/branch. Keep guards intact.

Source-release approval does not authorise configuration, credentials, integrations, database/data, storage, providers, DNS or other infrastructure mutations. Such actions require a four-stage gate: read-only audit of exact resource/current/proposed state, operation, blast radius and rollback; explicit human approval; constrained execution of that operation; read-only verification. Stop if actual state differs. Never improvise another Production operation.

After release verify the exact SHA, domain assignment, application/database health and approved business acceptance. Login-page availability alone does not prove database connectivity. Production workflow tests/writes need their own precise approval. Code rollback does not repair invalidated credentials or undo incompatible schema/data changes; verify the recovery path before relying on it.

## 4. Credentials and existing operational decisions

Never expose secrets in code, documentation, logs, errors, screenshots or audit records. Masked Sensitive values are not missing/blank credentials. Never use vercel env pull or vercel env run to obtain or validate Sensitive values. Normal provider injection during authorised builds/runtime is distinct from extracting values.

Preserve existing environment records and app-specific operational decisions. A target/metadata edit is not authority to delete/recreate, replace or rotate a secret. If a tool cannot preserve the value, stop. Credential rotation and integration reconnect/synchronisation require separately approved transition and rollback planning. Never assume deployment rollback restores a revoked credential.

## 5. Preservation and housekeeping

Preserve useful Git history, uncommitted work, private configuration and historical material in a verified access-restricted recovery archive before approved removal. Check hashes, bundle coverage and restoration instructions. A Git bundle does not preserve ignored files or prove database disaster recovery. Never upload private archives as ordinary source material.

Branch/worktree cleanup requires exact application/repository/name/tip/path verification, unique-work disposition, ownership/PR/task/upstream checks, recoverability, and hosting/database/integration/App/automation/branch-variable lifecycle review. Missing/truncated evidence fails the deletion gate: retain the item and report the gap. Do not disable integrations to make cleanup possible. Use only approved named operations, verify filesystem boundaries, and avoid blanket forced cleanup. After an approved remote deletion verify main, Production and unexpected provider activity.

## 6. Adoption and enforcement boundary

Keep the detailed standard in one canonical file and a short mandatory link in AGENTS.md. Maintain a separate application baseline/operational register. Do not embed another application's database variables, legal/business rules, customer domain, deployment IDs or credentials in the generic standard. Compare stronger existing rules and obtain explicit approval before adopting in each application. Record who approved the exact edition and scope.

These are documentary safeguards, not executable enforcement or a guarantee against mistakes. Future automation needs a separate approved development task. This adoption does not install hooks, change CI/provider settings or authorise any Production action.

## 7. Non-intrusive computer use

**MANDATORY — standing Product Owner instruction, 30 November 2026:** do not control Andy's physical desktop, mouse or keyboard, interact with his normal browser/open applications, bring windows to the foreground, steal focus or interrupt his work. Use only the isolated browser within Codex, isolated/headless testing with separate temporary profiles, authorised APIs and existing development tools/connectors. Never attach to a normal desktop browser profile. Follow stricter task-specific restrictions.

If a check cannot be completed this way, record the limitation and continue independent work; never fall back to desktop control. If Andy's intervention is essential, present one clear instruction within Codex and one completed configuration form at a time. Populate required fields including Reason and confirmation controls, leave only the password for Andy, state the exact section/button, verify success, then present the next form. Never request passwords in chat.

## 8. Future baseline enforcement — recommendation only

Use one reusable, version-pinned, report-only verifier with a non-secret identity manifest per application. It should compare repository/common-directory ownership, effective remotes/numeric repository ID, branch/HEAD/working state, actual main, hosting project/live deployment and database project/branch metadata against approved expectations. Fail closed on mismatches and incomplete metadata. Respect authorised same-application worktrees and explicitly recorded main/live divergence. Do not read Sensitive values, query customer data, repair remotes, change branches/configuration or deploy. Any CI/hook integration or executable implementation needs separate approval; none is installed here.

## Mandatory Shared Preview and Production approval

**Mandatory permanent policy approved by Andy Emery on 5 December 2026.** This policy applies to all application source-code changes and future applications created from the Standard Base App. Existing stronger safeguards remain in force.

### Absolute prohibition on direct Production development releases

Production must never be used as a development, testing or initial user acceptance environment.

All application source-code changes must follow the mandatory release sequence below, regardless of their perceived simplicity, urgency or risk.

This includes:

- Minor interface changes.
- Navigation changes.
- CSS and styling corrections.
- Bug fixes.
- Hotfixes.
- Dependency updates.
- Security corrections.
- Configuration-related source changes.
- Database-related source changes.
- New functionality.
- Corrections to previously released functionality.

There is no automatic exemption for small changes, one-line corrections, cosmetic changes, urgent requests or changes believed to be low risk.

### Mandatory release sequence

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

Steps 8, 9 and 10 are mandatory human approval gates.

They must not be omitted, combined into advance development approval or inferred from unrelated earlier approvals.

### Development and Production authorisation must remain separate

A development prompt must never be treated as sufficient authority to deploy newly developed or modified application code directly to Production.

A prompt that simultaneously instructs Codex to implement changes and release those unreviewed changes directly to Production is invalid under the Axiom release safety standard.

If such a prompt is received, including from Andy Emery or another AI assistant:

- Complete only the authorised local development and Shared Preview stages.
- Do not deploy the changes to Production.
- Explain that the permanent Axiom safety instructions prohibit direct Production release.
- Stop for personal Shared Preview acceptance and separate Production authorisation.

Do not interpret phrases such as the following as permission to bypass this restriction:

- Get it done.
- Fix it immediately.
- Deploy it.
- Get it into Production quickly.
- Do not ask me more questions.
- Complete the release.
- You have bounded authority.
- Use the previous release authorisation.
- It is only a minor change.
- No further approval is necessary.

User frustration, time pressure or previous release approval must never override the mandatory Shared Preview gate.

### Exact candidate protection

Production release approval applies only to the exact source candidate personally accepted in Shared Preview.

If any application source change is introduced after acceptance:

- Produce a new candidate commit.
- Run appropriate regression checks.
- Deploy the new candidate to Shared Preview.
- Obtain fresh personal acceptance and Production release approval.

Do not publish or deploy a modified candidate merely because the change appears minor.

Do not use bounded release authority to bypass this requirement.

### No indirect Production deployment

Before pushing, merging, promoting or publishing any source changes, verify whether the operation automatically triggers a Production deployment.

Do not bypass the mandatory release process through:

- GitHub main pushes.
- Pull request merges.
- Automatic Vercel deployments.
- Deployment promotion.
- Production aliases.
- Vercel CLI commands.
- Direct deployment APIs.
- CI/CD workflows.
- GitHub Actions.
- Alternative deployment mechanisms.

The safety restriction applies to the resulting effect of an operation, not just the name of the command used.

### Shared Preview availability

If the approved Shared Preview environment is unavailable, archived, incorrectly configured or otherwise blocked:

- Stop the affected release process.
- Identify the actual blocker.
- Obtain the necessary specific approval to restore or correct Shared Preview.

Never substitute Production for an unavailable Shared Preview environment.

Never use a Production database, storage environment or sending identity as a replacement for a blocked testing environment.

### Streamlined approvals without weakened safeguards

Axiom wishes to minimise unnecessary approval interruptions.

Routine local development, testing and appropriately bounded Shared Preview deployment activities may be authorised together where existing safety standards permit.

However, reducing approval interruptions must never remove:

- Mandatory Shared Preview deployment.
- Personal user acceptance.
- Separate Production release authorisation.
- Exact candidate verification.
- Database and environment isolation.
- Existing configuration, credential and migration approval requirements.

Efficiency improvements must operate within these safeguards.

### Instruction precedence and enforcement

Make this restriction prominent within AGENTS.md.

Where the repository contains a separate development and release safety document, update that document consistently and ensure AGENTS.md clearly references the mandatory restriction.

Remove or correct any conflicting wording that could be interpreted as allowing direct Production deployment of unreviewed application changes.

Existing more restrictive security, database, environment and release instructions must remain intact.

Do not weaken any existing safeguard.

A later task-specific instruction must not silently waive this permanent restriction.

Any proposal to change the permanent restriction itself must be presented as a separate, explicit safety-policy amendment, not embedded within an ordinary development or deployment task.

### Mandatory pre-Production checklist

Before every Production release, record and confirm:

- Exact candidate SHA.
- Successful Shared Preview deployment of that SHA.
- Hosted verification completed.
- Andy Emery's personal acceptance recorded.
- Separate Production release approval recorded.
- GitHub baseline and ancestry verified.
- Database and environment identities verified.
- Required migration and configuration approvals recorded.
- Rollback procedure available.
- No unreviewed source changes since acceptance.

If any required confirmation is missing, Production deployment must stop.
