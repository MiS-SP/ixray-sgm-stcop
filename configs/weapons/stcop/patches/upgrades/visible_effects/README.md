# STCOP visible upgrade effects

This directory is the final upgrade-effect policy layer for STCOP. It is loaded by
`stcop_upgrade_patches.ltx` after every family definition and per-weapon balance patch in
both the global system INI and the standalone `item_upgrades.ltx` context.

## Contract

An ordinary upgrade node may apply only the gameplay fields represented by its UI
`property`. Examples:

- `prop_bullet_speed`: `bullet_speed` only;
- `prop_dispersion`: `fire_dispersion_base` and
  `fire_dispersion_condition_factor`;
- `prop_recoil`: camera recoil fields only;
- `prop_reliability`: wear, misfire, and dispersion-degradation fields only;
- `prop_rpm`: `rpm` only;
- `prop_weight`: `inv_weight` only.

A multi-property node keeps the union of its named categories. Purpose-built composite
properties, including component replacement and RPG-7 modules, remain intentionally
composite.

## Files

- `base_templates.ltx` cleans inherited SGM sections and STCOP-patched base templates.
- `families_*.ltx` removes cross-category values explicitly owned by STCOP family sections.
- `visible_effects_only.ltx` is the single include point and must remain the final include in
  `stcop_upgrade_patches.ltx`.

Keep gameplay values in the owning `p_*.ltx` or `upgrades/families/u_*.ltx` file. This
directory owns only DLTX key deletions. When adding or changing an upgrade, compare its
effective section after inheritance with the node's `property`; add a deletion here only
for fields outside that displayed category.
