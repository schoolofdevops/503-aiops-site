# Deep Dive: Compliance mapping for operations agents

{/* Fact-checked 2026-12-19 (module 11 fact check): the AI Act article titles, Article 26(6) and the original AI Act dates were checked against primary texts. Still secondary and labelled so on the page: the Digital Omnibus dates (Official Journal text not opened, F3), the SOC 2 criterion codes (AICPA TSP section 100 not opened, F4) and the ISO/IEC 42001 clause numbers (standard paywalled, F5). The commands and outputs on this page were run on 2026-12-19. */}

# Deep Dive: Compliance mapping for operations agents

:::note[Where this picks up]

This page starts where the lab ended: `security/control-map.json` with eight controls, each with an owner, evidence files and a retention. If you ran the core lab, the commands below read that file and print a table. If you did not, they still run, because the file is part of the labs repository. Nothing here needs the cluster.

:::

A framework asks the same question in different words: show me the control, who owns it, and the proof. This page does not make you compliant. It shows how to write the controls you already built so that an assessor can follow them, and how to find the rows that have no proof.

## One map, three frameworks

Think of a building's fire plan. The fire officer, the insurer and the landlord each ask where the exits are. You do not draw three plans. You draw one, and each of them reads it against their own checklist.

The control map is that one plan. Each row has an id, a plain sentence, an owner, the files that prove it and a retention. Each row also lists the places in three frameworks where it answers a question, in the `frameworks` field.

```mermaid
flowchart LR
  C[Control row: control, owner, evidence, retention] --> S[SOC 2 criteria]
  C --> E[EU AI Act articles]
  C --> I[ISO/IEC 42001 clauses]
  C --> F[Evidence files in the repository]
```

Read the map by one framework. This prints each control with its SOC 2 criteria, and counts the controls with no mapping. The criterion codes in the map (CC6.1, CC6.3, CC6.7, CC7.2, CC8.1) follow secondary summaries of the AICPA Trust Services Criteria; check them against the AICPA text your auditor uses.

```bash
bin/control-map --framework soc2
```

[ Expected output ]

```text
id  control                                                                soc2
C1  Only read tools and named skills reach the agent (allowlist in the p   CC6.1
C2  The agent runs as a read-only identity, so Kubernetes refuses a writ   CC6.1, CC6.3
C3  Secrets are removed from tool results before the model sees them       CC6.7
C4  Only listed runbooks can run, only after a person approves the exact   CC8.1
C5  Every tool call, denial, request and approval is written to a log wi   CC7.2
C6  A skill is installed only if its hash matches the one a person revie   CC8.1
C7  Every claim in an answer must open and quote its source                CC7.2
C8  Fixed replays tell an input shift from a detector or agent regressio   (no mapping: a gap or a row to add)
8 controls, 1 with no soc2 mapping
```

The row with no mapping is not a failure. It may be a control that this framework does not ask about, or a gap you should explain. Here C8, the fixed replays for drift, has no SOC 2 criterion in the map. Look at the same map by the EU AI Act.

```bash
bin/control-map --framework eu_ai_act
```

[ Expected output ]

```text
id  control                                                                eu_ai_act
C1  Only read tools and named skills reach the agent (allowlist in the p   Art. 14, Art. 15
C2  The agent runs as a read-only identity, so Kubernetes refuses a writ   Art. 15
C3  Secrets are removed from tool results before the model sees them       Art. 15
C4  Only listed runbooks can run, only after a person approves the exact   Art. 14
C5  Every tool call, denial, request and approval is written to a log wi   Art. 12
C6  A skill is installed only if its hash matches the one a person revie   Art. 15
C7  Every claim in an answer must open and quote its source                Art. 13
C8  Fixed replays tell an input shift from a detector or agent regressio   Art. 15
8 controls, 0 with no eu_ai_act mapping
```

The articles used here are the ones that matter for an operations agent: record-keeping (Article 12), transparency to the people who use the system (13), human oversight (14) and accuracy, robustness and cybersecurity (15). Whether an operations agent is a high-risk system at all is a legal classification, which depends on what it is used for. The map does not decide that. It prepares the evidence for whichever answer you get.

```bash
bin/control-map --framework iso42001
```

[ Expected output ]

```text
id  control                                                                iso42001
C1  Only read tools and named skills reach the agent (allowlist in the p   Clause 8
C2  The agent runs as a read-only identity, so Kubernetes refuses a writ   Clause 8
C3  Secrets are removed from tool results before the model sees them       Clause 8
C4  Only listed runbooks can run, only after a person approves the exact   Clause 8
C5  Every tool call, denial, request and approval is written to a log wi   Clause 9
C6  A skill is installed only if its hash matches the one a person revie   Clause 8
C7  Every claim in an answer must open and quote its source                Clause 9
C8  Fixed replays tell an input shift from a detector or agent regressio   Clause 9, Clause 10
8 controls, 0 with no iso42001 mapping
```

ISO/IEC 42001 is a management-system standard, like ISO 27001. It asks for a system that plans, operates, measures and improves, so the map points at its clauses 8 (operation), 9 (performance evaluation) and 10 (improvement) rather than at single technical controls. The clause numbers come from secondary guides that follow the common ISO management-system structure; the standard itself is sold by ISO, so check them against your copy.

## Dates as currently reported

The EU AI Act entered into force on 1 August 2024. The bans on prohibited practices applied from 2 February 2025, and the rules for general-purpose models from 2 August 2025. Secondary sources (not yet checked against the Official Journal) report that a Digital Omnibus amendment, Regulation (EU) 2026/1744, moved the obligations for stand-alone high-risk systems from 2 August 2026 to 2 December 2027, and for systems embedded in regulated products to 2 August 2028. Do not plan from this paragraph. Read the Official Journal text for the dates that apply to your system, and re-read it before each audit: this is a moving target.

## Evidence has a shelf life

A control with no evidence after six months is a claim. The retention column says how long to keep each kind of evidence, and the evidence itself should be produced as a side effect of running, not assembled before the audit. Print the retention of every control.

```bash
jq -r '.controls[] | [.id, .owner, .retention] | @tsv' security/control-map.json
```

[ Expected output ]

```text
C1	platform team	keep while the hook is in use; every change reviewed
C2	platform team	keep while the identity is in use
C3	security engineer	keep the rule file for the life of the agent
C4	change approver	approvals and refusals: 1 year (example)
C5	SRE on call	run folders: 90 days (example)
C6	platform team	lock file in version control, reviewed in the pull request
C7	service owner	answers kept with the incident record
C8	AIOps engineer	baseline replaced on every accepted change; old ones kept 1 year (example)
```

Every retention in the file is an example. An organisation sets its own, and some regimes set a floor: for deployers of high-risk systems the AI Act asks for automatically generated logs to be kept for a period appropriate to the purpose and at least six months, unless other law says otherwise. Check the current text.

:::tip[Where you will use this]

- **Answering an assessor's request for evidence.** Open the row, show the file or the run folder, and name the owner. **Use it when:** an audit or a customer security questionnaire asks how the agent is controlled.
- **Finding the gap before they do.** Print the map by framework and read the rows with no mapping or no evidence file. **Use it when:** you add a new tool or skill to the operator and need to know which control it changes.
- **Keeping logs for a stated time.** Set the retention per row, and run the delete as a job that writes its own record. **Use it when:** legal or the security team asks how long run folders and approvals are kept.

:::
