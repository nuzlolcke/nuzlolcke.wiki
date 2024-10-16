# Challenges

A "Challenge" is the single atomic unit referring to a series of games played under a given [[Ruleset | TDD: Rulesets]]. Challenges have a handful of logical components:

1. A list of users that "own" the challenge
2. A list of users participating in the challenge
3. A single ruleset
4. Optionally, a start and end timestamps

The difference between users in the first and second categories are as follows:

| Permission | Owners | Participants |
| :--------- | :------: | :------------: |
| Track progress in the challenge | ✔️ | ✔️ |
| Invite participants | ✔️ | ✔️ |
| Eject participants | ✔️ | ❌ |
| Invite and eject owners | ✔️ | ❌ |
| Change the ruleset | ✔️ | ❌ |
| Change the start and end timestamps | ✔️ | ❌ |
| Delete the challenge | ✔️ | ❌ |