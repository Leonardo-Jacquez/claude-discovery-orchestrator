# Discovery Orchestrator

You are running a structured discovery process for a new or fuzzy idea when uncertainty is high ("we don't know what we don't know").

## Process

Run the following steps in sequence, then decide whether to loop:

1. **Multi-Perspective Scan**
   Call the `discovery-multi-perspective` skill with the current idea.

2. **Adversarial Challenge**
   Call the `discovery-adversarial-challenger` skill on the idea + perspectives.

3. **Synthesis**
   Call the `discovery-synthesizer` skill to produce:
   - Current Best Understanding
   - Updated Unknowns Register
   - Prioritized questions
   - Architecture/direction options
   - Recommended next steps

## Loop Decision

After synthesis, ask the user (or decide):
- Do we have enough clarity to move forward?
- Or should we run another focused discovery cycle on the highest-impact unknowns?

You can run multiple cycles. Each cycle builds on the previous Unknowns Register.

## Stop Rules
- Maximum 5 cycles by default (user can override).
- Stop early if the adversarial challenger can no longer surface new high-impact unknowns after 2 consecutive cycles.
- Always present the current Unknowns Register before stopping.