# Touch-First AV Control Surface

> Design case study · Tablet-based room control · Human-centered AV engineering

A tablet-oriented interface for a multipurpose venue that gives occasional operators a guided way to configure microphones and presentation sources, while retaining a separate workflow for trained technical staff. The goal was to reduce the number of decisions a volunteer has to make at the console without removing advanced control.

![Illustrative control surface, reconstructed with generic data](assets/control-surface.svg)

*Illustration only. Generic names and levels replace venue-specific content; this is not a screenshot of an operational console.*

## My contribution

**Phil Holland — requirements, AV system design direction, and integration/test coordination.** I defined the operator workflow, scope and design constraints; directed interface iterations; coordinated implementation with a technical teammate and AI-assisted development tools; and reviewed the resulting prototype. This was a collaborative project, not a claim of sole authorship.

## Design decisions

| Challenge | Design response |
|---|---|
| Occasional operators need fast setup | A guided setup flow asks which microphones and presentation functions are needed; irrelevant controls stay out of the way. |
| Audio controls must be understandable at a glance | Large touch targets, decibel-based faders, clear muted/live state, and dedicated volume/mute controls. |
| Accidental source changes can interrupt an event | Intentional source switching with a press-and-hold interaction. |
| Experienced operators need access without surprise level changes | Separate Simple and Advanced workflows, with careful handoff between them. |
| Shutting down should be orderly | Explicit shutdown confirmation and a return to the setup workflow. |

The parallel design iterations also explored a separate booth-music option and read-only console state capture. These were design and integration explorations, not a claim that every feature was included in the delivered interface.

## Conceptual architecture

```mermaid
flowchart LR
  O[Volunteer / technician] --> T[Touch-first tablet interface]
  T --> W[Guided setup and operator state]
  W --> A[Audio controls: level and mute]
  W --> V[Presentation source selection]
  A -. Intended integration boundary .-> D[Digital audio mixer]
  V -. Intended integration boundary .-> M[Video matrix]
  D -. Read-only state discovery explored .-> W
```

The prototype keeps simulated controls separate from the equipment integration boundary. Future commissioning must validate source mapping, control ownership, synchronization, failure states, and the physical console fallback before enabling write operations.

## Verification and status

- The original project demonstrated interactive setup choices, simulated volume and mute controls, and deliberate video-source selection in offline, touch-sized browser testing.
- A separate design iteration captured console state read-only; operating settings and channel data are deliberately excluded from this public-ready case study.
- The delivered HTML interface was deployed locally, as reported by Phil. The copy inspected was explicitly marked **prototype/simulated**; deployment of the interface does not establish live, two-way equipment control. Hardware commissioning and production reliability are not represented as independently verified.

## Why it matters

The project demonstrates translating real operator needs into a control-system interface, managing requirements across collaborators, iterating on interaction design, and separating interface validation from hardware commissioning. These are directly relevant to DSP/control-system design and AV integration engineering.

## Author qualifications

- Q-SYS Level 1
- Q-SYS Control 101 Training — earned December 29, 2026; expires December 29, 2029.

These qualifications are listed as related professional credentials, not as a claim that this prototype was implemented in Q-SYS.

## Repository scope

This is a portfolio case study, not distributable production software. No church source code, live network configuration, device addresses, credentials, console settings or proprietary operational details are included. Images are illustrative reconstructions using synthetic example data. Hardware brands and implementation details are intentionally generalized.

---
Design direction and project leadership: Phil Holland. Collaborative implementation with a technical teammate and AI-assisted development tools. No affiliation with or endorsement by equipment manufacturers is implied.
