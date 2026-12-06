---
status: approved
---

# Design brief: DeadLens

## The one spatial moment

The **DEADLENS** 3D title falls into the player's room and reacts as they walk through it while Gemini Live plans a room-specific mystery. Ahead of them, a glow draws their eye to a falling paper case brief that settles in the room, lights up as they approach, reads the mission aloud, and starts a three-minute countdown to investigate glowing clues around them using only their voice.

## Why it belongs on glasses

- Uses: shares your view, draws in the world, leaves your body free
- Why it's better than the phone or laptop version: The player becomes a detective in their own physical room, looking between real surroundings and spatial clues placed in world space while keeping both hands free and speaking naturally to investigate.

## Product or overlay

- Type: mystery game (AR detective experience anchored in the player's room)
- What the real version would sense: On SPECS, Gemini Live uses room camera context through Snap's Remote Service Gateway (`RemoteServiceGateway.lspkg`) during the title sequence to plan a room-specific case from the game's existing prop catalog, and stays live for spoken inspection, PIN/code entry, deductions, and final submission.
- Stand-in for the preview: In laptop Preview, feed Gemini Live a supplied description or reference frame of the simulated room (keeping the laptop microphone and Gemini Live session live in Preview). Author simple reusable 3D stand-in props at build time if models are missing and catalog them so Gemini selects and connects those assets at runtime.

### Mystery Director skill

Give Gemini Live a **Mystery Director** skill/instruction set listing:
- Each available prop ID in the catalog
- Which other props it can connect to
- Which voice interactions it supports
- What each interaction requires and what it reveals

Rules enforced by the Lens:
- Each episode must contain **two linked clues across four to five props, followed by one final deduction** (one clue unlocks or explains the next).
- Define the expected **Suspect** and **Evidence** when the case is generated.
- Lock the solution and clue dependencies once the brief is read.
- Validate the generated plan and track completed steps in Lens state so an early guess or conversational misunderstanding cannot trigger a win.
- Example puzzle chain (illustrating the intended logic; actual catalog determines selectable models):
  1. A receipt says: **"Use the time the clock stopped."**
  2. The stopped clock shows **0815**.
  3. The player speaks that PIN (`0815`, preserving leading zeroes) to the phone, which reveals a photo of someone opening a lockbox with badge **27**.
  4. The player matches badge **27** to its owner, then names the **Suspect** and cites the **Evidence**.

## Where things live

- Where the user is looking during the main task: Around the room where clues are placed, keeping a clear route through the opening title and an unobstructed central line of sight.
- **DEADLENS** 3D Title: Large falling 3D letters that react as the player walks through them; cleared when the investigation begins.
- Opening Paper Case Brief: Falls into view ahead of the player slightly below eye level and roughly 100 cm away; stays fixed at that room position so the player can return to it to give their deduction and see the final **CASE CLOSED** or **CASE UNSOLVED** stamp.
- Prop Glows & Clues: Placed directly on or beside relevant catalog props in comfortable viewing space, appearing only when relevant (no persistent HUD panels cluttering the room).
- Stylized Detective Robot & **LEVEL COMPLETE** Ending: Appears at the opening letter on solve (oversized round head, dark visor, compact torso, articulated arms and legs to stamp **CASE CLOSED** and salute), while giant **LEVEL COMPLETE** 3D letters fall into the room and balloons pop into confetti around them.

## Hands and input

- **Voice-only gameplay** on both SPECS and laptop Preview (standard Preview movement controls WASD / Q / E / mouse-look are used only to walk and look around).
- Spoken actions routed through Gemini Live + microphone:
  - Inspect props (e.g., *"Inspect the clock"*)
  - Enter codes/PINs (e.g., *"Enter zero eight one five"* — preserve leading zeroes)
  - Fill **Suspect** and **Evidence** on the opening letter
  - Say **"Close the case"** to submit both fields
- Validation: Accept the deduction only after the required puzzle chain is complete and both **Suspect** and **Evidence** are correct. An incomplete, premature, or wrong submission leaves the case open so the player can correct it while time remains.

## When things show

- **Opening**: Falling **DEADLENS** letters appear, react to player movement, then clear as investigation starts. Gemini Live plans the case during the title sequence.
- **Brief**: A glow draws attention to the falling paper letter; approaching lights up the clue and reads the case brief aloud. The **180-second countdown starts when the brief's audio finishes**.
- **Investigation**: Glows highlight relevant props; no timer HUD cluttering the player's view. At **30 seconds remaining**, give one spoken warning: **"Thirty seconds left, detective."**
- **Victory (on correct submission before zero)**: Stop the countdown. Gemini Live says **"Congratulations, detective. You solved the case!"** The stylized robot stamps **CASE CLOSED** onto the opening letter, giant **LEVEL COMPLETE** letters fall into the room, balloons pop into confetti as they land, and the robot salutes.
- **Timeout (at zero)**: Gemini Live says **"Time's up, detective. This case remains unsolved."** Stamp the opening letter **CASE UNSOLVED** and end the session. A late submission cannot trigger the victory sequence.

## Done criteria

Each criterion must be verified against Preview (automated via LEAF where supported, plus manual live-speech testing reported separately):

1. The **DEADLENS** title falls and reacts as the player walks through it. The letter drops ahead, glows on approach, reads the brief aloud, and starts the 180-second timer when playback ends.
2. Two different simulated room contexts produce room-appropriate cases using catalog props, with two linked clues across four to five props and one final deduction.
3. The laptop mic can inspect props, enter the correct PIN (preserving leading zeroes), fill both deduction fields, and submit the case. An incorrect or premature submission leaves it open. A corrected submission plays the full victory sequence.
4. The 30-second warning (**"Thirty seconds left, detective."**) plays once. At zero, the timeout line plays, the letter shows **CASE UNSOLVED**, and the case ends without allowing a late win.
5. The opening, clues, and celebration leave the room visible, and every gameplay action is available by voice.

## Out of scope

- Multi-player / Connected Lenses.
- Persistent progress across sessions.
- Generating new 3D models at runtime (select from pre-authored catalog props).

## Risks and open questions

- Verify the **laptop microphone -> Gemini Live -> game action** path early in Preview with a real spoken command (requires `RemoteServiceGateway.lspkg` v4.0.0+ and generated RSG tokens).
- Physical SPECS room-camera context and real-world walking feel can only be fully verified on physical SPECS hardware (report SPECS-only checks separately from Preview checks).

## Build notes for CLAD

- Build for SPECS in `deadlens.esproj` (`DeadLens`). Gameplay is **voice-only** on SPECS and in laptop Preview; this overrides the template's mouse-interaction default.
- Confirm the Lens Studio MCP connection (`ListAllPanels`), install `RemoteServiceGateway` (v4.0.0+) and `Leaf`, and generate all three RSG tokens (`SNAP`, `OPENAI`, `GOOGLE`) after signing in to Lens Studio.
- Get one complete episode working end-to-end in Preview before polishing visuals. Test the laptop mic -> Gemini Live -> game action path early with real speech.
- Use real-world scale in centimeters. Keep the room visible (additive display: black renders as transparent; keep text light and readable).
- Write and run LEAF tests for the criteria LEAF can cover, manually check live speech in Preview, and report automated results, live speech results, and SPECS-only items separately.
- Keep the build single-player and do not record, identify, or follow people.

## After the build: judge it

1. **Does it work?** Review which LEAF scenarios passed and which live-speech / SPECS checks were verified manually.
2. **Walk around it.** Open Interactive Preview (WASD to move, Q/E down/up, right-drag or Shift to look around) and speak via the laptop mic.
3. **Check the demo:** Record a public YouTube demo under 3 minutes showing the opening and an early solve in Preview, and keep `deadlens/` and `devpost/` in the public repository.
