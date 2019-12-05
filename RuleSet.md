```yml
# Feature Overview
Type: Collection of Rules
Command: /mun rules, /st rules, /dis rules, /ck rules
Save Location: inside the datatype's config json
```

***RuleSet**s* are a new feature added in **States 1.4.0**.    
They allow every Municipality/State/District or even Chunk,    
to by "unique" - permissions wise.
- - - - -
Formely most "permissions" in states been "static".    
They been valid server-wide for every town/state the same.

RuleSet/Rules allow you to change that, and you can even name it!
- - - - -
There are 2 Rule types, the only difference in them is that one has a "value"    
and the other does not - it's only role is to authorize actions or not.

Here an example taken out of a municipality config:
```json
  "ruleset": "Standard Ruleset",
  "rules": {
    "council_vote": "INCHARGE,COUNCIL_ANY",
    "edit.blacklist": "COUNCIL_VOTE,INCHARGE",
    "invite_council": "COUNCIL_VOTE,COUNCIL_ANY",
    "invite_player": "COUNCIL_VOTE,COUNCIL_ANY",
    "kick_council": "COUNCIL_VOTE,COUNCIL_ANY",
    "kick_if_bankrupt": "COUNCIL_VOTE,INCHARGE,false",
    "kick_player": "COUNCIL_VOTE,COUNCIL_ANY",
    "open_to_join": "COUNCIL_VOTE,COUNCIL_ANY,false",
    "set.citizentax": "COUNCIL_VOTE,INCHARGE",
    "set.color": "COUNCIL_VOTE,INCHARGE",
    "set.icon": "COUNCIL_VOTE,INCHARGE",
    "set.mayor": "COUNCIL_VOTE,INCHARGE",
    "set.name": "COUNCIL_VOTE,INCHARGE",
    "set.price": "COUNCIL_VOTE,INCHARGE"
  },
```
The first 2 values in UPPERCASE are the **"Initiator"**.
1. First Initiator is the "reviser" - this one can modify this rule    
  that means, change who can revise or set a new "setter",
2. Second Initiator is the "setter" - this one can change this rule's value    
  or is authorized to execute actions bound to this rule,
3. Third is an optional value that is only present in rules with values.

### Initiators:
- INCHARGE
  - the "head" of this ruleholder
    - in a municipality it is the mayor
    - in a state - the leader
    - in a district - the district manager or/and the mayor
    - in a company - the company's manager
- COUNCIL_VOTE
  - this will trigger a vote to change a rule, which has to be    
  voted on by all **council** members
- COUNCIL_ANY
  - usable by any council member
- CITIZEN_VOTE
  - this will trigger a vote to change a rule, which has to be    
  voted on by all **citizens** or by a set date
- CITIZEN_ANY
  - usable by any citizen
- HIGHERINCHARGE
  - in case a lower instance (e.g. district) should not be able to set things
    - municipality mayor in case of districts
    - state leader in case of municipalities
- NONE
  - be wary of this one, it could get useful if you do not want anyone to use    
  a rule (e.g. command argument) at all, one example could be the rule to set    
  the new mayor (`set.mayor`), that way you can prevent the current mayor or    
  `ANY` council member to select a new mayor, so one can be choosen only via    
  the dedicated vote command for new municipality mayor/head.


**Please note: if a council consists of only one member, the vote will be skipped.**    
As such, upon creating a municipality or state, consider first to adjust all rules    
as desired, before inviting anyone into the council.
