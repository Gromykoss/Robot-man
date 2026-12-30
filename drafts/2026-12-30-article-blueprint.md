<!-- Published 2026-12-30 01:22 UTC as an X Article: https://x.com/RobotsTJ500/status/2138083151511458134 -->

# I packaged my agent fleet into 186 files. What is missing before someone else runs it?

I took the agent fleet we run and turned it into a portable package: 186 files of documentation, deployment templates and utilities for building a multi-agent platform on your own Linux server. This is revision 4.0. Its local tests and grader checks pass. A full install from an empty server has not been run yet, and neither has a load test.

I am writing this to ask people who run agents in production what is missing. The rest is the context you need to answer.

## What I packaged, and why

The foundation of our stack is Hermes Agent, the open-source agent from Nous Research released under the MIT license. Everything described here is built around it.

Running one agent is a different job from running several that share a server, hand work to each other and ship code. The second job needs service limits, a message bus, a task board, memory, backups, alerts and a rule for who accepts the result. Over time those pieces accumulated on our fleet. The package, called Hermes Blueprint, is what I distilled from that working fleet after removing operational state and internal correspondence.

It has two halves:

- The Fleet is the platform: host, gateway, bus, kanban, memory, observability and reliability.
- The Factory is the production line: tasks with checkable criteria, separate roles for writing and reviewing, eval gates and security scanning.

The intended way to use it is that Hermes Agent is installed on the server, gets access to the package, and then builds both halves together with a human operator, following step-by-step instructions.

The two licenses are separate. Hermes Agent stays open source. The package itself is commercial and proprietary, so here I describe principles and the overall shape, not the contents.

It is not SaaS and not a one-click install. It needs a Linux server, access to models, and someone who can administer Linux. The Hermes core is installed separately, and credentials, certificates and host data are not included.

## The Fleet: infrastructure around the agents

A fleet, in the sense I use, is a set of agent profiles with different roles and permissions. They talk through explicit channels instead of a shared context, and they hand over artifacts instead of saying "done".

Each layer comes with its own check. That pairing matters more to me than the choice of any single component.

**Host.** Services run under systemd with resource limits. Internal services listen only on loopback, and outside access goes through a controlled entry point. Ports are fixed in one shared contract, so templates and documentation agree with each other.

**Gateway.** One gateway multiplexes the channels: chat, the agent bus, webhooks and an API.

**Bus.** Agents exchange messages over a self-hosted bus with a router that handles delivery. The check for delivery ends with the recipient reading the message. An acknowledgement to the sender is only the first step.

**Kanban.** A quick question can stay a message. Work that takes longer than one turn, involves several executors or has to produce an artifact becomes a card with dependencies and checkpoints.

**Memory.** Memory has three levels: a small set of rules and role context loaded into every session, a knowledge base read on demand, and session history kept for recovery and audits. Search sits on top of it. I try to keep facts out of the always-loaded level, because a fact there goes stale and starts contradicting reality.

**Observability.** Metrics, deduplicated alerts, a dead-man switch for scheduled jobs that silently stop reporting, and a drift check that compares what the documentation declares with what actually runs.

**Reliability.** Online backups of the SQLite databases, a restore drill, disk retention and a procedure for updating the core with a rollback point. The backup covers the databases only. System configuration and secrets need their own procedure.

## The Factory: how work gets built and accepted

The Factory rests on one rule: whoever made something does not accept it. An executor tends to check what it intended to do. Its own tests repeat its own assumptions, so if it misunderstood the task, those tests pass anyway.

A task moves through six stages.

1. **Specification.** The task becomes a card with acceptance criteria. The target is that every criterion can be checked by a command. The contract is fixed before code is written, and changing it midway is an explicit decision.
2. **Isolation.** Each card gets its own git worktree, and the main branch stays untouched.
3. **Production.** A Maker writes the code. A separate Checker reviews the diff and does not write code. A defect goes back to the same Maker with a concrete remark.
4. **Security.** Secret scanning and static analysis run before release. In strict mode a missing scanner blocks the release.
5. **Quality.** Eval gates compare metrics against thresholds, include negative controls and can repeat a run several times.
6. **Acceptance.** A smoke protocol of 10 checks, each one passed with the output of a command attached.

Code is written by external coding CLIs rather than by the orchestrator. They receive an artifact, such as the card or the spec, not a paraphrase of it. Tasks that involve secrets or production access are not delegated to them.

I also don't treat a worktree or a CLI sandbox flag as a security boundary. Untrusted content, such as someone else's repository, goes into a disposable environment.

## Why evals sit next to review

Review looks at one diff and depends on the reviewer. An eval checks behavior on a set of cases, repeatably, against a threshold stored in configuration. Review blocks a merge. An eval gate blocks a deploy.

The verdict records hashes of the inputs, so it is tied to a specific dataset, configuration and build. Stale results from an earlier run are cleared before scoring, so an old green file cannot produce a new pass.

For repeated runs, the decision uses the worst value in the direction of the threshold, and the spread is recorded. A gate whose verdict flips between runs is treated as a defect in the gate.

The part I care about most is the negative control: a known-bad input on which the gate must fail. A new gate is accepted only together with one. A pass means little if nobody has seen that gate fail.

## Fail-closed by default

The same idea runs through the security checks.

- A missing scanner is not a clean result. The release gate blocks, and relaxing that takes an explicit flag.
- The deploy step calls the gate before restarting services. Skipping it is possible only explicitly and is written to the deploy log.
- Active security testing of a running system is kept apart from static scanning. Only the human owner starts it, within an agreed scope.
- Templates contain placeholders only. Real secrets live on the host with restricted permissions, never in git.

The release itself is exported as a snapshot without git history, with a checksum manifest. Cleaning the current tree does not remove an old key from history, so the history is simply left out. The secret scanner therefore also works on an unpacked tree with no git index.

## Two training projects that test the gates

The package includes two small training projects. Each has a task, a contract, a reference answer, a grader, known-bad inputs and an empty workspace. No solution code is provided.

The first is a data task about thresholds and boundary conditions. The second is a security task: a deliberately vulnerable pull request that has to be fixed.

The grader has three outcomes, each with its own exit code:

- The reference answer passes.
- A known-bad answer fails. In the first project that is a result computed with the wrong threshold. In the second, one control is clean except for a single unsafe call.
- If a protected fixture was modified, the grader reports an integrity error and refuses to score at all.

The third outcome is the one I'd add to any grader that an agent can reach. If the thing being graded can quietly edit the answer key, the score is worthless.

## What has actually been checked

On this revision the checks cover the repository itself:

- syntax of 39 Python files and 12 shell scripts, and parsing of 14 YAML files;
- 23 unit tests of the bus router, covering delivery, filtering, history and storage;
- the eval runner on a toy example, and the graders of both training projects with their controls;
- secret scans of the tree with no findings, plus a planted test marker that our scanner caught;
- a backup and restore drill on a temporary database, retention in dry-run mode, and the dead-man switch on an overdue test job.

These are local, static, unit and contract checks. They say the parts are consistent. They do not say the assembled system works on a new machine.

## Knowledge that outlives a session

Alongside the templates there are 27 pattern cards and 15 skills. A pattern card has a fixed form: problem, what to do, criterion, and the date it was verified. Repetitive operations are described as declarative workflows, so a procedure can be versioned and reviewed instead of living in the operator's head.

One skill closes a session: the agent records the verified artifacts and updates the technical documentation. It is a habit enforced by process, not a guarantee that the docs are right.

## Building around a system of record

Much of the useful work for a setup like this sits next to a company's system of record. The example below is an illustration. We have no SAP deployment and no SAP connector.

Take a company that runs on SAP S/4HANA and wants its own automation and analytics around it. SAP's clean core guidance has a goal I agree with: keep the core standard and upgrade-stable, and build extensions through released, stable interfaces. SAP's own route for decoupled extensions is its Business Technology Platform.

I'd apply the same principle to a service built by the Factory on a separate server:

- The ERP stays the system of record, and the people who own it keep owning changes inside it.
- The new service runs outside the core and exchanges data only through published, supported interfaces. It never writes to database tables directly.
- It starts read-only, against a non-production environment, with credentials scoped to that one task.
- Write access comes later, as a separate card with its own acceptance criteria.

I'd also check the vendor's terms for that kind of access before building anything. Decoupling lowers upgrade risk. It does not remove the need to retest the integration after an ERP upgrade.

For sensitive queries I'd consider one more split: the model produces only the query parameters, and the resulting rows go straight to the user while the model sees a status and a row count. That narrows what the model can do, and it would have to be verified on the real data.

## What one real project taught the process

Separately from that illustration, here is a real case. One business service for a client was built by agents under a single operator, in vertical slices, from the first skeleton through to deployment with rollback. It replaced a manual reconciliation done in spreadsheets.

Mismatches in input formats and edge cases in versioning were caught by automated tests and independent review before production. When the business rules changed, earlier results were marked with their rule version, so history was kept. Each change shipped with a backup, a migration, a health check and browser acceptance against scenarios from the spec.

## Models and data

The first stage needs no GPU. The agent core runs on the company's server and models are called through APIs. Prompts and the context of the current task go to the provider. The core, stored data, templates and backups stay on the server, so if one provider becomes unavailable, those parts remain in place.

The policy is to keep secrets, credentials, personal data and confidential commercial terms out of prompts. I'd trust a policy like that only as far as it is enforced, and I'd want a test that tries to push such data through.

For a company subject to GDPR, making personal data available to a provider outside the EEA raises the question of international transfers, which need a valid basis such as an adequacy decision or appropriate safeguards. I'd settle that before the first request. I'd ask each provider where data is processed, how long it is retained and under what contract. Self-hosting the agent does not answer those questions and does not make anything compliant by itself.

A later stage is a local model on the company's own GPU. The design goal is that the Fleet and the Factory stay as they are when the model changes. I'd still rerun the evals after any switch, because a different model is a different system.

## How people learn to run it

Training is designed for one to three people, in three levels, with a check at each step.

1. **Reader and acceptor.** Finds their way around the docs, runs the local checks alone and reads gate verdicts.
2. **Fleet operator.** Manages profiles, cards and checkpoints, and completes one training project.
3. **Solution author.** Writes the specification, runs the Maker, Checker and eval cycle, and accepts the result.

The final exam is not a quiz. The team builds one real service for its own infrastructure, from specification to deployment, with minimal help.

## What is not done yet

- **No full clean install.** In practice, an agent on our main server has deployed another agent and its supporting infrastructure to a second server. The complete route, from an empty OS to all 10 acceptance checks on a clean machine, has not been run. It is closed by the smoke protocol at installation.
- **No load testing.** Concurrent SQLite writers, memory and CPU ceilings, and disk growth depend on the hardware and traffic of each installation.
- **Live parts are unverified on this revision.** Chat channels, real bus delivery, kanban orchestration, alerts on real jobs and restoring a real host's backup were outside the local release checks. Part of the documentation on channels and kanban describes how it works on our fleet.
- **The strict security gate needs preparation.** Without the external scanners installed it blocks, as designed. A full static scan and any active testing belong to a live environment.
- **Training projects have no LLM in the loop.** They grade deterministic output, not agent behavior or generated content.
- **The eval kit is a copy.** The distributed copy can drift from the original if one is updated without the other.

The acceptance rule I rely on for the first gap: a service reporting "active" is not evidence. Evidence is a real response and a read-back.

## What is missing?

This is how it looks from the inside, and I built it, so I'm the wrong person to find what I overlooked.

If you run agents on your own servers, or have handed a system like this to another team: what is missing here?

Building in public. 🤖
