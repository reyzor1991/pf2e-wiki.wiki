Module contains few feature to improve Party Sheet

# Roll template
Create roll template when click on skill secret if Meta/Ctrl) (copy check if Shift)

https://github.com/reyzor1991/pf2e-wiki/assets/6688366/58bc0bdc-a33a-4951-9e10-e79e0115b92f

# z-Scatter deposit tokens

# Health Estimate
<img width="404" alt="Screenshot 2023-10-24 at 19 19 05" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/186be4f2-12e9-49d8-a907-53f30fee7969">

# Hide Wealth from PCs
<img width="217" alt="Screenshot 2023-10-24 at 19 23 02" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/007a3d0e-7597-4b49-83b8-00bf17038758">

# Button for create encounter for party
<img width="291" alt="Screenshot 2023-10-24 at 19 23 46" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/cb438dd7-5452-4ea1-856f-77e46ae10f69">

# Buttons to call Travel Duration Calculators
<img width="213" alt="Screenshot 2023-10-24 at 19 25 09" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/6045a096-95c0-4dc0-9415-8a93af5551e8">

# Add leader in party sheet
<img width="708" alt="Screenshot 2023-10-24 at 19 26 04" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/6de91aa2-f8ce-4805-9288-126e748cd82f">

# Subsystems
<img width="497" alt="Screenshot 2023-10-24 at 19 27 32" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/665b2c9d-b9d1-4fb0-a8ab-731b41665e9e">

<img width="743" alt="Screenshot 2023-10-24 at 19 27 08" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/575ffc3a-d0ce-4451-9c5a-fe454db4d773">

# Show Actor Effects
<img width="723" alt="Screenshot 2023-10-24 at 19 29 18" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/3b199b2a-17c5-486c-ac3c-33bace168881">

# Food/Water Tracker
<img width="195" alt="Screenshot 2023-10-24 at 19 30 20" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/93cad6e3-132d-4927-9aca-c849e820e619">

# Party Sharing

https://github.com/reyzor1991/pf2e-wiki/assets/6688366/c89e9243-b928-4a74-ac65-ac631174817d

# Print inventory
<img width="518" alt="Screenshot 2023-10-24 at 19 32 51" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/ae4a3012-b72b-4bab-9c96-19fce974b666">

# Max Bulk for Party Sheet
<img width="547" alt="Screenshot 2023-10-24 at 19 34 11" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/a8d23a88-99c9-4d9f-a466-69869e001f52">

<img width="514" alt="Screenshot 2023-10-24 at 19 34 52" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/491e4820-9f1f-42ba-968f-a1f9e88b7ed2">

# Inline Influence checks
```@Check[type:diplomacy|dc:33|traits:action:influence,npc-name:NPC 1]{Make impression on an NPC 1}```

```@Check[type:diplomacy|dc:15|traits:action:chases,npc-name:Sajan]{Sajan scares crowd}```

- action:influence - necessary to trigger skill check
- npc-name:NPC 1 - necessary to write to subsystem npc name

Points of result

    criticalFailure: -1
    failure: 0
    success: 1
    criticalSuccess: 2

# Damage All
<img width="313" alt="Screenshot 2024-01-08 at 10 08 53" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/3b9365ee-0d77-4c6f-8e80-b9ee6edd3c0b">

# Achievements
<img width="508" alt="Screenshot 2024-01-10 at 14 31 42" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/6a98a49a-f43a-4653-ad52-36177f6ec154">


<img width="718" alt="Screenshot 2024-01-10 at 12 41 42" src="https://github.com/reyzor1991/pf2e-wiki/assets/6688366/ffd29ff1-60e6-45a2-b2bb-6009f4872e28">


# Changelog

Version 0.0.55
-  Add Achievements

Version 0.0.54
-  Damage all button

Version 0.0.53
-  Prepare senses to new release 
-  Health Estimate - show HP/SP as combined label

Version 0.0.52
-  Fix showing effects

Version 0.0.51
-  Fix add to combat

Version 0.0.50
-  Fix inventory css

Version 0.0.49
-  Change logic of Inline sub-system checks

Version 0.0.48
-  Show stamina in party sheet
- Add tooltip to hp/sp values

Version 0.0.47
-  New print option (show price), print loot actor

Version 0.0.46
-  Hide information about race/class/sex at Party sheet (setting option) 

Version 0.0.45
-  Focus points / Spell Info (setting option)

Version 0.0.44
-  Improve css Focus points

Version 0.0.43
-  Show Focus points / Spell Info in party sheet

Version 0.0.42
-  Fix css

Version 0.0.41
-  Fix reroll Influence checks

Version 0.0.40
-  Inline Influence checks

Version 0.0.39
-  Avoid errors during migration

Version 0.0.38
-  Show only used subsystems, sort subsystem records
-  Added Party Members to Created Encounter

Version 0.0.37
-  Max Encumbered. Not add items behaviour (setting option)

Version 0.0.36
-  Add Subsystems

Version 0.0.35
-  Add Infiltration Sub system. Click pregen button to generate fields

Version 0.0.34
-  Add Max Bulk for Party Sheet. Notify about Encumbered

Version 0.0.33
-  Avoid pregen rewriting

Version 0.0.32
-  Add Reputation pregen for Blood Lord

Version 0.0.31
-  Share items fix

Version 0.0.30
-  Share items fix

Version 0.0.29
-  Fix extended Print inventory

Version 0.0.28
-  Print inventory - add rarity, traits, description

Version 0.0.27
-  New feature - print inventory (First stage)

Version 0.0.26
-  Fix collapsed tab Party Sharing

Version 0.0.25
-  Party Sharing update style

Version 0.0.24
-  Party Sharing - add party actor to list

Version 0.0.23
- Add Party Sharing support(tested/few issues) Thank you Apostol Apostolov for idea 

Version 0.0.22
- Add Food/Water Tracker

Version 0.0.21
- Add Effects

Version 0.0.20
- Add Reputation Subsystem 

Version 0.0.19
- Make rollable buttons in Actor section

Version 0.0.18
- Add leader in party sheet

Version 0.0.17
- Easy Version of Travel Duration Calculator 

Version 0.0.16
- Button to call Travel Duration Calculator 

Version 0.0.15
- Button for create encounter for party

Version 0.0.14
- Hide Wealth from PCs

Version 0.0.13
- DC based on average lvl of party

Version 0.0.12
- Return z-Scatter
- Change logic creating of checks (secret if Meta/Ctrl) (copy check if Shift)
- Health Estimate fix

Version 0.0.11
- Delete encumbrance
- Delete deposit PC Tokens

Version 0.0.10
- Upgrade circle method
- Add free space method

Version 0.0.9
- Prompt window for choice drop method
- Check wall collision

Version 0.0.8
- Secret Skill template when click shift

Version 0.0.7
- When deposit PC Tokens from Party Token - use z-Scatter

Version 0.0.6
- When deposit PC Tokens from Party Token - use circle method

Version 0.0.1-5
- Create secrets roll template when click on skill
- Health Estimate - replace HP to label and use gradient color
- Add Party Sheet To Inventory Encumbrance of Party Actor