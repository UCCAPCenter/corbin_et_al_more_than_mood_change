# More Than a Mood Change: Evaluating the Impact of Depressive Symptomology on Individual and Joint-Action Social-Motor Behaviors

If you have questions, please email: tamara.lorenz@uc.edu

Thanks for viewing the poster. Here are some supporting materials definitions for our poster Corbin et al., *More Than Mood Change* presented at the 2026 International Conference on Perception and Action in Omaha, Nebraska. Here we investigated how depression as measured using the Center for Epidemiologic Studies Depression Scale (CES-D Scale, https://nida.nih.gov/sites/default/files/Mental_HealthV.pdf) and physical load shape **intrapersonal** and **interpersonal** movement coordination during a joint pick-and-place task.

Coordination is quantified with recurrence quantification analysis:
- **mdRQA** (multidimensional RQA) for each individual's *own* movement (intrapersonal).
- **mdCRQA** (multidimensional cross-RQA) for coordination *between* partners (interpersonal).

## Poster

[![More Than Mood Change — poster preview](figures/poster.png)](figures/poster.pdf)

*Click the image for the full-resolution PDF.*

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
