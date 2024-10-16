# Rulesets

A Ruleset is a predefined set of rules enforced by the challenge run. Consider the following rules:

* When a player loses with a champion, that champion is no longer allowed to be played in the Challenge
* When a player dies a total of X times with a champion, that champion is no longer allowed to be played in the Challenge
* Players must choose a single champion to play in every game until it is eliminated
* Players have a roster of size N they can choose between
* Players have a roster of size N they can choose between, and replenish that roster as champions rotate out of it

Any Ruleset will be a subset of the supported rules, for instance a player and their friends might decide to do a run that contains:

* When a player loses with a champion, that champion is no longer allowed to be played in the challenge
* Players have a roster of size 3 they can choose between, and replenish that roster as champions rotate out of it

Rulesets should be tracked per Challenge, and a set of commonly-used Rulesets should be suggested to the player when starting a new Challenge.