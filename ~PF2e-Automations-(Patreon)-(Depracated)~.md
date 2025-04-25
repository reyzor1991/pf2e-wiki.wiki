Module is Depracated. Need to use PF2e Automations Patreon V3

# Module for automate action/feats/spells.

Apply effect/condition automatically, when fail saving throw/crit specialization/cast spell.

When module was installed, need to press Sync Rules button to apply new rules to system

<img width="545" alt="Screenshot 2024-03-12 at 17 29 59" src="https://github.com/reyzor1991/pf2e-automations/assets/6688366/2e5cc7fb-3452-4a07-8dd4-2395cee21f81">

<img width="998" alt="Screenshot 2024-03-12 at 17 30 10" src="https://github.com/reyzor1991/pf2e-automations/assets/6688366/a1fddfe5-0d2c-4b87-9f24-d6353f335fdc">



https://github.com/reyzor1991/pf2e-wiki/assets/6688366/ecf98ff9-9c70-4b6e-89a2-9fa433a6162f




Example how to add own handler
```
Hooks.on('ready', function () {
    if (game?.pf2eautomations?.registerMessageCreateHandler) {
        game.pf2eautomations.registerMessageCreateHandler('bane-test', async (message) => {
            console.log('handling banes spell');
        })
    }
});
```

### List of features:



<details>
<summary>Attacks</summary>

* Aqueous Blast
* Braggart Exemplary Finisher
* Briny Bolt
* Decrease Alchemical Crossbow Missed Attacks
* Glue Bomb
* Rooting Rune
* Shining Ammunition
* Wolf Jaws

</details>

<details>
<summary>Damage</summary>

* Bloodthirsty Rune
* Bottled Lightning
* Boulder Seed
* Crushing Rune
* Decrease Alchemical Crossbow
* Disrupting Rune
* Dread Ampoule Critical Hit
* Dread Ampoule Hit
* Fearsome Rune
* Frost Vial
* Ghost Charge
* Intimidating Strike
* Lay on Hands
* Necrotic Bomb
* Ooze Ammunition
* Remove Champion's Resistance
* Seedpod

</details>

<details>
<summary>Skills</summary>

* Bon Mot
* Catfolk Dance
* Dirty Trick
* Disarm
* Goblin Song
* Grapple
* Known Weaknesses
* Overdrive
* Panache
* Predictable
* Subsist
* Tamper
* Terrified Retreat
* Treat Disease
* Trip
* Tumble Behind

</details>

<details>
<summary>Spells</summary>

* Aberrant Form
* Accelerating Touch
* Adapt Self
* Adaptive Ablation
* Aerial Form
* Agile Feet
* Albatross Curse
* Allegro
* Ancestral Form
* Ancestral Memories
* Angel Form
* Angelic Halo
* Angelic Wings
* Animal Feature
* Animal Form
* Ant Haul
* Anticipate Peril
* Apex Companion
* Arcane Countermeasure
* Armor of Bones
* Ash Form
* Athletic Rush
* Bane
* Battlefield Persistence
* Bind Undead
* Bless
* Blessing of Defiance
* Blood Ward
* Blur
* Boost Eidolon
* Bottle the Storm
* Bullhorn
* Canopy Crawler
* Celestial Brand
* Channeling Block
* Chromatic Armor
* Cinder Gaze
* Claws of the Otter
* Clawsong
* Cloak of Light
* Competitive Edge
* Conductive Weapon
* Cosmic Form
* Countless Eyes
* Courageous Anthem
* Daemon Form
* Dancing Shield
* Darkened Sight
* Darkvision
* Death Ward
* Deep Sight
* Demon Form
* Detect Magic
* Devil Form
* Devouring Dark Form
* Diabolic Edict
* Dinosaur Form
* Dirge of Doom
* Discern Secrets
* Divine Infusion From Spell
* Dragon Form
* Eat Fire
* Element Embodied
* Elemental Absorption
* Elemental Form
* Elemental Gift
* Elemental Motion
* Elephant Form
* Embrace the Pit
* Endure
* Enduring Might
* Energy Absorption
* Energy Aegis
* Enlarge
* Envenom Companion
* Euphoric Renewal
* Evolution Surge
* Extract Poison
* Face in the Crowd
* False Vitality
* Ferrous Form
* Fey Form
* Fiery Body
* Fire Shield
* Flame Barrier
* Flame Dancer
* Flame Wisp
* Flashy Disappearance
* Fleet Step
* Flicker
* Flurry of Claws
* Fly
* Forbidding Ward
* Foresight
* Fortify Summoning
* Gecko Grip
* Ghostly Shift
* Ghostly Weapon
* Glass Form
* Glass Shield
* Glimpse Weakness
* Glutton's Jaws
* Gravity Weapon
* Gray Shadow
* Guidance
* Guided Introspection
* Haste
* Healer's Blessing
* Heroism
* Hidden Mind
* Hidebound
* Hymn of Healing
* Illusory Disguise
* Illusory Shroud
* Infectious Enthusiasm
* Infuse Vitality
* Inner Upheaval
* Inscrutable Mask
* Insect Form
* Inside Ropes (3rd level)
* Instant Armor
* Iron Gut
* Juvenile Companion
* Lashunta's Life Bubble
* Levitate
* Life Boost
* Life Connection
* Life Link
* Life-Giving Form
* Lifelink Surge
* Light
* Lucky Number
* Magic Hide
* Magic Stone
* Magic's Vessel
* Malignant Sustenance
* Mimic Undead
* Mirror Image
* Monstrosity Form
* Moon Frenzy
* Mountain Resilience
* Musical Accompaniment
* Mystic Armor
* Nature Incarnate
* Necromancer's Generosity
* Nudge Fate
* Nudge the Odds
* Nymph's Token
* Oaken Resilience
* Object Memory
* One with the Land
* Ooze Form
* Organsight
* Penumbral Disguise
* Pest Form
* Phase Familiar
* Phoenix Ward
* Physical Boost
* Plant Form
* Pocket Library
* Practice Makes Perfect
* Primal Summons
* Prismatic Armor
* Prismatic Shield
* Protect Companion
* Protection
* Protective Ward
* Protector's Sphere
* Qi Form
* Qi Rush
* Rallying Anthem
* Rapid Adaptation
* Read the Air
* Regenerate
* Reinforce Eidolon
* Repel Metal
* Resist Energy
* Return the Favor
* Rousing Splash
* Runic Body
* Runic Weapon
* Sacred Form
* Safeguard Secret
* Sand Form
* See the Unseen
* Serrate
* Share Life
* Shield
* Shields of the Spirit
* Shifting Form
* Shillelagh
* Shrink
* Silence
* Song of Strength
* Soothe
* Soothing Words
* Speaking Sky
* Spiral of Horrors
* Spirit Sense
* Stabilize
* Stoke the Heart
* Stormwind Flight
* Summoner's Visage
* Sure Strike
* Swarm Form
* Sweet Dream
* Tailwind
* Tailwind 8 hours
* Take Root
* Tempest Cloak
* Tempest Form
* Tempt Fate
* Thermal Remedy
* Thermal Stasis
* Thicket of Knives
* Thundering Dominance
* Touch of the Moon
* Touch of the Void
* Translocate
* Traveler's Transit
* Tremorsense
* Triple Time
* Unblinking Flame Aura
* Unblinking Flame Ignition
* Unbreaking Wave Vapor
* Unfettered Movement
* Untamed Form
* Untamed Shift
* Untwisting Iron Augmentation
* Untwisting Iron Pillar
* Unusual Anatomy
* Vapor Form
* Vision of Weakness
* Vital Beacon
* Vital Luminance
* Warp Step
* Wash Your Luck
* Weapon Surge
* Wind Jump
* Wooden Fists
* Zealous Conviction

</details>

<details>
<summary>Saving Throw</summary>

* Aberrant Whispers
* Acknowledge Fan
* Agonizing Cries Aura Immunity
* Agonizing Despair
* Albatross Curse
* Alien Presence Aura Immunity
* Allergen Aura Immunity
* Alluring Scent Aura Immunity
* Ancestral Touch
* Animus Mine
* Appetizing Aroma Aura Immunity
* Aromatic Lure
* Ash Cloud
* Ashen Wind
* Aura of Angry Crystals Immunity
* Aura of Blinding Light Immunity
* Aura of Charm Immunity
* Aura of Doom Immunity
* Aura of Forgetfulness Immunity
* Aura of Peace Immunity
* Aura of Protection Immunity
* Aura of Sobs Immunity
* Aura of Whispers Immunity
* Baleful Glare Aura Immunity
* Befuddle
* Bestial Curse
* Blasting Stone
* Blight Aura Immunity
* Blinding Aura Immunity
* Blinding Halo Aura Immunity
* Blindness
* Blindpepper Bomb
* Blindpepper Bomb Blinded
* Blindpepper Bomb Dazzled
* Blood Vendetta
* Brawling Critical Specialization
* Breath of Silt Aura Immunity
* Breath of the Bog Aura Immunity
* Brilliant
* Bullying Bluster Aura Immunity
* Calm
* Calming Presence Aura Immunity
* Chattering Teeth Aura Immunity
* Commanding Presence Aura Immunity
* Critical Debilitation
* Curse of Boiling Blood
* Curtain of Calm Aura Immunity
* Cute But Deadly Aura Immunity
* Daze
* Daze Amped
* Deafness
* Death Stench Aura Immunity
* Deepest Fear Aura Immunity
* Dehydrate
* Desiccation Aura Immunity
* Despair Aura Immunity
* Destabilizing Field Aura Immunity
* Disorienting Faces Aura Immunity
* Divine Decree
* Divine Wrath
* Draining Presence Aura Immunity
* Dread Flickering Aura Immunity
* Ecstatic Hunger Aura Immunity
* Evil Eye
* False Authority Aura Immunity
* Fascination of Flame Aura Immunity
* Fear
* Fear Fleeing
* Fear the Sun
* Firearm Critical Specialization
* Flail Critical Specialization
* Frightful Presence
* Frightful Presence Aura Immunity
* Frost Rune
* Frostbite
* Game Hunter Dedication
* Gentle Facade Aura Immunity
* Gibbering Aura Immunity
* Gory Finish
* Great Despair Immunity
* Greater Thundering Rune
* Grieving Aura Immunity
* Hallucinatory Scale Dust Aura Immunity
* Hammer Critical Specialization
* Heavy Aura Immunity
* Ill Omen
* Ill Omen Immunity
* Jinx
* Laughing Fit
* Lay on Hands (Vs. Undead)
* Light Aura Immunity
* Loathsome Stench Aura Immunity
* Luminous Lure Aura Immunity
* Maddening Cacophony Aura Immunity
* Magic-Warping Aura Immunity
* Malevolent Mishaps Aura Immunity
* Malodorous Smoke Aura Immunity
* Masked Intentions Aura Immunity
* Menacing Guardian Aura Immunity
* Miasma Aura Immunity
* Miasma of Pollution Aura Immunity
* Mindfog Aura Immunity
* Mocking Laughter Aura Immunity
* Musk Aura Immunity
* Necrotic Runoff Aura Immunity
* Never Mind
* Noxious Scent Aura Immunity
* Odor of Rot Aura Immunity
* Ominous Footsteps Aura Immunity
* Pacifying Aura Immunity
* Pained Muttering Aura Immunity
* Painful Vibrations Deafened
* Painful Vibrations Sickened
* Paralyze
* Peaceful Aura Immunity
* Perfume Aura Immunity
* Petrify
* Phantom Pain
* Powerful Stench Aura Immunity
* Predatory Aura Immunity
* Psychogenic Secretions Aura Immunity
* Pungent Aura Immunity
* Putrid Stench Aura Immunity
* Ripping Gaze Aura Immunity
* Rotting Stench Aura Immunity
* Scarecrow's Leer Aura Immunity
* Scintillating Aura Immunity
* Scrutinizing Presence Aura Immunity
* Shatterstone
* Sibilant Whispers Aura Immunity
* Skunk Bomb
* Skunk Bomb Blinded
* Sling Critical Specialization
* Slow
* Smoke Aura Immunity
* Smoldering Haze Aura Immunity
* Smoldering Stench Aura Immunity
* Stench Immunity
* Stinky Sweat Aura Immunity
* Stunning Blows
* Stupefy
* Synesthesia
* Terrifying Gaze Aura Immunity
* Terrorspores Aura Immunity
* The Desert
* Thundering Rune
* Tremor
* Tympanic Heartbeat Aura Immunity
* Unfathomable Infinity Aura Immunity
* Unluck Aura Immunity
* Unnerving Presence Aura Immunity
* Unrest Aura Immunity
* Utter Despair Aura Immunity
* Water Pressure Aura Immunity
* Weeping Aura Immunity
* World-Shaking Throw

</details>

<details>
<summary>Equipment</summary>

* Energy Robe of Electricity
* Energy Robe of Fire
* Force Shield
* Ghost Lantern
* Ghost Scarf
* Tome of Restorative Cleansing
* Viper Rapier
* Wyrm Claw - Armor

</details>

<details>
<summary>Consumable</summary>

* Ablative Armor Plating
* Antidote
* Antiplague
* Applereed Mutagen Greater
* Applereed Mutagen Lesser
* Applereed Mutagen Moderate
* Apricot of Bestial Might
* Assassin Vine Wine
* Bestial Mutagen Greater
* Bestial Mutagen Lesser
* Bestial Mutagen Major
* Bestial Mutagen Moderate
* Blood Booster
* Bloodhound Mask
* Bomber's Eye
* Bravo's Brew
* Cheetah's Elixir
* Choker Arm Mutagen Greater
* Choker Arm Mutagen Lesser
* Choker Arm Mutagen Major
* Choker Arm Mutagen Moderate
* Clandestine Cloak
* Cloud Buns
* Cognitive Mutagen Greater
* Cognitive Mutagen Lesser
* Cognitive Mutagen Major
* Cognitive Mutagen Moderate
* Cold Iron Blanch
* Darkvision Elixir
* Deadweight Mutagen Greater
* Deadweight Mutagen Lesser
* Deadweight Mutagen Major
* Deadweight Mutagen Moderate
* Dragon's Blood Pudding
* Dragonfly Potion
* Drakeheart Mutagen Greater
* Drakeheart Mutagen Lesser
* Drakeheart Mutagen Major
* Drakeheart Mutagen Moderate
* Eagle Eye Elixir
* Elixir of Life
* Elixir of Life (Minor)
* Elysian Dew
* Energized Cartridge
* Energizing Pill
* Energy Mutagen Greater
* Energy Mutagen Lesser
* Energy Mutagen Major
* Energy Mutagen Moderate
* Escape Fulu
* Eye of the Unseen
* Feyfoul
* Fire and Iceberg
* Fury Cocktail
* Galvanic Chew
* Gecko Potion
* Ghost Oil
* Ghostbane Fulu
* Hydra Mutagen
* Ichthyosis Mutagen
* Insight Coffee
* Juggernaut Mutagen Greater
* Juggernaut Mutagen Lesser
* Juggernaut Mutagen Major
* Juggernaut Mutagen Moderate
* Life-Boosting Oil
* Malleable Mixture
* Mistform Elixir
* Necrotic Cap
* Numbing Tonic
* Numbing Tonic (Minor)
* Ommatophoric Mutagen
* Pallesthetic Mutagen
* Potency Crystal
* Potion of Acid Resistance
* Potion of Cold Resistance
* Potion of Electricity Resistance
* Potion of Emergency Escape
* Potion of Fire Resistance
* Potion of Flying
* Potion of Flying (Standard)
* Potion of Minute Echoes
* Potion of Sonic Resistance
* Potion of Stable Form
* Potion of Swimming
* Prey Mutagen
* Quicksilver Mutagen Greater
* Quicksilver Mutagen Lesser
* Quicksilver Mutagen Major
* Quicksilver Mutagen Moderate
* Red-Rib Gill Mask
* Sanguine Mutagen
* Sea Touch Elixir
* Sense-Dulling Hood
* Serene Mutagen Greater
* Serene Mutagen Lesser
* Serene Mutagen Major
* Serene Mutagen Moderate
* Shrinking Potion
* Silver Crescent
* Silver Salve
* Silvertongue Mutagen Greater
* Silvertongue Mutagen Lesser
* Silvertongue Mutagen Major
* Silvertongue Mutagen Moderate
* Sixfingers Elixir
* Skeptic's Elixir
* Soothing Toddy
* Soothing Tonic
* Sorcerous Sweets Candy
* Spiderfoot Brew
* Stalk Goggles
* Stone Body Mutagen Greater
* Stone Body Mutagen Lesser
* Stone Body Mutagen Moderate
* Stone Fist Elixir
* Stormbreaker Fulu
* Theatrical Mutagen
* Vermin Repellent Agent
* Viperous Elixir
* War Blood Mutagen Greater
* War Blood Mutagen Lesser
* War Blood Mutagen Major
* War Blood Mutagen Moderate

</details>

<details>
<summary>Other</summary>

* Absorb Memories
* Accept Echo
* Activate Defenses
* Adaptive Strike
* Aid
* Alchemical Crossbow
* Alchemical Strike
* Aldori Parry
* Anadi Venom
* Ancestral Journey
* Ancestral Response
* Anoint Ally
* Arcane Cascade
* Arcane Propulsion
* Armor in Earth
* Artificer's Command
* Assimilate Lava
* Aura of Command
* Avenge In Glory
* Avoid Notice
* Barbed Net
* Battle Cry
* Battlemage's Apotheosis
* Bend Time
* Blade Barrage
* Blessed Armament
* Blizzard Evasion
* Blood Frenzy
* Blood Fury
* Blood Magic
* Blood Soak
* Bloom Regeneration
* Bodyguard's Defense
* Bond In Light
* Bone Spikes
* Bone Swarm
* Bristle
* Brutal Rally
* Buckler Dance
* Bullet Dancer Stance
* Bully the Departed
* Bully's Rage
* Calculate Threats
* Call Upon the Brightness
* Cat Nap
* Catharsis
* Ceremony of Protection
* Channel Elements
* Channel The Godmind
* Chaotic Spell
* Clan's Edge
* Clue In
* Cobra Stance
* Cobra Stance (Cobra Envenom)
* Combat Grab
* Conduct Energy
* Consolidated Overlay Panopticon
* Consult The Stars
* Core Cannon
* Cover Tracks
* Crane Stance
* Crawl
* Crimson Shroud
* Cunning Fervor
* Cut from the Air
* Daily Obedience
* Daydream Trance
* Defend
* Defensive Advance
* Defensive Instincts
* Defensive Recovery
* Deific Conduit
* Deity's Protection
* Desert Wind
* Desperate Wrath
* Destined Kill
* Devise A Stratagem - Didactic Strike
* Devise a Stratagem
* Die Another Day
* Disarming Stance
* Disrupting Strikes
* Disruptive Stance
* Divine Aegis
* Divine Infusion
* Divine Strategy
* Divine Wings
* Dragon Stance
* Dragon's Rage Wings
* Drop Prone
* Dualborn
* Dueling Dance
* Dueling Parry
* Duelist's Challenge
* Duelist's Challenge Target
* Earth Impulse Junction
* Elemental Assault
* Elemental Fervor (Damage)
* Elemental Fervor (Saves)
* Elementalist Dedication
* Emblazon Armament
* Energize Wings
* Energy Shot
* Entity's Resurgence
* Envenom Fangs
* Everstand Stance
* Excommunication
* Extravagant Parry
* Eye of the Arclords
* Fade Into Daydreams
* Fane's Fourberie
* Favorable Winds
* Fencer Exemplary Finisher
* Fervor of Force
* Follow the Expert
* Forever Furious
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
* Grab
* Graceful Poise
* Guardian's Deflection
* Guardian's Embrace
* Guided Skill
* Guided by the Stars
* Harden Flesh
* Hardwood Armor
* Harrow the Fiend
* Harrower Dedication
* Heaven's Thunder
* Heraldic Statue
* Heroic Recovery
* Hungry Goblin
* Hustle
* Hydraulic Deflection
* Impassable Wall Stance
* Impose Order (Psychic)
* Indomitable Spirit
* Intimidating Strike
* Investigate
* Ironblood Stance
* Jellyfish Stance
* Juvenile Flight
* Kip Up
* Liberating Step
* Lichen's Tenacity
* Life-Giving Magic
* Lingering Fury
* Lunging Stance
* Maiden's Mending
* Marshal Dedication
* Masquerade of Seasons Stance
* Masterful Hunter
* Metal Carapace
* Metallic Skin
* Mighty Rage
* Mobile Shot Stance
* Monastic Archer Stance
* Monster Warden
* Mountain Stance
* Mountain Stronghold
* Multishot Stance
* Mutate Weapon
* Nanite Surge
* Oracle curse
* Oracular Warning
* Orchard's Endurance
* Overpowering Fervor
* Paragon's Guard
* Peafowl Stance
* Pistol Twirl
* Point Blank Stance
* Poison Weapon
* Powder Punch Stance
* Prayer-Touched Weapon
* Precious Ammunition
* Predictable
* Prevailing Position
* Prone When Critical Fails Acrobatic Skill
* Propulsive Leap
* Psi Strikes
* Psychic Rapport
* Radiant Circuitry
* Rage
* Rain of Embers Stance
* Raise a Tome
* Recall Under Pressure
* Reckless Abandon (Goblin)
* Reflective Ripple Stance
* Renewed Vigor
* Repair Module
* Repeat a Spell
* Replenishment of War
* Retributive Strike
* Ricochet Stance
* Root Magic
* Rose's Tranquility
* Rough Terrain Stance
* Saoc Astrology
* Scout
* Scout - Exploration
* Screaming Skull
* Sea Glass Guardians
* Search
* Security
* Selfish Shield
* Shadow Sight
* Shattershields
* Sheathed in Light
* Shed Tail
* Shooting Stars Stance
* Six Pillars Stance
* Sky and Heaven Stance
* Smite
* Sniping Duo Dedication
* Soaring Flight
* Spark Fist
* Spike Skin
* Spin Tale
* Spiral Sworn
* Spirit Empathy
* Stand
* Starlight Armor
* Stoked Flame Stance
* Stone Body
* Stoney Deflection
* Striking Retribution
* Stumbling Stance
* Tail Toxin
* Tangled Forest Stance
* Tenacious Stance
* Thermal Nimbus
* Tidal Shield
* Tiger Stance
* Tiller's Drive
* Titanic Rage
* Towering Presence
* Track
* Tunnel Wall
* Twinned Defense
* Unleash Psyche
* Ursine Avenger Form
* Victorious Vigor
* Vitality-Manipulating Stance
* Vivacious Bravado
* Volatile Rage
* Walking the Cardinal Paths
* Watchful Gaze
* Weapon Infusion
* Whirling Blade Stance
* Whirlwind Stance
* Wings Of Air
* Wolf Stance

</details>
