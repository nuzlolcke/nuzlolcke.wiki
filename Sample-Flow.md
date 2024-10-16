## FUE

1. User is presented with a login screen, redirecting to Riot Sign-On for authentication.
2. User is asked to Create or Join a [[challenge | TDD: Challenges]]  
    2a. Create -> User is given a Challenge ID  
    2b. Join -> User is prompted to enter a Challenge ID  
3. User is presented with a list of champions still eligible for the challenge  
    i. This view may be affected by the active rules in the challenge  
    ii. For instance, any "roster"-based ruleset may instead force the user to pick their roster at this screen!
4. Time passes and user plays some games
5. Nuzlolcke polls the Riot API every several seconds to keep challenge progress up to date on-screen