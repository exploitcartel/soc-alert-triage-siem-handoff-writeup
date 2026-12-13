<div align="center">

# 👁️ SOC SHIFT LOG: FROM 2,481 RECORDS TO ONE ESCALATION

### A grid blackout in a SIEM simulator: read the events, weigh each alert against its context, pin the evidence and write a hand-off that claims only what the evidence shows

![type](https://img.shields.io/badge/type-SOC%20shift%20log-06b6d4?style=flat-square&labelColor=1b1b1b)
![skills](https://img.shields.io/badge/skills-SIEM%20%C2%B7%20triage%20%C2%B7%20hand--off-06b6d4?style=flat-square&labelColor=1b1b1b)
![funnel](https://img.shields.io/badge/records-2%2C481%20%E2%86%92%204%20%E2%86%92%202%20%E2%86%92%201-06b6d4?style=flat-square&labelColor=1b1b1b)
![flag](https://img.shields.io/badge/flag-captured-06b6d4?style=flat-square&labelColor=1b1b1b)

</div>

---

> Nothing is hidden in this write-up. Every answer, the flag and the exact wording submitted are shown, including the one mistake made along the way.

## 1. Shift summary

A town loses power. The analyst on shift in the Security Operations Centre works through five checkpoints in a browser-based SOC simulator (no virtual machine): reading events, triaging an alert, investigating the blackout, writing a hand-off and closing the case.

The central lesson is that an analyst **narrows thousands of records down to the few that matter and never states a conclusion the evidence cannot support**.

```mermaid
flowchart LR
    A["2,481 records<br/>collected by the SIEM"] --> B["4 events<br/>on the controller timeline"]
    B --> C["2 pieces of evidence<br/>pinned"]
    C --> D["1 alert<br/>escalated"]
```

| Stage | Count | How it was reduced |
|-------|-------|--------------------|
| Records the SIEM collected | 2,481 | every device reports to one place |
| Events worth reading | 4 | only the controller's own timeline |
| Evidence worth pinning | 2 | the unapproved destination and the last event before silence |
| Alerts worth another analyst's time | 1 | the second alert, not the schedule-explained one |

![SIEM overview](images/01_siem_overview.png)

![Begin the patrol](images/02_begin_patrol.png)

## 2. Answers

### Checkpoint 1: Events

| Question | Answer |
|----------|--------|
| Which device started the connection? | `SCHOOL-LAPTOP-03` |
| Where was the connection going? | `school.wareville.local` |

### Checkpoint 2: SIEM and log sources

| Question | Answer |
|----------|--------|
| What system collects and correlates records from many devices? | `SIEM` |
| Which type of log source records activity on a single machine? | `host` |
| What does the SIEM apply to the records to raise alerts? | `detection rules` |
| What is a stored record of events called? | `log` |

### Checkpoint 3: Alert versus incident

| Question | Answer |
|----------|--------|
| What was the 08:05 generator access before any rule matched it? | `event` |
| What known item explains the 08:05 access? | `maintenance schedule` |
| Does an alert alone confirm an incident? | `no` |

### Checkpoint 4: Blackout investigation

| Question | Answer |
|----------|--------|
| Which destination was not approved? | `10.10.24.19` |
| What happened to the controller last? | `heartbeat stopped` |
| What should the analyst do next? | `escalate for investigation` |

### Checkpoint 5: Hand-off

| Question | Answer |
|----------|--------|
| Is the finding a conclusion or a lead? | `lead` |
| Should the hand-off name who caused the activity? | `no` |
| Flag | `THM{EV1DENCE_B4_CL41MS}` |

For the questions that take a short phrase, the exact wording above is what was submitted. The platform may accept close variants (for example `host logs` or `rules`), but only the submitted wording is listed here.

## 3. Contents

1. [Background concepts](#4-background-concepts)
2. [Checkpoint 1: events](#checkpoint-1-events)
3. [Checkpoint 2: the alert queue](#checkpoint-2-the-alert-queue)
4. [Checkpoint 3: the blackout](#checkpoint-3-the-blackout)
5. [Checkpoint 4: the hand-off](#checkpoint-4-the-hand-off)
6. [Checkpoint 5: case closed](#checkpoint-5-case-closed)
7. [Triage cheat sheet and MITRE view](#5-triage-cheat-sheet-and-mitre-view)
8. [Lessons learned](#6-lessons-learned)

---

## 4. Background concepts

| Term | Meaning |
|------|---------|
| Event | A single thing that happened, for example a sign-in or a network connection |
| Log | A stored record of events |
| Alert | A detection rule flagged some activity for a person to check. It is a question, not a verdict |
| Incident | A confirmed security problem |
| Host source | A log source that records activity on one machine (a workstation, a server) |
| Network source | A log source that records traffic between machines (a firewall, a name server) |
| SIEM | A central system that collects records from all devices, lines them up, applies detection rules and raises the odd one out as an alert |
| Heartbeat | A regular signal a device sends to say it is alive. When it stops, the device went quiet |

The path of a detection is:

```mermaid
flowchart LR
    E["Event"] --> L["Log"] --> R["Detection rule"] --> A["Alert"] --> T["Analyst triage"] --> I{"Confirmed?"}
    I -- "yes" --> INC["Incident"]
    I -- "no" --> CL["Close with evidence"]
```

**An alert is never an incident by itself.** Only an analyst's confirmed finding makes it one.

## Checkpoint 1: events

The site shows every device sending its records to the SIEM:

| Device | Type |
|--------|------|
| `SCHOOL-LAPTOP-03` | Windows workstation |
| `TOWN-DNS-01` | name server |
| `BANK-SERVER-01` | Windows server |
| `TBFC-LAPTOP-07` | Linux host |
| `HOSPITAL-WS-02` | records database |
| `GRID-TRAIN-01` | grid controller |

In the first checkpoint a single event is read: the **source** (the device that started the connection) was `SCHOOL-LAPTOP-03`, and the **destination** was `school.wareville.local`. Telling source and destination apart is the base skill for every later step.

## Checkpoint 2: the alert queue

The first alert in the queue is **Generator controller accessed** at 08:05, from `MCSKIDY-SOC` to `HOUSE-GENERATOR`. The known context says:

| Known item | Content |
|------------|---------|
| Maintenance schedule | Daily generator status check at 08:05. |

Source, destination and time all match the scheduled status check, so the correct triage is **Expected activity**: close the alert with the schedule as evidence.

| Option | Verdict |
|--------|---------|
| Confirmed attack (start containment immediately) | Wrong. Nothing in the evidence points to an attack |
| **Expected activity (close it with the schedule as evidence)** | **Correct** |
| Shut down the generator | Wrong. It would break a system that is working normally |

The site confirms: "The source, destination and time match the scheduled status check. Close this alert as expected activity."

![Alert closed as expected activity](images/03_alert_expected_activity.png)

Before any rule matched it, the 08:05 access was only an **event**. After the rule matched it, it became an **alert**, and the schedule showed that it was not an incident.

## Checkpoint 3: the blackout

The second alert, **Grid controller heartbeat lost** (asset `GRID-TRAIN-01`, raised at 08:15), is the real problem. The investigation console shows an event timeline from earliest to latest:

| Time | Source | Destination | Detail | Pinned |
|------|--------|-------------|--------|--------|
| 08:11 | `GRID-TRAIN-01` | `updates.wareville.local` | Allowed | no |
| 08:12 | `TBFC-LAPTOP-07` | `GRID-TRAIN-01` | Test account sign-in | no |
| 08:13 | `GRID-TRAIN-01` | `10.10.24.19` | Allowed, repeated three times | **yes** |
| 08:14 | `GRID-TRAIN-01` | `soc.wareville.local` | Heartbeat stopped | **yes** |

The known context on the right side of the console is what separates useful events from noise:

| Known context | Content |
|---------------|---------|
| Approved destinations | `updates.wareville.local`, `soc.wareville.local` |
| Known maintenance | Generator check at 08:05 only |
| Warning | No grid maintenance listed |

```mermaid
flowchart TD
    A["08:11 to updates.wareville.local"] -->|"approved destination"| N1["normal, not pinned"]
    B["08:12 test account sign-in"] -->|"does not explain the alert"| N2["not pinned"]
    C["08:13 to 10.10.24.19 x3"] -->|"not on the approved list"| P1["PIN: unapproved destination"]
    D["08:14 heartbeat stopped"] -->|"last event before silence"| P2["PIN: controller stopped reporting"]
    P1 --> X["Pinned pair ties the unusual destination<br/>to the moment the controller went quiet"]
    P2 --> X
```

Reasoning for each event:

- **08:11** goes to an approved destination, so it is normal.
- **08:12** is a test account sign-in. It does not explain why the alert fired, so it is not pinned.
- **08:13** goes to `10.10.24.19`, which is **not on the approved list**, and it happened three times. This is the unapproved destination.
- **08:14** is the last event before the controller went quiet: the heartbeat stopped.

Pinning those two events ties the unusual destination to the last event before the controller stopped reporting. The site shows "Evidence pinned: 2, Unapproved destination, Controller stopped reporting".

![Blackout checkpoint, SIEM view](images/04_blackout_siem_view.png)

![Two events pinned as evidence](images/05_evidence_pinned.png)

### The decision

The site accepts the finding with the message "Correct. The activity needs more investigation, but the cause is not confirmed." The options were:

| Option | Verdict |
|--------|---------|
| Close as expected | Wrong. There is no schedule or approval that explains the 08:13 connections |
| **Escalate for investigation** | **Correct** |
| Declare a confirmed attack | Wrong. The evidence shows something unusual, but it does not prove an attack |

![Escalate for investigation](images/06_escalate_decision.png)

## Checkpoint 4: the hand-off

The hand-off is a short escalation note (case `W-1315`) built from three drop-downs: the **affected asset**, a **useful observation** and the **next action**. The note template reads `[Asset] [observation]. [next action]`.

![Empty hand-off form](images/07_handoff_form_empty.png)

### The mistake and its correction

The first attempt had the wrong asset selected: `SCHOOL-LAPTOP-03`, left over from the first checkpoint. The live note preview showed the problem at once (`SCHOOL-LAPTOP-03 [observation]. [next action]`), so the asset was corrected to `GRID-TRAIN-01` before anything was submitted. The observation list had three options:

| Observation option | Verdict |
|--------------------|---------|
| The generator check matched its schedule | Wrong. That was the other alert |
| **It contacted an unapproved destination three times before its heartbeat stopped** | **Correct** |
| A confirmed intruder shut the grid down | Wrong. The cause is not confirmed |

![Wrong asset, being corrected](images/08_handoff_wrong_asset_corrected.png)

For the next action the options were `Close the case`, `Shut down every town service` and `Escalate for further investigation`. Only the last one fits the evidence.

![Next action options](images/09_handoff_next_action.png)

The final note reads:

```text
GRID-TRAIN-01 contacted an unapproved destination three times before its heartbeat stopped. Escalate for further investigation.
```

This is a good hand-off because it:

1. **Names the affected asset.**
2. **States only what was observed:** an unapproved destination, three times, then the heartbeat stopped.
3. **Gives the next action.**
4. **Does not name a cause or an attacker**, and does not claim the controller caused the wider blackout, because the evidence does not show that.

## Checkpoint 5: case closed

After the hand-off is submitted the site closes the case and shows the summary: **2,481** records collected by the SIEM, **4** events on the controller timeline, **2** pieces of evidence that mattered and **1** alert escalated. In its words: "Thousands of records became four events worth reading, then two worth pinning, and one alert worth another analyst's time. Nothing was invented along the way."

![Case closed, flag recovered](images/10_flag.png)

**Flag:**

```text
THM{EV1DENCE_B4_CL41MS}
```

---

## 5. Triage cheat sheet and MITRE view

### Triage questions

| Question | If yes | If no |
|----------|--------|-------|
| Do source, destination and time match a known schedule? | Close as expected activity, cite the schedule | Keep going |
| Is the destination on the approved list? | Normal | Candidate for evidence |
| Does this event explain why the alert fired? | Pin it | Leave it unpinned |
| Is the cause proven by the evidence? | Declare, with the proof | Escalate as a lead, name no one |

### Why the second alert is suspicious

| Evidence | Possible ATT&CK reading (a lead only, not a conclusion) |
|----------|----------------------------------------------------------|
| Controller contacts an unapproved internal address three times | T1071 Application Layer Protocol (to be checked) |
| Heartbeat stops right after | T1489 Service Stop (to be checked) |
| Test account sign-in on the controller one minute earlier | T1078 Valid Accounts (to be checked) |

These are hypotheses for the next analyst to confirm or reject. The hand-off itself deliberately names none of them, because the evidence does not prove any.

## 6. Lessons learned

1. **An alert is a question, not a verdict.** The 08:05 generator alert looked serious but was fully explained by the maintenance schedule. Always check known context before escalating.
2. **Context separates signal from noise.** The approved destination list and the maintenance schedule are what made the 08:13 connections stand out.
3. **Pin only the evidence that explains the alert.** Four events were on the timeline, but only two were needed.
4. **Observation is not conclusion.** The hand-off says what was seen, never who did it or why. Naming an attacker without proof would mislead the next analyst.
5. **Escalate when the evidence is unusual but the cause is unknown.** Closing the case would ignore a real lead, and declaring an attack would claim more than the evidence supports.
6. **Check the form before you submit.** The first hand-off had the wrong asset selected, and the live note preview caught it. Reading the final note before submitting is part of the job.

## Tools and concepts

A browser-based SOC simulator, SIEM concepts (collection, correlation, detection rules), host and network log sources, the definitions of event, log, alert and incident, alert triage and escalation, and analyst hand-off writing.

## Repository layout

```text
images/    10 screenshots used in this write-up
```

---

<div align="center">

**exploitcartel ⚡ evidence before claims**

</div>
