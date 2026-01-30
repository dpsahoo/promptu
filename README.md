# promptu
Placeholder for quick prompts


Update the Party Data Flow diagram (party-data-current-state.drawio) with the following changes:

## 1. LAYOUT & ALIGNMENT - CRITICAL

Make ALL horizontal arrows perfectly straight (parallel to eye level). No angled/diagonal arrows.
- Align all layer boxes (Raw, Validated, TTS, Integrated, Access) to the same vertical center line
- Align Source Systems boxes so their output arrows connect horizontally straight to Raw Layer
- Align Consumer Views boxes so arrows from Access Layer connect horizontally straight
- Align TRS box so the Parquet → S3 → SQS arrows are perfectly horizontal
- If boxes need to move vertically to achieve straight arrows, move the boxes, not the arrows
- The flow should look like a clean horizontal pipeline, not a zigzag

## 2. TRS / KOR BOX - RESTRUCTURE

### Replace current TRS/KOR box with TWO separate elements:

**Box 1: TRS Service**
- Label: "TR SERVICE / TRS"
- Remove all the KOR, ASIC Regulatory Reporting, TR-RepoForms, MAS, EMIR content from inside this box
- Inside the box, show only:
  - A small S3 bucket icon
  - Text: "Ingests Party Views"
  - Text: "Parquet → S3"
- Keep the "In Progress" status indicator

**Box 2: KOR (new, lighter/faded box)**
- Add a NEW separate box to the right of TRS
- Label: "KOR"
- Subtitle: "(ASIC Regulatory Reporting)"
- Style: lighter/faded appearance to show it's downstream and outside our scope
- Inside can briefly list: TR-RepoForms, MAS, EMIR
- Draw a simple arrow from TRS → KOR with label "TRS sends to KOR"

This shows that our responsibility ends at pushing to the TRS S3 bucket, and TRS handles onward delivery to KOR.

## 3. CONTENT CLARIFICATIONS

### v1/v2 Party Model clarification
Add a small inset note box below or beside the Party Model (Integrated Layer) box that says:
"v1 (Current): Fenergo source only
v2 (Planned): + Central Customer + CRWS"

### CRWS status update
- In the Integrated Layer / Party Model section, add a note or visual indicator showing CRWS data is "Not yet loaded" 
- Consider greying out or using a dotted line for the CRWS → Party Model connection to show it's not yet active
- Add text: "CRWS integration pending" near that connection

## 4. VISUAL IMPROVEMENTS

### DEV tag readability
- Add a white or light background box behind the green "DEV" labels to improve contrast
- Alternatively, use a darker green color for the DEV text

### "6 Data Gaps" warning
- Make the warning triangle and text slightly larger (increase by ~20%)
- Add a footnote reference number (e.g., "See Blocker #3") that links to the Current Blockers section

### dbt Jobs callout
- Anchor the "dbt Jobs" label more clearly between Integrated Layer and Access Layer
- Draw a small bracket or connector showing it's the transformation mechanism at that boundary

## 5. BLOCKER VISUAL LINKING

Add reference numbers to the blockers at the bottom and link them visually to the relevant parts of the diagram:

- Blocker #4 (Interface contract in progress - Durga + Vikram + Pat): Add status "IN PROGRESS" after it
- Blocker #5 (S3/SQS delivery integration needs setup & testing): 
  - Add a dotted line or reference marker from this blocker to the "Parquet → S3" arrow going to TRS
  - Or add a small circled "5" near that arrow that references this blocker

## 6. TTS LAYER POSITIONING

The TTS Layer box sits awkwardly between Validated and Integrated. Either:
- Option A: Move it slightly below the main horizontal flow (since it's a parallel concern for point-in-time snapshots, not the main transformation path)
- Option B: If it IS in the main flow, ensure arrows in and out are perfectly horizontal and aligned with other layers

## 7. VERSION UPDATE

Update the version number in the bottom right from "Version 1.3" to "Version 1.4" and update the date to today's date.

---

Priority order if changes conflict: 
1. Straight horizontal arrows (most important)
2. Box alignment to support straight arrows
3. TRS/KOR separation (S3 bucket icon in TRS, KOR as faded downstream box)
4. v1/v2 clarification note
5. CRWS "not yet loaded" indicator
6. Blocker visual linking
7. Other visual improvements