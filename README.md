# ISO-27001-CheatSheet

We are working at RandomCorp

# Foundations

- ISO 27001 is a management system standard - how you decide and prove, not what you bought
- Clauses 4-10 are the requirements; Annex A is the control set you justify against your list
- Every concept lands on RandomCorp, so you see the decision and not just the definition

- ISO 27001 provides REQUIREMENTS for an ISMS - not guidelines on how to implement one
- 'Shall' is obligatory and auditable; 'should' is guidance. 27001 shalls, 27002 shoulds
- You certify against 27001 only - ISO 27002 certification does not exist


## Basic terms:

- **CIA**: The three bigger terms/pillar of cyber security
  - **Confidentiality**:
  - **Integrity**:
  - **Availability**:
- **Threats**, inside or out (manage exposure);
  - **vulnerabilities** are yours (fix them;
  - **risk** is where they meet
- An **incident** is **events** with a significant probability of compromising operations - not every event qualifies.
 
## Clauses 4-10 and Annex A
- Unnumbered introduction, then clauses 1-3 (scope, vocabulary), then clauses 4-10, then Annex A
- Clauses 4-10 are auditable and cannot be excluded - scope and control applicability are what your decided
- Annex A: 93 controls in 4 themes - Organizational 37, People 8, Physical 14, Technological 34


## PDCA
- Plan = clauses 4-7, Do = clause 8, Check = clause 9, Act = clause 10
- Check is the phase organizations skip because it produces bad news - finding your own NCs is success
- RandomCorp took 12 months, and the month-one scope decision shaped everything after it

# Context of the organization
- Internal issues are inside your boundary and changeable; external issues act on you and you respond
- SWOT and PESTLE are convention, not requirements - the clause cares that you determined the issues
- Documenting context is not required; determining monitoring and reviewing it is

Interested parties and their requirements
- An interested party can affect the ISMS or be affected by it - no commercial relationship needed
- The clause wants their requirements and which you'll address; satisfying everyone is not the goal
- Where a contract is stricter than the law, the contact is the number you must hit

# Scope statement line by line
- A good scope statement is short, specific and boring - named services, not 'our information systems'
- Every exclusion carries a justification, and every justification is a claim an auditor can verify
- Scope must stay consistent with the risk assessment, SoA, asset inventory and policy

# Leadership
- Clause 5.1 places duties on top management personally - several cannot be delegated to a security function
- Objectives must be compatible with strategic direction; ISMS requirements integrated into a real process
- The auditor's test: ask the CEO a question and see whether they answer or look at the CISO

## The information security policy 5.2
- The policy is not a staff rulebook it's a short, high-level statement of intent that top management own
- Two commitments must be explicit: satisfy applicable requirements, and continually improve the ISMS
- Documented, communicated internally, available to interested parties as appropriate - not the same as published.
 
## Roles, responsibilities and authorities
- Two responsibilities are named explicitly: ensuring conformance, and reporting performance to top management
- Clause 5.3 requires no document information - a RACI is convention, not obligation
- Controls belong with whoever runs the thing being controlled - that's integration in practice

# Planning and Risk
- Define criteria first - setting acceptance criteria after seeing results is how everything comes out acceptable
- The 2022 standards does not mandate an asset-based method; it demands consistent, valid, comparable results
- A risk owner need accountability and authority - if they can't approve the fix, they're not the owner

## Risk assessment
- A register with no spread of scores carries no information - the distribution is read first
- Acceptance threshold need real consequences attached, or they're just numbers in a spreadsheet
- Contractual and regulatory requirements can force treatment below your threshold

## Risk treatment and the Statement of Applicability
- Four options: modify, avoid, share, retain - you can share financial consequence, never accountability.
- Two approvals required: the treatment plan, and separately the residual risk. Both by risk owned
- Annex A is a completeness check against controls you already determined - and you may add controls it lacks

## Objectives and planning of changes (6.2, 6.3)
 - Objectives must be measurable, monitored, communicated and updated - prefer outcomes over activities
 - Pair an easy objective with a hard one, so completion is never mistaken for effectiveness
 - Clause 6.3 is new in 2022: when the ISMS needs to change, change it in a planner manner

# Support - Clause 7

## Resources, competence and awareness
- Determining resources and not providing them is a nonconformity, not a plan
- Competence must be demonstrable and retained as evidence - training is one option among several
- Competence applies to those whose work affects security performance; awareness applies to everyone

## Communication
- Five questions: what, when, with whom, who communicates, and how
- 'When' is a clock, not a sentiment - 1 hours, 24 hours, 72 hours, each tied to a trigger
- Name one external voice, and make it someone other than the person fixing the incident

## Documented information
- Documented information covers documents and records - you update a document; an altered record isn't evidence
- Required extent varies with size, complexity and competence - the standard says so explicitly
- Control means availability, protection, version control, retention and disposition - external documents included

# Clauses 8-10: Operation, Evaluation and Improvement
## Operational planning and control
- Clause 8 is short because the thinking happened in clause 6 - this is do it, and keep evidence
- 'Confidence the process were carried out as planned' means evidence; an unrecorded process is hard to demonstrate
- You can outsource the activity but never the requirement - externally provided process stay yours

## Monitoring, measurement, analysis and evaluation (9.1)
- Determine what to monitor, the methods, when, who, and when results are analyzed - five decisions named in the clause
- 'Nothing bad happened' might be a working ISMS or might be luck; measurement is how you tell them apart
- A good metric can get worse, measures an outcome, traces to a risk, and has an owner and a cadence

## Internal audit and management review (9.2, 9.3)
- You need an audit programme responsive to process importance and previous results, not a fixed annual sweep
- Auditors need not be external, but most not audit their own work
- The audit tests conformity to the standard and to your own requirements

## Nonconformity, corrective action and improvement
- Correction fixes the instance; corrective action removes the cause. Only the second stops recurrence
- The clause requires you to evaluate whether cause analysis is needed - 'no' is legitimate if justified
- Always ask whether similar nonconformities exist elsewhere - that turns one fix into a systematic improvement

# Annex A in Practice
## 24.024 - How Annex A actually works - themes, attributes and the SoA link
- Organizational 37 - People 8 - Physical 14 - Technological 34 - and only a third is technical
- Annex A is reached from 6.1.3 as a completeness check; you never start from the list
- Five attributes let you filter - control type splits into preventive, detective and corrective
- From here, every control is an answer of a problem. The full 93 are in the workbook.

## Organizational I - governance, assets and information
- These controls prevent drift - information nobody is responsible for. None of the fixes is technical
- Owners are individuals, not teams - an auditor will ask a named person what they own
- Classification without labeling exists only in a document; the two go together or not at all

## Organizational II - access, supplier and cloud
- The dangerous account is usually legitimate - a leaver's or a supplier's. Identity lifecycle closes it
- Access reviews need active confirmation; silence must not renew access, or the review is a threate
- Cloud control 5.23 includes exit - how you get date out, and how you know it was deleted
- Your check: which control puts security terms in a supplier contract, and which checks they're met?

## Organizational III - incidents, continuity and compliance
- 5.24 is the foundation - incident controls are written before the incident
- Contain and preserve together; resetting the password cost them the evidence
- 5.27 learning is a control, not a courtesy - it produced the MFA rollout
- You check: is a reported suspicious email an event or an incident, and which control decides?

## People controls - joiner, mover, leaver
- The theme is the employment lifecycle, not remote working - 6.7 is one control of eight
- Screening is proportionate to role, classification and risk; tearing beats one depth for everyone
- The mover is the forgotten case - a role change must trigger a review, or access accumulates

## Physical controls - the office and the cloud region
- Physical access goes underneath every logical control at once, rather than defeating them one by one
- Read the theme as layers: perimeter, entry, secure area, desk. Tailgating defeats entry - hence separate monitoring
- The cloud narrows where some controls apply; you named offices are in scope regardless of where servers live

## Technological I - Identity, endpoints, malware and backup
- MFA defeats a stolen credential; periodic password rotation is not current guidance and would not have helped
- Length over complexity, screen against breached lists, reset on suspicion rather than on a schedule
- Logging and monitoring are separate controls - logs nobody reads give forensics with no detection

## Technological II - Networks, development and change
- Availability is a third of the triad - a change that downs a clinical system is a security event
- Segmentation decides how far a mistake travels; good controls remove the option rather than relying on judgement
- 8.32 does not forbid urgent change - it requires managed change, with an emergency path that still gets reviewed

# Certification and Exam Preparation
## The certificate journey - Stage 1, Stage 2, surveillance
- Ready, stage 1, stage 2, decision, surveillance
- Major blocks; minor needs a plan
- Organizations certified; people qualified

## Which foundation exam? Formats differ by scheme
- Format, pace, pass mark, training rules
- No single official exam
- Vocabulary, structure, documents, order

## How to answer clause-based exam question
- Find the word that differ
- Documented, sequence, definition
- Distrust absolutes

## Recap, your next 30 days, and where to go deeper
- Clauses 4 to 10, in order
- Thirty days, four steps
- The resource pack and next courses
