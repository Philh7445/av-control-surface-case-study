# Touch-First AV Control Surface

> Design case study · Tablet-based room control · Human-centered AV engineering

A tablet-oriented interface for a multipurpose venue that gives occasional operators a guided way to configure microphones and presentation sources, while retaining a separate workflow for trained technical staff. The goal was to reduce the number of decisions a volunteer has to make at the console without removing advanced control.

[![Chapel Control home screen with Simple Mode for sound and screens and Advanced Mode for the soundboard and presets](assets/chapel/mode-selection.jpg)](assets/chapel/mode-selection.jpg)

## Chapel Control screenshots

In **Simple Mode**, a volunteer sees only the audio controls needed for the event. This example uses two microphones, booth music and sound from a stage laptop. In **Advanced Mode**, a technician mixes audio at the console and uses the tablet to preview one of six presets or select a screen source.

| Simple Mode · Audio and screens | Advanced Mode · Matrix presets |
| :--- | :--- |
| [![Two microphone faders, booth music, device sound and Stage selected as the screen source](assets/chapel/simple-mixer.jpg)](assets/chapel/simple-mixer.jpg) | [![Six matrix presets with Preset 2 selected and manual screen sources alongside](assets/chapel/advanced-presets.jpg)](assets/chapel/advanced-presets.jpg) |

### Guided setup

A presenter can show slides without sending laptop audio to the speakers. If the event doesn’t need screens, the panel goes straight from step 3 to review.

| 1. Choose microphones | 2. Add music |
| :--- | :--- |
| [![Choose one to four microphones or no microphones](assets/chapel/microphones.jpg)](assets/chapel/microphones.jpg) | [![Choose whether to play music from the booth](assets/chapel/music.jpg)](assets/chapel/music.jpg) |
| **3. Use the chapel screens?** | **4. Choose a source** |
| [![Choose whether to show slides, photos or video on the chapel screens](assets/chapel/screens.jpg)](assets/chapel/screens.jpg) | [![Choose a device on stage, in the sound booth or connected wirelessly](assets/chapel/source.jpg)](assets/chapel/source.jpg) |
| **5. Include device audio?** | **6. Review before starting** |
| [![Choose whether the laptop’s audio plays through the chapel speakers](assets/chapel/device-audio.jpg)](assets/chapel/device-audio.jpg) | [![Review two microphones, music and the stage source before applying the setup](assets/chapel/review.jpg)](assets/chapel/review.jpg) |

*Select a screenshot for a larger view. These are browser captures of the offline tablet prototype with example levels. Venue branding, contact details and equipment labels have been omitted or generalized for public viewing. No equipment was connected.*

[Earlier concept illustration](assets/control-surface.svg)

## My contribution

**Phil Holland — requirements, AV system design direction, and integration/test coordination.** I defined the operator workflow, scope and design constraints; directed interface iterations; coordinated implementation with a technical teammate and AI-assisted development tools; and reviewed the resulting prototype. This was a collaborative project, not a claim of sole authorship.

## Design decisions

| Challenge | Design response |
|---|---|
| Occasional operators need fast setup | A guided setup flow asks which microphones and presentation functions are needed; irrelevant controls stay out of the way. |
| Audio controls must be understandable at a glance | Color-changing faders show percentage levels, with a separate mute button for each input. |
| Accidental source changes can interrupt an event | A confirmation prompt precedes source changes. In Simple Mode, changing the source mutes device audio. |
| Experienced operators need access without surprise level changes | Separate Simple and Advanced workflows, with careful handoff between them. |
| Shutting down should be orderly | Explicit shutdown confirmation and a return to the setup workflow. |

The illustrated workflow keeps booth music separate from presentation audio. Matrix presets are previews only.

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

This is a portfolio case study, not distributable production software. No church source code, live network configuration, device addresses, credentials, console settings or proprietary operational details are included. The screenshots show simulated controls. The earlier concept illustration uses synthetic data.

---
Design direction and project leadership: Phil Holland. Collaborative implementation with a technical teammate and AI-assisted development tools. No affiliation with or endorsement by equipment manufacturers is implied.
