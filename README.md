# Omegaverse for Crusader Kings III

***Who doesn't want mpreg in their medieval dynasty simulator?!***

Bring the Omegaverse to the medieval world of Crusader Kings III!

Omegaverse introduces a secondary gender system to CK3, featuring inheritable genetics, male pregnancy, custom reproductive mechanics, heats and ruts, and new opportunities for dynastic storytelling.

The mod is designed to integrate with CK3's existing mechanics while keeping changes to vanilla systems as minimal as possible.

---

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Existing Saves](#existing-saves)
- [Compatibility](#compatibility)
- [Genetics and Inheritance](#genetics-and-inheritance)
- [Roadmap](#roadmap)
- [Feedback and Contributions](#feedback-and-contributions)
- [Credits](#credits)
- [Changelog](#changelog)

---

## Features

### Secondary Genders

Characters can have one of three secondary genders:

- **Alpha**
- **Beta**
- **Omega**

Each secondary gender has an additional genetic subtype: **Dominant**, **Standard**, or **Recessive**.

Dominant and Recessive Betas manifest as **Unstable Betas**.

Secondary genders influence reproductive capabilities, fertility, inheritance, and cycle mechanics independently of a character's primary gender.

Existing characters receive their secondary genders during initialization, while children born throughout the campaign inherit their genetics from their biological parents.

### Hidden Genetics and Manifestation

A child's secondary gender remains hidden until adolescence.

- **Age 10:** Characters begin receiving hints about their inherited secondary gender.
- **Age 16:** Their secondary gender and genetic subtype are revealed.

Players may receive manifestation events concerning their own character or their children.

### Pregnancy and Birth

The custom pregnancy system extends CK3's reproductive mechanics beyond the limitations of vanilla pregnancies.

Depending on their secondary gender, eligible characters may carry or sire children independently of their primary gender.

Features include:

- Male pregnancy and female sires
- Custom conception and pregnancy mechanics
- Pregnancy loss and complications
- Custom birth events
- Biological parentage tracking
- Congenital trait inheritance
- Dynastic and house assignment

Pregnancies involving a female bearer and a male sire continue to be handled through CK3's vanilla pregnancy system.

### Heats and Ruts

Adult Alphas experience ruts, while adult Omegas experience heats.

Each cycle progresses through several stages:

1. Start
2. Peak
3. Ebb
4. Recovery

The character's current cycle is reflected in their traits and trait descriptions. Cycles also influence fertility and the chances of conception.

### Cycle Induction Scheme

Characters can initiate an intrigue-based scheme to induce a heat or rut in an eligible adult Alpha or Omega.

The outcome is influenced by the participants' traits, genetic subtypes, intrigue skill, and relationships.

Following successful induction, the player may invite the target to spend the night together, offer assistance, or leave them alone.

### Character Window Integration

The character window supports custom biological parentage.

The **Parents** section displays Omegaverse parents when available and falls back to CK3's vanilla parent display for other characters.

This allows children with same-sex biological parents to display their parentage directly in the character window.

---

## Installation

Omegaverse is available through Steam Workshop, Nexus Mods, and GitHub.

### Steam Workshop

Subscribe to the mod and enable it in your preferred playset through the Paradox Launcher.

### Manual Installation

Download the mod and extract it into your Crusader Kings III mod directory.

**Windows:**

`Documents/Paradox Interactive/Crusader Kings III/mod/`

**Linux:**

`~/.local/share/Paradox Interactive/Crusader Kings III/mod/`

Ensure that the mod descriptor points to the correct installation directory, then enable the mod through the Paradox Launcher. 

---

## Existing Saves

Omegaverse supports initialization in existing campaigns! 

### Starting a New Campaign

The mod initializes automatically when starting a new campaign. No additional setup is required.

### Adding Omegaverse to an Existing Campaign

1. Enable Omegaverse in your playset.
2. Load your existing campaign.
3. Open the Decisions menu.
4. Select **Update Omegaverse**.
5. Confirm the decision to initialize the mod.

Existing characters without secondary genders will receive their genetics, allowing the Omegaverse mechanics to function without starting a new campaign.

### Updating From an Older Version

The mod uses an internal save version to determine whether a campaign requires initialization or an update.

When an update is required, the **Update Omegaverse** decision becomes available.

Previously assigned secondary genders are preserved during initialization.

**It is recommended to create a backup of your save before installing or updating the mod.**

---

## Compatibility

Omegaverse aims to remain compatible with other mods by implementing its own mechanics rather than replacing vanilla systems wherever possible.

### GUI Compatibility

Mods that replace the following file may require a compatibility patch:

`gui/window_character.gui`

Without a compatibility patch, the custom Omegaverse parent display may not appear correctly.

### Other Gameplay Mods

Mods that significantly alter pregnancy, birth, genetics, family relationships, or character creation may require additional compatibility adjustments.

Compatibility with every mod and DLC combination cannot be guaranteed.

Community-made compatibility patches are welcome!

---

## Genetics and Inheritance

The following tables describe the probabilities used when assigning secondary genders and genetic subtypes.

These values may change as the mod continues to develop and its mechanics are balanced.

### Starting Character Genetics

During initialization, living characters aged 16 or older who have not yet received a secondary gender are assigned their genetics according to their circumstances.

Existing pregnancies take priority over parenthood.

| Character | Alpha | Beta | Omega |
|---|---:|---:|---:|
| Pregnant character | 0% | 50% | 50% |
| Male character with children | 50% | 50% | 0% |
| Non-pregnant female character with children | 0% | 50% | 50% |
| Childless, non-pregnant character | 13.6% | 72.7% | 13.6% |

These restrictions help preserve consistency with existing vanilla pregnancies and family relationships.

Characters younger than 16 receive hidden genetics through the inheritance system.

### Starting Genetic Subtypes

| Dominant | Standard | Recessive |
|---:|---:|---:|
| 80% | 10% | 10% |

### Secondary Gender Inheritance

Children inherit their secondary gender according to the combination of their biological parents' secondary genders.

| Parent Pair | Alpha | Beta | Omega |
|---|---:|---:|---:|
| Alpha + Omega | 40% | 20% | 40% |
| Alpha + Beta | 55% | 35% | 10% |
| Beta + Omega | 10% | 35% | 55% |
| Beta + Beta | 10% | 80% | 10% |
| Fallback | 15% | 70% | 15% |

Fallback probabilities are used when applicable parental genetics are unavailable.

### Genetic Subtype Inheritance

Genetic subtypes are inherited separately from secondary genders.

| Parent Pair | Dominant | Standard | Recessive |
|---|---:|---:|---:|
| Dominant + Dominant | 80% | 15% | 5% |
| Dominant + Recessive | 25% | 50% | 25% |
| Recessive + Recessive | 5% | 15% | 80% |
| Dominant + Standard | 45% | 50% | 5% |
| Recessive + Standard | 5% | 50% | 45% |
| Standard + Standard | 10% | 80% | 10% |
| Fallback | 10% | 80% | 10% |

### Congenital Trait Inheritance

The custom birth system also handles the inheritance of congenital traits, including:

- Intellect
- Beauty
- Physique

---

## Roadmap

- [ ] Functional bastard and legitimacy system
- [ ] Pregnancy belly support for custom pregnancies
- [ ] Additional pregnancy and birth events
- [ ] Additional heat and rut events
- [ ] Expanded character interactions
- [ ] More relationship and storytelling opportunities
- [ ] Further balancing and compatibility improvements
- [ ] Waaaaay too many other things...

The roadmap is subject to change as development progresses.

---

## Feedback and Contributions

This is my first ever mod, and I'm continuing to learn and improve it as development progresses.

I'm currently working with a very small testing team (literally just one person :D), so bug reports, suggestions and general feedback are especially appreciated.

If you're interested in contributing, feel free to open an issue or pull request.

Thank you for checking out the mod and I hope you enjoy it!

---

## Credits

**HolgerW**: Character window GUI changes supporting both Omegaverse and vanilla parent displays.

Special thanks to everyone who has tested the mod, reported issues, offered suggestions or supported its development.

---

## Changelog

### Version 1.1.0

- Scheme events to induce the cycle in other characters
- migration logic for adding the mod to an already existing campaign (can be done through decisions in game!)
- future save migration logic
- added the debugging tools again (can only be used while in debug mode!)

### Version 1.0.1

- removed unnecessary debugging output from the public release
- added support for congenital traits
- improved background processing to reduce performance impact

### Version 1.0.0 

- secondary genders
- genetic subtypes
- initial population genetics assignment
- gender and subtype inheritance
- hidden secondary genders for children
- hint system
- manifestation events
- male pregnancy and female sires
- custom conception mechanics
- custom pregnancy and birth events
- custom biological parentage tracking
- heat and rut mechanics
- cycle-dependent fertility
- integration with existing vanilla births

---

*Omegaverse is an ongoing development project. Features, mechanics, and balancing may change in future releases.*
