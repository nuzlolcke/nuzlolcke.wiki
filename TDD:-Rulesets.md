# Rulesets

A Ruleset is a predefined set of [[Rules | TDD: Rules]] enforced by the challenge run.

Any Ruleset will be a subset of the supported rules, for instance a player and their friends might decide to do a run that contains:

* When a player loses with a champion, that champion is no longer allowed to be played in the challenge
* Players have a roster of size 3 they can choose between, and replenish that roster as champions rotate out of it

Rulesets should be tracked per [[Challenge | TDD: Challenges]], and a set of commonly-used Rulesets should be suggested to the player when starting a new Challenge.

## Storage

A Ruleset is little more than a list of Rules with a name attached to it.

```
{
    "name" : string,
    "rules": List<Rule>
}
```

Since Rulesets are developer-authored, it's unlikely at this time that a need will arise to key them on anything but their name. Additionally, it seems likely at the outset that we'll want to denormalize the rules within each individual Challenge to easily support custom rulesets.