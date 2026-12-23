# Omegaverse dev notes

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

Base chances for each parent pair are already set. They are listed in the comments at the top of `common/scripted_effects/omegaverse_scripted_effects.txt`, the values are in `common/script_values/omegaverse_chance_values.txt`. The preset chosen by the player shifts them. Every possible gender keeps at least 10%. Subtypes (dominant, standard, recessive) work the same way.

Genetic traits (beauty etc.) use vanilla chances. If the sire is female or the bearer is male, traits from other mods are not inherited by themselves.

## Omegaverse pregnancy

Used for same sex pregnancies or when the sire is female or the bearer is male. A male sire with a female bearer has a normal vanilla pregnancy.

Conception works backwards: sex happens first, the pregnancy is rolled later.

Sex -> `had_sex` memory -> quarterly on_action (with delays, so it checks monthly) -> `omegaverse_carrying_child` -> baby via `create_character`

- `make_pregnant` and `on_birth_child/mother/father` are not used.
- Don't remove the `had_sex` memory or nobody gets pregnant!
- To block pregnancies, override `omegaverse_needs_custom_pregnancy_trigger`.
- **Chance:** conception rolls against a few things like cycle stage and subtype of the bearer.
- **Too late:** `had_sex` memories older than 30 days no longer count.
- **Timing:** the pregnancy trait appears after 35-50 days, birth follows 240-270 days after conception is rolled.
- **Complications and twins:** own events, twins use the vanilla chances.
- **Vanilla pregnancies:** ended early if the mother can't bear or the real father can't sire.

## Cycles (heat and rut)

Only adult alphas (rut) and omegas (heat) have cycles.

Start -> peak -> ebb -> end -> next cycle after 3-5 years

- The first cycle starts 6-18 months after the secondary gender is revealed at 16.
- **Traits:** `omegaverse_in_heat_trait` and `omegaverse_in_rut_trait`.
- **Phase flags:** `omegaverse_cycle_start`, `omegaverse_cycle_peak`, `omegaverse_cycle_ebbed`.
- Pregnant omegas skip their heat until later.
- `omegaverse_cycle_generation` is a counter that cancels old delayed events. Use `omegaverse_reset_cycle` to stop a cycle and `omegaverse_schedule_cycle` to start a new chain.
- Induce Cycle is a secret scheme that starts a cycle early. Only players use it.

## Scent

Alphas and omegas get one of 16 random scents, saved in `var:omegaverse_scent`. When an alpha goes into rut, omegas in the same court who are attracted to them get a temporary opinion bonus. The same goes for alphas when an omega goes into heat.

## Mates

Both bonds are scripted relations between an alpha and an omega. They work next to a marriage.

- **Mate** (`omegaverse_mate`): chosen through the Claim as Mate scheme. One at a time, ends only by death or fate.
- **Fated mate** (`omegaverse_fated_mate`): found by chance, 2% a year or 5% when joining a court. Each character gets one chance. It only counts as a mate once claimed.
- Both raise opinion and fertility.

## Family and houses

A child has a sire and a bearer, both can be any sex. Vanilla only has one father and one mother slot, so the mod keeps its own lists: `omegaverse_parents`, `omegaverse_children`, `omegaverse_siblings`, `omegaverse_grandparents`. The family tab reads them.

- **House:** patrilineal = sires house, matrilineal = bearers house for same-sex couples. Other couples and bastards follow vanilla rules.
- **Same-sex couples:** the parent who gives the house gets the vanilla father or mother slot. The other parent gives claims instead.
- **Affairs:** the spouse is the presumed parent, the real sire is hidden behind a secret. `omegaverse_reveal_heritage_effect` swaps the lists when it comes out.

## Settings and saves

- **Settings:** a character interaction for players, with gender, chance presets and the debug menu under Advanced Settings.
- **Chance presets:** how common alphas, betas and omegas are, saved as global variables such as `omegaverse_setting_preset`. They only affect characters who get their secondary gender after the change.
- **Setup:** runs at game start. On older saves, a monthly check compares `omegaverse_save_version` and updates the save by itself.

## Vanilla overrides

The mod replaces these vanilla parts:

- `can_have_children_with`: vanilla checks for opposite sexes. The mod checks if one can sire and the other can bear.
- `marriage_ai_accept_fertility_modifier`: the same check for marriage AI.
- **GUI files:** `window_character.gui`, `cooltip.gui`, `interaction_templates.gui` and `interaction_concubine.gui`. Changes are marked `######### Omegaverse`.

## Fallbacks

If something is missing, the mod repairs it by itself:

- **Parents missing:** the hidden secondary gender of the child uses the basic chances instead of the parents.
- **Character without a secondary gender:** checked when they are created or join a court and once a year.
- **Adult whose secondary gender is still hidden:** revealed by a yearly check.
- **Missing family lists** (`omegaverse_parents` etc.): rebuilt by a yearly check.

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

- **Pregnancies:** conception needs the vanilla `had_sex` memory, so keep it. To block pregnancies with a female sire or male bearer, override `omegaverse_needs_custom_pregnancy_trigger`.
- **GUI:** if you also change `window_character.gui`, `cooltip.gui`, `interaction_templates.gui` or `interaction_concubine.gui`, the files need to be merged. Omegaverse changes are marked `######### Omegaverse`.
- **Overrides:** the mod overrides vanilla triggers and modifiers in files starting with `zz_`. Start yours with `zzz_` so they load later.
