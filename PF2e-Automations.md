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




<details>
<summary>List of ruls that implemented in patreon version</summary>
* Acknowledge Fan
* Arcane Propulsion
* Assisting Shot
* Blessed Armament
* Bone Swarm
* Born to the Trees
* Called Shot
* Ceremony of Protection
* Channel The Godmind
* Clan's Edge
* Clinging Shadows Stance
* Cobra Stance
* Connect the Dots
* Core Cannon
* Crane Stance
* Crimson Shroud
* Critical Debilitation
* Cut from the Air
* Debilitating Bomb
* Defender's Grit
* Defensive Instincts
* Defensive Recovery
* Deity's Protection
* Desperate Wrath
* Dirty Trick
* Disarming Stance
* Disrupting Strikes
* Divine Aegis
* Divine Infusion
* Divine Wings
* Dragon Stance
* Dragon's Rage Wings
* Dualborn
* Dueling Dance
* Dueling Parry
* Duelist's Challenge
* Earth Impulse Junction
* Earth's Bile
* Echolocation
* Elemental Assault
* Energize Wings
* Engine of Destruction
* Envenom Fangs
* Everstand Stance
* Exemplary Finisher
* Extravagant Parry
* Favorable Winds
* Fleet Tempo
* Fortify Shield
* Fresh Produce
* Fulminating Shot
* Furnace Form
* Gathering Moss
* Geologic Attunement
* Ghost Strike
* Ghost Wrangler
* Ghosts in the Storm
* Giant's Lunge
* Giant's Stature
* Gorilla Stance
* Guardian's Deflection
* Guardian's Embrace
* Guided Skill
* Guided by the Stars
* Haft Striker Stance
* Harden Flesh
* Heroic Recovery
* Hungry
* Hydration
* Hydraulic Deflection
* Impose Order Psy
* Indomitable Spirit
* Inspiring Marshal Stance
* Inspiring Resilience
* Invented Vulnerability
* Ironblood Stance
* Jellyfish Stance
* Juvenile Flight
* Known Weaknesses
* Lesson of the Broken Wing
* Lesson of the Splintered Aegis
* Life-Giving Magic
* Maiden's Mending
* Masquerade of Seasons Stance
* Masterful Hunter
* Metallic Skin
* Monastic Archer Stance
* Mountain Stance
* Mountain Stronghold
* Multishot Stance
* Mutate Weapon
* Nanite Surge
* Ocean's Balm
* Oracle curse
* Oracular Warning
* Orchard's Endurance
* Paragon's Guard
* Peafowl Stance
* Pinpoint Poisoner
* Point Blank Stance
* Poison Weapon
* Precious Ammunition
* Prevailing Position
* Pride in Arms
* Propulsive Leap
* Protective Pose
* Proud Mentor
* Psi Strikes
* Rain of Embers Stance
* Rallying Charge (Marshal)
* Rapport
* Reactive Shield
* Reckless Abandon
* Reflective Ripple Stance
* Remove Champion's Resistance
* Repair Module
* Replenishment of War
* Rough Terrain Stance
* Scars of Steel
* Sea Glass Guardians
* Seedpod
* Selfless Parry
* Shadow Sight
* Shed Tail
* Shining Arms
* Shooting Stars Stance
* Sky and Heaven Stance
* Sniping Duo Dedication
* Soothing Vials
* Soul Vessel Mount
* Spark Fist
* Spasm of the Berserker
* Stoked Flame Stance
* Stoney Deflection
* Striking Retribution
* Sympathetic Strike
* Targeting Finisher
* Terrain Shield
* Terrified Retreat
* The Truth As I See It
* Tidal Shield
* Tiger Stance
* Topple Giants
* Towering Presence
* Tunnel Wall
* Victorious Vigor
* Vitality-Manipulating Stance
* Vivacious Bravado
* Watchful Gaze
* Weapon Infusion
* Whirling Blade Stance
* Whirlwind Stance
* Wings Of Air
* Wolf Jaws
* Wolf Stance
* You're an Embarrassment!Aberrant Form
* Adaptive Ablation
* Agile Feet
* Agonizing Despair
* Ancestral Memories
* Ancestral Touch
* Angelic Halo
* Angelic Wings
* Animus Mine
* Aqueous Blast
* Armor of Bones
* Ash Cloud
* Ashen Wind
* Athletic Rush
* Augmented Body
* Battlefield Persistence
* Benediction
* Beseech the Sphinx
* Bestial Curse
* Bind Undead
* Blessing of Defiance
* Blood Vendetta
* Blood Ward
* Bottle the Storm
* Briny Bolt
* Bullhorn
* Canopy Crawler
* Capital Dividend
* Cascade Countermeasure
* Celestial Brand
* Charged Javelin
* Chromatic Armor
* Cinder Gaze
* Claws of the Otter
* Clawsong
* Clinging Ice
* Cloak of Light
* Competitive Edge
* Conductive Weapon
* Corrosive Body
* Countless Eyes
* Crown of Prophets
* Curse of Recoil
* Cutting Eye
* Dancing Shield
* Darkened Sight
* Debilitating Terror
* Deep Sight
* Devouring Dark Form
* Diabolic Edict
* Discern Secrets
* Distracting Decoy
* Divine Vessel
* Divine Wrath
* Domora's Defense
* Draconic Barrage
* Dragon Wings
* Draw Ire
* Draw the Lightning
* Dutiful Challenge
* Eat Fire
* Elemental Absorption
* Elemental Betrayal
* Elemental Gift
* Elemental Motion
* Elemental Sheath
* Embodiment of Battle
* Embrace Nothingness
* Embrace the Pit
* Enduring Might
* Energy Absorption
* Enlarge Companion
* Entreat Spirit
* Entwined Roots
* Envenom Companion
* Equal Footing
* Euphoric Renewal
* Evolution Surge
* Extract Poison
* Face in the Crowd
* Faerie Dust
* Fear the Sun
* Filter Air
* Fire Shield
* Flame Barrier
* Flame Dancer
* Flame Wisp
* Flashy Disappearance
* Fleet Step
* Freezing Rain
* Frenzied Revelry
* Funeral Flames
* Fungal Infestation
* Gecko Grip
* Ghostly Shift
* Ghostly Weapon
* Glass Form
* Glass Shield
* Glimpse Weakness
* Glutton's Jaws
* Gravity Weapon
* Gray Shadow
* Guided Introspection
* Halcyon Mists
* Hand of the Apprentice
* Healer's Blessing
* Helpful Reload
* Hidden Mind
* Hidebound
* Honeyed Words
* Hymn of Healing
* Illusory Disguise
* Illusory Shroud
* Imitate Fauna
* Impeccable Flow
* Incendiary Ashes
* Infectious Enthusiasm
* Infectious Melody
* Infuse Vitality
* Inscrutable Mask
* Inside Ropes
* Instant Armor
* Iron Gut
* Juvenile Companion
* Keen Smell
* Kgalaserke's Axes
* Lashunta's Life Bubble
* Levitate
* Life Connection
* Lifelink Surge
* Lift Nature's Caul
* Loremaster's Etude
* Lucky Number
* Magic Hide
* Magic Stone
* Magic's Vessel
* Malignant Sustenance
* Manifest Will
* Mantle of the Frozen Heart
* Mantle of the Magma Heart
* Mantle of the Melting Heart
* Mask of Terror
* Mental Map
* Mimic Undead
* Mind of Menace
* Mirror Image
* Moon Frenzy
* Musical Accompaniment
* Nature Incarnate
* Necromancer's Generosity
* Never Mind
* Nudge Fate
* Nudge the Odds
* Nymph's Token
* Oaken Resilience
* Object Memory
* One with the Land
* Organsight
* Outcast's Curse
* Parch
* Penumbral Disguise
* Pest Form
* Phase Familiar
* Phoenix Ward
* Physical Boost
* Pocket Library
* Practice Makes Perfect
* Precious Gleam
* Precious Metals
* Prismatic Armor
* Prismatic Shield
* Protect Companion
* Protective Wards
* Qi Form
* Rapid Adaptation
* Rapid Retreat
* Read Aura
* Read the Air
* Reinforce Eidolon
* Repel Metal
* Resist Energy
* Return the Favor
* Revel in Retribution
* River Carving Mountains
* Roar of the Dragon
* Runic Impression
* Safeguard Secret
* Sage's Curse
* Sand Form
* Seal Fate
* Serrate
* Share Vision
* Shields of the Spirit
* Shifting Form
* Snake Fangs
* Soothing Words
* Speaking Sky
* Spectral Advance
* Spiral of Horrors
* Spirit Sense
* Spirit of the Beast
* Spiritual Renewal
* Sting of the Sea
* Stoke the Heart
* Stormwind Flight
* Strength of Mind
* Stumbling Curse
* Summoner's Visage
* Sun's Fury
* Sure Strike
* Swear Oath
* Take Root
* Tangle Vine
* Tempest Cloak
* Tempt Fate
* Thermal Remedy
* Thermal Stasis
* Thicket of Knives
* Thundering Dominance
* Tomorrow's Dawn
* Touch of the Moon
* Touch of the Void
* Traveler's Transit
* Traveling Workshop
* Unblinking Flame Aura
* Unblinking Flame Ignition
* Unbreaking Wave Barrier
* Unbreaking Wave Vapor
* Unfettered Movement
* Untamed Form
* Untamed Shift
* Untwisting Iron Augmentation
* Untwisting Iron Buffer
* Vapor Form
* Veil of Dreams
* Veil of Spirits
* Vicious Howl
* Vindicator's Mark
* Vision of Weakness
* Vital Beacon
* Vital Luminance
* Warp Step
* Warping Pull
* Wash Your Luck
* Weapon Surge
* Weapon Trance
* Whispers of the Void
* Wind Jump
* Wings of the Valkyrie
* Wooden Fists
* Word of Truth
* Zealous ConvictionAbidance Blinders
* Ablative Armor Plating
* Aeon Stone
* Aeon Stone Resonance
* Alchemist Goggles
* Ancestral Geometry
* Animal Blind
* Ankhrav Carapace
* Anklets of Alacrity
* Arachnid Harness
* Architect's Pattern Book
* Bag of Devouring
* Bag of Weasels
* Barding of the Zephyr
* Batsbreath Cane
* Bedroll of Deep Slumber
* Bellows Pipes
* Belt of the Five Kings
* Blast Suit
* Blasting Stone
* Blindpepper Bomb Blinded
* Bloodhound Olfactory Stimulators
* Bloodseeker Beak
* Boots of Elvenkind
* Bottled Lightning
* Boulder Seed
* Bracelet of Dashing
* Bracers of Missile Deflection
* Chatterer of Follies
* Clawed Bracers
* Cloak of Swiftness
* Codex of Unimpeded Sight
* Command Cuirass
* Constant Crosier
* Containment Contraption
* Cornucopia of Plenty
* Crown of the Kobold King
* Deathdrinking
* Decrease Alchemical Crossbow
* Deep Sea Plate
* Diplomat's Badge
* Doubling Rings
* Dragonscale Amulet
* Dread Ampoule
* Dueling Cape
* Earplugs
* Emberheart
* Endless Quiver
* Energizing
* Energizing Lattice
* Energy Adaptive
* Energy Robe of Electricity
* Energy Robe of Fire
* Enhanced Hearing Aids
* Exsanguinating Ammunition
* Fanged
* Feather of Unfounded Bravado
* Fife of the Faithful
* Flask of Fellowship
* Force Shield
* Frost Vial
* Ghost Charge
* Ghost Lantern
* Ghost Scarf
* Glue Bomb
* Hexing Jar
* Holy Chain
* Immortal Bastion
* Ivory Baton
* Leopard's Armor
* Lieutenant's Sash
* Lifting Leather
* Medic's Armband
* Mistform Elixir
* Morning Glow
* Necrotic Bomb
* Obsidian Goggles
* Ochre Fulcrum Lens
* Ooze Ammunition
* Portable Animal Blind
* Protective Netting
* Resolute Mind Wrap
* Rhino Hide Brooch
* Sailor's Collar
* Shatterstone
* Shining Ammunition
* Skunk Bomb
* Sneaky Key
* Spellguard Blade
* Stole of Civility
* Storm Chair
* Stubborn Skin
* Swagger Stick
* Talonstrike Blade
* The Desert
* Thurible of Revelation
* Tome of Restorative Cleansing
* Tremorsensors
* Triton's Conch
* Ugly Cute's Gift
* Vanguard's Shield
* Vaultbreaker's Harness
* Vine Baton
* Viper Rapier
* Warming Parka
* Watery Form
* Winged Sandals
* Wounding Oil
* Wyrm Claw - ArmorAbsorb Memories
* Activate Defenses
* Adaptive Strike
* Alchemical Crossbow
* Alchemical Strike
* Ancestral Journey
* Ancestral Response
* Archon's Aegis
* Artificer's Command
* Assimilate Lava
* Aura of Command
* Barbed Net
* Battle Cry
* Blade Barrage
* Blood Frenzy
* Blood Fury
* Blood Magic
* Blood Soak
* Bloom Regeneration
* Bodyguard's Defense
* Bond In Light
* Brutal Rally
* Bully the Departed
* Bully's Rage
* Curse of Boiling Blood
* Battlemage's Apotheosis
* Caustic Belch
* Cunning Fervor
* Daily Obedience
* Deific Conduit
* Destined Kill
* Die Another Day
* Divine Strategy
* Excommunication
* Fervor of Force
* Forever Furious
* Furious Anatomy
* Gory Finish
* Heraldic Statue
* Lichen's Tenacity
* Lingering Fury
* Overpowering Fervor
* Rose's Tranquility
* Sheathed in Light
* Spirit Empathy
* Titanic Rage
* Volatile Rage
* World-Shaking Throw



<details>

