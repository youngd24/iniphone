# LEGEND01 → INIVGWU01-01 (3845): T1 Tie Trunk + Non-Local UDP Routing

Routes calls dialed to **3600–3699** on the MERLIN LEGEND (local extensions 5xxx) out the 100D DS1 to the Cisco 3845 over a T1 CAS (E&M) tie, and back.

Status: **Working both directions** (2026-12-13).

Reference: *MERLIN LEGEND Release 6.0 System Programming* (555-660-111). Page numbers below refer to that manual.

---

## Topology

| Item | LEGEND01 | 3845 (INIVGWU01-01) |
|---|---|---|
| Interface | 100D DS1, slot 5 | T1 0/2/0 |
| Channels | Trunks 809–832 (slot/port 5/1–5/24) | `ds0-group 0` → voice-port `0/2/0:0` |
| Signaling | T1 tie emulation, TIE-PBX, Wink/Wink | `e&m-wink-start` |
| Clock | Loop (recover from 3845) | `clock source internal` |
| Cabling | T1 crossover, back-to-back | — |
| Local numbering | 5xxx | 36xx |

---

## Prerequisite

**Hybrid/PBX mode is required.** Non-local dial plans, trunk pools, and UDP routing don't exist in Key mode (pp. 1-74, 3-19, 4-401). Check under SysProgram → System → Mode.

---

## Legend procedure

### 1. DS1 type: T1, all channels tie (p. 4-89)

`LinesTrunks → LS/GS/DS1 → 5 → Enter → Type → T1 → All TIE → TIE-PBX`

- The framing and zero-code suppression must match the 3845. Legend factory: D4 / AMI-ZCS. Cisco unspecified defaults: ESF / B8ZS. Compare the Legend **DS1 Information** report against `show controllers t1 0/2/0`.
- Signaling mode: Robbed Bit (factory).

### 2. Tie trunk options (pp. 4-121 – 4-133)

`LinesTrunks → TIE Lines → <option>`

At the "Enter trunk for assignment" prompt, enter the **trunk number** (`809`) or **slot/port as `sspp`** (`0501`). Use **Next** to step through to 832.

| Option | Value | Notes |
|---|---|---|
| Direction | Two Way | Factory default |
| Intype / Outtype | Wink | Factory default. Must match Cisco `ds0-group` type. Lucent recommends Delay for R6 tandem tie trunks; Wink works fine back-to-back. |
| Inmode / Outmode | Touch-Tone | **Factory default is Rotary**; this system was already TouchTone. |
| E&M Signal | Type 1S | Left as-is |
| Dialtone | Remote | Left as-is; inbound from 3845 works |
| AnsSupvr / Disconnect | 300 ms / 300 ms | Left as-is |

Verify: **SysProgram → Print → TrunkInfo → TIE** (Tie Trunk Information report).

### 3. Put tie trunks in a pool (pp. 4-72 – 4-76)

`LinesTrunks → Pools → 891 → Enter`

- Factory tie trunk pool is **891**.
- **Use the block method**: select the Lines 801–820 block, toggle LEDs on for 809–820 → Enter; then Lines 821–840 block, toggle on 821–832 → Enter. A lit green LED means the trunk is in the pool.
- Single-line entry mode gives **no on-screen confirmation**. It just returns to the prompt.
- A trunk must be removed from its current pool before it can go into another.
- Don't give users dial access or Pool buttons for this pool (security alert, p. 4-73). Calls reach it through UDP routing only.

### 4. Switch identifier (pp. 4-82 – 4-86)

`LinesTrunks → More → UDP → SwNumBlock → 809 → Enter → 832 → Enter → 41 → Enter`

- **41–50** = non-satellite, non-LEGEND switch (fits the 3845).
- Required on private networked trunks. CO trunks stay null.

Verify steps 3 and 4: **SysProgram → Print → TrunkInfo → General** (General Trunk Information report). Trunks 809–832 should show **Pool 891** and **Extern Switch 41**.

### 5. Non-local dial plan range (pp. 3-19 – 3-23)

`SysRenumber → NonLocalUDP → 3600 → Enter → 3699 → Enter → (dial digits) 4 → Enter → (pattern) 1 → Enter`

- The **"Enter the number of dial digits for the range"** prompt is **not in the R6.0 manual**. It appears on this system's release. Enter **4** (users dial 4 digits; the 3845 expects 4).
- The system rejects the range if any local number conflicts with it.
- Verify: **Non-Local Dial Plan** report (sample p. F-11).

### 6. UDP routing: pattern 1, route 1 (pp. 4-401 – 4-412)

`Tables → UDPRouting → 1 → Enter → 1 → Enter → <option>`

Re-enter pattern 1 / route 1 for each option.

| Option | Value | Notes |
|---|---|---|
| Pool | **891** | Required |
| FRL | 0 recommended for lab | Factory 3. A call succeeds only if extension FRL ≥ route FRL. *Record the value actually set:* `____` |
| Absorb | 0 | Factory; send all 4 digits |
| Digits (other/prepend) | none | Factory; send 36xx as dialed |
| Data | Voice/Data | Factory |

---

## 3845 side (for reference)

```
controller T1 0/2/0
 clock source internal
 cablelength short 110
 description CAS DS1 T1 to LEGEND01
 ds0-group 0 timeslots 1-24 type e&m-wink-start
!
voice-port 0/2/0:0
 description Tie to LEGEND01 trunks 809-832
!
dial-peer voice 5100 pots
 description Inbound from LEGEND01 tie
 translation-profile incoming LOCAL_ROUTING
 direct-inward-dial
 port 0/2/0:0
!
dial-peer voice 5101 pots
 description Outbound to LEGEND01
 destination-pattern 5[0-4]..
 port 0/2/0:0
 forward-digits all
```

Notes:

- **Inbound peer is matched by port, with no `incoming called-number`.** On POTS legs a called-number match wins first, so a `36..` or `.` peer would capture ShadyTel PRI inbound calls and change their handling.
- **`translation-profile incoming LOCAL_ROUTING`** gives Legend callers the same busy/SIT/nina diversions as local stations. Remove it to reach the real ports.
- **Outbound pattern is `5[0-4]..`, not `5...`.** `5...` would complete on "5553" and break 555-36xx seven-digit dialing. Adjust to the Legend's actual range.
- Existing 36xx POTS/SIP/loopback peers handle termination. No changes were needed there.

---

## Verification / troubleshooting

Legend reports: Tie Trunk Information, General Trunk Information, DS1 Information, Non-Local Dial Plan.

3845:

```
show controllers t1 0/2/0
show voice port summary          ! 0/2/0:0 channels idle
debug vpm signal                 ! wink handshake
debug voip dialpeer inout        ! confirm inbound matches peer 5100
show call active voice brief
```

Other notes:

- Calls arriving over tie trunks show as outside calls on Legend displays (no calling party info; p. 3-137).
- For "silence or fast busy" on non-local calls, see the R6.1 Network Reference (555-661-150), troubleshooting chapter, p. 6-6 onward.
- After changes: back up the Legend config and `write memory` on the 3845.
