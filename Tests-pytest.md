# pytest cases

> Generated, do not edit. Made from the test catalog and the run history on every run; a correction goes into the test, and this page follows.

| ID | Title | Last runs on main | Flakiness | Defects |
|---|---|---|---|---|
| [PY-ENG-001](#py-eng-001) | a code's ancestors stop at the division | ✓✓✓ | too few runs |  |
| [PY-ENG-002](#py-eng-002) | the leaves are the finest codes with a weight | ✓✓✓ | too few runs |  |
| [PY-ENG-003](#py-eng-003) | a negative weight is refused | ✓✓✓ | too few runs |  |
| [PY-ENG-004](#py-eng-004) | weights at one level of the tree | ✓✓✓ | too few runs |  |
| [PY-ENG-005](#py-eng-005) | one link of a two-item basket | ✓✓✓ | too few runs |  |
| [PY-ENG-006](#py-eng-006) | weights in any unit give the same link | ✓✓✓ | too few runs |  |
| [PY-ENG-007](#py-eng-007) | price indices on different bases give the same link | ✓✓✓ | too few runs |  |
| [PY-ENG-008](#py-eng-008) | an item without an index is priced with its parent | ✓✓✓ | too few runs |  |
| [PY-ENG-009](#py-eng-009) | an item with no index anywhere is left out and reported | ✓✓✓ | too few runs |  |
| [PY-ENG-010](#py-eng-010) | the all-items index is never a fallback | ✓✓✓ | too few runs |  |
| [PY-ENG-011](#py-eng-011) | chain-linking at December across a weight change | ✓✓✓ | too few runs |  |
| [PY-ENG-012](#py-eng-012) | the chain stops where a December or a year's weights are missing | ✓✓✓ | too few runs |  |
| [PY-ENG-013](#py-eng-013) | periods limit what is computed | ✓✓✓ | too few runs |  |
| [PY-ENG-014](#py-eng-014) | annual and monthly rates | ✓✓✓ | too few runs |  |
| [PY-ENG-015](#py-eng-015) | the annual average rate compares yearly averages | ✓✓✓ | too few runs |  |
| [PY-ENG-016](#py-eng-016) | rebasing keeps every rate | ✓✓✓ | too few runs |  |
| [PY-ENG-017](#py-eng-017) | each year links to its own file's December | ✓✓✓ | too few runs |  |
| [PY-ENG-018](#py-eng-018) | the pricing map prices an item with another code | ✓✓✓ | too few runs |  |
| [PY-ENG-019](#py-eng-019) | the pricing map's drop takes an item out and rescales | ✓✓✓ | too few runs |  |

## ENG

### PY-ENG-001

**a code's ancestors stop at the division** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L16)

- **Given** a five-digit COICOP code and a division code
- **When** their ancestors are listed
- **Then** the subclass lists its class, group and division, nearest first
- **And** a division has no ancestors (TOTAL is never one)

### PY-ENG-002

**the leaves are the finest codes with a weight** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L28)

- **Given** weights at several levels, a zero-weight group and a special aggregate
- **When** the leaves are taken
- **Then** only the finest weighted codes remain
- **And** a parent's uncovered share is left out, not priced with the parent
- **And** TOTAL and special aggregates are never leaves

### PY-ENG-003

**a negative weight is refused** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L41)

- **Given** a weight below zero
- **When** the leaves are taken
- **Then** a ValueError is raised

### PY-ENG-004

**weights at one level of the tree** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L52)

- **Given** weights at the division, group and class levels
- **When** the group level is asked for
- **Then** only the three-digit codes are returned

### PY-ENG-005

**one link of a two-item basket** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L64)

- **Given** 60% food up 10% and 40% clothing flat between December and January
- **When** the January link is computed
- **Then** it is 0.6 × 1.10 + 0.4 × 1.00 = 1.06

### PY-ENG-006

**weights in any unit give the same link** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L76)

- **Given** the two-item basket with weights 3 and 2 instead of 600 and 400
- **When** the link is computed
- **Then** it is still 1.06

### PY-ENG-007

**price indices on different bases give the same link** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L87)

- **Given** food on one base year and clothing on another, with the same movements
- **When** the link is computed
- **Then** it is still 1.06: only price ratios matter

### PY-ENG-008

**an item without an index is priced with its parent** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L99)

- **Given** a class with two subclasses, one of which has no index
- **When** the year is chained
- **Then** the subclass without an index moves with its class
- **And** the basket counts as fully covered
- **And** the fallback is reported once, from the subclass to its class

### PY-ENG-009

**an item with no index anywhere is left out and reported** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L116)

- **Given** a basket where one division has no index at any level
- **When** the year is chained
- **Then** the link uses the other items alone
- **And** the coverage drops to their share
- **And** the item is reported with no index used

### PY-ENG-010

**the all-items index is never a fallback** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L132)

- **Given** an item without an index and an all-items index that moved
- **When** the year is chained
- **Then** the item is left out rather than priced with the all-items index

### PY-ENG-011

**chain-linking at December across a weight change** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L146)

- **Given** two years with different weights and prices that move in December and January
- **When** the two years are chained
- **Then** December 2025 is 112.0 on the old weights
- **And** January 2026 is linked to December 2025 with the new weights (× 1.075)

### PY-ENG-012

**the chain stops where a December or a year's weights are missing** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L167)

- **Given** prices without December 2025
- **When** two years are chained, then again without the second year's weights
- **Then** the index ends at November 2025 the first time
- **And** January 2026 is missing both times

### PY-ENG-013

**periods limit what is computed** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L182)

- **Given** prices for two months
- **When** the chain is asked for January only
- **Then** only January's link is computed

### PY-ENG-014

**annual and monthly rates** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L200)

- **Given** an index flat at 100 in 2024 that rises by one point a month in 2025
- **When** the rates are computed
- **Then** the June annual rate is 6.0%
- **And** the monthly rate compares with the month before, December for January
- **And** an annual rate without the year before is missing

### PY-ENG-015

**the annual average rate compares yearly averages** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L215)

- **Given** two years of monthly index levels
- **When** the annual average rate is computed
- **Then** it compares the two years' average levels
- **And** it is missing without a full year
- **And** it differs from the mean of the twelve annual rates once the year before isn't flat

### PY-ENG-016

**rebasing keeps every rate** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L236)

- **Given** an index
- **When** it is rebased to 2025 = 100
- **Then** 2025 averages 100
- **And** the annual rates are unchanged

### PY-ENG-017

**each year links to its own file's December** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L251)

- **Given** December 2024 printed on different bases in the 2024 and the 2025 files
- **When** the years are chained with prices by year
- **Then** 2025 links to the December of its own file
- **And** December 2025 is 110, not 55

### PY-ENG-018

**the pricing map prices an item with another code** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L268)

- **Given** a pricing map that sends one item to its parent and another to a different class
- **When** the year is chained
- **Then** each item moves with the index the map names
- **And** both are reported as fallbacks

### PY-ENG-019

**the pricing map's drop takes an item out and rescales** · [`tests/test_engine.py`](https://github.com/agardelakos/traceconomics/blob/76fbdf5ebde4de130e97502ac7f2dffdeae328b6/tests/test_engine.py#L285)

- **Given** an item mapped to drop
- **When** the year is chained
- **Then** the item is left out and the rest rescaled, with full coverage
- **And** without the rule the item would be priced with its parent
