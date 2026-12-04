# Building a custom journey in FlowSpec

FlowSpec v0.2.0 includes a browser-based journey editor.

## Create a journey
1. Open the live FlowSpec site.
2. Click **＋ New** beside the journey selector.
3. Enter a journey name.
4. Add steps with **＋ Add step**.
5. For each step, provide a name, short description, and type:
   - **Screen** — a page or visible UI state.
   - **Action** — something the person or system does.
   - **Decision** — a point with multiple possible outcomes.

## Connect the steps
1. Click **＋ Connect steps**.
2. Choose the source and destination steps.
3. Add an outcome label such as Continue, Success, Failure, Yes, or No.
4. Add another connection for each possible route. A decision should normally have at least two outgoing connections.

## Review and save
- Click **Review this journey** to run the structural checks.
- Custom checks look for actions with no next step, decisions with fewer than two outcomes, unreachable steps, self-loops, and invalid references.
- Click **Save journey** to store a custom journey in this browser on this device.
- Browser storage is local to this browser. It is not synced to GitHub or another device.
- Use **Delete custom journey** to remove a saved custom journey.

## Important limitations
This is an early prototype. The reviewer checks the journey structure and the details entered into the editor. It does not inspect Figma files, screenshots, production behaviour, or design documentation elsewhere. A finding is a prompt for human review, not proof of a UX defect. Export, collaboration, cloud sync, and Figma integration are not included yet.
