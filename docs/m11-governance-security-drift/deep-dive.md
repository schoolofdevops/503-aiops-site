# Deep Dive: Compliance mapping for operations agents

{/* DRAFT: authored offline on 2026-12-18. The framework references and dates below are from the author's reading and from secondary sources: they need a fact-check against the primary texts before publication. */}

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

Read the map by one framework. This prints each control with its SOC 2 criteria, and counts the controls with no mapping.

```bash
bin/control-map --framework soc2
```

Expected output:

```text
<expected output — folded in during live lab validation>
```

The row with no mapping is not a failure. It may be a control that this framework does not ask about, or a gap you should explain. Here C8, the fixed replays for drift, has no SOC 2 criterion in the map. Look at the same map by the EU AI Act.

```bash
bin/control-map --framework eu_ai_act
```

Expected output:

```text
<expected output — folded in during live lab validation>
```

The articles used here are the ones that matter for an operations agent: record-keeping (Article 12), transparency to the people who use the system (13), human oversight (14) and accuracy, robustness and cybersecurity (15). Whether an operations agent is a high-risk system at all is a legal classification, which depends on what it is used for. The map does not decide that. It prepares the evidence for whichever answer you get.

```bash
bin/control-map --framework iso42001
```

Expected output:

```text
<expected output — folded in during live lab validation>
```

ISO/IEC 42001 is a management-system standard, like ISO 27001. It asks for a system that plans, operates, measures and improves, so the map points at its clauses 8 (operation), 9 (performance evaluation) and 10 (improvement) rather than at single technical controls.

## Dates as currently reported

The EU AI Act entered into force on 1 August 2024. The bans on prohibited practices applied from 2 February 2025, and the rules for general-purpose models from 2 August 2025. Secondary sources report that a Digital Omnibus amendment, Regulation (EU) 2026/1744, moved the obligations for stand-alone high-risk systems from 2 August 2026 to 2 December 2027, and for systems embedded in regulated products to 2 August 2028. Do not plan from this paragraph. Read the Official Journal text for the dates that apply to your system, and re-read it before each audit: this is a moving target.

## Evidence has a shelf life

A control with no evidence after six months is a claim. The retention column says how long to keep each kind of evidence, and the evidence itself should be produced as a side effect of running, not assembled before the audit. Print the retention of every control.

```bash
jq -r '.controls[] | [.id, .owner, .retention] | @tsv' security/control-map.json
```

Expected output:

```text
<expected output — folded in during live lab validation>
```

Every retention in the file is an example. An organisation sets its own, and some regimes set a floor: for deployers of high-risk systems the AI Act asks for automatically generated logs to be kept for a period appropriate to the purpose and at least six months, unless other law says otherwise. Check the current text.

:::tip[Where you will use this]

- **Answering an assessor's request for evidence.** Open the row, show the file or the run folder, and name the owner. **Use it when:** an audit or a customer security questionnaire asks how the agent is controlled.
- **Finding the gap before they do.** Print the map by framework and read the rows with no mapping or no evidence file. **Use it when:** you add a new tool or skill to the operator and need to know which control it changes.
- **Keeping logs for a stated time.** Set the retention per row, and run the delete as a job that writes its own record. **Use it when:** legal or the security team asks how long run folders and approvals are kept.

:::
