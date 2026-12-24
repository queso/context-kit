# Auto-merge rules: context-kit

An automated merge check reads this file from the base branch of each pull request opened by an
agent. It runs in shadow mode: it reports "would merge" or "would hand it to a maintainer" and
merges nothing.

A merge to main publishes nothing and deploys nothing. It runs CI again on main. New projects start
from a clone of main, so a merge does reach everyone who clones the starter after it.

## What "would merge" requires

- `Validate`, `Postgres` and `OKtoMerge / Review` each concluded `success` on the PR head. All three
  run on every PR to main. `neutral` and `skipped` do not count as success.
- At most 200 changed lines and 8 files.
- Every file is in `allow_paths` and none is in `deny_paths`. `.github/**` and agent instruction
  files are always denied.
- No dependency change, no test deleted, skipped or loosened, no assertion line edited, no route
  handler or server action added or changed, and a `Refs #n` to an issue labelled `agent`.

Files outside `allow_paths` go to a maintainer. That includes the shadcn components, the
database and middleware tests, the test preload in `test/`, the root config files and `prd/`.

How the check reads a diff: a test file is one under `__tests__/`, `test/` or `tests/`, or one named
`*.test.*` or `*.spec.*`. An assertion line contains `expect`, `assert` or a matcher such as
`.toBe`. The route rule matches single added and removed lines in every file of the PR. Neither rule
sees a change inside a handler body or an expected value on a line of its own, so `route.ts` files
are denied by path.

```yaml
max_changed_lines: 200  # small enough to read in one sitting
max_changed_files: 8  # keeps a verdict to one focused change
required_checks:
  - "Validate"  # typecheck, Biome, design-system lint, bun test on SQLite, next build
  - "Postgres"  # migrations and bun test against Postgres
  - "OKtoMerge / Review"  # review check; passes only when it concludes success
allow_paths:
  - "app/**"  # pages, layout, metadata and their tests
  - "lib/**"  # shared helpers and their tests
  - "docs/**"  # docs
  - "README.md"  # readme
  - "CHANGELOG.md"  # changelog
deny_paths:
  - ".github/**"  # CI and Dependabot config; the check also denies these on its own
  - "app/**/route.ts"  # route handlers: the route rule below misses body-only edits
  - "app/api/**"  # API routes and their tests
  - "db/*.ts"  # connection, URL parsing and the migration runner
  - "db/{schema,migrations}/**"  # schema and SQL migrations
  - "drizzle.config.ts"  # migration generation
  - "instrumentation.ts"  # runs migrations at server start
  - "middleware.ts"  # CORS and rate limiting on every API request
  - "lib/{env,security-headers,rate-limiter}.ts"  # env validation, CSP and HSTS, rate limits
  - "lib/__tests__/{env,security-headers,rate-limiter}.test.ts"  # the tests that guard them
  - "next.config.ts"  # applies the security headers
  - "**/Dockerfile*"  # container build
  - "**/docker-compose*.yml"  # local stack
  - "**/.env*"  # environment files and secrets
  - "renovate.json"  # decides which dependency updates merge on their own
  - "**/CLAUDE*.md"  # agent instructions, and part of what the starter ships
  - "**/AGENTS*.md"  # nested agent instructions in app/, db/ and lib/
  - "**/.claude/**"  # agent settings at any depth
  - "ateam.config.json"  # commands that agents run
  - "AUTO_MERGE.md"  # a PR must not loosen the rules it is judged by
deny_kinds:
  - new_or_bumped_dependency  # any package.json or lockfile change
  - test_deleted_skipped_or_loosened  # deleted test, added skip/only, or fewer assertion lines
  - expected_value_edited  # a removed or edited assertion line in a test file
  # new or changed route handler or server action:
  - route_action_added_or_changed  # diff matches export ((async )?function|const) (GET|POST|PUT|PATCH|DELETE|OPTIONS|HEAD)\b|export (const )?\{[^}]*\b(GET|POST|PUT|PATCH|DELETE|OPTIONS|HEAD)\b|['"]use server['"]
  - missing_issue_reference  # PR body must say Refs #n to an issue labelled agent
```
