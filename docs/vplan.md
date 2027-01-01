# Verification Plan - Synchronous FIFO (v1)

## 1. Parameters & Interface
- `DATA_WIDTH = 8`, `DEPTH = 8`
- Signals: `clk`, `rst_n` (active-low, synchronous), `wr_en`, `wdata`, `rd_en`, `rdata`, `full`, `empty`
- Read latency: Registered output (1 clock cycle after accepted read)

## 2. Key Corner-Case Rules
- **Write when `full == 1`:** Blocked (ignored), even if `rd_en == 1` on the same cycle.
- **Read when `empty == 1`:** Blocked (ignored); `rdata` holds its previous value.
- **Simultaneous `wr_en == 1` and `rd_en == 1`:**
  - At `empty`: write accepted, read blocked (`count` increases by 1).
  - At `MID` (not full, not empty): both accepted (`count` unchanged).
  - At `full`: read accepted, write blocked (`count` decreases by 1).

## 3. Feature List
| ID  | Feature                  | Expected Behavior                                      |
|-----|--------------------------|--------------------------------------------------------|
| F01 | Reset & on-the-fly reset | After `rst_n=0` at posedge `clk`: `empty=1`, `full=0`, `rdata=0` |
| F02 | FIFO ordering            | Data read matches exact order written                  |
| F03 | Full & Empty flags       | `full=1` at DEPTH entries; `empty=1` at 0 entries      |
| F04 | Overflow & Underflow     | Ignored without corrupting stored data or pointers     |
| F05 | Simultaneous Read/Write  | Follows the 3 rules in Section 2                       |
| F06 | Functional Coverage      | Hit EMPTY/MID/FULL crossed with `{wr_en, rd_en}`       |

