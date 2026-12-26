---
name: sems-playbook
description: >-
  Build a free Strategy Execution Management System (SEMS) module on
  Semantius. Use for requests to build an SEMS, OKR, strategic planning or KPI
  tracking system, in any wording. Typical entities: Strategic Objective,
  Strategic Plan, Focus Area, Initiative, KPI, KPI Actual, KPI Target,
  Progress Update, Initiative Milestone, Department, Core Value, Key Result,
  OKR Cycle. Agent-first system of record: entities, relationships, roles,
  permissions, rules and business logic, from a data model driven by metadata.
---

# SEMS Playbook

Build a Strategy Execution Management System (SEMS) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Strategic plan and objectives. Entities: Strategic Objective, Strategic
  Plan, Focus Area.
- Strategic initiatives. Entities: Initiative.
- KPI tracking. Entities: KPI, KPI Actual, KPI Target, Strategic Objective.
  Enums: Unit of Measure.
- Progress updates. Entities: Progress Update, Initiative, Strategic
  Objective.

**Common:**

- Initiative milestones. Entities: Initiative Milestone, Initiative.
- Department plans. Entities: Department, Strategic Objective, Strategic
  Plan.
- Mission, vision and values. Entities: Core Value, Strategic Plan.
- OKRs. Entities: Key Result, OKR Cycle, Strategic Objective. Enums: Unit of
  Measure.

**Also available:**

- Strategy review meetings. Entities: Strategy Review.
- Initiative teams. Entities: Initiative Team Member, Initiative. Enums:
  Initiative Role.
- Balanced scorecards. Entities: Scorecard, Scorecard Measure, KPI, KPI
  Actual, KPI Target. Enums: Scorecard Perspective.
- Initiative budgets and costs. Entities: Initiative Budget Line, Initiative
  Cost, Initiative. Enums: Cost Category.
- Strategic risks. Entities: Strategic Risk, Strategic Objective. Enums:
  Risk Category.
- SWOT analysis. Entities: SWOT Item, Strategic Analysis, Strategic
  Objective. Enums: Finding Type.
- Tags. Entities: Tag.
- Corrective actions. Entities: Corrective Action, KPI, KPI Actual, KPI
  Target.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Key result check-ins. Entities: Key Result, Key Result Check-in, OKR
  Cycle, Strategic Objective.
- Shared responsibility for objectives. Entities: Objective Contributor,
  Strategic Objective.
- Shared objectives across departments. Entities: Department, Objective
  Contribution, Strategic Objective.
- Shared reporting periods. Entities: KPI, KPI Actual, KPI Target,
  Reporting Period.
- Strategy map. Entities: Objective Link, Strategic Objective.
- Goal alignment across teams. Entities: Objective Alignment, Strategic
  Objective.
- Initiative issues. Entities: Initiative, Initiative Issue.
- Initiatives supporting several objectives. Entities: Initiative,
  Initiative Contribution, Strategic Objective.
- Decision log. Entities: Strategic Decision.
- Initiative benefits. Entities: Initiative, Initiative Benefit.
- Initiative dependencies. Entities: Initiative, Initiative Dependency.
- Initiative proposals. Entities: Initiative, Initiative Proposal.
- KPI library. Entities: KPI, KPI Definition.
- KPI values by location, product or other breakdown. Entities: KPI, KPI
  Actual, KPI Breakdown.
- KPIs calculated from other KPIs. Entities: KPI, KPI Actual, KPI
  Component.
- Programs of initiatives. Entities: Initiative, Strategic Program.
- Review agendas. Entities: Review Agenda Item, Strategic Objective,
  Strategy Review.
- KPI benchmarks. Entities: KPI, KPI Actual, KPI Benchmark.
- Initiative scoring. Entities: Initiative, Initiative Score, Scoring
  Criterion.
- Business cases. Entities: Business Case, Initiative.
- Capacity planning for initiatives. Entities: Department, Initiative,
  Staff Allocation, Staff Capacity.
- External frameworks and standards. Entities: External Framework,
  Framework Alignment, Framework Requirement, Strategic Objective.
- Initiative stage gates. Entities: Gate Review, Initiative, Stage Gate.
- Lessons learned. Entities: Initiative, Lesson Learned.
- Plan approval. Entities: Plan Approval, Strategic Plan.
- Plan change requests. Entities: Plan Change Request, Strategic
  Objective, Strategic Plan.
- Risk mitigation actions. Entities: Risk Mitigation, Strategic Objective,
  Strategic Risk.
- Scenario planning. Entities: Strategic Plan, Strategy Scenario.
- Several strategy maps. Entities: Objective Link, Strategic Objective,
  Strategy Map.
- Stakeholder input. Entities: Stakeholder, Stakeholder Feedback.
- Stakeholders. Entities: Stakeholder.
- Strategic assumptions. Entities: Strategic Assumption.
- Benefit tracking over time. Entities: Benefit Actual, Initiative,
  Initiative Benefit.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Project management (Department)
- Financial planning and accounting (Department)
- Enterprise risk management (Department)
- Employee performance management (Department)
- Business intelligence
- Board management

Similar products: AchieveIt, Cascade, ClearPoint Strategy, Spider Impact,
Perdoo, Profit.co, WorkBoard.

**Notes (modeling facts the build applies):**

- KPI records the last change of its calculation method, with date and
  reason (SEC guidance on published KPIs).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `sems` ("Strategy Execution Management System") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Key result check-ins, Shared responsibility for objectives, Shared
   objectives across departments, Shared reporting periods, Strategy map and
   28 more. Just ask if you want to see the full list." This is information,
   not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Initiative milestones, Department
   plans, Mission, vision and values, OKRs), and apply any feature choices
   already named in the request. Also available features (Strategy review
   meetings, Initiative teams, Balanced scorecards, Initiative budgets and
   costs, Strategic risks, SWOT analysis, Tags, Corrective actions) are
   included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Strategy Execution Management System" with slug `sems`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
