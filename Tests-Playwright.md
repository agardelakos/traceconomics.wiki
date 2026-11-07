# Playwright cases

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

| ID | Title | Last runs on main | Flakiness | Defects |
|---|---|---|---|---|
| [PW-CALC-001](#pw-calc-001) | untouched, it shows the published series' latest rate | ✓✓✓ | too few runs |  |
| [PW-CALC-002](#pw-calc-002) | another starting group shows its own rate and goes in the address | ✓✓✓ | too few runs |  |
| [PW-CALC-003](#pw-calc-003) | a household type is a starting group too | ✓✓✓ | too few runs |  |
| [PW-CALC-004](#pw-calc-004) | the group finder's link starts from its group; an unknown one from the default | ✓✓✓ | too few runs |  |
| [PW-CALC-005](#pw-calc-005) | moving a slider gives the engine's rate, adjusts the others, and Reset undoes it | ✓✓✓ | too few runs |  |
| [PW-CALC-006](#pw-calc-006) | in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares | ✓✓✓ | too few runs |  |
| [PW-CALC-007](#pw-calc-007) | it says so instead of showing a number | ✓✓✓ | too few runs |  |

## CALC

### PW-CALC-001

**untouched, it shows the published series' latest rate** · [`site/tests/ui/calculator.ui.ts`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/site/tests/ui/calculator.ui.ts#L39)

- **Given** the calculator, opened with nothing changed
- **When** the result is drawn
- **Then** your rate and the starting group's rate are the published series' latest annual rate, for its month
- **And** the all-households rate is shown beside them
- **And** it says your basket is the group's, with no difference and no Reset
- **And** the chart is drawn

Examples: `el: untouched, it shows the published series' latest rate`, `en: untouched, it shows the published series' latest rate`

### PW-CALC-002

**another starting group shows its own rate and goes in the address** · [`site/tests/ui/calculator.ui.ts`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/site/tests/ui/calculator.ui.ts#L64)

- **Given** the calculator in English
- **When** renters are picked as the starting group
- **Then** the result is the renters' published latest rate
- **And** the address carries the group (`from=tenure/renter`)

### PW-CALC-003

**a household type is a starting group too** · [`site/tests/ui/calculator.ui.ts`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/site/tests/ui/calculator.ui.ts#L78)

- **Given** an address that starts from a household type (`from=hhtype/A2_DCH`)
- **When** the calculator opens
- **Then** that household type is the starting group, with its published latest rate
- **And** the list offers the six household types under their own heading

### PW-CALC-004

**the group finder's link starts from its group; an unknown one from the default** · [`site/tests/ui/calculator.ui.ts`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/site/tests/ui/calculator.ui.ts#L91)

- **Given** an address naming a starting group, as the group finder links
- **When** the calculator opens
- **And** it opens again with an unknown group
- **Then** the named group is the starting group, with its published rate
- **And** an unknown group falls back to the default, the poorest fifth

### PW-CALC-005

**moving a slider gives the engine's rate, adjusts the others, and Reset undoes it** · [`site/tests/ui/calculator.ui.ts`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/site/tests/ui/calculator.ui.ts#L105)

- **Given** the calculator at the poorest fifth's basket
- **When** one category's share is set to 40%
- **And** Reset is pressed
- **Then** your rate is what the engine computes for those shares, and the difference from the group is stated
- **And** the moved category says it was changed and the others say they were adjusted to keep 100%
- **And** Reset brings back the group's basket and rate

### PW-CALC-006

**in euros a month: shares, a total, the engine's rate; a bad amount is flagged; then back to shares** · [`site/tests/ui/calculator.ui.ts`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/site/tests/ui/calculator.ui.ts#L151)

- **Given** the calculator switched to euros a month
- **When** two categories get 300 and 700 euros
- **And** another gets an amount that isn't a number
- **And** the starting group changes
- **And** it switches back to shares, then clears the amounts
- **Then** the total, each share and your rate follow from the amounts
- **And** the bad amount is flagged as invalid
- **And** the amounts are kept for the new group
- **And** the sliders start from the euros' shares
- **And** clearing empties the amounts

### PW-CALC-007

**it says so instead of showing a number** · [`site/tests/ui/calculator.ui.ts`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/site/tests/ui/calculator.ui.ts#L203)

- **Given** the calculator's data file answers with an error
- **When** the calculator opens
- **Then** it says the data couldn't be loaded, and shows no result
