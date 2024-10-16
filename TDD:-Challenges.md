# Challenges

A "Challenge" is the single atomic unit referring to a series of games played under a given [[Ruleset | TDD: Rulesets]]. Challenges have a handful of logical components:

1. A distinguishing (user-specified) name for the challenge
2. A list of users that "own" the challenge
3. A list of users participating in the challenge
4. A single ruleset
5. Optionally, a start and end timestamps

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

## Storage

Challenges will be stored in a database by UUID, and logically be a blob with the following shape:

```
{
    "id": UUID,
    "description": string,
    "owners": List<RiotPUUID>,
    "participants": List<RiotPUUID>,
    "ruleset": Ruleset,  # which is itself basically just a List<Rule>
    "begin": Optional<datetime>,
    "end": Optional<datetime>    
}
```

