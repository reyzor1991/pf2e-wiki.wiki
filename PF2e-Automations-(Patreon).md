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

* Glue Bomb
* Rooting Rune
* Braggart Exemplary Finisher
* Briny Bolt
* Aqueous Blast
* Wolf Jaws
* Decrease Alchemical Crossbow Missed Attacks

</details>


<details>
<summary>Spells list</summary>

* Buzzing Bites
* Synesthesia
* Entropic Wheel
* Darkvision
* Darkened Sight
* Tremorsense
* Blessing of Defiance
* One with the Land
* Angelic Wings
* Sacred Form
* Energy Aegis
* Unblinking Flame Ignition
* Flashy Disappearance
* Qi Rush
* Thicket of Knives
* Levitate
* Shifting Form
* Organsight
* Magic Hide
* Channeling Block
* Silence
* Serrate
* Life-Giving Form
* Mirror Image
* Energy Absorption
* Angel Form
* Phase Familiar
* Plant Form
* Shrink
* Blood Ward
* Dragon Form
* Unusual Anatomy
* Flicker
* Hidebound
* Celestial Brand
* Dancing Shield
* Tempt Fate
* Fire Shield
* Embrace the Pit
* Song of Strength
* Lucky Number
* Read the Air
* Physical Boost
* Lashunta's Life Bubble
* Gecko Grip
* Infectious Enthusiasm
* Tailwind
* Animal Form
* Unfettered Movement
* Resist Energy
* Shields of the Spirit
* Untamed Form
* Phoenix Ward
* Elephant Form
* Runic Body
* Elemental Motion
* Claws of the Otter
* Infuse Vitality
* Musical Accompaniment
* Chromatic Armor
* Thermal Remedy
* Dinosaur Form
* Death Ward
* Element Embodied
* Bless
* Runic Weapon
* Stabilize
* Life Link
* Forbidding Ward
* Guided Introspection
* Touch of the Void
* Bind Undead
* Gravity Weapon
* Anticipate Peril
* Monstrosity Form
* Fey Form
* Albatross Curse
* Enduring Might
* Discern Secrets
* Ghostly Weapon
* Foresight
* Malignant Sustenance
* Light
* Life Boost
* Touch of the Moon
* Elemental Form
* Cinder Gaze
* Nudge the Odds
* Mountain Resilience
* Share Life
* Hymn of Healing
* Ooze Form
* Dirge of Doom
* Allegro
* Adaptive Ablation
* Tempest Cloak
* Conductive Weapon
* Iron Gut
* Penumbral Disguise
* Prismatic Shield
* Aberrant Form
* Flurry of Claws
* Euphoric Renewal
* Speaking Sky
* Devil Form
* Unbreaking Wave Vapor
* Necromancer's Generosity
* Shillelagh
* Vital Beacon
* Aerial Form
* Healer's Blessing
* Protector's Sphere
* Regenerate
* Pocket Library
* Extract Poison
* Flame Dancer
* Fly
* Protect Companion
* Flame Barrier
* Return the Favor
* Bane
* Illusory Disguise
* Eat Fire
* Fiery Body
* Stormwind Flight
* Life Connection
* Apex Companion
* Spiral of Horrors
* Battlefield Persistence
* Safeguard Secret
* Magic's Vessel
* Thermal Stasis
* Guidance
* Agile Feet
* Rapid Adaptation
* Nymph's Token
* Sure Strike
* Angelic Halo
* Envenom Companion
* Endure
* Warp Step
* Arcane Countermeasure
* Glutton's Jaws
* Glass Form
* Accelerating Touch
* Face in the Crowd
* Untwisting Iron Augmentation
* Weapon Surge
* Wash Your Luck
* Nudge Fate
* Glimpse Weakness
* Flame Wisp
* Sand Form
* Pest Form
* Protection
* Demon Form
* Bullhorn
* Ant Haul
* Blur
* Qi Form
* Spirit Sense
* Protective Ward
* Evolution Surge
* Competitive Edge
* Ancestral Form
* Hidden Mind
* Wooden Fists
* Zealous Conviction
* Elemental Gift
* Oaken Resilience
* Stoke the Heart
* Sweet Dream
* Vital Luminance
* Diabolic Edict
* Adapt Self
* Thundering Dominance
* Daemon Form
* Take Root
* Nature Incarnate
* Courageous Anthem
* Bottle the Storm
* Insect Form
* Traveler's Transit
* Practice Makes Perfect
* Animal Feature
* Heroism
* Juvenile Companion
* Ash Form
* Shield
* Fleet Step
* Inner Upheaval
* Soothing Words
* Object Memory
* Illusory Shroud
* Tailwind 8 hours
* Mystic Armor
* Gray Shadow
* Untamed Shift
* Soothe
* Wind Jump
* Ghostly Shift
* Lifelink Surge
* Reinforce Eidolon
* Prismatic Armor
* Armor of Bones
* Cloak of Light
* Vapor Form
* Magic Stone
* Rallying Anthem
* Enlarge
* Devouring Dark Form
* Athletic Rush
* Divine Infusion From Spell
* Countless Eyes
* Glass Shield
* Cosmic Form
* Ancestral Memories
* Summoner's Visage
* Elemental Absorption
* Inscrutable Mask
* Rousing Splash
* Boost Eidolon
* Deep Sight
* Vision of Weakness
* See the Unseen
* Untwisting Iron Pillar
* Tempest Form
* Clawsong
* Triple Time
* Instant Armor
* Haste
* Swarm Form
* Fortify Summoning
* Translocate
* Ferrous Form
* Canopy Crawler
* Mimic Undead
* False Vitality
* Repel Metal
* Detect Magic
* Primal Summons
* Moon Frenzy
* Lingering Composition
* Fortissimo Composition
* Extend Boost
* Reactive Shield

</details>

<details>
  <summary>Saving Throws</summary>

* Ill Omen
* Never Mind
* Fear Fleeing
* Phantom Pain
* Frostbite
* Skunk Bomb
* Blood Vendetta
* Acknowledge Fan
* World-Shaking Throw
* Daze
* Fear the Sun
* Blindpepper Bomb
* Ash Cloud
* Skunk Bomb Blinded
* Divine Wrath
* Blasting Stone
* Brawling Critical Specialization
* Curse of Boiling Blood
* Laughing Fit
* Critical Debilitation
* Flail Critical Specialization
* Greater Thundering Rune
* Agonizing Despair
* Albatross Curse
* Frost Rune
* Blindpepper Bomb Dazzled
* Divine Decree
* Fear
* Shatterstone
* Blindness
* Petrify
* Game Hunter Dedication
* Stupefy
* Jinx
* Dehydrate
* Aromatic Lure
* Brilliant
* Hammer Critical Specialization
* Blindpepper Bomb Blinded
* The Desert
* Stunning Blows
* Deafness
* Bestial Curse
* Ancestral Touch
* Firearm Critical Specialization
* Tremor
* Aberrant Whispers
* Evil Eye
* Gory Finish
* Slow
* Thundering Rune
* Painful Vibrations Deafened
* Painful Vibrations Sickened
* Frightful Presence
* Daze Amped
* Befuddle
* Animus Mine
* Synesthesia
* Paralyze
* Sling Critical Specialization
* Calm
* Ashen Wind
* Lay on Hands (Vs. Undead)
* Bane Save
* Trueshape

</details>

<details>
  <summary>Damage</summary>

* Intimidating Strike
* Bloodthirsty Rune
* Dread Ampoule Critical Hit
* Lay on Hands
* Fearsome Rune
* Dread Ampoule Hit
* Frost Vial
* Ghost Charge (Enfeebled)
* Bottled Lightning
* Necrotic Bomb
* Ghost Charge (Enfeebled 2)
* Crushing Rune
* Seedpod
* Disrupting Rune
* Decrease Alchemical Crossbow
* Boulder Seed (Critical Hit)
* Remove Champion's Resistance

</details>

<details>
  <summary>Skill checks</summary>

* Knockdown
* Push
* Escape
* Grab/Improved Grab/Grapple
* Demoralize
* Disarm
* Feint
* Subsist
* Tumble Behind
* Treat Disease
* Goblin Song
* Dirty Trick
* Panache
* Terrified Retreat
* Grapple
* Tamper
* Known Weaknesses
* Overdrive
* Bon Mot
* Disarm
* Catfolk Dance
* Trip
* Predictable
* Treat Wounds
* Battle Medicine

</details>

<details>
  <summary>Other</summary>

* Anoint Ally
* Arcane Propulsion
* Clue In
* Drakeheart Mutagen Greater
* Deity's Protection
* Bully's Rage
* Drakeheart Mutagen Lesser
* Cat Nap
* Tiller's Drive
* Elemental Fervor
* Alchemical Crossbow
* Fortify Shield
* Guardian's Embrace
* Bestial Mutagen Lesser
* Divine Infusion
* Stone Body Mutagen Moderate
* Spirit Empathy
* Serene Mutagen Greater
* Choker Arm Mutagen Greater
* Harrower Dedication
* Masterful Hunter
* Elixir of Life
* Avenge In Glory
* Sorcerous Sweets Candy
* Drakeheart Mutagen Moderate
* Blood Frenzy
* Dragon's Rage Wings
* Energy Shot
* Hydraulic Deflection
* Cognitive Mutagen Moderate
* Rage
* Excommunication
* Intimidating Strike
* Vitality-Manipulating Stance
* Cover Tracks
* Forever Furious
* Mutate Weapon
* Peafowl Stance
* Deadweight Mutagen Moderate
* Channel Elements
* Serene Mutagen Lesser
* Consolidated Overlay Panopticon
* Harrow the Fiend
* Sea Glass Guardians
* Ironblood Stance
* Elementalist Dedication
* Devise A Stratagem - Didactic Strike
* Shattershields
* Shooting Stars Stance
* Calculate Threats
* Smite
* Multishot Stance
* Quicksilver Mutagen Moderate
* Cognitive Mutagen Lesser
* Cognitive Mutagen Greater
* Liberating Step
* Rose's Tranquility
* Choker Arm Mutagen Major
* Ghost Wrangler
* Security
* Elemental Assault
* Ricochet Stance
* Antidote
* Stone Body Mutagen Lesser
* Entity's Resurgence
* Blood Fury
* Victorious Vigor
* Dueling Parry
* Silvertongue Mutagen Major
* Deific Conduit
* Artificer's Command
* Blade Barrage
* Point Blank Stance
* Avoid Notice
* Arcane Cascade
* Blizzard Evasion
* Reckless Abandon (Goblin)
* Watchful Gaze
* Energy Mutagen Greater
* Drop Prone
* Clan's Edge
* Ghosts in the Storm
* Gorilla Stance
* Desert Wind
* Impose Order (Psychic)
* Rain of Embers Stance
* Applereed Mutagen Greater
* Eagle Eye Elixir
* Cobra Stance
* Cognitive Mutagen Major
* Bloom Regeneration
* Hardwood Armor
* Applereed Mutagen Lesser
* Soaring Flight
* Bond In Light
* Follow the Expert
* Emblazon Armament
* Bone Swarm
* Crawl
* Maiden's Mending
* Apricot of Bestial Might
* Radiant Circuitry
* Stoney Deflection
* Dragon Stance
* Combat Grab
* Poison Weapon
* Wolf Stance
* Volatile Rage
* Absorb Memories
* Life-Giving Magic
* Quicksilver Mutagen Major
* Paragon's Guard
* Fresh Produce
* Energy Mutagen Lesser
* Harden Flesh
* Chaotic Spell
* Lunging Stance
* Die Another Day
* Tunnel Wall
* Stone Body Mutagen Greater
* Metal Carapace
* Nanite Surge
* Activate Defenses
* Brutal Rally
* Spark Fist
* Hungry Goblin
* Stumbling Stance
* Defensive Recovery
* Drakeheart Mutagen Major
* Blood Magic
* Pistol Twirl
* Weapon Infusion
* Vivacious Bravado
* Rough Terrain Stance
* Renewed Vigor
* Ghost Strike
* Desperate Wrath
* Barbed Net
* Disarming Stance
* Ceremony of Protection
* Ancestral Response
* Defensive Instincts
* Serene Mutagen Moderate
* Battle Cry
* Predictable
* Extravagant Parry
* Daily Obedience
* Consult The Stars
* Root Magic
* Psychic Rapport
* Cut from the Air
* Marshal Dedication
* Dualborn
* Scout
* Blessed Armament
* Search
* Six Pillars Stance
* Unleash Psyche
* Guided by the Stars
* Indomitable Spirit
* Applereed Mutagen Moderate
* Kip Up
* Heaven's Thunder
* Metallic Skin
* Monastic Archer Stance
* Sky and Heaven Stance
* Striking Retribution
* Furnace Form
* Replenishment of War
* Bodyguard's Defense
* Favorable Winds
* Spin Tale
* Antiplague
* Bullet Dancer Stance
* Divine Aegis
* Mobile Shot Stance
* Starlight Armor
* Scout - Exploration
* Silver Salve
* Quicksilver Mutagen Greater
* Blood Soak
* Fade Into Daydreams
* Deadweight Mutagen Greater
* Deadweight Mutagen Lesser
* Duelist's Challenge
* Shed Tail
* Wings Of Air
* Juggernaut Mutagen Major
* Bestial Mutagen Greater
* Numbing Tonic
* Masquerade of Seasons Stance
* Grab
* Fervor of Force
* Juggernaut Mutagen Moderate
* Spike Skin
* Silvertongue Mutagen Greater
* War Blood Mutagen Lesser
* Destined Kill
* Impassable Wall Stance
* Tiger Stance
* Jellyfish Stance
* Ancestral Journey
* Tidal Shield
* Daydream Trance
* Thermal Nimbus
* Reflective Ripple Stance
* Quicksilver Mutagen Lesser
* Disrupting Strikes
* War Blood Mutagen Moderate
* Energy Mutagen Moderate
* Eye of the Arclords
* Saoc Astrology
* Bone Spikes
* Repair Module
* Divine Strategy
* Guardian's Deflection
* Energize Wings
* Track
* Ghostbane Fulu
* Energy Mutagen Major
* Disruptive Stance
* Aldori Parry
* Investigate
* Graceful Poise
* War Blood Mutagen Major
* Divine Wings
* Battlemage's Apotheosis
* Mountain Stronghold
* Crane Stance
* Hustle
* Juvenile Flight
* Towering Presence
* Giant's Lunge
* Whirling Blade Stance
* Oracular Warning
* Recall Under Pressure
* Stoked Flame Stance
* Psi Strikes
* Prone When Critical Fails Acrobatic Skill
* Crimson Shroud
* Alchemical Strike
* Bestial Mutagen Moderate
* Silvertongue Mutagen Lesser
* Selfish Shield
* Retributive Strike
* Accept Echo
* Devise a Stratagem
* Defend
* Tangled Forest Stance
* Prayer-Touched Weapon
* Bestial Mutagen Major
* Everstand Stance
* Spiral Sworn
* Sniping Duo Dedication
* Choker Arm Mutagen Lesser
* Prevailing Position
* Raise a Tome
* Juggernaut Mutagen Lesser
* Sheathed in Light
* Mistform Elixir
* Call Upon the Brightness
* Geologic Attunement
* Mountain Stance
* Silvertongue Mutagen Moderate
* Fane's Fourberie
* Adaptive Strike
* Monster Warden
* Buckler Dance
* Envenom Fangs
* Bully the Departed
* Stormbreaker Fulu
* Juggernaut Mutagen Greater
* Overpowering Fervor
* Dueling Dance
* Twinned Defense
* Giant's Stature
* Lingering Fury
* Cunning Fervor
* Stone Body
* Lichen's Tenacity
* Catharsis
* Fulminating Shot
* Duelist's Challenge Target
* Heroic Recovery
* Whirlwind Stance
* Assimilate Lava
* Heraldic Statue
* Deadweight Mutagen Major
* Core Cannon
* Bend Time
* Tail Toxin
* Propulsive Leap
* Screaming Skull
* War Blood Mutagen Greater
* Conduct Energy
* Channel The Godmind
* Repeat a Spell
* Follow the Expert (Exploration)
* Stand
* Ursine Avenger Form
* Titanic Rage
* Tenacious Stance
* Powder Punch Stance
* Armor in Earth
* Bristle
* Aid
* Shadow Sight
* Defensive Advance
* Orchard's Endurance
* Serene Mutagen Major
* Precious Ammunition
* Mighty Rage
* Walking the Cardinal Paths
* Choker Arm Mutagen Moderate
* Guided Skill
* Anadi Venom
* Gathering Moss
* Earth Impulse Junction
* Fencer Exemplary Finisher
* Furious Anatomy
* Sorcerer Bloodlines
* Hunt Prey
* Master Strike
* Self Effect
* Toggle Gravity Weapon
* Toggle First Attack
* Hag Blood Magic
* Known Weaknesses
* Delete Shield Effect
* Critical Specialization
* Stunning Fist/Stunning Blows
* Delete Effects After Damage/Roll
* Delete Feint Effects
* Stumbling Stance
* Wardens Boon
* Shared Prey
* Caustic Belch
* The Oscillating Wave
* Shield Warden
* Weapon Runes
* Debilitating Strike
* Martial Performance
* Familiar actions
* Sorcerous Sweets
* Impose Order Psy
* Channeling Block
* Forcible Energy
* Tamper
* Roll Initiative actions/feats
* Conjure Bullet
* Pinpoint Poisoner
* Extend Smite
* Apparition Sense
* Winter Sleet
* Dash of Herbs
* Game Hunter
* Shields of the Spirit Damage
* Doubling Rings
* Red-Gold Mortality
* Exploration Effects
* Bag of Devouring
* Bag of Weasels
* Refocus
* Blessing of Defiance


</details>

