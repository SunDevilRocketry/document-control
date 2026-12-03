# Liquids Dashboard Requirement Test Summary

Generated: 2026-12-02T22:50:46.837Z

| Test case | Requirements | Status |
| --- | --- | --- |
| defaults mass flow to kg/s and converts from the internal g/s value | Unmapped | PASS |
| tracks severity and presents off-nominal alerts | RQ.NLFS.00019, RQ.NLFS.00020 | PASS |
| exposes configurable units, theme, and alert audio | RQ.NLFS.00035, RQ.NLFS.00036, RQ.NLFS.00037, RQ.NLFS.00038 | PASS |
| restores saved user settings between mounts | RQ.NLFS.00039 | PASS |
| indicates when telemetry exceeds its allowed age | FC.NLFS.LD.2, FC.NLFS.LQDDAQ.2 | PASS |
| shows an abort recommendation after an HTTP 500 data failure | FC.NLFS.LD.2, FC.NLFS.LQDDAQ.1 | PASS |
| displays the API as disconnected after connection loss | FC.NLFS.LD.2, FC.NLFS.LQDDAQ.2 | PASS |
| recommends a manual abort when a LabJack control command fails | FC.NLFS.LD.3 | PASS |
| renders all P&ID controls and sends abort | RQ.NLFS.00004, RQ.NLFS.00007 | PASS |
| highlights abort when the valve state is not safe | RQ.NLFS.00009 | PASS |
| pauses or resumes the fire according to its state | Unmapped | PASS |
| warns when the fire pauses inside the ignition window | Unmapped | PASS |
| restores valves while paused and resumes only on request | Unmapped | PASS |
| blocks valve commands while /status reports the DAQ unhealthy | Unmapped | PASS |
| disables actuators LQD-DAQ reports as unwired | Unmapped | PASS |
| simulates LOx Main movement for 1.5 seconds without a live DAQ source | Unmapped | PASS |
| shows a live main valve's motion and position from the DAQ | Unmapped | PASS |
| debounces an off-photogate main and raises a warning after 400 ms | Unmapped | PASS |
| blocks valve commands while DAQ data is stale | Unmapped | PASS |
| skips the DAQ abort only in mock-only mode | Unmapped | PASS |
| preserves a snapshot of mock valve state while connected and restores it on disconnect | Unmapped | PASS |
| formats readings with precision based on their displayed magnitude | Unmapped | PASS |
| manages and reports the LQD-DAQ connection | RQ.NLFS.00012, RQ.NLFS.00040, RQ.NLFS.00013 | PASS |
| nudges a main toward open or closed and shows its photogate | Unmapped | PASS |
| reports CSV recording status without a recording control | Unmapped | PASS |
| exposes valve output state and status-colored readings | RQ.NLFS.00004, RQ.NLFS.00005, RQ.NLFS.00006 | PASS |
| renders the three required rolling charts | RQ.NLFS.00014, RQ.NLFS.00042, RQ.NLFS.00043, RQ.NLFS.00044 | PASS |
| gives immediate moving feedback and disables a moving valve | RQ.NLFS.00010, RQ.NLFS.00011 | PASS |
| animates connected main-valve opening and closing directions | Unmapped | PASS |
| derives the step start from its earliest action and finds ignition T+0 | Unmapped | PASS |
| converts GUI time back to DAQ time | Unmapped | PASS |
| uses dashboard names when describing DAQ actions | Unmapped | PASS |
| labels normally-open valves by how they move | Unmapped | PASS |
| rejects malformed sequences or sequences without ignition T+0 | Unmapped | PASS |
| shows ignition-relative step times and follows the DAQ stream timer | Unmapped | PASS |
| keeps FIRE and STOP as separate actions | Unmapped | PASS |
| interpolates the live timer between SSE time samples | Unmapped | PASS |
| posts timer edits in the DAQ timebase only while the DAQ timer is paused | Unmapped | PASS |
| shows a normally-open valve closed when energised and open when not | Unmapped | PASS |
| applies DAQ valve state on connect and holds it on disconnect when requested | Unmapped | PASS |
| resets to the no-source state when preservation is disabled | Unmapped | PASS |
| uses the DAQ tc0 reading and status for inlet temperature | Unmapped | PASS |
| propagates source status to derived flow and mixture readings | Unmapped | PASS |
| maps PTs to their cart roles, converts thrust to newtons, and ignores photogates | Unmapped | PASS |
| uses the most severe configured source status for mixture ratio | Unmapped | PASS |
