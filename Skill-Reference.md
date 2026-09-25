# Skill reference

Every skill, grouped by phase. Each page has the details.

| Skill | Trigger | Purpose | Page |
| --- | --- | --- | --- |
| `wtf.setup` | "set up wtf" | Pre-flight check and installer. Run once per repo. | [Getting started](Getting-Started) |
| `wtf.steer-vision` | "create the vision doc" | Product constitution: purpose, users, principles | [Steering docs](Steering-Docs) |
| `wtf.steer-tech` | "create the tech doc" | Stack, architecture, constraints, ADRs | [Steering docs](Steering-Docs) |
| `wtf.steer-design` | "create the design doc" | Design principles, tokens, component patterns | [Steering docs](Steering-Docs) |
| `wtf.steer-qa` | "create the QA doc" | Test strategy, coverage thresholds, Definition of Done | [Steering docs](Steering-Docs) |
| `wtf.spike` | "run a spike on X" | Time-boxed technical investigation before you commit to an approach | [Planning](Planning) |
| `wtf.write-epic` | "create an epic" | Define a strategic initiative | [Planning](Planning) |
| `wtf.write-feature` | "create a feature" | Describe one user-facing capability with its stories and Gherkin | [Planning](Planning) |
| `wtf.write-trace` | "create a trace" | Claim one story's scenarios as one implementation pass | [Planning](Planning) |
| `wtf.epic-to-features` | "break down this epic" | Propose and create all Features for an Epic | [Planning](Planning) |
| `wtf.feature-to-traces` | "plan all traces for feature #12" | Validate the Trace Plan and create all Traces for a Feature | [Planning](Planning) |
| `wtf.design-feature` | "design feature #12" | Map the full UX flow for a Feature and write the Design Handoff | [Planning](Planning) |
| `wtf.refine` | "re-aim feature #12" | Update an existing Epic, Feature, or Trace from new insights | [Planning](Planning) |
| `wtf.loop` | "go", "start building", "build it all" | Chain implement → verify → PR → re-aim for every Trace, Skeleton first | [Autonomous execution](Autonomous-Execution) |
| `wtf.design-trace` | "design trace #42" | Map the claimed scenarios to Figma frames and component specs | [Running Traces](Running-Traces) |
| `wtf.implement-trace` | "implement trace #42" | Draft the technical approach and drive TDD over the Scenario Claim | [Running Traces](Running-Traces) |
| `wtf.verify-trace` | "verify trace #42" | Run the claimed scenarios and record a pass or fail verdict | [Running Traces](Running-Traces) |
| `wtf.create-pr` | "create a PR" | Open a PR with a description derived from the Trace, Feature, and Epic | [Running Traces](Running-Traces) |
| `wtf.pr-review` | "review PR #42" | Review a PR's code against the linked Trace spec | [Running Traces](Running-Traces) |
| `wtf.report-bug` | "report a bug" | File a structured Bug issue linked to the originating Trace | [Bugs and hotfixes](Bugs-and-Hotfixes) |
| `wtf.hotfix` | "production is down", "emergency fix for #X" | Cut a hotfix branch from `main` and fix. Bypasses the planning hierarchy. | [Bugs and hotfixes](Bugs-and-Hotfixes) |
| `wtf.reflect` | "let's reflect" | Capture session learnings and route them into the steering docs | [Steering docs](Steering-Docs) |
| `wtf.changelog` | "write the changelog", "generate release notes" | Derive user-facing release notes from closed Traces and Features | [Release and closure](Release-and-Closure) |
| `wtf.retro` | "run a retro on this epic", "close out the epic" | Close an Epic with a planned-versus-shipped comparison and routed learnings | [Release and closure](Release-and-Closure) |
| `wtf.health` | "project health check", "what's blocked" | Cross-issue status scan with actionable findings | [Release and closure](Release-and-Closure) |
| `ste-writing` | "make this plain" | Rewrite prose into ASD-STE100 Simplified Technical English. WTF skills apply the same rules to issues and PR bodies. | — |
