# Selenium cases

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

| ID | Title | Last runs on main | Flakiness | Defects |
|---|---|---|---|---|
| [SEL-CALC-001](#sel-calc-001) | untouched, the result is the published rate | ✓✓✓ | too few runs |  |
| [SEL-CALC-002](#sel-calc-002) | every starting group gives its published rate | ✓✓✓ | too few runs |  |
| [SEL-CALC-003](#sel-calc-003) | the address picks the starting group | ✓✓✓ | too few runs |  |
| [SEL-CALC-004](#sel-calc-004) | an unknown group in the address is ignored | ✓✓✓ | too few runs |  |
| [SEL-CALC-005](#sel-calc-005) | a slider changes the result; Reset restores it | ✓✓✓ | too few runs |  |
| [SEL-CALC-006](#sel-calc-006) | each slider says whether it moved | ✓✓✓ | too few runs |  |
| [SEL-CALC-007](#sel-calc-007) | a new starting group resets the sliders | ✓✓✓ | too few runs |  |
| [SEL-CALC-008](#sel-calc-008) | spending entered in euros | ✓✓✓ | too few runs |  |
| [SEL-CALC-009](#sel-calc-009) | a wrong amount is marked and ignored | ✓✓✓ | too few runs |  |
| [SEL-CALC-010](#sel-calc-010) | the chart shows the starting group, then yours | ✓✓✓ | too few runs |  |
| [SEL-CALC-011](#sel-calc-011) | data that fails to load says so | ✓✓✓ | too few runs |  |

## CALC

### SEL-CALC-001

**untouched, the result is the published rate** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/selenium/test_calculator.py#L34)

- **Given** the calculator, opened with nothing changed
- **When** the result is drawn
- **Then** your rate and the poorest fifth's rate are its published latest annual rate, for its month
- **And** the all-households rate is shown
- **And** it says your basket is the group's, with no Reset

Examples: `en`, `el`

### SEL-CALC-002

**every starting group gives its published rate** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/selenium/test_calculator.py#L57)

- **Given** the calculator in English
- **When** a starting group is picked
- **Then** the result is that group's published latest rate, under its name
- **And** the address carries the group

Examples: `all/all`, `B/Q1`, `B/Q2`, `B/Q3`, `B/Q4`, `B/Q5`, `tenure/renter`, `tenure/owner`, `tenure/rent_free`, `pensioners/pensioners`, `pensioners/other`, `hhtype/A1`, `hhtype/A1_DCH`, `hhtype/A2`, `hhtype/A2_DCH`, `hhtype/A_GE3`, `hhtype/A_GE3_DCH`

### SEL-CALC-003

**the address picks the starting group** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/selenium/test_calculator.py#L75)

- **Given** an address with `?from=pensioners/pensioners`
- **When** the calculator opens
- **Then** pensioner households are the starting group, with their published rate

### SEL-CALC-004

**an unknown group in the address is ignored** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/selenium/test_calculator.py#L88)

- **Given** an address with `?from=nobody`
- **When** the calculator opens
- **Then** the starting group is the default, the poorest fifth

### SEL-CALC-005

**a slider changes the result; Reset restores it** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/selenium/test_calculator.py#L100)

- **Given** the calculator at the poorest fifth's basket
- **When** the first category goes up 5 points
- **And** Reset is pressed
- **Then** the other categories are rescaled so the shares still add up to 100%, and a notice says so
- **And** the difference from the group is stated
- **And** Reset brings back the group's rate and every slider

### SEL-CALC-006

**each slider says whether it moved** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/selenium/test_calculator.py#L137)

- **Given** the calculator at a starting group's basket, every slider saying it is the group's
- **When** one slider moves
- **Then** that slider says you changed it
- **And** at least one other says it was adjusted to keep 100%

### SEL-CALC-007

**a new starting group resets the sliders** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/selenium/test_calculator.py#L154)

- **Given** a slider moved away from the group's basket
- **When** renters are picked as the starting group
- **Then** the result is the renters' published rate
- **And** Reset is gone: nothing is changed any more

### SEL-CALC-008

**spending entered in euros** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/selenium/test_calculator.py#L172)

- **Given** the calculator switched to euros a month
- **When** three categories get 100, 200 and 100 euros
- **And** it switches back to shares
- **Then** the total and each category's share follow from the amounts
- **And** the result is marked as changed
- **And** the sliders start from the euros' shares

### SEL-CALC-009

**a wrong amount is marked and ignored** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/selenium/test_calculator.py#L206)

- **Given** the calculator in euros
- **When** an amount that isn't a number is typed, then a valid one
- **And** the amounts are cleared
- **Then** the wrong amount is marked invalid and counts as nothing
- **And** the valid one is accepted and totalled
- **And** clearing empties the amounts

### SEL-CALC-010

**the chart shows the starting group, then yours** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/selenium/test_calculator.py#L235)

- **Given** the calculator drawn
- **When** a slider moves
- **Then** the chart's label names the starting group alone at first
- **And** then the group and your basket

### SEL-CALC-011

**data that fails to load says so** · [`tests/selenium/test_calculator.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/selenium/test_calculator.py#L252) · tags: console_errors

- **Given** the calculator's data file blocked
- **When** the calculator opens
- **Then** it says the data couldn't be loaded, and shows no result
