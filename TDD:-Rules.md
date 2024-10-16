# Rules

A "Rule" is a single restriction enforced by a Challenge. For groups of such Rules, see [[Rulesets | TDD: Rulesets]]

## Examples

* When a player loses with a champion, that champion is no longer allowed to be played in the Challenge
* When a player dies a total of X times with a champion, that champion is no longer allowed to be played in the Challenge
* Players must choose a single champion to play in every game until it is eliminated
* Players have a roster of size N they can choose between
* Players have a roster of size N they can choose between, and replenish that roster as champions rotate out of it

## Storage

A Rule object will contain a UUID for a primary key, a description, a version number (to support loading old databases with new versions of the software with different rule implementations and vice versa), and a params blob for arbitrary data to support things like the "N" in "Roster of size N."

```
{
    "id": UUID,
    "description": string,
    "version": semver_string,
    "params": { ... arbitrary blob interpreted at runtime ... }
}
```

## Versioning

Because Rules themselves are the most highly-customized behavior in the Nuzlolcke, writing custom behavior for each rule seems like the way to go. Some rules can be parameterized (for instance: "How many losses before a champion is eliminated" with a default of 1), but app behavior pursuant to each rule must be custom-implemented, therefore any attempt to express them in some sort of DSL seems foolhardy at this early juncture.

However, since implementations might vary over time as bugs are fixed and written, and since Challenges should behave consistently between application versions, rules in a Challenge should be versioned to dispatch to the correct behavior within Nuzlolcke. This will also allow a version of Nuzlolcke to load data from a source that contains a rule invalid for that version of the application without experiencing unexpected behavior. A [[Challenge | TDD: Challenges]] will have a logical version number equal to the highest version of its constituent rules, and if the loading Nuzlolcke application is too old to run a Challenge then a user-facing message should be displayed. That message could be tweaked if the application is only off by a patch version (consider: Challenge 1.2.3, Nuzlolcke 1.2.1 likely would work, barring some bug fixes that might make a rule behave poorly but not non-functionally).