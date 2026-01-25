### This page exists to explain the halos that are added by Descended Angel, and what they do.

Currently, all the halos can be equipped in the custom halo slot added by the mod using Curios API. When equipped, the halos grant 4 buffs. The basic ones are an increase in health, and an increase in armor. The halos also increase healing while they are equipped, and increase the damage the Player does against the undead.

All four bonuses are scaled by tier, meaning the higher the tier the larger the bonuses. The health and armor are scaled by `base + multi(tier - 1) * tier`. which is then multiplied by an _effectiveness modifier_. The _base_, _multi_ and _effectiveness_ are all alterable in the Config files.

The increased healing and increased damage vs undead are done through onLivingHeal and onLivingHurt events, where `1 + basePerTier * tier` added to the default healing/damage. This _basePerTier_ can also be edited in the Config file for the mod.


The halo models are made using Blockbench, and rendered using Geckolib.