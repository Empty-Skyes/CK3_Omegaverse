# Omegaverse dev notes

How the mod works inside. For features and settings see the [README](README.md).

- [Info](#info)
- [Inheritance](#inheritance)
- [Omegaverse pregnancy](#omegaverse-pregnancy)
- [Cycles](#cycles-heat-and-rut)
- [Scent](#scent)
- [Mates](#mates)
- [Family and houses](#family-and-houses)
- [Betrothals](#betrothals)
- [Settings menu](#settings-menu)
- [Game rules](#game-rules)
- [World Type](#world-type)
- [Setup and saves](#setup-and-saves)
- [Fallbacks](#fallbacks)
- [Vanilla overrides](#vanilla-overrides)
- [After a game patch](#after-a-game-patch)
- [Compatibility](#compatibility)

## Info

- **Sire:** makes the baby. Alphas (any sex) and male betas.
- **Bearer:** carries the baby. Omegas (any sex) and female betas.
- **Male sire + female bearer:** normal vanilla pregnancy.
- **Female sire or male bearer:** omegaverse pregnancy.
- **Destiny:** the hidden secondary gender of a child.
- **Subtypes:** alphas and omegas are dominant, standard or recessive. Betas are standard or unstable.
- **Unrevealed characters:** count by their vanilla sex (male = sire, female = bearer).

## Inheritance

Every child gets a hidden secondary gender, called destiny. It is rolled at birth from the sire (makes the baby) and the bearer (carries the baby), then becomes a trait at 16.

1. **Birth:** the child gets two flags, `omegaverse_destined_alpha/beta/omega` and `omegaverse_destined_dominant/standard/recessive`, plus the trait `omegaverse_unrevealed_secondary_gender`.
2. **Age 16:** the flags are replaced by the real trait, e.g. `omegaverse_dominant_alpha`.

Base chances for each parent pair are already set. They are listed in the comments at the top of `common/scripted_effects/omegaverse_scripted_effects.txt`, the values are in `common/script_values/omegaverse_chance_values.txt`. The preset chosen by the player shifts them. A gender at 0 is never rolled, if nothing is left the roll is even. Subtypes (dominant, standard, recessive) work the same way.

Genetic traits (beauty etc.) use vanilla chances. If the sire is female or the bearer is male, traits from other mods are not inherited by themselves.

## Omegaverse pregnancy

Used for same sex pregnancies or when the sire is female or the bearer is male. A male sire with a female bearer has a normal vanilla pregnancy.

Married and concubine couples roll once a month, like vanilla. Sex adds an extra roll, also without marriage: sex happens first, the pregnancy is rolled later.

Sex -> `had_sex` memory -> quarterly on_action (with delays, so it checks monthly) -> `omegaverse_carrying_child` -> baby via `create_character`

- `make_pregnant` and `on_birth_child/mother/father` are not used.
- Don't remove the `had_sex` memory or sex can't lead to a pregnancy!
- **Monthly roll:** uses the vanilla fertility rules (`omegaverse_monthly_conception_chance`) and child limit (`omegaverse_couple_child_limit`). It covers rulers, their courts, consorts who are in no court and barons with their consorts. The last two have their own pulse (`omegaverse_outside_court_conception_pulse`), because the ruler and court pulses miss them.
- To block pregnancies, override `omegaverse_needs_custom_pregnancy_trigger`.
- **Chance after sex:** conception rolls against a few things like cycle stage and subtype of the bearer.
- **Too late:** `had_sex` memories older than 30 days no longer count.
- **Timing:** the pregnancy trait appears after 35-50 days, birth follows 240-270 days after conception is rolled.
- **Complications and twins:** own events, twins use the vanilla chances.
- **Vanilla pregnancies:** ended early if the mother can't bear or the real father can't sire.
- **Pregnant pose for men:** the women's animations converted to the male skeleton (`male_body/omegaverse_male_body_misc_pregnant*.anim`). In `portrait_animations/animations.txt` every pregnant check is swapped for `omegaverse_portrait_pregnant_trigger`.

## Cycles (heat and rut)

Only adult alphas (rut) and omegas (heat) have cycles.

Start -> peak -> ebb -> end -> next cycle after 3-5 years

- The first cycle starts 6-18 months after the secondary gender is revealed at 16.
- **Traits:** `omegaverse_in_heat_trait` and `omegaverse_in_rut_trait`.
- **Phase flags:** `omegaverse_cycle_start`, `omegaverse_cycle_peak`, `omegaverse_cycle_ebbed`.
- Pregnant omegas skip their heat until later.
- Cycles after the first show as a message in the corner (`msg_omegaverse_cycle`). If the global variable `omegaverse_setting_cycle_events` is set, they open the events 1012 and 1013 instead.
- `omegaverse_cycle_generation` is a counter that cancels old delayed events. Use `omegaverse_reset_cycle` to stop a cycle and `omegaverse_schedule_cycle` to start a new chain.
- Induce Cycle is a secret scheme that starts a cycle early. Only players use it.

## Scent

Alphas and omegas get one of 16 random scents, saved in `var:omegaverse_scent`. When an alpha goes into rut, omegas in the same court who are attracted to them get a temporary opinion bonus. The same goes for alphas when an omega goes into heat.

## Mates

Both bonds are scripted relations between an alpha and an omega. They work next to a marriage.

- **Mate** (`omegaverse_mate`): chosen through the Claim as Mate scheme. One at a time, ends only by death or fate.
- **Fated mate** (`omegaverse_fated_mate`): found by chance, 2% a year or 5% when joining a court. Each character gets one chance. It only counts as a mate once claimed.
- Both raise opinion and fertility.
- Family is blocked unless both faiths and the faiths of their lieges allow it: close family for mates (`omegaverse_is_mate_blocked_family_trigger`), extended family too for fated mates (`omegaverse_is_fated_blocked_family_trigger`). Both use vanilla family plus the omegaverse lists.

## Family and houses

A child has a sire and a bearer, both can be any sex. Vanilla only has one father and one mother slot, so the mod keeps its own lists: `omegaverse_parents`, `omegaverse_children`, `omegaverse_siblings`, `omegaverse_grandparents`. The family tab reads them.

- **House:** patrilineal = Sire's House, matrilineal = Bearer's House, for every married couple. The game shows the new names, script still uses the old ones. Children of concubines join the house of whoever holds the concubine. Bastards follow vanilla rules.
- **Same-sex couples:** the parent who gives the house gets the vanilla father or mother slot. The other parent gives claims instead, on all counties and higher titles. They are kept in the variable list `omegaverse_slotless_claims` and follow title gains and losses.
- **Affairs:** the spouse is the presumed parent, the real sire is hidden behind a secret. `omegaverse_reveal_heritage_effect` swaps the lists when it comes out.

### Which house a marriage has

Always ask `omegaverse_is_matrilineal_marriage_trigger = { SPOUSE = ... }`, the game itself is often wrong:

- **Two men:** the game never saves matrilineal. It is stored in the variable list `omegaverse_matrilineal_husbands` on both.
- **Two women:** the game saves every marriage as matrilineal. Sire's House is stored in the variable list `omegaverse_lineality_swapped` on both.
- **Man and woman:** the same list is used when the house was switched later.

How it gets picked:

- **Marriage window:** `omegaverse_bearers_house_default_trigger` decides what is ticked for the player. For two men and two women `omegaverse_husbands_matrilineal_send` saves the pick when the offer is sent.
- **Popup:** `omegaverse_settings.4001`, if a couple was married or betrothed before both secondary genders were known. Betrothed couples get the pick at the wedding (`omegaverse_house_pick_wedding`).
- **Settings menu:** `omegaverse_swap_lineality_effect`, moves the children they already have too.
- **AI:** two women get Sire's House like other couples (`omegaverse_ai_two_women_house`). With only males or only females `omegaverse_ai_same_sex_house` keeps the children in the house of the ruler or noble.
- **Character window:** the vanilla icon only knows what the game saved. If it differs, `omegaverse_marriage_icon_sire` or `omegaverse_marriage_icon_bearer` shows instead.

## Betrothals

When a secondary gender is revealed at 16, both sides of a betrothal are checked. Betrothed characters, player included, are revealed on their 16th birthday instead of a month later, before they can marry.

**They can have children:** a player gets the house popup from above.

**They cannot have children:**

1. Each AI side gets one roll (`omegaverse_ai_break_betrothal_chance`) to break it through the vanilla `break_betrothal_interaction`.
2. If nothing broke, a player who decides for one side (own betrothal, courtier or landed child, same rules as vanilla) gets the popup `omegaverse_manifestation.0004`. It breaks it at the same mild costs and shows them.

- While the popup is open, `omegaverse_betrothal_hold` keeps the couple from marrying (`omegaverse_betrothal_not_on_hold_trigger` in both marriage interactions).
- The costs for these pairs are mild, also in the normal vanilla interaction (`omegaverse_childless_break_costs_effect`).

## Settings menu

A character interaction for players (`omegaverse_settings_interaction`), the events are in `omegaverse_settings_events.txt`.

- **Main menu:** `omegaverse_settings.0001`. The label of an option shows the current pick.
- **How It Works:** `omegaverse_settings.6001` to `6007`, text only. The welcome popup (`omegaverse_setup.0001`) opens them too. Update their texts when a mechanic, setting or game rule changes.
- **Chances:** `omegaverse_settings.2000` leads to the gender and subtype presets. They are saved as global variables (`omegaverse_setting_preset`, `omegaverse_setting_sub_preset`) and only affect characters who get their secondary gender after the change
- **Preset names:** the preset called Default in the game is `recommended` in the loc and game rule keys.
- **Advanced Settings:** the og debug menu, `omegaverse_debug.9000`.

### Hidden tools

The rerolls (`omegaverse_debug.9013`, normal and extreme) and the Cleaner (`omegaverse_debug.9012`, Clean Character and Clean Save) still work but have no visible button, because they can break a lot. To show them, remove `trigger = { always = no }` from their two options in `omegaverse_debug.9000`.

## Game rules

All three are in `common/game_rules/omegaverse_game_rules.txt`. Rules are locked once a game has started.

- **Secondary Genders** (`omegaverse_gender_preset`) and **Subtypes** (`omegaverse_subtype_preset`): `omegaverse_apply_preset_rules_effect` copies them into the settings before the first setup, so they count for the start roll too.
- **World Type** (`omegaverse_new_characters`): see below.

| World Type | Key | Full Equality | Only one sex | Replaces history |
|---|---|---|---|---|
| Default | `omegaverse_new_characters_both` | no | no | no |
| Full Equality | `omegaverse_new_characters_equal` | yes | no | no |
| New Characters Male / Female | `omegaverse_new_characters_new_males` / `_new_females` | yes | yes | no |
| Everyone Male / Female | `omegaverse_new_characters_males` / `_females` | yes | yes | yes |

Don't check the rule itself, use the triggers:

- `omegaverse_recommended_rules_trigger`: Full Equality is on
- `omegaverse_only_males_trigger`, `omegaverse_only_females_trigger`, `omegaverse_one_sex_trigger`: only one sex
- `omegaverse_history_swap_rule_trigger`: history is replaced too
- `omegaverse_same_sex_marriage_rule_trigger`: same-sex marriage, by rule or the vanilla one

## World Type

### Full Equality

It wins over the vanilla game rules. `has_game_rule` on a vanilla rule does not see it. That is why vanilla checks of `full_gender_equality` (doctrine choices, martial custom texts, Genghis Khan, Seljuk leader) still act like the rule is off.

- **Start:** `omegaverse_vanilla_rules_game_start_effect` runs the vanilla effects for same-sex relations, sexuality and gender equality. It also covers what vanilla skips: the sexuality of barons and their families plus titles with their own gender law. No rulers are removed.
- **Yearly check** (`yearly_global_pulse`, a few weeks after January 1st): `omegaverse_yearly_equal_faiths` sets rites and martial customs back, `omegaverse_yearly_equal_laws` realm laws and title laws. Only what differs is touched. Titles without a holder at the start get their law here later.
- **Faiths:** their doctrines follow the rites, so only the rites are changed.
- **Barons:** their realm laws are left alone, `every_ruler` skips them.

### New characters

Script cannot change the sex of a character. New ones get the right sex where script can set it, the others are swapped for a new character.

- **Set directly:** omegaverse births, vanilla births (`omegaverse_vanilla_pregnancy_sex`), the `*_female_chance` values, two pool templates and the families from `game_rule_create_spouse_and_children`.
- **Generated at the start:** `omegaverse_start_sex_effect` swaps everyone the game generated without family, spouses included.
- **Generated later:** the game fills new courts, the pool, guests and mercenary bands by itself, half and half. `omegaverse_new_court_sex` swaps the wrong ones a day later.
- **Left out of both:** family, historical characters and anyone with a job other than a council seat or court physician. The new one takes over those jobs together with the education. Chaplains only change if the clergy rules of both faiths allow the new sex.
- Lowborn historical characters are listed in `omegaverse_history_character_effects.txt`, so the start swap knows them.

### Characters from history

Only with Everyone Male or Everyone Female. `omegaverse_history_swap_effect` (`omegaverse_swapped_effects.txt`) replaces them with a copy of the other sex before the setup roll. The weddings are after it (`omegaverse_history_swap_weddings_effect`), because they need the secondary genders.

- **Secondary gender:** mothers and wives become Omegas, fathers and husbands become Alphas (their partners get a role that fits). So patrilineal and matrilineal mean the same as before.
- **Vanilla parent slot:** two parents of the same sex share one. The ruler gets it. If both rule, the bearer gets a child who is their only heir. Else the one whose house the child has gets it. The other parent is only in the omegaverse lists.
- **Titles:** camps, estates and nomad camps belong to a title, so they move with it. Afterwards `omegaverse_hs_lieges_effect` gives every vassal their old liege back.
- **Lost:** everything by character id (story events, achievements), nicknames and perks.
- **Left out:** rulers at war (script cannot hand over a war), holy orders, clergy whose faith does not allow the new sex and everyone who is pregnant, imprisoned, travelling or in an army.

### Sweep

`omegaverse_sweep` (`omegaverse_sweep_effects.txt`) swaps every living AI character who still has the wrong sex, no matter where they come from. It runs 10 days after the start, then four times a year from `yearly_global_pulse`.

- Uses the same phases as the history swap (`omegaverse_hs_swap_list_effect`). The extra parts only run while the global `omegaverse_sweep_running` is set: secondary gender, omegaverse family lists, more relations, truces (always five years) and court positions.
- **At a later sweep:** at war or a war is fought for them, in an army, imprisoned, hostage, travelling, at an activity, pregnant or their partner is, target of a scheme of the player.
- **Never:** holy orders and clergy if the rite forbids the new sex.
- **Also lost:** opinions, hooks, secrets and schemes.
- With New Characters everyone of the other sex who is left at the end of the start gets the flag `omegaverse_history_stays` and is skipped.
- Court positions are listed twice, once to save and once to restore. Positions of other mods have to be added to both.

### AI marriages

- `omegaverse_ai_one_sex_marriage_trigger` in both marriage interactions stops AI proposals to the other sex and to partners of the same sex who are not attracted or cannot have children. AI rulers from 35 on without children may still marry the other sex.
- `omegaverse_same_sex_matches` is the backup, once a year for unmarried AI rulers and their dynasty members at court from age 20. Matches from other courts need a yes from the vanilla marriage interaction. Courts of players are left alone.

## Setup and saves

- **New game:** `on_game_start_after_lobby` runs the World Type parts, the setup and the weddings. The order matters, see the top of `omegaverse_on_actions.txt`.
- **Older saves:** a monthly check compares `omegaverse_save_version` with `omegaverse_current_save_version` and updates the save by itself. The decision does the same right away. Raise the value when old saves need an update or the changelog popup should show.
- **No cycle events from the lobby:** delayed events would copy its huge scope into the save. The setup only marks the cycles, `omegaverse_start_pending_cycles` starts them.

## Fallbacks

If something is missing, the mod repairs it by itself. The gender, family and parentage checks wait until the setup has run (`omegaverse_setup_done_trigger`):

- **Parents missing:** the hidden secondary gender of the child uses the basic chances instead of the parents.
- **Character without a secondary gender:** checked when they are created or join a court and once a year.
- **Adult whose secondary gender is still hidden:** revealed by a yearly check.
- **Missing family lists** (`omegaverse_parents` etc.): rebuilt by a yearly check.
- **Mate died:** the bond is removed a day later, older saves get a yearly check.

## Vanilla overrides

Scripts are in files starting with `zz_`. Changed lines in script and GUI copies are marked `######### Omegaverse`.

**Children and marriage**

- `can_have_children_with`: vanilla checks for opposite sexes. The mod checks if one can sire and the other can bear.
- `marriage_ai_accept_fertility_modifier`: the same check for marriage AI, also when an AI ruler or heir is the one proposing.
- `ai_wants_matrilineal_marriage`: only bearers want matrilineal, sires always patrilineal.
- `marriage_ai_accept_succession_modifier` and `marriage_interaction_auto_accept_trigger`: the incorrect lineality check goes by sire and bearer (`omegaverse_incorrect_lineality_trigger`).
- `has_proper_reason_to_break_betrothal_trigger`: a couple that cannot have children counts as a proper reason.
- `pregnancy_is_bastard`: also needs a running pregnancy, because the mod can end a vanilla pregnancy before the bastard event runs.
- `00_marriage_interactions.txt`: full vanilla copy. Holds the house pick, betrothal and AI marriage checks. The AI also takes same-sex concubines it can have children with.

**World Type**

- `allowed_to_marry_same_sex_trigger`: Full Equality counts too.
- `heterosexuality_chance`, `homosexuality_chance`, `bisexuality_chance` and `asexuality_chance`: Full Equality comes first.
- **Female chance values** (`root_soldier_female_chance` etc.): follow the sex of new characters. Use them for your own characters.
- `pool_repopulate_intrigue` and `pool_repopulate_learning`: only the female chance is new.
- `game_rule_create_spouse_and_children`: follows the sex of new characters.

**Looks and texts**

- `should_use_fat_animation` and the three `should_use_*pregnant_animation` triggers: pregnant men count too.
- **Baby bump:** `male_body.asset` and the male clothing `.asset` files have an added pregnant shape (`omegaverse_bs_body_pregnant`).
- **Pregnant pose:** `portrait_animations/animations.txt`. The changes have no marker, search for `omegaverse_portrait_pregnant_trigger`.
- **GUI files:** `window_character.gui`, `cooltip.gui`, `interaction_templates.gui`, `interaction_concubine.gui`, `interaction_marriage.gui` and `window_character_finder.gui`.
- **Matrilineal/patrilineal texts:** renamed to Bearer's House and Sire's House in `localization/english/replace/omegaverse_lineality_l_english.yml`.

## After a game patch

Compare these with the new vanilla files and add the changes again:

- all `zz_` files, `00_marriage_interactions.txt` and the GUI files
- `animations.txt`, `male_body.asset` and the male clothing `.asset` files
- `omegaverse_history_character_effects.txt`: make the list new if `history/characters` changed
- `omegaverse_couple_child_limit`: the child limits per rank are typed in, script cannot read them from the defines
- the court position lists of the sweep, if there are new positions

The Princes of Darkness patch (`omegaverse_pod`) has its own `animations.txt` made from the PoD file. Copy that one again after every PoD update too.

## Compatibility

What to know if your mod touches births, parents, traits or the same files.

### Babies and parents

A baby has a sire and a bearer. If the sire is female or the bearer is male, the baby is made with `create_character`, so `on_birth_child/mother/father` never fire.

- These babies have the flag `omegaverse_child`.
- Read their parents from `var:omegaverse_bearer` and `var:omegaverse_sire` on the baby. The sire can be missing.
- `mother` and `father` are not reliable. Same-sex parents only fill one of them.
- The bearer can be male, so avoid `is_female` checks on a mother.
- `on_join_court` fires for these babies too. If yours assigns traits there skip characters with `omegaverse_child`.
- If you change the parents of a character, update the variable list `omegaverse_parents` too. The family tab reads it.

### Suggestion: inheriting your own traits

Traits from your mod are not inherited by these babies. One option is to add them one day after birth, once the parents are set. This is only an example, so use whatever fits your mod:

```
on_character_created = {
    on_actions = { delay = { days = 1 } my_compat_newborn }
}

my_compat_newborn = {
    effect = { # keep checks in here, not in a trigger
        if = {
            limit = {
                has_character_flag = omegaverse_child
                age < 1
            }
            # var:omegaverse_bearer = carried the baby, any sex
            # var:omegaverse_sire = made the baby, any sex, can be missing
            # your inheritance here
        }
    }
}
```

### Checking characters

- **Secondary gender:** use `has_trait_with_flag` with `omegaverse_alpha_gender`, `omegaverse_beta_gender` or `omegaverse_omega_gender`. There are several traits per gender.
- **Who can have children:** use `omegaverse_can_sire_trigger` and `omegaverse_can_bear_trigger`.
- **Pregnant:** check the trait `omegaverse_carrying_child` as well as `is_pregnant`.

### Pregnancies and files

- **Pregnancies:** conception from sex needs the vanilla `had_sex` memory, so keep it. To block pregnancies with a female sire or male bearer, override `omegaverse_needs_custom_pregnancy_trigger`.
- **Files:** if you also change one of the vanilla copies from [Vanilla overrides](#vanilla-overrides) (GUI, marriage interactions, animations), the files need to be merged. The same markers show the omegaverse changes.
- **Overrides:** the mod overrides vanilla triggers and modifiers in files starting with `zz_`. Start yours with `zzz_` so they load later.
