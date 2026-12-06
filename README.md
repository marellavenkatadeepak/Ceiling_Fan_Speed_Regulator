# Ceiling Fan Speed Regulator (Finite Automaton)

A **3rd Year CSE** mini-project for the **Theory of Computation (TOC)** subject, modeling a ceiling fan speed regulator as a Deterministic Finite Automaton (DFA) in **JFLAP** (`Ceiling_Fan_Speed_Regulator.jff`).

## Overview

The regulator cycles through four discrete speed states on each toggle input (`T`):

```
OFF ──(T)──▶ SPEED1 ──(T)──▶ SPEED2 ──(T)──▶ SPEED3 ──(T)──▶ OFF
```

## Automaton Specification

- **Type:** Finite Automaton (`fa`)
- **States ($Q$):** `OFF` ($q_0$), `SPEED1` ($q_1$), `SPEED2` ($q_2$), `SPEED3` ($q_3$)
- **Alphabet ($\Sigma$):** `{T}` (toggle / regulator step)
- **Start State:** `OFF`
- **Accepting (Final) States ($F$):** `{OFF, SPEED1, SPEED2, SPEED3}` (every valid operating state)

### Transition Table

| Current State | Input | Next State |
| :--- | :---: | :--- |
| `OFF` (Initial) | `T` | `SPEED1` |
| `SPEED1` | `T` | `SPEED2` |
| `SPEED2` | `T` | `SPEED3` |
| `SPEED3` | `T` | `OFF` |

## How to Run

1. Open [JFLAP](https://www.jflap.org/).
2. Load `Ceiling_Fan_Speed_Regulator.jff`.
3. Use **Input → Step by State** or **Fast Run** with strings of `T` (e.g., `T`, `TT`, `TTT`, `TTTT`) to observe the state transitions.
