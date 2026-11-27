***Who doesn't want mpreg in their medieval dynasty simulator?!***

---

Bring the Omegaverse to the medieval world of Crusader Kings III!
This mod adds an Omegaverse-inspired secondary gender system to CK3, featuring genetic inheritance, male pregnancy, custom pregnancy mechanics, and heats and ruts.

---

## Features

### Secondary Genders
Characters can be **Alpha**, **Beta**, or **Omega**, with an additional genetic subtype of **Dominant**, **Standard**, or **Recessive**.
Dominant and Recessive Betas present as **Unstable Beta**.
The mod assigns genetics to living characters after the lobby. Children born during play can inherit their genetics through both vanilla and custom births. The tables below cover startup and inheritance rolls.

### Hidden Genetics
A child's secondary gender starts out hidden. A hint updates the hidden trait description three months after their **10th birthday**, and the reveal is scheduled one month after their **16th birthday**. Players can see events for their own character or their children.

### Pregnancy & Birth
The custom pregnancy system supports eligible male characters carrying a child and eligible female characters siring one. CK3 handles pregnancies with a female bearer and a male sire through its vanilla system.
Custom pregnancy events cover birth, pregnancy loss, and complications. Custom births record the bearer and sire, roll for congenital traits such as intellect, beauty, and physique, and give the child the sire's house where available, falling back to the bearer's house.

### Cycles, Heats & Ruts
Adult Alphas experience ruts and adult Omegas experience heats. Trait descriptions track the current stage, and the cycle affects fertility.

### Character Window
The **Parents** row displays the mod's recorded parents when available and falls back to CK3's standard parent display.

---

## Information
This is my first ever mod, so please bear with me while I continue developing and improving it!
I'm currently working with just one tester, so bug reports and feedback are especially appreciated.
If you encounter any issues or have suggestions, please leave a comment!
Thanks for checking out the mod, and I hope you enjoy it!!!

### Compatibility
Other mods that replace `gui/window_character.gui` may need a compatibility patch to show the Omegaverse Parents row.

### Credits
Thanks to **HolgerW** for the character window GUI changes that show either Omegaverse parents or vanilla parents!

---

## Roadmap
- Functional bastard system
- Expand relationship support in the character window
- More Events
- Waaaaay too many things...

---

## Starting Character Genetics

After the lobby, these rolls apply to living characters age 16 or older who have yet to receive a secondary gender or the hidden genetics trait. Pregnancy takes priority over existing parenthood. Characters under 16 go through the inheritance roll and start with hidden genetics.

| Character at Game Start | Alpha | Beta | Omega |
|---|---:|---:|---:|
| Pregnant | 0% | 50% | 50% |
| Male with children | 50% | 50% | 0% |
| Female with children and not pregnant | 0% | 50% | 50% |
| Childless and not pregnant (intended) | 13.6% | 72.7% | 13.6% |


## Secondary Gender Genetics (Alpha / Beta / Omega)
| Parent Pair | Alpha | Beta | Omega |
|---|---:|---:|---:|
| Alpha + Omega | 40% | 20% | 40% |
| Alpha + Beta | 55% | 35% | 10% |
| Beta + Omega | 10% | 35% | 55% |
| Beta + Beta | 10% | 80% | 10% |
| Fallback | 15% | 70% | 15% |

## Genetic Subtype Inheritance (Dominant / Standard / Recessive)
| Parent Pair | Dominant | Standard | Recessive |
|---|---:|---:|---:|
| Dominant + Dominant | 80% | 15% | 5% |
| Dominant + Recessive | 25% | 50% | 25% |
| Recessive + Recessive | 5% | 15% | 80% |
| Dominant + Standard | 45% | 50% | 5% |
| Recessive + Standard | 5% | 50% | 45% |
| Standard + Standard | 10% | 80% | 10% |
| Fallback | 10% | 80% | 10% |
