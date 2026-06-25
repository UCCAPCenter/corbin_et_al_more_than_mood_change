# More Than Mood Change

Supporting materials and a worked **recurrence-analysis glossary** for Corbin et al., *More Than Mood Change* — a study of how depression (CESD) and physical load shape **intrapersonal** and **interpersonal** movement coordination during a joint pick-and-place task.

Coordination is quantified with recurrence quantification analysis:
- **mdRQA** (multidimensional RQA) for each individual's *own* movement (intrapersonal).
- **mdCRQA** (multidimensional cross-RQA) for coordination *between* partners (interpersonal).

---

## How to read a recurrence analysis

![Indicative recurrence analysis for one dyad-trial: (left) the two partners' movement time series (A blue, B orange); (middle) the cross-recurrence plot; (right) the diagonal recurrence profile used to extract the lead–follow lag.](figures/indicative_RQA_panel.png)

Recurrence analysis flags **every moment a movement state recurs**. In the **cross-recurrence plot** (middle panel), two kinds of structure carry the information:

- **Diagonal** structures = the partners retrace the *same trajectory* (a sequence of states, in order) → **coordination / predictability**.
- **Vertical** structures = a partner *stays put* in one state while the other moves → **stalling / "getting stuck."**

The **diagonal recurrence profile** (right panel) plots recurrence at each time **lag** between partners. Its **peak** tells you *who leads* and *how strongly* they couple (here, peak lag ≈ 21 samples; a peak at lag 0 would mean perfectly synchronous movement).

---

## Measure glossary

### Diagonal-line measures — predictability / coupling
*(from the diagonal structures in the cross-recurrence plot)*

| Measure | What it is | Higher value means |
|-|-|-|
| **%DET** (Determinism) | % of recurrence on diagonal lines | More regular, predictable, structured coordination |
| **L** (Mean Line Length) | Average diagonal length | Longer-sustained coordinated/predictable stretches |
| **Lmax** (Max Line Length) | Longest diagonal line | More stable coordination (resists perturbation) |

### Vertical-line measures — stalling / "stuck"
*(from the vertical structures in the cross-recurrence plot)*

| Measure | What it is | Higher value means |
|-|-|-|
| **LAM** (Laminarity) | % of recurrence on vertical lines | Movement stalls in a state more *often* |
| **TT** (Trapping Time) | Average vertical length | Stalls last *longer* once they occur |

> **LAM vs. TT:** LAM = *how often* the system gets stuck; TT = *how long* it stays stuck.

### Lead–follow measures — interpersonal only
*(from the diagonal recurrence profile, right panel)*

| Measure | What it is | Interpretation |
|-|-|-|
| **maxlag** | The lag of the profile's **peak** | *Who leads, and by how much* — peak at 0 = synchronous; shifted peak = one partner leads by that delay |
| **maxRR** | Recurrence rate **at** the peak lag | The dyad's **peak coupling strength** (height of the profile's peak) |

> **maxlag and maxRR are a pair:** maxlag is the *position* of the coordination peak (who leads); maxRR is its *height* (how strong the best-lag coordination is).

---

## Interpreting direction in this study

- For **intrapersonal** (mdRQA), the same measures describe one person revisiting their *own* movement states: higher **%DET** = more rigid/repeating motor patterns; higher **LAM/TT** = more stalling/lingering (a candidate signature of psychomotor stalling).
- Higher is **not** always "better." For dyadic/multivariate coordination, *looser* coupling (lower DET/RR) can sometimes be more functional for a joint task — interpret direction in light of the task, not as "more = good."

---

*To render the figure, place the indicative panel at `figures/indicative_RQA_panel.png` (or update the image path above).*
