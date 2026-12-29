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
- [Game Rules](#game-rules)
- [Omegaverse Settings](#omegaverse-settings)
- [Genetics and Inheritance](#genetics-and-inheritance)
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

Every child needs someone who sires and someone who bears:

- **Alphas** sire, no matter if they are a man or a woman
- **Omegas** bear, no matter if they are a man or a woman
- **Betas** work like in vanilla: men sire, women bear

Alphas are better fighters, Omegas are weaker in a fight but better diplomats. The subtype decides how strong this is.

Male Omegas are clean shaven.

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
- Spouses and concubines can conceive every month, with the same rules as vanilla couples. This covers rulers, barons, courtiers plus spouses who live in no court
- Sex gives an extra chance, also without marriage. Every encounter gets its own conception roll, oldest first, until one leads to a pregnancy
- Pregnancy news depends on who the sire is (spouse, mate, fated, lover, family or stranger)
- Pregnancy loss and complications
- Twins with vanilla chances, both can be named at birth
- Pregnant men show a baby bump and hold their belly
- Congenital traits are inherited with vanilla chances (all genetic traits, recessive ones included)

Pregnancies involving a female bearer and a male sire continue to be handled through CK3's vanilla pregnancy system. If the secondary genders do not allow the pregnancy (for example a female Alpha) it ends right away.

### Marriage

- The character finder, the marriage window and the concubine window show the secondary gender icon in every row. A heart marks characters who have a living mate in the marriage and concubine windows
- Both windows show the chance of children by secondary gender. Couples whose secondary genders allow no children show None, Unknown means one of them is not revealed yet
- The AI judges fertility by secondary gender when it proposes, accepts or refuses
- The AI may break off a betrothal once both secondary genders are known and the couple cannot have children. For your own betrothals and the ones of your court you get a popup and decide yourself. Breaking such a betrothal has only small penalties

### Bearer's House and Sire's House

The children of a married couple join the house of the parent who carries them (**Bearer's House**, matrilineal in vanilla) or the house of the other parent (**Sire's House**, patrilineal in vanilla).

- You pick it in the marriage window, two men and two women can choose too. The window already ticks the one that keeps the children in your house
- If you married or got betrothed before both secondary genders were known, a popup lets you pick once they are
- You can switch it later in the [Omegaverse Settings](#omegaverse-settings)
- The icon next to the spouse in the character window shows which one a marriage has
- The AI picks by secondary gender, so rulers keep their own house

### Parentage

The mod keeps its own family lists (parents, children, grandparents, siblings). They are the main source for who belongs to whom. The vanilla mother and father slots are used as well so heirs plus vanilla events keep working.

- Parents of different sex both get a vanilla parent slot, like vanilla
- With two men or two women vanilla only has room for one of them. It is the parent whose house the child joins. The other parent passes on claims to their counties and higher titles instead: a new title adds a claim, a lost one removes it. Children shut out by the gender law get none
- Culture and faith come from the parent whose house the child joins
- Children of concubines are not bastards. They join the house of whoever holds the concubine
- Bastards get no claims from their sire, legitimized children do
- Sires get a birth event and can name the child
- Newborns join the court of the bearer if they rule, else the sire's court, else the court their parents live in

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

The first one starts 6 to 18 months after the secondary gender is revealed. A heat or rut lasts about a year and a half, the next one follows 3 to 5 years later. Pregnant Omegas get theirs later.

The first heat or rut is a full event. Later ones show as a small popup in the corner, the Omegaverse Settings can switch them back to full events.

The current cycle stage is reflected in the character's trait description. Cycles also influence fertility and the chances of conception.

### Mates

Alphas and Omegas can bond as mates. A mate bond gives a strong opinion bonus plus a fertility boost.

- One mate for life: once bonded you cannot claim another
- Only death or fate ends a mate bond, it cannot be broken
- Close family (parents, grandparents, children, grandchildren, siblings) can only become mates if both faiths and the faiths of their lieges allow it. For fated mates this counts for more distant family too.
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
- A **Mate** row sits next to Friends, a **Fated Mate** row shows while the fated bond is unclaimed. The mate's portrait has a heart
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

Omegaverse replaces these vanilla files:

- `gui/window_character.gui`
- `gui/window_character_finder.gui`
- `gui/shared/cooltip.gui`
- `gui/interaction_templates.gui`
- `gui/interaction_marriage.gui`
- `gui/interaction_concubine.gui`
- `common/character_interactions/00_marriage_interactions.txt`
- `gfx/portraits/portrait_animations/animations.txt`
- the male body and male clothing `.asset` files in `gfx/models/portraits`

If another mod replaces the same files, whichever loads last wins. Load Omegaverse after it to keep the family lists, the Mate rows, the relation tooltips, the marriage and concubine changes plus the baby bump and pregnant pose.

It also overrides some vanilla scripts for marriage, fertility, sexuality and the sex of new characters, in files starting with `zz_`. The [dev notes](DEV_NOTES.md) list all of them.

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

### Upgrading from 2.1.1 or 2.1.2

Nothing to do, the changes apply while you play. The game rules only work in a new campaign. In a running one you can still change the presets in the Omegaverse Settings.

### Upgrading from 2.1.0

Saves from 2.1.0 update by themselves. Running heat and rut timers restart once, which shrinks the save file a lot. Old fertility penalties on male Omegas and female Alphas are removed.

### Upgrading from 1.1.x or 2.0.0

Older saves update the same way, by themselves within a month or right away through the decision. Family lists, scents, pregnancy fixes plus the new parentage rules are applied to everyone already in the world. From 2.0.0 the new parent slot rule for same sex parents is applied to existing children.

---

## Compatibility

Omegaverse aims to remain compatible with other mods by implementing its own mechanics rather than replacing vanilla systems wherever possible.

Mods that replace the same files as Omegaverse may require a compatibility patch (see [Load Order](#load-order) for the list).

Mods that significantly alter pregnancy, birth, genetics, family relationships or character creation may also require compatibility adjustments.

Making a compatibility patch? See the [dev notes](DEV_NOTES.md).

The dynasty tree is built by the game itself. It can only show parents who hold a vanilla parent slot, so a sire without a slot does not appear there. The character window shows them.

---

## Game Rules

Pick these before you start a new campaign. They cannot be changed in a running one.

- **Omegaverse: World Type:** Default, Full Equality, New Characters Male, Everyone Male, New Characters Female or Everyone Female
- **Omegaverse: Secondary Genders:** Default, Alpha & Omega or Even
- **Omegaverse: Subtypes:** Default, Dominant & Recessive or Even

The last two are [presets](#presets). They count for everyone at the start and for births afterwards, you can still change them later in the Omegaverse Settings.

### World Type

| Setting | Full Equality | Children and new characters | Characters from history |
|---|---|---|---|
| Default | no, the vanilla rules decide | like vanilla | stay |
| Full Equality | yes | like vanilla | stay |
| New Characters Male / New Characters Female | yes | only that sex | stay |
| Everyone Male / Everyone Female | yes | only that sex | replaced by a copy of that sex |

Two Betas of the same sex cannot have children, so the Alpha & Omega preset fits best for a world of only men or only women.

### Full Equality

- Everyone is bisexual. A few events can still give someone another sexuality
- Every faith accepts same-sex relations and marriage
- Men and women have the same rights in realm laws, faiths and martial customs. Titles with their own gender law like France are included
- Once a year new or changed faiths, cultures and laws are set back to this, also a faith you create or reform yourself

It wins over the vanilla rules for sexuality, same-sex relations, same-sex marriage and gender equality, so leave the vanilla Gender Equality on Default. Unlike some of the vanilla ones, the Omegaverse rules do not block achievements themselves.

### Only Men or Only Women

**New characters:** children, courtiers, councillors, chaplains, physicians, spouses, wanderers and the families the game creates for the start all have the sex you picked. Some events, titles and temples still bring in the other one.

**Marriages of the AI:** it stops proposing to the other sex and picks partners of its own sex it is attracted to and can have children with. All the usual vanilla checks still count. Rulers from 35 on without children take a partner of either sex. Your own choices always stay free.

**Characters from history** (only Everyone Male and Everyone Female):

- They are replaced by a copy who keeps their name, looks, traits, titles, claims, relations and family. If you play one of them, you play the copy
- Mothers and wives become Omegas, fathers and husbands become Alphas. The children of a marriage still follow the same house as before
- Achievements, story events, nicknames and perks of the original are lost
- The start of a new game takes longer, most of all with Everyone Female: far more characters from history are men, so there are more to replace

**Four times a year** the game looks for characters who still have the other sex and replaces them too. Whoever is busy waits for a later time: rulers at war, everyone who is pregnant, imprisoned, travelling or in an army. These late copies also lose opinions, hooks and secrets. With New Characters Male or Female the characters from history stay. Holy orders are never replaced.

---

## Omegaverse Settings

Right click any character and pick **Omegaverse Settings** (in the Friendly interactions). No debug mode needed.

- **How It Works:** short info pages about the mod, also in the welcome popup
- **Secondary Gender:** change the secondary gender of the character. Children who have not manifested yet keep your pick as their destiny. Not possible during a pregnancy
- **Chances:** pick a [preset](#presets) or your own mix for how often each secondary gender and subtype is born from now on
- **Repeat Heats & Ruts:** show them as a corner popup or as full events
- **Children's House:** switch the marriage of the character between Bearer's House and Sire's House. Children they already have together move too. Only shown if they are married
- **Advanced Settings:** the full testing menu

### Advanced Settings

Shows the character's genetics, cycle, pregnancy, family, mate bonds plus secrets and lets you:

- Reset a character to unrevealed, set their destiny, trigger hints or the manifestation
- Force sex with a random partner, the spouse or yourself, twins, other pregnancy outcomes or a birth right now
- Reset bonds, force a fated or mate bond, search for a fated mate or finish a Claim as Mate scheme
- Restart the cycle, add a heat or rut, give a new scent
- See the final chances of every parent pair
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

This keeps existing vanilla pregnancies and families consistent. These are the odds of the Default preset. Another preset picked as a game rule shifts them, but what is None here stays None.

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

Presets decide how the world should look. Gender and subtype have their own one. Pick them as a [game rule](#game-rules) before the start or under **Chances** in the [Omegaverse Settings](#omegaverse-settings) at any time. Custom is only in the settings.

| Preset | What it does |
|---|---|
| Default | The odds from the tables above. Mostly Betas (or Standards), the others are rarer |
| Alpha & Omega (or Dominant & Recessive) | Only Alphas and Omegas, no new Betas |
| Even | Every gender is equally common |
| Custom | Rate each gender from 0 to 5. They are weighed against each other, so 5 / 5 / 5 is the same as Even. 0 means never, all at 0 counts as Even |

How a preset works:

- It sets the mix for characters without known parents, for example new courtiers
- Births keep the parent odds from the tables, the preset only pulls them toward your choice. Alpha + Beta parents still rarely get an Omega, Beta + Omega parents rarely an Alpha
- There is no minimum chance. What you leave out or set to 0 is never rolled
- Only Alphas or only Omegas means no births at all, someone has to sire and someone has to bear
- A preset you change during the game only counts for births and new characters from then on

Example: a child of two Betas is about

| Preset | Alpha | Beta | Omega |
|---|---:|---:|---:|
| Default | 10% | 80% | 10% |
| Alpha & Omega | 50% | 0% | 50% |
| Even | 27% | 46% | 27% |
| Custom (Alpha 5, Beta 1, Omega 1) | 65% | 22% | 13% |

Under Even two Betas still lean Beta, because the parents count too.

The exact numbers for every parent pair are shown in **Advanced Settings > Chances**.

### Congenital Trait Inheritance

The custom birth system inherits congenital traits with the same chances as vanilla, including:

- Intellect, beauty and physique
- Every other genetic trait, recessive ones included
- Twins use the vanilla twin chances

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

### Version 3.0.1

**Portraits**
- the belly no longer comes through the Southeast Asian commoner clothes of pregnant male omegas

### Version 3.0.0

**Portraits**
- pregnant male omegas now show a baby bump!!!!! ;D
- they also hold their belly like pregnant women do

**World type**
- new game rule Omegaverse: World Type, it can only be picked before a new campaign. On Default the vanilla rules decide
- Full Equality makes everyone bisexual, lets every faith accept same-sex relations and marriage and gives men and women the same rights. Titles with their own gender law like France are included
- new or changed faiths, cultures and laws are set back to equal once a year
- New Characters Male and New Characters Female: children and most new characters are only that sex, the ones the game creates for the start too. The characters from history stay
- Everyone Male and Everyone Female also replace the characters from history with a copy of that sex, who keeps the name, titles, claims and family. The start of a new game takes longer
- whoever still has the other sex is replaced later, the game looks for them four times a year
- all four have Full Equality on too
- in these worlds the AI marries its own sex. Partners have to be attracted to each other and able to have children

**Presets**
- new game rules Omegaverse: Secondary Genders and Omegaverse: Subtypes. They count for everyone from day one and can still be changed later in the Omegaverse Settings
- the presets count exactly now, the 10% minimum is gone. A gender or subtype at 0 never shows up, so you can play with only Alphas and Omegas
- the preset Recommended is now called Default

**Omegaverse Settings**
- new How It Works pages that explain the mod, also in the welcome popup
- gender and subtype chances are in one menu now
- new option Children's House to switch a marriage between Bearer's House and Sire's House. Children they already have together move too
- the options now have descriptions

**Heat and rut**
- repeat heats and ruts show as a small popup in the corner. You can switch back to the full events in the Omegaverse Settings

**Pregnancies**
- spouses and concubines with a male bearer or a female sire can now conceive every month, with the same rules as vanilla couples. Barons and spouses who live in no court are included. Sex still gives an extra chance
- the first time a courtier has sex now counts for a pregnancy too

**Marriage and children**
- matrilineal is now called Bearer's House in the game, patrilineal Sire's House. The children of a marriage always join that house
- two men and two women can pick the house too
- when you marry, Bearer's House is ticked if your side will carry the children and Sire's House if it will sire them. You can still change it
- a marriage or betrothal made before both secondary genders were known gets a popup once both are revealed, so you can pick the house
- the marriage window and the icon in the character window show the right house
- the AI picks the house by secondary gender, so rulers keep their own
- AI rulers avoid proposing to partners they cannot have children with
- the AI now takes same sex concubines it can have children with, if its faith or the game rules allow it
- children of concubines are no longer bastards
- the AI may break off a betrothal once both secondary genders are known and the couple cannot have children
- for your own betrothals and the ones of your court you get a popup instead: keep the betrothal or break it. The wedding waits until you decide
- breaking a betrothal of a couple that cannot have children has only small penalties
- children of two men or two women get claims on all counties and higher titles of the parent without a vanilla slot, kept up to date when titles are gained or lost

**Mates**
- a dead mate no longer blocks a new one
- close family can only become mates or fated mates if both faiths allow it. This now covers both parents of same sex couples too

**Interface**
- the character finder, the marriage window and the concubine window now show the secondary gender icon in every row
- characters with a living mate now show a heart in the marriage window, the concubine window and on the mate's portrait in the character window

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
- gender and subtype chance presets: Default, Alpha & Omega / Dominant & Recessive, Even or Custom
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
