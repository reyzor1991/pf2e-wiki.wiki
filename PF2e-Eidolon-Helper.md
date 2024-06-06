Module which sync hp handling logic between Summoner and Eidolon 

# Base steps
- Turn on option in settings

- Create eidolon (need to use [PF2e Companion Compendia](https://foundryvtt.com/packages/pf2e-animal-companions) or create actor with class eidolon)

- Choose actor(summoner)
- Target Eidolon of summoner
- Run macro "Set HP of Summoner to Eidolon"
If you get error check slug of Eidolon class
<img width="668" alt="Screenshot 2023-08-19 at 20 31 42" src="https://github.com/reyzor1991/foundry-vtt-pf2e-action-support/assets/6688366/a2e7a3ad-df05-4bd9-8d75-c5ba55d10c03">


After it, macro create linked hp bar 

When hero level ups, need to re-run macro to update hp bar


Summoner take damage when eidolon get it

https://github.com/reyzor1991/foundry-vtt-pf2e-action-support/assets/6688366/011d80eb-c6dd-4a01-b397-90bb8c55f2ca


Eidolon take damage when summoner get it

https://github.com/reyzor1991/foundry-vtt-pf2e-action-support/assets/6688366/ea3a59d3-53d6-4dfc-b4c1-8f681e0425fd


Restore HP when Rest For The Night

https://github.com/reyzor1991/foundry-vtt-pf2e-action-support/assets/6688366/b4be339a-7c83-4bde-a2e4-a5650252e1af


# Runes:

Check eidolon feats - sometimes feat provide item bonus to ac need to change type to untyped


https://github.com/reyzor1991/pf2e-wiki/assets/6688366/0b3df2d6-b70d-4f81-8a07-60832c8f7152





# Changelog

Version 0.0.13
- Fix Extend boost

Version 0.0.12
- Fix summoner of dedication

Version 0.0.11
- Support of dedication

Version 0.0.10
- Fix apply spell effect

Version 0.0.9
- Extend boost - check focus points

Version 0.0.8
- Not roll when cancel

Version 0.0.7
- Extend Boost standard DC

Version 0.0.6
- Fix issue with decreasing Frightened

Version 0.0.5
- Fix description of setting hint

Version 0.0.4
- Avoid errors when parse message

Version 0.0.3
- Avoid required dependencies issue

Version 0.0.2
- Fix issue when dismiss eidolon

Version 0.0.1
- Dying condition to summoner when eidolon down to 0 hp
- Dismiss eidolon when 0 hp(need warpgate)
- Handling of Boost Eidolon Spell
- Handling of Reinforce Eidolon Spell
- Drained Condition for Eidolon
- Summoner-Eidolon shared HP bar