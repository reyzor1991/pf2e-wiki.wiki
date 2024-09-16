Module for handling dying condition and related logic. Auto apply/delete dying/wounded/unconscious conditions


Download link
https://drive.usercontent.google.com/download?id=1bC8VoYF4hQu65LqXhtdl6llYjlDCHhWG

Heroic Recovery Macro - Handle https://2e.aonprd.com/Rules.aspx?ID=382

<img width="547" alt="image" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/c47d0e99-e2d5-4d8f-b661-137e64df3250">


<img width="543" alt="image" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/be0b9325-555e-42d9-a973-5ae017a395c5">


Rotate token when condition is set/unset to actor
<img width="550" alt="image" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/11893df7-5e3a-4efc-ad0d-1645fc634ffe">

# Errors

If you have issue with unconscious layer (status effect) run inc console to delete it and turn off setting
`_token.actor.effects.find(a=>a.statuses.has('unconscious'))?.delete()`

Contact me via github/discord to avoid this issue in future