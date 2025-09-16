Settings of module

<img width="775" alt="image" src="https://github.com/user-attachments/assets/700c7951-e1bb-479d-8730-a50bdbeb3b9c" />


# Manage Rule Settings

<img width="700" alt="image" src="https://github.com/user-attachments/assets/d7183afb-100c-4043-b4dd-df2f594e1231" />

- Rules grouped by types
- Possibility to activate/deactivate all rules
- Possibility to activate/deactivate specific rules 
- Possibility to activate/deactivate by group 
- Possibility to activate suggested rules
- Filter rules


# Roll Settings Menu

<img width="550" alt="image" src="https://github.com/user-attachments/assets/078040a9-c426-40eb-967f-bfb29d3c6ab2" />


# Hide Roll Menu

<img width="549" alt="image" src="https://github.com/user-attachments/assets/2d818fa9-6fc4-4292-aa9b-1c2260932d84" />

- Set roll as blind based on settings


# Incapacitation Roll Menu

<img width="550" alt="image" src="https://github.com/user-attachments/assets/cb3a8025-b095-4ada-b704-11f03fe8d66d" />

- Logic for overriding Incapacitation rules


# Combat Settings Menu

<img width="552" alt="image" src="https://github.com/user-attachments/assets/a24ca1d3-6969-40d7-8c40-c44861246db4" />

# Additional settings menu

<img width="552" alt="image" src="https://github.com/user-attachments/assets/fccc6ef6-d405-4d29-bd4b-25a6a1200e6e" />



# Create own rules

Open Game Settings -> PF2e Automations Patreon V3 -> Manage Rule Settings

<img width="705" height="441" alt="image" src="https://github.com/user-attachments/assets/e4d54e6f-5e8d-4b08-8589-ed8445e34d5f" />

Click Create Rule

<img width="509" height="391" alt="image" src="https://github.com/user-attachments/assets/a6dad80b-9c1f-40d7-8554-be9984c5d0e3" />

Fill fields

* Group - one of value : action,feat,spell,equipment,npc,other.   Unknown group name will be moved to Other tab
* Name - name of Rule for fast search
* Labels - any traits that related to this rule - for fast search (Not implemented)
* Source - link to item from compendium, to know related item for this rule


After it need to Add base/complex rule and save rule
Then need to active rule and reload game


BASE RULE

* Range - value of radius for specific type of target (for now only Ally within range)
* Target - specific logic of rule
* Trigger type - type of message for this rule

* * attack-roll
* * impulse-attack-roll
* * damage-roll
* * damage-taken
* * healing-taken
* * skill-check
* * perception-check
* * use
* * postInfo
* * create-item
* * delete-item
* * pre-delete-item
* * pre-update-item
* * start-turn
* * end-turn
* * spell-cast
* * saving-throw
* * self-effect

* Value - link to item / or name of condition
* * frightened
* * stunned 2
* * Compendium.pf2e.feat-effects.Item.1dxD3xsTzak6GNj5

* Predicate - list of restrictions for filtering messages

Example 
```
[{
    "or": [
        "outcome:failure",
        "outcome:criticalFailure"
    ]
}]
```


Example

<img width="732" height="452" alt="image" src="https://github.com/user-attachments/assets/771f9c64-9f2f-4255-b9f7-feedb3b4403b" />



CONPLEX RULE
would be later