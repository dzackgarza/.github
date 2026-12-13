# Default issue forms and completion validation

GitHub inherits the forms from this public account repository wherever a repository does not provide local issue templates. Use the appropriate native form: bug, feature, refactoring, proof, computational mathematics, formalization, literature, documentation, audit, or grouping. API/CLI submissions use the same headings: Objective, Context and evidence, Scope and constraints, Acceptance criteria. Keep prerequisite relationships native.

## Completion check

Use an actual Markdown tasklist in one `## Acceptance criteria` section. Do not remove or weaken the original acceptance obligations. Add issue-specific requirements when filing. When a requirement is met, check it and append a link to the actual published evidence on that same item. Example:

```markdown
## Acceptance criteria
- [x] The specified result is proved. [Proof](https://github.com/OWNER/REPO/blob/FULL_COMMIT_SHA/path/to/proof.md#theorem)
- [x] The certificate reproduces the result. [Certificate](https://github.com/OWNER/REPO/blob/FULL_COMMIT_SHA/path/to/check.py) [Run](https://github.com/OWNER/REPO/actions/runs/123)
```

Accepted evidence is an immutable full-SHA GitHub blob permalink (the cited commit must change that file, the file must be nonempty and still present on the default branch), a full-SHA delivery commit containing file changes, a merged PR into the current default branch, a successful Actions run on a published revision, or a completed native sub-issue. GitHub verifies reachability from the current default branch. Every task needs valid evidence; a successful run alone is not durable delivery. On mathematical research work units in research, evidence must include an actual change to writing/ (or a Lean proof in lean-categories); a computation-certificate work unit can also deliver its artifact under computations/reports/. Generic infrastructure commits do not discharge mathematical research. Native sub-issues must all be completed before closing a parent. Evidence is restricted to repositories owned by the same account and readable by the workflow's token. Link actual proofs, code, data and execution records; issue comments, branch-relative links, and self-reported status do not count. This checks publication and acceptance evidence, not mathematical validity or the semantic relevance of a cited artifact; substantive independent review still governs correctness.

The reusable workflow reopens invalid completed closures using the native Issues API. Not-planned/duplicate closures are not treated as completed. Newly filed issues must also fill the three common form sections. Existing issues preserve their original text and add the checkbox section and evidence before closing. Repository-specific forms may retain additional sections. The event workflow covers closures and edits to closed issues; a daily reconciliation covers the last seven days of post-activation closures (including changes made with a workflow token that do not trigger new runs). Manual dispatch with issue 0 audits all closures after activation, or with a specific number checks that issue including older closures. API access failures fail the run rather than attest completion. The GitHub token needs only contents/read, issues/write, pull-requests/read and actions/read. No repository checkout, LFS download, external credential or duplicate status store is needed.

Install `.github/workflows/issue-completion.yml` in each repository that should enforce closure; the `.github` default issue forms are inherited, but executable workflows are not. Choose an actual activation timestamp for a new rollout. Repositories with intentionally customized forms must retain their local requirements while using the common acceptance headings.
