# promptu
Placeholder for quick prompts


Fix the remaining layout issues in the Party Data Flow diagram (party-data-current-state.drawio):

## 1. ARROWS - STILL NOT STRAIGHT (CRITICAL)

Several arrows are still angled/diagonal. Make these perfectly horizontal:

### Source Systems → Raw Layer:
- Fenergo → src_fenergo_raw: Currently angled DOWN. Make horizontal.
- Central Customer (CC) → src_ccm_data_raw: Currently angled DOWN. Make horizontal.
- Credit Workstation (CRWS) → src_crws_raw: Currently angled DOWN. Make horizontal.

To fix: Move the Source Systems boxes vertically so each one aligns horizontally with its corresponding Raw Layer target. Stack them vertically on the left if needed, but each arrow must be perfectly horizontal.

### Raw Layer → Validated Layer:
- These arrows appear to curve or angle. Make them straight horizontal lines.

### Validated Layer → Integrated Layer:
- The arrow from src_crws_validated curves up to Party Model. Make it horizontal (may need to reposition the CRWS validated box).

### Integrated Layer → Access Layer:
- The "dbt Refresh Views" arrow appears okay but verify it's perfectly horizontal.

### Access Layer → TRS:
- Party Customer Static → TRS: Make horizontal
- Party Hierarchy → TRS: Make horizontal
- If the two consumer view boxes are at different vertical positions, either:
  - Align them vertically and have ONE arrow to TRS, OR
  - Keep them stacked but make BOTH arrows horizontal (TRS box may need to be taller)

## 2. BOX ALIGNMENT

Align these boxes to enable straight horizontal arrows:

- Stack the three Source Systems boxes (Fenergo, CC, CRWS) vertically on the left
- Align each source box's vertical center with its corresponding Raw Layer table
- The Raw Layer tables may also need to be stacked/aligned vertically to match

Think of it as THREE horizontal swim lanes:
- Lane 1: Fenergo → src_fenergo_raw → src_fenergo_validated → Party Model
- Lane 2: Central Customer → src_ccm_data_raw → src_ccm_data_validated → Party Model
- Lane 3: CRWS → src_crws_raw → src_crws_validated → Party Model

Each lane should be a straight horizontal line until it merges into the Party Model.

## 3. TTS LAYER POSITION

The TTS Layer is now below the main flow (good), but:
- Make sure any arrows connecting it to the main flow are clearly vertical (going down) or use a dotted line to show it's a reference/snapshot rather than the main data path
- If no arrows connect to it, that's fine — just keep it positioned as context

## 4. FENERGO SNAPSHOTS BOX

There's a "Fenergo snapshots" box floating near CRWS validated area.
- Is this supposed to connect to TTS Layer? If yes, draw a clear arrow.
- If it's just a label, make sure it's positioned clearly and not overlapping other elements.

## 5. KOR BOX

The KOR box (ASIC Regulatory Reporting) shows "(Downstream - outside our scope)" which is good.
- Make sure the "TRS sends to KOR" arrow is horizontal
- The KOR box styling looks lighter which is correct

## 6. MINOR CLEANUP

- The "6 DATA GAPS" box: check if the warning triangle icon is visible and the font is slightly larger than before
- Verify version number updated to 1.4 and today's date

---

PRIORITY: The three Source Systems → Raw Layer arrows being horizontal is the most important fix. This may require significant vertical repositioning of the source boxes.

The goal is: if I draw a horizontal line from any source system box, it should pass straight through to its raw layer target without going up or down.
