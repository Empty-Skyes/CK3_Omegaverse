# Omegaverse for Crusader Kings III

***Who doesn't want mpreg in their medieval dynasty simulator?!***

---

Bring the Omegaverse to the medieval world of Crusader Kings III!

Omegaverse introduces a secondary gender system to CK3, featuring inheritable genetics, male pregnancy, custom reproductive mechanics, heats and ruts and new opportunities for dynastic storytelling.

The mod is designed to integrate with CK3's existing mechanics while keeping changes to vanilla systems as minimal as possible.

---

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Load Order](#load-order)
- [Saves](#saves)
- [Compatibility](#compatibility)
- [Omegaverse Settings](#omegaverse-settings)
- [Genetics and Inheritance](#genetics-and-inheritance)
- [Roadmap](#roadmap)
- [Feedback and Contributions](#feedback-and-contributions)
- [Credits](#credits)
- [Changelog](#changelog)

---

## Features

### Secondary Genders

Characters can have one of three secondary genders: **Alpha, Beta or Omega**, with an additional genetic subtype of **Dominant, Standard or Recessive**.

Dominant and Recessive Betas manifest as **Unstable Betas**.

Secondary genders influence reproductive capabilities, fertility, inheritance and cycle mechanics independently of a character's primary gender.

Existing characters receive their secondary genders during initialization, while children born throughout the campaign inherit their genetics from their biological parents.

Female Alphas and male Omegas follow Omegaverse biology. Male Omegas are clean shaven.

### Hidden Genetics and Manifestation

A child's secondary gender remains hidden until adolescence.

- **Age 10:** Characters begin receiving hints about their inherited secondary gender.
- **Age 16:** Their secondary gender and genetic subtype manifest.

Players may receive manifestation events concerning their own character or their children.

### Scents

Alphas and Omegas carry a personal scent. It is shown in their trait description and grows stronger or fainter with their subtype. At the start of a cycle their scent can catch the attention of others.

### Pregnancy and Birth

The custom pregnancy system extends CK3's reproductive mechanics beyond the limitations of vanilla pregnancies.

Depending on their secondary gender, eligible characters may carry or sire children independently of their primary gender.

- Male pregnancy and female sires
- Every encounter gets its own conception roll, oldest first, until one leads to a pregnancy
- Courtiers can get pregnant too, not only rulers
- Pregnancy news depends on who the sire is (spouse, mate, fated, lover, family or stranger)
- Pregnancy loss and complications
- Twins with vanilla chances, both can be named at birth
- Congenital traits are inherited with vanilla chances (all genetic traits, recessive ones included)

Pregnancies involving a female bearer and a male sire continue to be handled through CK3's vanilla pregnancy system. If the secondary genders do not allow the pregnancy (for example a female Alpha) it ends right away.

### Marriage

- Male Omegas and female Alphas show up in the marriage and concubine lists
- The marriage and concubine windows show the chance of children by secondary gender. Same sex Alpha and Omega couples get a real chance, couples whose secondary genders allow no children show None. The tooltip explains why
- The AI judges fertility by secondary gender when it accepts or refuses a marriage

### Parentage

The mod keeps its own family lists (parents, children, grandparents, siblings). They are the main source for who belongs to whom. The vanilla mother and father slots are used as well so heirs plus vanilla events keep working.

- Parents of different sex both get a vanilla parent slot, like vanilla
- Same sex parents: vanilla only has one slot per sex. It goes to the parent whose house the child joins (the sire in a patrilineal marriage, the bearer in a matrilineal one). The other parent passes on claims to their titles instead
- Bastards get no claims from their sire, legitimized children do
- Sires get a birth event and can name the child
- Newborns join the court of the bearer if they rule, else the sire's court, else the court their parents live in
- Houses follow vanilla: patrilineal marriages follow the sire, matrilineal ones the bearer
- Culture and faith come from the parent whose house the child joins

### Secrets and Bastards

Bastards work like vanilla, with the bearer in the role of the mother and the sire in the role of the real father.

- A married bearer who is pregnant by someone else can confess or hide it
- Confessing makes a known bastard, just like vanilla
- Hiding it keeps the spouse as presumed parent with a secret on the bearer, same sex spouses included
- A spouse who could never have sired the child (for example two Omegas) means a known bastard from the start
- Exposed secrets (vanilla or Omegaverse) swap the family lists to the real sire right away

### Heats and Ruts

Adult Alphas experience ruts, while adult Omegas experience heats.

Each cycle progresses through several stages: Start, Peak, Ebb and End/Recovery.

The current cycle stage is reflected in the character's trait description. Cycles also influence fertility and the chances of conception.

### Mates

Alphas and Omegas can bond as mates. A mate bond gives a strong opinion bonus plus a fertility boost.

- One mate for life: once bonded you cannot claim another
- Only death or fate ends a mate bond, it cannot be broken
- **Claim as Mate** is a personal scheme: spouses, lovers, friends and fated partners agree fast, strangers take time
- Events along the way can improve your odds
- At the end the claimer can seal the bond or back out
- A sealed bond ends with the pair sleeping together

### Fated Mates

Some Alphas and Omegas are destined for each other. Fated pairs can find each other at any time, even if one of them already has a mate.

- When both accept, they become mates right away
- If one already has a mate they must choose: **Fate or Loyalty**
- A loyal choice leaves the fated bond unclaimed, it can still be claimed later through Claim as Mate
- A mate cast aside for a fated partner is hurt badly (heavy opinion loss, major stress plus a lasting modifier)
- The tooltip warns you before you cast a mate aside

### Cycle Induction Scheme

Characters can initiate an intrigue-based scheme to induce a heat or rut in an eligible adult Alpha or Omega.

The outcome is influenced by the participants' traits, genetic subtypes, intrigue skill and relationships. The scheme takes up to a year but goes faster between characters who get along or are mates.

Following successful induction, the player may invite the target to spend the night together, offer assistance or leave them alone.

### Character Window and Tooltips

The character window supports custom biological parentage.

- **Parents, Grandparents, Children and Siblings** show the Omegaverse family, even for the dead, with vanilla as fallback
- A **Mate** row sits next to Friends, a **Fated Mate** row shows while the fated bond is unclaimed
- Character tooltips add Omegaverse relations to the vanilla relation line (for example "Your Courtier, Son")

This allows children with same-sex biological parents to display their parentage directly in the character window.

---

## Installation

Omegaverse is available through Steam Workshop, Nexus Mods and GitHub.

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

## Load Order

Place Omegaverse below most other mods in your playset.

Omegaverse replaces `gui/window_character.gui`, `gui/shared/cooltip.gui`, `gui/interaction_templates.gui` plus `gui/interaction_concubine.gui`. If another mod replaces the same files, whichever loads last wins. Load Omegaverse after it to keep the family lists, the Mate rows, the relation tooltips plus the marriage and concubine window chances.

It also overrides the vanilla scripted trigger `can_have_children_with` plus the scripted modifier `marriage_ai_accept_fertility_modifier` (files starting with `zz_`) so marriages read secondary genders.

---

## Saves

Omegaverse supports initialization in existing campaigns!

### Starting a New Campaign

The mod initializes automatically when starting a new campaign. No additional setup is required.

### Adding Omegaverse to an Existing Campaign

Load your campaign with Omegaverse enabled. The mod sets itself up within the first month. A welcome popup shows once it is done.

If you do not want to wait:

1. Open the Decisions menu
2. Select **Update Omegaverse**
3. Confirm the decision

Existing characters without secondary genders will receive their genetics, allowing the Omegaverse mechanics to function without starting a new campaign.

### Upgrading from 2.1.0

Saves from 2.1.0 update by themselves. Running heat and rut timers restart once, which shrinks the save file a lot. Old fertility penalties on male Omegas and female Alphas are removed.

### Upgrading from 1.1.x or 2.0.0

Older saves update the same way, by themselves within a month or right away through the decision. Family lists, scents, pregnancy fixes plus the new parentage rules are applied to everyone already in the world. From 2.0.0 the new parent slot rule for same sex parents is applied to existing children.

---

## Compatibility

Omegaverse aims to remain compatible with other mods by implementing its own mechanics rather than replacing vanilla systems wherever possible.

Mods that replace `gui/window_character.gui`, `gui/shared/cooltip.gui`, `gui/interaction_templates.gui` or `gui/interaction_concubine.gui` may require a compatibility patch (see [Load Order](#load-order)).

Mods that significantly alter pregnancy, birth, genetics, family relationships or character creation may also require compatibility adjustments.

Making a compatibility patch? See the [dev notes](DEV_NOTES.md).

The dynasty tree is built by the game itself. It can only show parents who hold a vanilla parent slot, so a sire without a slot does not appear there. The character window shows them.

---

## Omegaverse Settings

Every player can open the **Omegaverse Settings** interaction on any character (in the Friendly interactions). No debug mode needed.

- **Secondary Gender:** change the secondary gender of the character. Children who have not manifested yet keep your pick as their destiny. Not possible during a pregnancy
- **Gender Chances:** pick how often each secondary gender is born from now on: Recommended, Alpha & Omega, Even or Custom (0 to 5 per gender)
- **Subtype Chances:** the same for subtypes: Recommended, Dominant & Recessive, Even or Custom
- **Advanced Settings:** the full testing menu (see below)

Parents still shape the odds of every birth. Every gender or subtype keeps at least 10% so none can die out in a line. Game start always uses the Recommended chances.

### Advanced Settings

Shows the character's genetics, cycle, pregnancy, family, mate bonds plus secrets and lets you:

- Reset a character to unrevealed, set their destiny, trigger hints or the manifestation
- Force sex with a random partner, the spouse or yourself, twins, other pregnancy outcomes or a birth right now
- Reset bonds, force a fated or mate bond, search for a fated mate or finish a Claim as Mate scheme
- Restart the cycle, add a heat or rut, give a new scent
- See the final chances of every parent pair
- Cleaner options that remove everything Omegaverse
- Rebuild the family lists of a character

---

## Genetics and Inheritance

Every character has a secondary gender (Alpha, Beta or Omega) plus a subtype (Dominant, Standard or Recessive). Children inherit both from their biological parents. The values may change as the mod is balanced.

**Odds:** Very High > High > Medium > Low > None. "Even" in the first table means a 50/50 split (not the Even preset).

### Starting Characters

When the mod is set up, characters aged 16 or older get their genetics based on their situation. Pregnancies come first, then parenthood. Younger characters get hidden genetics through the normal inheritance.

| Character | Alpha | Beta | Omega |
|---|---|---|---|
| Pregnant | None | Even | Even |
| Father | Even | Even | None |
| Mother | None | Even | Even |
| Childless | Low | Very High | Low |

This keeps existing vanilla pregnancies and families consistent. Game start always uses these odds, settings only count for births afterwards.

### Secondary Gender Inheritance

| Parents | Alpha | Beta | Omega |
|---|---|---|---|
| Alpha + Omega | High | Medium | High |
| Alpha + Beta | High | Medium | Low |
| Beta + Omega | Low | Medium | High |
| Beta + Beta | Low | Very High | Low |
| Unknown parents | Low | Very High | Low |

### Subtype Inheritance

| Parents | Dominant | Standard | Recessive |
|---|---|---|---|
| Dominant + Dominant | Very High | Low | Low |
| Dominant + Recessive | Medium | High | Medium |
| Recessive + Recessive | Low | Low | Very High |
| Dominant + Standard | High | High | Low |
| Recessive + Standard | Low | High | High |
| Standard + Standard or unknown | Low | Very High | Low |

Dominant and Recessive Betas manifest as Unstable Betas.

### Presets

In **Omegaverse Settings** you choose how the world should look. Gender and subtype have their own preset.

| Preset | What it does |
|---|---|
| Recommended | The odds from the tables above. Mostly Betas (or Standards), the others are rarer |
| Alpha & Omega (or Dominant & Recessive) | Alphas and Omegas instead of Betas. Betas only come from the 10% minimum |
| Even | Every gender is equally common |
| Custom | Rate each gender from 0 to 5. They are weighed against each other, so 5 / 5 / 5 is the same as Even |

How a preset works:

- It sets the mix for characters without known parents, for example new courtiers
- Births keep the parent odds from the tables, the preset only pulls them toward your choice. Alpha + Beta parents still rarely get an Omega, Beta + Omega parents rarely an Alpha
- Every possible gender or subtype keeps at least 10% chance, so none can die out in a line
- A new preset only affects births after you set it

Example: a child of two Betas is about

| Preset | Alpha | Beta | Omega |
|---|---:|---:|---:|
| Recommended | 10% | 80% | 10% |
| Alpha & Omega | 45% | 10% | 45% |
| Even | 27% | 46% | 27% |
| Custom (Alpha 5, Beta 1, Omega 1) | 65% | 22% | 13% |

Under Alpha & Omega two Betas can still have a Beta child thanks to the 10% minimum. Under Even they still lean Beta, because the parents count too.

The exact numbers for every parent pair are shown in **Advanced Settings > Chances**.

### Congenital Trait Inheritance

The custom birth system inherits congenital traits with the same chances as vanilla, including:

- Intellect, beauty and physique
- Every other genetic trait, recessive ones included
- Twins use the vanilla twin chances

---

## Roadmap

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

This is my first ever mod and I'm continuing to learn and improve it as development progresses!

I'm currently testing everything myself :D so bug reports, suggestions and general feedback are especially appreciated.

If you encounter any issues or have suggestions, feel free to leave a comment or open an issue on GitHub.

The source code is publicly available and community contributions are welcome!

If you're interested in contributing, feel free to open an issue or pull request.

Thank you for checking out the mod and I hope you enjoy it!

---

## Credits

**HolgerW**: Character window GUI changes supporting both Omegaverse and vanilla parent displays.

Special thanks to everyone who has tested the mod, reported issues, offered suggestions or supported its development.


---

## Changelog

### Version 2.1.2

**Marriage**
- the concubine window shows the right chance of children too, by secondary gender like the marriage window

### Version 2.1.1

**Saves**
- much smaller save files plus faster saving: heat and rut timers no longer carry game start data with them
- old saves shrink once the cycles restart

**Marriage**
- male omegas and female alphas show up in the marriage and concubine lists again
- pregnancies the secondary genders do not allow end early instead of lowering fertility
- marriage window shows the chance of children for same sex alpha and omega couples, None for couples who cannot have any
- the AI judges fertility by secondary gender when it accepts or refuses a marriage

**Children**
- culture plus faith come from the parent whose house the child joins

**Other**
- Advanced Settings: Cleaner with Clean Character plus Clean Save (testing only, breaks existing mates)
- calmer debug menu texts, game start chances shown once
- fixed tooltip errors in trait descriptions plus the settings menu

### Version 2.1.0

**Settings**
- Omegaverse Settings interaction for every player
- change the secondary gender of any character, unmanifested children keep it as their destiny
- gender and subtype chance presets: Recommended, Alpha & Omega / Dominant & Recessive, Even or Custom
- parents still shape the odds, every gender or subtype keeps at least 10%
- Advanced Settings: the debug menu for everyone, cleaned up with an info page, Clear All plus bond resets

**Inheritance**
- same sex parents: the house parent holds the parent slot like vanilla, the other parent gives claims
- secret bastards with a same sex presumed parent follow the same rule
- bastards get no claims from their sire, legitimized children do

**Other**
- secondary genders no longer take a personality trait slot
- old saves apply the new parent slot rule to existing children
- character window updated to the current game version (trade posts, company size, profit routes, trader location)
- family tab counts all omegaverse children and siblings in the heading

### Version 2.0.0

**Births and Parentage**
- sires are real parents (vanilla parentage, heirs)
- sires get a birth event and can name the child
- newborns join the right court instead of wandering
- houses like vanilla: patrilineal follows the sire, matrilineal the bearer
- same sex parents: the child gets claims on the sires titles
- courtiers can get pregnant too, not only rulers

**Secrets and Bastards**
- bastards and secret bastards work like vanilla
- confess or hide a child by another, your spouse reacts
- confessing makes a known bastard like vanilla
- a spouse who could never have sired the child means a known bastard
- exposed secrets show the real sire right away

**Pregnancy and Twins**
- pregnancy news depends on who the sire is
- every encounter gets its own conception roll, oldest first
- twins, both can be named at birth
- children inherit traits with vanilla chances

**Mates and Fated**
- scents for alphas and omegas
- fated mates
- one mate for life, only death or fate ends the bond
- Claim as Mate scheme with events, seal the bond or back out at the end
- Fate or Loyalty when your fated shows up while you have a mate
- a mate cast aside for a fated is hurt badly
- Induce Cycle takes up to a year, faster if you get along

**Interface**
- family tab shows omegaverse parents, grandparents, children and siblings, even for the dead
- Mate row next to friends, Fated row while unclaimed
- tooltips show omegaverse relations in the vanilla line
- male omegas are clean shaven

**Saves**
- old saves update by themselves within a month
- less yearly bloat

### Version 1.1.1

- small fix to the initialization logic

### Version 1.1.0

- scheme events to induce the cycle in other characters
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
