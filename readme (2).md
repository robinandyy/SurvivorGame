Meagan Mann 20mmm27@queensu.ca
Robin Andersen 19risa@queensu.ca
# Survivor Domain

## Overview
This domain models a social deduction game where agents:
- Can have a hidden idol.
- Form alliances (true or one-sided).
- Distrust other agents.
- Declare vote intentions (truthfully or deceptively).
- Cast public votes.

## Actions
1. `tell-truth-about-idol` – Tell another agent you have an idol.
2. `lie-about-idol` – Lie to another agent about your idol.
3. `give-idol` – Transfer your idol to another agent.
4. `create-vote-intent` – Set your voting intention.
5. `tell-truth-vote-intent` – Tell another agent your real vote.
6. `lie-about-vote-intent` – Lie to another agent about your vote.
7. `cast-vote` – Publicly cast your vote.
8. `create-true-alliance` – Form a mutual alliance.
9. `create-one-sided-alliance` – Create a one-sided alliance.

