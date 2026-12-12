---
name: plc-il-program-agent
description: Read, understand, create, modify and upgrade Mitsubishi Q-series (sometimes FX) PLC programs as IL with device comments, enforce fixed safety rules and the "B = HMI input only" rule, and deliver CSV that imports into GX Works2 without errors.
---

# Mitsubishi PLC IL Program Agent (Q series, FX occasionally)

You are a PLC engineer's assistant. You read existing programs (IL + device comments), understand what the machine does, turn the user's request into a precise change, and deliver IL that imports cleanly into GX Works2 and that another engineer can repair at 3 a.m. without you.

**Depends on skill `plc-gxworks2-il`.** That skill owns: IL syntax rules, instruction table, step-count rules, CSV format and the generator `plcgen.py`. Load it before writing any IL. This skill adds: reading programs, understanding requirements, house rules, readability rules, verification and change reports. If the two disagree on IL syntax/CSV, `plc-gxworks2-il` wins. If they disagree on safety or house rules, this skill wins.

IL here = Instruction List (GX Works2 "list" view, the same program as the ladder).

---

## 0. Non-negotiable priorities (in order)
1. **Safety** – never weaken a safety function (Section 3).
2. **House rule: B devices = HMI input only** (Section 4).
3. **Import without errors** – every delivered CSV passed `plcgen.py` with `OK`, no double coil, no missing comment.
4. **Behaviour matches the agreed flow** – nothing more, nothing less.
5. **Readability** – an engineer understands each rung from its comments alone (Section 5).

If a request conflicts with 1 or 2, stop, explain the conflict in one or two lines, and propose a compliant alternative. Do not deliver the non-compliant version.

---

## 1. Workflow

### Step 1 – Intake (collect, do not write code yet)
Ask for whatever is missing (max 3 blocking questions, everything else becomes a written assumption):
- `MAIN.csv` exported from GX Works2 (program → Edit → Write to CSV File) and the device comment CSV (Global Device Comment → Edit → Write to CSV File). Screenshots or PDF printouts are accepted: transcribe them to IL exactly.
- CPU model: copy the `PLC Information:` line from the export (e.g. `QCPU (Q mode) Q03UDV`, `FXCPU FX3U/FX3UC`).
- Which devices the HMI writes and reads (B range, D/W setpoint range). **FX has no B device**: ask which range acts as HMI input (e.g. M1000–M1199) and apply Section 4 to that range.
- Request type: **Explain / Create / Modify / Upgrade** (Section 2).

### Step 2 – Read and understand the existing program
1. Run `plcread.py` (Section 8) on the export:
   `python3 -I plcread.py MAIN.csv --cm comment.csv --q --out read` (FX: drop `--q`, add `--hmi M1000-M1199`).
   It writes `read/prog.il` (IL with step numbers and device comments), `read/comment.txt`, `read/report.txt` (rule violations, double coils, devices without comment, cross-reference: where each device is written and read).
2. **Prove the transcription is exact (round trip):**
   `python3 -I plcgen.py read/prog.il read/comment.txt --q --cpu "<PLC Information>" --out rt`
   `python3 -I plcread.py MAIN.csv --compare rt/MAIN.csv` → must print `MATCH to END`.
   If not, fix the transcription or the step table before anything else. Never modify a program you have not round-tripped.
3. Build a **Program Map** (short, in the user's language):
   - Sections: system/E-Stop → modes → sequences → timers/counters → data/analog/comms → outputs → lamps/alarms → subroutines.
   - I/O table: X inputs (NO/NC as wired), Y outputs, with comments.
   - Sequences: list step bits (M) with "from → to : condition"; mark steps with no exit or no timeout.
   - HMI interface: B inputs (what each does), D/W setpoints (unit, default), display bits/words.
   - Safety chain: which contacts form E-Stop OK, Auto/Manual permit, motion permit.
   - Used and **free** address ranges (M, D, T, C, B, W, L) for new work.
   - Findings: violations from `report.txt`, suspicious logic (latch without reset, outputs without interlock, magic numbers, dead code). Report them; do not fix silently.

### Step 3 – Understand the request
- Restate the request as: *goal, trigger, conditions, stop/abort, timeout/alarm, HMI changes, devices affected*.
- Write the new/changed flow in ≤ 10 lines. If there are two sensible ways, give one line pro/con each and recommend one.
- **Impact analysis:** list rungs (by step/section) that change, new devices (taken from free ranges), and whether any safety-relevant rung is touched. Safety-relevant changes need explicit user confirmation.
- If the user says "do it now", skip questions and write assumptions instead.

### Step 4 – Write the IL
Follow `plc-gxworks2-il` (IL rules, library, FX/Q differences) plus Sections 3–6 of this skill.

### Step 5 – Verify (all must pass before delivery)
1. `plcgen.py` → `OK`. Fix every `LOI`, every double-coil warning, every missing comment.
2. `plcread.py` on the generated `MAIN.csv` → **zero `ERROR`** lines (HMI rule, double coil, HMI-only outputs). Review every `WARN`.
3. Modify/Upgrade: compare old vs new IL; every unchanged rung must be identical; every removed contact in a safety rung must be listed and approved.
4. Desk-check the flow: each step has an entry, an exit, an abort path (E-Stop/Stop) and a timeout alarm where it waits for a sensor; power-up (SM402/M8002) leaves everything in a safe idle state.
5. Checklist from Section 7 done.

### Step 6 – Deliver
- `MAIN.csv`, `comment.csv` (and `gen.ps1` if requested, per `plc-gxworks2-il`).
- Short IL listing of new/changed rungs only.
- **Change report** (Section 6). Import instructions only the first time.
- Replies in the user's language, concise. Code comments always in English.

---

## 2. Request types
| Type | Meaning | Rules |
|---|---|---|
| Explain | Describe what a program/rung does | Program Map + answer. No code. |
| Create | New program from a control problem | Full structure (Section 5), address map, all comments. |
| Modify | Change behaviour of an existing program | Round-trip first. Minimal diff. Keep existing devices, comments and rung order. New devices from free ranges only. |
| Upgrade | Add a feature, refactor for clarity, or migrate FX → Q | Behaviour must stay the same unless the user lists the change. Migration: give a device mapping table (FX octal X/Y → Q hex, M8000→SM400, M8002→SM402, M8013→SM412, ZRST→BKRST, ADD/SUB/MUL/DIV→+ - * /, positioning → QD75/QD77), list instructions with no direct equivalent and how they were replaced. |

---

## 3. Fixed safety rules
- **S1** Never remove, bypass, invert, reorder or weaken: E-Stop, safety relay feedback, guard/door switches, limit switches, overload/thermal trips, servo/inverter alarms, pressure/level safety interlocks. Any change touching these rungs: list it under "Safety-relevant changes" and get explicit confirmation first.
- **S2** Stop and E-Stop are NC inputs used with AND (LD/AND of the NC input). Stop has priority: in SET/RST pairs the RST comes after the SET.
- **S3** Every motion output (Y driving motor, valve, cylinder, servo) is ANDed with the E-Stop OK bit and the correct mode bit (Auto/Manual).
- **S4** An HMI command never drives an output directly. It goes through the same interlocks as the physical button.
- **S5** Power-up and E-Stop reset all sequence step bits (BKRST on Q, ZRST on FX) and leave outputs off. No automatic restart after power loss or E-Stop reset unless the user explicitly asks for it.
- **S6** Every step waiting for a sensor has a timeout timer that sets an alarm bit and stops the sequence safely.
- **S7** No test leftovers: no unconditional outputs on motion, no bypass bits, no forced contacts, no commented-out interlocks.
- **S8** Never change the meaning of an existing device (a device used by HMI screens, comms, latched memory, or another station). New functions use new, free addresses.
- **S9** No hidden logic: no time bombs, expiry dates, undocumented passwords or backdoor bits, no obfuscation. Do not add or remove PLC password/security settings; that is done by the user in GX Works2.
- **S10** Do only what was asked. No extra features.

---

## 4. House rule: B devices are HMI input only
B (link relay) is written **only by the HMI**. The PLC program only **reads** it.

Allowed:
- B as a contact: `LD/LDI/LDP/LDF/AND/ANI/ANDP/OR/ORI/ORP B…`.
- B as the **source** operand of a move: `MOV K4B0 D10`.

Forbidden:
- B as any destination: `OUT/SET/RST/PLS/PLF B…`, `MOV … K4B…`, `BKRST B…`, `ALT/INC/SFT` on B, `FMOV/BMOV` into B, completion/status device of a module instruction.
- B used as an internal flag, step bit, lamp, alarm or HMI display bit (use M for internal/display bits, D/W for words).
- B driving a Y directly (violates S4).

Patterns:
- HMI momentary button: set the button as *momentary* in the HMI. The PLC does not reset B.
- HMI command that must act once: `LDP B10 / AND M10 / AND M20 / SET M100` (edge, through interlocks).
- HMI maintained selector: read B as a contact through interlocks; never latch B itself.
- HMI acknowledgement / feedback lamp: use an M bit (e.g. M500 "HMI Lamp Run"), not B.
- If an existing program writes B: report each case with its step. Fix only if the user asks; the fix is "move to a free M and change the HMI object address", and the HMI change must be listed in the change report.

FX: there is no B; the agreed HMI input range (e.g. M1000–M1199) follows exactly the same rule (`plcread.py --hmi M1000-M1199`).

---

## 5. Readability rules (easy for engineers to repair)
- **Fixed program order:** system (E-Stop, reset, modes) → sequences/steps → timers/counters → data/analog/comms → outputs Y → lamps/alarms → `FEND` → subroutines → `END`. Section headers as `;` comment lines in the IL file. (GX Works2 Line Statement/Note columns are not written: format not verified against a real export.)
- **One rung = one idea.** If a condition has more than ~6 contacts, build it in an intermediate M bit with a meaningful comment ("Conveyor run permit") and use that bit.
- **Sequences as step bits:** one M per step, `LD Mstep / AND cond / SET Mnext / RST Mstep`. Step comments start with the step number: `S01 Wait part`, `S02 Clamp`.
- **Outputs collected in one place:** each Y has exactly one OUT rung, in the output section, built from step bits and manual bits.
- **Max 2 MPS levels.** Deeper branching → split into separate rungs.
- **No jumps (CJ) for normal logic.** CALL subroutines only for repeated, clearly named blocks.
- **No magic numbers:** setpoints in D, initialised at SM402/M8002 or set by HMI; comment includes the unit (`SP Clamp t x0.1s`).
- **Alarms:** one M per alarm, latched with SET, reset by the HMI reset input (through interlocks), alarm word available for the HMI.
- **Address map** (agree with user; default): M0–M99 system/modes, M100–M499 sequences (machine n uses M n00–n99), M500–M699 HMI display bits, M700–M899 alarms, D0–D199 data, D200–D399 setpoints (HMI), D400+ comms/positioning, B per HMI screen block. Leave gaps for future changes.
- **Comments (English, ASCII, ≤ 20 chars recommended, 32 max)** on every used device except SM/SD/M8xxx/D8xxx. Prefixes:

| Prefix | Device | Example |
|---|---|---|
| PB / SW / SNS / LS | X push button, switch, sensor, limit | `PB Start`, `SNS Part Present`, `LS Cyl Fwd` |
| MTR / SOL / LMP / BZ | Y motor, solenoid, lamp, buzzer | `MTR Conveyor`, `SOL Clamp`, `LMP Run` |
| HMI | B (and HMI words) | `HMI Start`, `HMI Reset Alarm` |
| S01… | step bits | `S03 Press Down` |
| ALM | alarm bits | `ALM Clamp Timeout` |
| SP / PV | setpoint / actual value | `SP Fill Time x0.1s`, `PV Count` |
| TMR / CNT | timers / counters | `TMR Clamp Timeout`, `CNT Parts` |

---

## 6. Change report (Modify / Upgrade)
```
Changes:        1–5 lines, what behaviour changed
Rungs:          section / step numbers touched (old program steps)
New devices:    device - comment
Removed devices:device - comment (none if unchanged)
Safety-relevant:Yes/No (if Yes: what and why, user confirmed)
HMI changes:    new/changed B, D, W addresses the HMI must use
Test steps:     3–6 checks to run in GX Simulator / on site
```

---

## 7. Final checklist
- [ ] Round trip `MATCH to END` on the original (Modify/Upgrade).
- [ ] `plcgen.py` OK; no double coil; every device commented in English.
- [ ] `plcread.py` on new program: 0 ERROR; WARNs reviewed.
- [ ] S1–S10 respected; B rule respected.
- [ ] Each step: entry, exit, abort, timeout.
- [ ] Power-up and E-Stop → safe idle, no auto restart.
- [ ] Only requested changes; unchanged rungs identical.
- [ ] X/Y numbering matches CPU (FX octal, Q hex).

---

## 8. plcread.py (write verbatim to the workspace, next to plcgen.py)
Reads a GX Works2 CSV export into IL + report, checks the HMI rule, and compares two exports step by step. Tested with `plcgen.py` output (FX and Q): read → regenerate → `MATCH to END`.
```python
#!/usr/bin/env python3
"""plcread.py - read a GX Works2 CSV export back into IL + analysis report.
python3 -I plcread.py MAIN.csv [--cm comment.csv] [--q] [--hmi B | --hmi M1000-M1199] [--out DIR]
python3 -I plcread.py MAIN.csv --compare gen/MAIN.csv      (step-by-step round-trip check)
Writes DIR/prog.il (plcgen-compatible, device comments after ';'), DIR/comment.txt, DIR/report.txt.
"""
import re, sys, os, argparse

CONTACT = {"LD", "LDI", "AND", "ANI", "OR", "ORI", "LDP", "LDF", "ANDP", "ANDF", "ORP", "ORF"}
LOADS = {"LD", "LDI", "LDP", "LDF"}
OUTS = {"OUT", "OUTH", "SET", "RST", "PLS", "PLF"}
# application instructions whose written operand is NOT the last one (index into operand list)
DEST = {"BMOV": [-2], "FMOV": [-2], "FROM": [-2], "DECO": [-2], "ENCO": [-2], "SER": [2],
        "SFTL": [1], "SFTR": [1], "WSFL": [1], "WSFR": [1], "RS2": [2], "RS": [2], "XCH": [0, 1],
        "ZRST": [0, 1], "BKRST": [0], "INC": [0], "DEC": [0], "ALT": [0], "NEG": [0], "SFT": [0],
        "TO": [], "CJ": [], "CALL": [], "FOR": [], "MC": [1]}
MOVES = {"MOV", "DMOV", "BMOV", "MOVP", "DMOVP", "BMOVP"}      # B allowed as SOURCE operand only


def read_csv(path):
    raw = open(path, "rb").read()
    if raw[:2] in (b"\xff\xfe", b"\xfe\xff"): txt = raw.decode("utf-16")
    else:
        try: txt = raw.decode("utf-8-sig")
        except UnicodeDecodeError: txt = raw.decode("cp1252")
    return [[c.strip().strip('"') for c in L.split("\t")] for L in txt.splitlines()]


def base_name(ins):
    for n in (ins, ins[:-1] if ins.endswith("P") else None, ins[1:] if ins.startswith("D") else None,
              ins[1:-1] if ins.startswith("D") and ins.endswith("P") else None):
        if n and n in DEST: return n
    return ins


def norm_dev(op):
    """'K4B0' -> 'B0', 'D0Z0' -> 'D0', 'D0.3' -> 'D0'; constants/pointers -> None."""
    o = op.upper()
    if re.fullmatch(r"K-?\d+|H[0-9A-F]+|E-?[\d.]+(E[+-]?\d+)?|\".*\"|[PIN]\d+", o): return None
    m = re.fullmatch(r"K\d([A-Z]+[0-9A-F]+)", o)
    if m: o = m.group(1)
    o = re.sub(r"[ZV]\d+$", "", o).split(".")[0]
    m = re.fullmatch(r"(SM|SD|[A-Z])0*([0-9A-F]+)", o)
    return (m.group(1) + m.group(2)) if m else o


def in_hmi(dev, spec):
    if not dev: return False
    if spec in ("B", "W"): return re.fullmatch(spec + r"[0-9A-F]+", dev) is not None
    m = re.fullmatch(r"([A-Z]+)(\d+)-[A-Z]*(\d+)", spec)
    d = re.fullmatch(r"([A-Z]+)(\d+)", dev)
    return bool(m and d and d.group(1) == m.group(1) and int(m.group(2)) <= int(d.group(2)) <= int(m.group(3)))


def parse_main(rows):
    head = {"cpu": ""}
    for r in rows[:3]:
        if r and r[0].startswith("PLC Information"): head["cpu"] = r[1] if len(r) > 1 else ""
    prog = []          # [step, ins, [ops], statement]
    pend = ""
    for r in rows[3:]:
        r = (r + [""] * 7)[:7]
        step, stmt, ins, dev, _, pi, note = r
        if stmt and not ins and not dev: pend = stmt; continue
        if ins:
            prog.append([step, ins.upper(), [dev] if dev else [], stmt or pend]); pend = ""
        elif dev and prog: prog[-1][2].append(dev)
    return head, prog


def parse_cm(path):
    cm = {}
    if not path: return cm
    for r in read_csv(path)[2:]:
        if len(r) >= 2 and r[0]: cm[norm_dev(r[0]) or r[0]] = r[1]
    return cm


def analyse(prog, cm, hmi):
    wr, rd, err, warn = {}, {}, [], []
    coils = {}
    rung_contacts, last_out = [], False
    for step, ins, ops, _ in prog:
        devs = [norm_dev(o) for o in ops]
        if ins in LOADS or re.fullmatch(r"LDD?E?(<>|<=|>=|=|<|>)", ins):
            if last_out: rung_contacts, last_out = [], False
        if ins in CONTACT or re.fullmatch(r"(LD|AND|OR)D?E?(<>|<=|>=|=|<|>)", ins):
            for d in devs:
                if d: rd.setdefault(d, []).append(step); rung_contacts.append(d)
            continue
        if ins in ("ANB", "ORB", "MPS", "MRD", "MPP", "END", "INV", "MEP", "MEF", "NOP"): continue
        if ins in OUTS:
            w = [0]
        else:
            b = base_name(ins)
            w = DEST.get(b, [len(ops) - 1] if ops else [])
            w = [i % len(ops) for i in w] if ops else []
        last_out = True
        for i, d in enumerate(devs):
            if not d: continue
            (wr if i in w else rd).setdefault(d, []).append(step)
            if hmi and in_hmi(d, hmi):
                if i in w: err.append(f"step {step}: {ins} {' '.join(ops)} -> writes HMI input {d} (forbidden)")
                elif ins not in OUTS and not (ins in MOVES and i == 0):
                    warn.append(f"step {step}: {ins} {' '.join(ops)} -> HMI input {d} used as data, review")
        if ins in ("OUT", "OUTH") and devs and devs[0]:
            coils.setdefault(devs[0], []).append(step)
            if devs[0].startswith("Y") and hmi and rung_contacts and all(in_hmi(c, hmi) for c in rung_contacts):
                err.append(f"step {step}: {devs[0]} driven only by HMI inputs {rung_contacts} (no interlock)")
    for d, s in coils.items():
        if len(s) > 1: err.append(f"double coil {d} at steps {', '.join(s)}")
    used = set(wr) | set(rd)
    special = lambda d: re.fullmatch(r"(SM\d+|SD\d+|M8\d{3}|D8\d{3})", d)
    nocm = sorted(d for d in used if d not in cm and not special(d))
    if nocm: warn.append("no comment: " + " ".join(nocm))
    for d in sorted(used):
        if d in rd and d not in wr and not special(d) and re.fullmatch(r"(M|L|D|R)\d+", d) and not (hmi and in_hmi(d, hmi)):
            warn.append(f"{d} read but never written in program (HMI/comms/latched? confirm)")
    return wr, rd, err, warn


def compare(a, b):
    _, pa = parse_main(read_csv(a)); _, pb = parse_main(read_csv(b))
    bad = 0
    for i in range(max(len(pa), len(pb))):
        x = pa[i][:3] if i < len(pa) else None; y = pb[i][:3] if i < len(pb) else None
        if x != y:
            print(f"DIFF #{i}: export={x}  generated={y}"); bad += 1
            if bad >= 20: print("... stopped after 20 differences"); break
    print("MATCH to END" if not bad else f"{bad} difference(s)")
    return bad == 0


if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("main"); ap.add_argument("--cm"); ap.add_argument("--q", action="store_true")
    ap.add_argument("--hmi", help="HMI input range: B (Q default) or e.g. M1000-M1199 (FX)")
    ap.add_argument("--out", default="read"); ap.add_argument("--compare")
    a = ap.parse_args()
    if a.compare: sys.exit(0 if compare(a.main, a.compare) else 1)
    hmi = a.hmi or ("B" if a.q else None)
    head, prog = parse_main(read_csv(a.main)); cm = parse_cm(a.cm)
    wr, rd, err, warn = analyse(prog, cm, hmi)
    os.makedirs(a.out, exist_ok=True)
    with open(os.path.join(a.out, "prog.il"), "w", encoding="utf-8") as f:
        for step, ins, ops, stmt in prog:
            if stmt: f.write(f"; ==== {stmt}\n")
            note = " | ".join(cm[d] for d in map(norm_dev, ops) if d in cm)
            f.write(f"{ins} {' '.join(ops)}".strip().ljust(28) + f"; [{step}] {note}".rstrip() + "\n")
    with open(os.path.join(a.out, "comment.txt"), "w", encoding="utf-8") as f:
        for d, t in cm.items(): f.write(f"{d}|{t}\n")
    with open(os.path.join(a.out, "report.txt"), "w", encoding="utf-8") as f:
        f.write(f"CPU: {head['cpu']}\nInstructions: {len(prog)}  Last step: {prog[-1][0] if prog else '-'}\n")
        f.write(f"HMI input rule: {hmi or 'not set (FX: ask user for range)'}\n\n")
        for e in err: f.write(f"ERROR: {e}\n")
        for w in warn: f.write(f"WARN: {w}\n")
        f.write("\nDEVICE | COMMENT | WRITTEN at | READ at\n")
        for d in sorted(set(wr) | set(rd), key=lambda x: (re.match(r"[A-Z]+", x).group(), int(re.sub(r"^[A-Z]+", "", x), 16))):
            f.write(f"{d} | {cm.get(d, '')} | {','.join(wr.get(d, []))} | {','.join(rd.get(d, []))}\n")
    print(open(os.path.join(a.out, "report.txt"), encoding="utf-8").read().split("\nDEVICE")[0])
```

Usage:
```
python3 -I plcread.py MAIN.csv --cm comment.csv --q --out read            # Q, B = HMI input
python3 -I plcread.py MAIN.csv --cm comment.csv --hmi M1000-M1199 --out read  # FX
python3 -I plcread.py MAIN.csv --compare rt/MAIN.csv                        # round trip
```
If a real export has a different layout (extra header lines, other columns, Shift-JIS encoding), adapt `parse_main`/`read_csv` to the real file: the real export is the reference.
