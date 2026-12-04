# Main
This page is a dump of all genes from the mod. The information about the genes presented here may not be complete, as it only provides general features and introductory information, while other parts of the mechanics are explained as you use the gene.

Use ctrl+f for navigation.

This information is relevant for version: [v2.3.7](https://github.com/WVCSergkart/WVC_RacesBiotech/releases/tag/v2.3.7_MechamatasNight)

# Archite
## Never dead
defName: `WVC_NeverDead` | geneClass: `WVC_XenotypesAndGenes.Gene_Undead`

> Carriers of this gene cannot die. No matter how severe their wounds are, they always rise from the dead. The only way to kill them is to destroy their entire body.


- Complexity: +7
- Archite capsules: +2

- Effects:
	* In case of death, after some time the carrier will be resurrected, completely healthy and without damage.
	* If the carrier’s brain was destroyed, then the carrier loses all experience in skills.
	* Cannot resurrect rotten bodies.
	* If the carrier's body has rotted at the time of resurrection, it will be resurrected as a shambler of the owner's faction.

**Selection weight (Genepack chance)**: 0.032% or 0.00032

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Undead
defName: `WVC_Undead` | geneClass: `WVC_XenotypesAndGenes.Gene_Undead`

> Carriers of this gene cannot die. No matter how severe their wounds are, they always rise from the dead. The only way to kill them is to destroy their entire body.


- Complexity: +7
- Archite capsules: +2

- Effects:
	* In case of death, after some time the carrier will be resurrected, completely healthy and without damage.
	* If the carrier’s brain was destroyed, then the carrier loses all experience in skills.
	* Cannot resurrect rotten bodies.
	* If the carrier's body has rotted at the time of resurrection, it will be resurrected as a shambler of the owner's faction.
	* Cooldown between resurrections will take 2-12 days.

**Selection weight (Genepack chance)**: 0.032% or 0.00032

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Backup
defName: `WVC_Backup` | geneClass: `WVC_XenotypesAndGenes.Gene_Backup`

> Carriers of this gene have a strong psychic connection with the mechanoid fleet. Upon death, their body skips to the nearest ship, where they undergo regeneration and can then return.


- Complexity: +3
- Archite capsules: +3

- Effects:
	* Destroys the pawn's body upon death.
	* The pawn can be recalled through the console, summoned as a boss mechanoid.
	* This summoning returns all pawns that died with this gene, if they still exist.
	* Only a mechanitor can summon.
	* Summon will fail if mechhive is deactivated.

**Selection weight (Genepack chance)**: 0.0009999999% or 1E-05

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Destined dead
defName: `WVC_Dustogenic_Reincarnation` | geneClass: `WVC_XenotypesAndGenes.Gene_Reincarnation`

> Carriers of this gene have a strong connection with the psychic field. Their death never happens by accident, this event is part of their destiny. And when fate takes its toll and death overtakes them, descendants will surely come to replace them.


- Takes effect after age: 13

- Complexity: +3
- Archite capsules: +1

- Effects:
	* After death, within 15 days, a descendant may arrive.
	* If the pawn is resurrected during this time, the descendant will not arrive.
	* Descendant inherits xenotype, genes, backstory, skills, traits and apperance of the carrier.
	* Chrono age must be above 200 years.

**Selection weight (Genepack chance)**: 0.032% or 0.00032

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Obsession
defName: `WVC_Obsession` | geneClass: `WVC_XenotypesAndGenes.Gene_Obsession`

> Carriers of this gene have a strong psychic bond with their children. Upon death, part of their personality and memories is passed on to one random offspring.


- Takes effect after age: 13

- Complexity: +3
- Archite capsules: +1

- Effects:
	* Upon death, replaces the backstory, skills, and traits of one random offspring.
	* If the target pawn is not an adult, only skills are replaced.
	* The target pawn must belong to the player's faction and be on the same map as the deceased.
	* The target pawn must be older than the baby.

**Selection weight (Genepack chance)**: 0.032% or 0.00032

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Cellular
defName: `WVC_Shapeshift_Deathless` | geneClass: `WVC_XenotypesAndGenes.Gene_Cellular`

> Carriers of this gene have archites that transfer their consciousness to the cellular-psychic level, making them almost unkillable. As long as their body has a piece of dark archotechnology in it, they can recover.


- Complexity: +7
- Archite capsules: +4

- Effects:
	* Incoming damage multiplier +20%
	* Mental break threshold +10%
	* Scarifier scars +2.0
	* Carrier cannot be killed by direct damage.
	* Allows to kill the carrier by extracting the anomaly shard.
	* Healing: 1 hp/day

**Selection weight (Genepack chance)**: 0.0009999999% or 1E-05

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Dead stomach
defName: `WVC_DeadStomach` | geneClass: `WVC_XenotypesAndGenes.Gene_HungerlessStomach`

> Carriers of this gene never experience hunger. They get the vitamins and nutrients the body needs differently.


- Complexity: +7
- Metabolic efficiency: -8
- Archite capsules: +1

- Effects:
	* Hunger rate factor x10%
	* Hunger bar is replenished over time.
	* Efficiency depends on overall metabolism.

- Immune to:
	* Gut worms

- Mood:
	* Removes: Ate low-class food: -8

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
## Incrementer
defName: `WVC_Incrementer` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that can instantly install any standard implants into the carrier.


- Complexity: +1
- Archite capsules: +1

- Gives ability:
	* Incrementer

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
## Total healing
defName: `WVC_MechaHidden_ArchiteForge` | geneClass: `WVC_XenotypesAndGenes.Gene_RestoreMissingBodyParts`

> Carriers of this gene have archites that regenerate lost limbs or heal scars.


- Complexity: +4
- Archite capsules: +2

- Effects:
	* Restores a missing body part or heals scars every 15-30 days.

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
## Invisibility
defName: `WVC_Invisibility` | geneClass: `WVC_XenotypesAndGenes.Gene_Invisibility`

> Carriers of this gene can psychically influence the minds of others, becoming completely invisible to them.


- Complexity: +4
- Archite capsules: +1

- Effects:
	* In invisibility, the carrier gets tired and hungry very quickly.
	* Allows to toggle invisibility.

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
## Death refusal
defName: `WVC_DeathRefusal` | geneClass: `WVC_XenotypesAndGenes.Gene_DeathRefusal`

> Carriers of this gene have archites capable of slowly generating seeds of nanoscale archotech machines that can recreate life.


- Complexity: +7
- Archite capsules: +1

- Effects:
	* Every 6 days gives 1 death refusal attempt up to a maximum of 2.

**Selection weight (Genepack chance)**: 0.022% or 0.00022
## Repair skin
defName: `WVC_RepairSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_ArchiteSkin`

> Carriers of this gene have archites that restore skin and repair clothes.


- Complexity: +4
- Archite capsules: +1

- Effects:
	* Very slowly regenerates external wounds and scars
	* If there are no wounds or scars, repairs the clothes worn by the owner.

**Selection weight (Genepack chance)**: 0.025% or 0.00025
## Stasis stomach
defName: `WVC_StasisStomach` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene have archites that greatly slow down the body's natural utilization of nutrients.


- Complexity: +3
- Archite capsules: +3

- Effects:
	* Hunger rate factor x0%

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Archite blood
defName: `WVC_MechaPowerSource_Vanometric` | geneClass: `Verse.Gene`

> Carriers of this gene have archites in their blood, which improve blood circulation and optimize blood saturation with nutrients. Which improves the genetic and metabolic quality.


- Complexity: +5
- Metabolic efficiency: +5
- Archite capsules: +2


**Selection weight (Genepack chance)**: 0.075% or 0.00075

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
## Devourer
defName: `WVC_Chimera_Devourer` | geneClass: `WVC_XenotypesAndGenes.Gene_Devourer`

> Carriers of this gene have corrupted archites capable of disassembling a person into atoms in seconds, absorbing the genetic code and converting the victim into reserves of nutrients.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +5
- Archite capsules: +3

- Effects:
	* Max nutrition +2
	* Allows to kill any pawn and gaining a long-lasting hunger buff.
	* It is considered an execution.
	* Absorbs all accumulated experience of the target.
	* Using the ability can inhumanize the caster.
	* Chimera: Absorbing all target genes.
	* Nucleus: Trigger fleshmass overgrow.
	* Fleshshaper: Adds the target's xenotype to the list of available ones.

- Gives ability:
	* Devourer

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Mecha-network
defName: `WVC_MechaAI_MechanitorNetwork` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that enhance the owner's psychic mechanitor abilities. Thanks to this, the mechanoids distribute their load within the psychic network, which allows for increased efficiency of the mechs under the owner's control.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Mech repair speed +50% (colony mechs >= 8)
	* Mech gestation speed +50% (colony mechs >= 12)
	* Mech work speed offset +50% (colony mechs >= 16)
	* Mech work speed offset +25% (colony mechs >= 20)
	* Mech repair speed +25% (colony mechs >= 20)
	* Mech gestation speed +25% (colony mechs >= 20)
	* Mech work speed offset +25% (colony mechs >= 24)
	* Mech repair speed +25% (colony mechs >= 24)
	* Mech gestation speed +25% (colony mechs >= 24)
	* Mech work speed offset +50% (colony mechs >= 30)
	* Mech repair speed +50% (colony mechs >= 30)
	* Mech gestation speed +50% (colony mechs >= 30)

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Fleet connected
defName: `WVC_ArchiteFleetConnected` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that amplify the mechlink's signal, allowing the bearer to establish a stable link with a nearby fleet of mechanoids and use their systems. This link opens up access to the almost endless possibilities of mechanoid control.


- Complexity: +3
- Archite capsules: +2

- Suppressed traits:
	* Psychically dull
	* Psychically deaf

- Effects:
	* Mech bandwidth +74.0
	* Mech control groups +6
	* Mech work speed offset +100%
	* Mech gestation speed +100%
	* Mech repair speed +100%

**Selection weight (Genepack chance)**: 0.125% or 0.00125

# Fleshmass
## Sacrificer
defName: `WVC_Sacrificer` | geneClass: `WVC_XenotypesAndGenes.Gene_Sacrificer`

> Carriers of this gene have a special psychic connection with the void. They involuntarily act as a beacon for void energy, slowly consuming those around them. However, this comes with a reward.


- Takes effect after age: 3

- Complexity: +7
- Archite capsules: +3

- Effects:
	* Allows to edit xenogenes.
	* While the monolith and mechhive is active, it sacrifices one pawn every few hours.
	* The target is selected relative to the selected gene mode.
	* Each pawn killed in this way is exchanged for a reward determined by the mode.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Holder
defName: `WVC_Holder` | geneClass: `WVC_XenotypesAndGenes.Gene_Holder`

> Carriers of this gene have archites that are capable of disassembling and reassembling pawns with a specific genetic pattern.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +6
- Archite capsules: +3

- Effects:
	* Allows to hold pawns. Pawn must have the holded gene.
	* Time for held pawns progresses unevenly. Their illnesses can progress and their wounds can heal, but their intellectual abilities are completely frozen.
	* Holded pawns cannot die while they are in the gene. However, if their illnesses progress too much, they may die upon leaving the holder.
	* Pawns can be released at any time.

**Selection weight (Genepack chance)**: 0% or 0
## Holded
defName: `WVC_Holded` | geneClass: `WVC_XenotypesAndGenes.Gene_Holded`

> Carriers of this gene have archites that are capable of holding the consciousness of the carriers while they are being held by the holder.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +3

- Effects:
	* Pawns with this gene can be held by the holder gene.
	* If the pawns have no tasks, they will automatically look for a holder.
	* While held, only some hediffs and some genes remain active.

**Selection weight (Genepack chance)**: 0% or 0
## Fleshmass nucleus
defName: `WVC_FleshmassNucleus` | geneClass: `WVC_XenotypesAndGenes.Gene_FleshmassNucleus`

> Carriers of this gene have archites that form inside the fleshmass nucleus. It causes constant mutations. However, the death of the carrier can cause the appearance of a fleshmass heart.


- Takes effect after age: 13

- Complexity: +3
- Archite capsules: +5

- Effects:
	* Healing: for each mutation (mutation level * 2) hp/day
	* Causes mutations from time to time.
	* Mutations obtained in this way differ from the standard ones.
	* If the mutation fails, one of the mutations progresses and becomes stronger.
	* Death of the gene carrier spawns a fleshmass heart.

- Mood:
	* Removes: Flesh tentacle: -6
	* Removes: Flesh whip: -6

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
## Fleshmass heart
defName: `WVC_FleshmassHeart` | geneClass: `WVC_XenotypesAndGenes.Gene_FleshmassHeart`

> Carriers of this gene have archites that form inside the fleshmass heart. It causes constant mutations. However, the death of the carrier can cause the appearance of a fleshmass entity.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +2

- Effects:
	* Mutations delay factor x170%
	* Healing: for each mutation (mutation level * 2) hp/day
	* Causes mutations from time to time.
	* Mutations obtained in this way differ from the standard ones.
	* If the mutation fails, one of the mutations progresses and becomes stronger.
	* Death of the gene carrier spawns a fingerspike or toughspike.

- Mood:
	* Removes: Flesh tentacle: -6
	* Removes: Flesh whip: -6

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Fleshmass thinker
defName: `WVC_FleshmassBrain` | geneClass: `WVC_XenotypesAndGenes.Gene_FleshmassBrain`

> Carriers of this gene have a cancerous mass of semi-sentient flesh in their brains, capable of some limited thought and communication with the carrier. This allows them to process information from several points of view and conduct passive research.


- Takes effect after age: 13

- Complexity: +1
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Research speed +10%
	* Passively generates research points.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
## Fleshmass armor
defName: `WVC_FleshmassArmor` | geneClass: `WVC_XenotypesAndGenes.Gene_FleshmassArmor`

> Carriers of this gene have a cancerous mass of semi-sentient flesh all over their skin which provides decent protection but damages clothing due to constant growths.


- Complexity: +1
- Metabolic efficiency: +1
- Archite capsules: +2

- Effects:
	* Incoming damage multiplier x80%
	* Flammability x120%
	* Armor - Blunt +75.0%
	* Armor - Sharp +63.0%
	* Armor - Heat -12.0%
	* Damage to apparels: 40 hp/day
	* Damage is reduced in space.
	* Ignores nudist clothing.

- Mood:
	* Removes: Ratty apparel: -3
	* Removes: Tainted {0}: -5

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
## Deadlife builder
defName: `WVC_FleshmassBuilder` | geneClass: `WVC_XenotypesAndGenes.Gene_DeadlifeBuilder`

> Carriers of this gene have a cancerous mass of semi-sentient flesh with nests of archites capable of performing some construction work and repairing buildings.


- Takes effect after age: 13

- Complexity: +3
- Metabolic efficiency: -5
- Archite capsules: +2

- Effects:
	* Construction speed +20%
	* Occasionally repairs or constructs buildings.
	* Can only work on 3 buildings or frames at a time.
	* Each colonist over 1 reduces the effect.
	* Construction or repair by this gene creates deadlife gas.
	* Does not haul resources and does not repair breakdowns.

- Mood:
	* Removes: Death pall: -4
	* Removes: Gray pall: -3
	* Removes: Deadlife dust: -4

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
## Flesh master
defName: `WVC_FleshlingMaster` | geneClass: `WVC_XenotypesAndGenes.Gene_FleshlingCreator`

> Carriers of this gene have a cancerous mass of semi-sentient flesh capable of creating a mindless duplicate of the carrier that will work.


- Takes effect after age: 18

- Complexity: +3
- Metabolic efficiency: -5
- Archite capsules: +2

- Effects:
	* Every day, creates a mutant-duplicate called a fleshmass-duplicate, up to 3.
	* Each duplicate can perform jobs with skill 8, but cannot be leveled up.
	* Each pawn with this gene increases the colony's fleshmass-duplicate limit by 3.

**Selection weight (Genepack chance)**: 0% or 0
## Self-devour stomach
defName: `WVC_SelfdevourStomach` | geneClass: `WVC_XenotypesAndGenes.Gene_SelfDevourStomach`

> Carriers of this gene have archites that can recycle organs and limbs to satisfy the carrier's hunger.


- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* When hunger is low, destroys a random limb or organ and restores the hunger bar.
	* The amount of nutrition received depends on the amount of meat, the factor for raw nutrition and the maximum nutrtion of the pawn.
	* Can kill the carrier.

**Selection weight (Genepack chance)**: 0% or 0
## Fleshmass regeneration
defName: `WVC_FleshmassRegeneration` | geneClass: `WVC_XenotypesAndGenes.Gene_FleshmassRegeneration`

> Carriers of this gene have cancerous mass of semi-sentient flesh that regenerate wounds and restore lost limbs depending on the number of wounds and scars.


- Complexity: +4
- Metabolic efficiency: -3
- Archite capsules: +3

- Effects:
	* Basic healing: 4 hp/day. This value is divided by the summary HP percentage. And then multiplied by the number of wounds, scars and lost limbs.

**Selection weight (Genepack chance)**: 0% or 0
## Fleshmass immunity
defName: `WVC_FleshmassImmunity` | geneClass: `WVC_XenotypesAndGenes.Gene_FleshmassImmunity`

> Carriers of this gene have a special cancerous mass of semi-sentient flesh organ that adapts to diseases, providing permanent immunity to known diseases.


- Complexity: +3
- Archite capsules: +1

- Effects:
	* Forms permanent immunity to diseases some time after receiving them.
	* Does not cure an already acquired disease.

**Selection weight (Genepack chance)**: 0% or 0
## Flycatcher skin
defName: `WVC_FlycatcherSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_FlycatcherSkin`

> Carriers of this gene have a cancerous mass of semi-sentient flesh covering the skin and capable of digesting anything that touches it, mainly small insects.

Tip: Use the genes settings gizmo to control the gene.


- Complexity: +3
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* In warm biomes with high plant density, it replenishes ~10% /day, at non-extreme temperatures.
	* Allows to switch the eating of worn apparels.
	* Each apparel loses 20 HP /day, restoring 2% /day.
	* Does not work in space.

- Immune to:
	* Infection
	* Muscle parasites

**Selection weight (Genepack chance)**: 0% or 0
## Deadlife breath
defName: `WVC_Deadlife` | geneClass: `WVC_XenotypesAndGenes.Gene_Deadlife`

> Carriers of this gene have corrupted archites. Their bodies are practically woven from them, their very presence in the region leads to the raising of the dead.


- Takes effect after age: 13

- Metabolic efficiency: -7
- Archite capsules: +1

- Effects:
	* Passively creates deadlife gas and shamblers if there are corpses on the map.
	* If there are no corpses, the gene goes into a cooldown of 24 hours.
	* Shamblers only live for a few hours.
	* Slowly accumulates death refusal attempts.
	* Each colonist over 1 increases the cooldown and slows down the accumulation of death refusal attempts.
	* Ignores all quest, prisoner, mutant and deathresting pawns.

- Mood:
	* Removes: Death pall: -4
	* Removes: Gray pall: -3
	* Removes: Deadlife dust: -4

**Selection weight (Genepack chance)**: 0% or 0
## Fleshmass reproduction
defName: `WVC_FleshmassReproduction` | geneClass: `WVC_XenotypesAndGenes.Gene_FleshmassReproduction`

> Carriers of this gene become pregnant on their own and completely by accident.


- Takes effect after age: 13

- Archite capsules: +1

- Effects:
	* Carrier has a 5% chance of becoming pregnant each day. This chance is affected by fertility.

**Selection weight (Genepack chance)**: 0.02% or 0.0002

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Fleshmass fertility
defName: `WVC_FleshmassFertility` | geneClass: `Verse.Gene`

> Carriers of this gene have abnormal fertility and one extra reproductive organ.


- Complexity: +1
- Archite capsules: +1

- Effects:
	* Fertility x800%
	* Allows to impregnate pawns by command at any time.
	* If the opinion is below 100, ability will trigger a negative moodlet.

- Gives ability:
	* Tentacle implanter

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Fleshmass aging
defName: `WVC_FleshmassAging` | geneClass: `WVC_XenotypesAndGenes.Gene_FleshmassAging`

> Carriers of this gene are made up partly of a cancerous flesh mass that progresses at an incredible rate, they reach adulthood in a matter of days, but are highly likely to develop cancer if they are not immune to it.


- Complexity: +1
- Metabolic efficiency: -5
- Archite capsules: +3

- Aging factors curve:
	* 0 years: x2000%

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Temperature adaptive
defName: `WVC_MinMaxTemp_Adaptive` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene are able to quickly adapt to the surrounding temperature.


- Complexity: +3
- Metabolic efficiency: -4
- Archite capsules: +1

- Effects:
	* Changes the temperature offset relative to hypothermia and heatstroke.
	* Every few hours, the temperature sensitivity shifts by 2 degrees.
	* This will continue until hypothermia and heatstroke subsides.
	* Temperature adaptation occurs independently and is cumulative.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Offspring devourer
defName: `WVC_OffspringDevourer` | geneClass: `WVC_XenotypesAndGenes.Gene_OffspringDevourer`

> Carriers of this gene have archites that process the fetus during a standard pregnancy.


- Takes effect after age: 13

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Abort pregnancy 3 days after start.
	* Fleshmass nucleus: Trigger fleshmass overgrow.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Fleshmass anti-tox
defName: `WVC_Fleshmass_ImmunToxRes` | geneClass: `Verse.Gene`

> Carriers of this gene have a cancerous mass of semi-sentient flesh that rewires the immune system to fight toxins. This makes the carrier immune to toxins but significantly weakens their defenses against disease.


- Complexity: +3
- Archite capsules: +2

- Effects:
	* Immunity gain speed x20%
	* Toxic resistance +100%
	* Toxic environment resistance +100%

**Selection weight (Genepack chance)**: 0% or 0
## Fleshmass tox-boost
defName: `WVC_Fleshmass_MultToxRes` | geneClass: `Verse.Gene`

> Carriers of this gene have a cancerous mass of semi-sentient flesh that greatly enhances existing protection against toxins.


- Complexity: +4
- Archite capsules: +1

- Effects:
	* Toxic resistance x300%
	* Toxic environment resistance x300%
	* Doesn't grant immunity to toxins on its own. However, it increases the effect of any other sources, including negative ones, by x3

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Space breath
defName: `WVC_Fleshmass_Breathless` | geneClass: `Verse.Gene`

> Carriers of this gene have a cancerous mass of semi-sentient flesh that reacts to vacuum, quickly adapting the host's body to space.


- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Toxic environment resistance +20% (in space)
	* Vacuum resistance +100% (in space)
	* Min comfortable temperature -999.0C (in space)

**Selection weight (Genepack chance)**: 0% or 0
## Mother`s legacy
defName: `WVC_GreatMother` | geneClass: `WVC_XenotypesAndGenes.Gene_GreatMother`

> Carriers of this gene have a special genetic condition that changes the genetics of their offspring depending on the mother's genetics.


- Complexity: -3
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Replaces and added some of the genes in the offspring during a basic pregnancy or bud pregnancy.
	* Affected genes: Fleshmass fertility, no wound healing, mother`s legacy, very unattractive, quick study, delicate, nullified pain and holder.
	* Birth quality offset: +15%

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Agevenator
defName: `WVC_Agevenator` | geneClass: `WVC_XenotypesAndGenes.Gene_Agevenator`

> Carriers of this gene can change their age at will.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 18

- Complexity: +3
- Archite capsules: +3

- Effects:
	* Passively rejuvenates or ages to the chosen age.

- Aging factors curve:
	* 13 years: x100%
	* 18 years: x0%

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)

# Duplicator
## Duplicator
defName: `WVC_Duplicator` | geneClass: `WVC_XenotypesAndGenes.Gene_Duplicator`

> Carriers of this gene can create a duplicate of any human with the help of a somewhat injector organ. Upon contact with a target, corrupted archites will begin the process of replicating the target, creating an exact copy of it. This can have terrible side effects.


- Takes effect after age: 3

- Complexity: +4
- Archite capsules: +4

- Effects:
	* Carrier can create a copy of a human target.
	* Copy inherits the target's genes, backstory, and appearance.
	* Target can be any human, including a caster.
	* Ability has a 15 days cooldown (x2 for duplicates).

- Gives ability:
	* Duplicator

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
## Stable duplication
defName: `WVC_Duplicator_LowOutChance` | geneClass: `WVC_XenotypesAndGenes.Gene_Duplicator_MeSource`

> Carriers of this gene have a slightly lower chance of undesirable outcomes when using the duplicator gene.


- Requires: [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#duplicator) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#duplicator))

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Duplicator outcome factor x75%
	* Doesn't work on duplicates.

**Selection weight (Genepack chance)**: 0% or 0
## Fail-proof duplication
defName: `WVC_Duplicator_ZeroOutChance` | geneClass: `WVC_XenotypesAndGenes.Gene_Duplicator_MeSource`

> Carriers of this gene do not have any undesirable outcomes when using the duplicator gene.


- Requires: [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#duplicator) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#duplicator))

- Complexity: +3
- Archite capsules: +3

- Effects:
	* Duplicator outcome factor x0%
	* Doesn't work on duplicates.

**Selection weight (Genepack chance)**: 0% or 0
## Duplicates library
defName: `WVC_Duplicator_SkillsSync` | geneClass: `WVC_XenotypesAndGenes.Gene_Duplicator_Skills`

> Carriers of this gene have a special psychic connection with their duplicates, allowing them to use knowledge in skills and share them with them.


- Requires: [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#duplicator) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#duplicator))

- Complexity: +2
- Archite capsules: +3

- Effects:
	* Doesn't work on duplicates.
	* Affects only reachable duplicates of the pawn.
	* Synchronizes the skill level of duplicates and the original.
	* If the skill level increases, the experience is reset.

**Selection weight (Genepack chance)**: 0% or 0
## Death chain
defName: `WVC_Duplicator_DeathChain` | geneClass: `WVC_XenotypesAndGenes.Gene_Duplicator_DeathChain`

> Carriers of this gene have a strong psychic connection with their duplicates. If the carrier dies, so will their duplicates.


- Requires: [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#duplicator) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#duplicator))

- Complexity: -3
- Archite capsules: +3

- Effects:
	* Death triggers the death of duplicates and source.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
## Duplicator bandwidth
defName: `WVC_Duplicator_Bandwidth` | geneClass: `WVC_XenotypesAndGenes.Gene_Duplicator_Bandwidth`

> Carriers of this gene can absorb the bandwidth of their duplicates.


- Requires: [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#duplicator) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#duplicator))

- Complexity: +2
- Archite capsules: +1

- Effects:
	* Doesn't work on duplicates.
	* Gradually absorbs the bandwidth of duplicates, increasing the bandwidth of the carrier.
	* Duplicates bandwidth: x0

**Selection weight (Genepack chance)**: 0% or 0
## Duplicator psy-sensitivity
defName: `WVC_Duplicator_PsychicSensitivity` | geneClass: `WVC_XenotypesAndGenes.Gene_Duplicator_PsychicSensitivity`

> Carriers of this gene have archites that enhance psy-sensitivity depending on the psy-sensitivity of duplicates.


- Requires: [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#duplicator) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#duplicator))

- Complexity: +2
- Archite capsules: +1

- Effects:
	* Doesn't work on duplicates.
	* Psychic sensitivity: +10% from psy-sens of each duplicate.
	* For duplicates created by the obelisk, the update takes longer.
	* The effect increases gradually.

**Selection weight (Genepack chance)**: 0% or 0
## Duplicator psylink
defName: `WVC_Duplicator_Psylink` | geneClass: `WVC_XenotypesAndGenes.Gene_Duplicator_Psylink`

> Carriers of this gene have special innate psychic abilities and can receive psyfocus from the meditation of their duplicates.


- Requires: [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#duplicator) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#duplicator))

- Complexity: +2
- Archite capsules: +2

- Effects:
	* Doesn't work on duplicates.
	* Guarantees psylink or forms it over time.
	* Passively replenishes the psyfocus of relatively meditating duplicates.

**Selection weight (Genepack chance)**: 0% or 0

# Special abilities
## Mech smokepop
defName: `WVC_SmokepopMech` | geneClass: `Verse.Gene`

> Carriers of this gene exhale smoke when they breathe and, under certain conditions, can exhale a fairly large cloud of smoke.


- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +1

- Forced traits:
	* Creepy breathing

- Effects:
	* Breathing +5%

- Gives ability:
	* Smokepop

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Mech longjump
defName: `WVC_LongjumpMech` | geneClass: `Verse.Gene`

> Carriers of this gene have ultrafast muscles which allow them to jump short distances.


- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Move speed +0.20

- Gives ability:
	* Longjump

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Firefoam pop
defName: `WVC_FirefoampopMech` | geneClass: `Verse.Gene`

> Carriers of this gene have small accumulations of foam under the skin, they can release some of these accumulations, which will allow them to put out the fire.


- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +1

- Suppressed traits:
	* Pyromaniac

- Effects:
	* Flammability x10%

- Gives ability:
	* Firefoam pop

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
## Resurrect mech
defName: `WVC_ResurrectionMech` | geneClass: `Verse.Gene`

> Carriers of this gene can affect the self-repair function of severely damaged mechanoids.


- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Mech repair speed +20%

- Gives ability:
	* Resurrect mech

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Frenzy heart
defName: `WVC_GeneFrenzy` | geneClass: `Verse.Gene`

> Carriers of this gene can, at will, saturate the bloodstream with adrenaline, allowing the user to move and attack at high speeds for a short time.


- Complexity: +1
- Metabolic efficiency: -1

- Gives ability:
	* Frenzy

**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Sharp feathers
defName: `WVC_Dustogenic_FeatherBlades` | geneClass: `Verse.Gene`

> Carriers of this gene have sharp feathers with which they can throw them at a distance.


- Requires: [Feathered wings](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#feathered-wings) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#feathered-wings))
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: -1

- Gives ability:
	* Hardened feathers

**Selection weight (Genepack chance)**: 0.09% or 0.0009
## Heavy mech summon
defName: `WVC_MechSummon_Heavy` | geneClass: `WVC_XenotypesAndGenes.Gene_MechsSummon`

> Carriers of this gene have a special bond with the mechanoid fleet and can sometimes summon mechanoids.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +4
- Archite capsules: +2

- Effects:
	* Mech bandwidth +8.0
	* Mech control groups +1
	* After activating the ability, summons 1 heavy class mechanoid.
	* Cooldown 15 days.

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Medium mech summon
defName: `WVC_MechSummon_Medium` | geneClass: `WVC_XenotypesAndGenes.Gene_MechsSummon`

> Carriers of this gene have a special bond with the mechanoid fleet and can sometimes summon mechanoids.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +1

- Effects:
	* Mech bandwidth +6.0
	* After activating the ability, summons from 1 to 2 medium class mechanoids.
	* Cooldown 15 days.

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Ultra mech summon
defName: `WVC_MechSummon_UltraHeavy` | geneClass: `WVC_XenotypesAndGenes.Gene_MechsSummon`

> Carriers of this gene have a special bond with the mechanoid fleet and can sometimes summon mechanoids.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +4
- Archite capsules: +3

- Effects:
	* Mech bandwidth +12.0
	* Mech control groups +1
	* After activating the ability, summons 1 ultra heavy class mechanoid.
	* Cooldown 30 days.

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Light mech summon
defName: `WVC_MechSummon_Light` | geneClass: `WVC_XenotypesAndGenes.Gene_MechsSummon`

> Carriers of this gene have a special bond with the mechanoid fleet and can sometimes summon mechanoids.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +1

- Effects:
	* Mech bandwidth +4.0
	* After activating the ability, summons from 1 to 5 light class mechanoids.
	* Cooldown 15 days.

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Archite psylink
defName: `WVC_ArchitePsylink` | geneClass: `WVC_XenotypesAndGenes.Gene_Psylink`

> Carriers of this gene have a natural tendency towards psychic abilities.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +2

- Effects:
	* Carriers of this gene have a chance of forming a psylink permanently.
	* Psyfocus is passively replenished relative to the psylink's level.

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Natural psylink
defName: `WVC_NaturalPsylink` | geneClass: `WVC_XenotypesAndGenes.Gene_SimplePsylink`

> Carriers of this gene have a natural tendency towards psychic abilities.


- Complexity: +3
- Metabolic efficiency: -3

- Effects:
	* Carriers of this gene have a chance of forming a psylink permanently.

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Mechlink
defName: `WVC_ArchiteMechlink` | geneClass: `WVC_XenotypesAndGenes.Gene_Mechlink`

> Carriers of this gene have a natural tendency to overseer mechanoid-like life forms.


- Complexity: +1
- Archite capsules: +1

- Effects:
	* Carriers of this gene have a chance of forming a mechlink permanently.

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
## Natural mechlink
defName: `WVC_NaturalMechlink` | geneClass: `WVC_XenotypesAndGenes.Gene_Mechlink`

> Carriers of this gene have a natural tendency to overseer mechanoid-like life forms.


- Complexity: +2
- Metabolic efficiency: -3

- Effects:
	* Golembond +4.0
	* Mech bandwidth -4.0
	* Mech control groups -1
	* Carriers of this gene have a chance of forming a mechlink permanently.

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Golem mechlink
defName: `WVC_SwarmConnection_Golems` | geneClass: `WVC_XenotypesAndGenes.Gene_Golemlink`

> Carriers of this gene have archites capable of animating stone chunks, turning them into stone mechanoids - golems.


- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: -3
- Archite capsules: +1

- Effects:
	* Golembond +8.0
	* Mech bandwidth +2.0
	* Mech control groups +1
	* Carriers of this gene have a chance of forming a mechlink permanently.
	* Animates from 1 to 3 chunks present within the map every 4-7 days.
	* If there are no chunks, it summons golems instead. Summoned golems are limited to simple types.
	* A overseer can reproduce with the help of medicoroid golem.

**Selection weight (Genepack chance)**: 0.2% or 0.002

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)

# Reimplanters - Xenotypes and Genes
## Hive maker
defName: `WVC_Reimplanter_HiveMaker` | geneClass: `WVC_XenotypesAndGenes.Gene_HivemindMaker`

> Carriers of this gene can resurrect and implant a germline into a dead person through a somewhat gross-looking injector organ. The victim receives the desired set of genes, inherits some of the caster's genes, and loses skills and backstory.


- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +1

- Effects:
	* Target gets the selected geneset, caster skills, random caster genes and loses backstory.
	* Pawns with this gene are considered part of the Hivemind.
	* Does not trigger hivemind synchronization.

- Gives ability:
	* Hive maker

**Selection weight (Genepack chance)**: 0% or 0
## Thrall maker
defName: `WVC_ReimplanterThrallMaker` | geneClass: `WVC_XenotypesAndGenes.Gene_ThrallMaker`

> Carriers of this gene can resurrect and implant a germline into a dead person through a somewhat gross-looking injector organ. The victim receives the desired set of genes, inherits some of the caster's genes, and loses skills and backstory. Pawns resurrected in this way become mutants and can no longer become normal.


- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +1

- Effects:
	* Target gets the selected geneset, caster skills, random caster genes and loses backstory.
	* Target becomes a mutant, loses ideology and becomes immune to most diseases.

- Gives ability:
	* Thrall maker

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Storage implanter
defName: `WVC_StorageImplanter` | geneClass: `WVC_XenotypesAndGenes.Gene_StorageImplanter`

> Carriers of this gene can implant a saved xenogerm into another person through a somewhat gross-looking injector organ. Their own genetic material will then regrow very slowly. If they implant while their genes are regrowing, they will die.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +3

- Effects:
	* Completely changes the genes of the target pawn to the genes of the saved geneset.
	* To create a geneset, any gene capable of preserving them is required.
	* Can't be absorbed forcly.
	* Supports implanter sub-genes

- Gives ability:
	* Storage implanter

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Hybrid implanter
defName: `WVC_HybridImplanter` | geneClass: `WVC_XenotypesAndGenes.Gene_HybridImplanter`

> Carriers of this gene can copy part of the genetic information of another person through a somewhat gross-looking injector organ, and combine it with part of their own genetic information, thus creating a hybrid.


- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +2

- Effects:
	* Genes are chosen randomly, but for each geneset they are predetermined in advance.
	* If the total metabolism does not fit into the limit between -5 and +5, then the hybridization will fail. Shapeshifter (chimera, morpher, shapeshifter) genes allow to bypass this limitation.
	* Regardless of the result, the ability will go on a 5 days cooldown.
	* Copies half of the target's genes and implants them as xenogenes.
	* If the gene is not a xenogene, half of the existing xenogenes will be lost.

- Gives ability:
	* Hybrid implanter

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Mergekin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mergekin)
## Merge implanter
defName: `WVC_MergeImplanter` | geneClass: `WVC_XenotypesAndGenes.Gene_MergeImplanter`

> Carriers of this gene are able to merge their geneset with the geneset of the target, thus creating an endogenous hybrid.


- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +2

- Effects:
	* Genes are chosen randomly, but for each geneset they are predetermined in advance.
	* If the total metabolism does not fit into the limit between -5 and +5, then the hybridization will fail. Shapeshifter (chimera, morpher, shapeshifter) genes allow to bypass this limitation.
	* Regardless of the result, the ability will go on a 5 days cooldown.
	* Merge the target's genes and the caster's genes, and implant the resulting geneset into the target and caster.

- Gives ability:
	* Merge implanter

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Mergekin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mergekin)
## Delayed implanter
defName: `WVC_Hands_Angel` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that grow special glands on their palms that contain the archite virus. This virus is capable of changing the target's genes to the caster's genes.


- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Changes the target's genes to the caster's genes some time after the ability is used.

- Gives ability:
	* Delayed implant

**Selection weight (Genepack chance)**: 0.08% or 0.0008

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Replacer
defName: `WVC_Replacer` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that can replace a target with a fairly accurate, though not perfect, copy of the carrier.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +3

- Effects:
	* Replaces the target's backstory, appearance, traits, skills, and genes with those of the caster.
	* Can't be absorbed forcly.
	* Cooldown: 30 days

- Gives ability:
	* Replacer

**Selection weight (Genepack chance)**: 0% or 0
## Xenogerm implanter
defName: `WVC_ReimplanterNatural_Xenogenes` | geneClass: `WVC_XenotypesAndGenes.Gene_Implanter`

> Carriers of this gene can implant a copy of their xenogerm into another person through a somewhat gross-looking injector organ. Their own genetic material will then regrow very slowly. If they implant while their genes are regrowing, they will die. Germline genes will be unaffected.


- Takes effect after age: 3

- Complexity: +3
- Metabolic efficiency: -2

- Effects:
	* Сhanges the xenogenes of the target pawn to the xenogenes of the caster.
	* Does not affect endogenes.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant xenogerm

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Xenogerm implanter
defName: `WVC_ReimplanterArchite_Xenogenes` | geneClass: `WVC_XenotypesAndGenes.Gene_Implanter`

> Carriers of this gene can implant a copy of their xenogerm into another person through a somewhat gross-looking injector organ. Their own genetic material will then regrow very slowly. If they implant while their genes are regrowing, they will die. Germline genes will be unaffected.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +1

- Effects:
	* Сhanges the xenogenes of the target pawn to the xenogenes of the caster.
	* Does not affect endogenes.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant xenogerm

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Post xeno-implanter
defName: `WVC_ReimplanterArchite_RiseXenogenes` | geneClass: `WVC_XenotypesAndGenes.Gene_PostImplanter`

> Carriers of this gene can reimplant their genes into a corpse through a somewhat gross-looking injector organ. As a result, the dead man comes to life and receives a caster xenotype and a copy of the genes.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +1

- Effects:
	* The target can only be a human corpse.
	* Can't be absorbed forcly.
	* Сhanges the xenogenes of the target pawn to the xenogenes of the caster.
	* Does not affect endogenes.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant xenogerm (corpse)

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Post xeno-implanter
defName: `WVC_ReimplanterNatural_RiseXenogenes` | geneClass: `WVC_XenotypesAndGenes.Gene_PostImplanter`

> Carriers of this gene can reimplant their genes into a corpse through a somewhat gross-looking injector organ. As a result, the dead man comes to life and receives a caster xenotype and a copy of the genes.


- Takes effect after age: 3

- Complexity: +3
- Metabolic efficiency: -2

- Effects:
	* The target can only be a human corpse.
	* Can't be absorbed forcly.
	* Сhanges the xenogenes of the target pawn to the xenogenes of the caster.
	* Does not affect endogenes.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant xenogerm (corpse)

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Germline implanter
defName: `WVC_ReimplanterArchite_Endogenes` | geneClass: `WVC_XenotypesAndGenes.Gene_Implanter`

> Carriers of this gene can implant a copy of their germline into another person through a somewhat gross-looking injector organ. Their own genetic material will then regrow very slowly. If they implant while their genes are regrowing, they will die. Xenogerm genes will be unaffected.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +1

- Effects:
	* Сhanges the endogenes of the target pawn to the endogenes of the caster.
	* Does not affect xenogenes.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant germline

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Germline implanter
defName: `WVC_ReimplanterNatural_Endogenes` | geneClass: `WVC_XenotypesAndGenes.Gene_Implanter`

> Carriers of this gene can implant a copy of their germline into another person through a somewhat gross-looking injector organ. Their own genetic material will then regrow very slowly. If they implant while their genes are regrowing, they will die. Xenogerm genes will be unaffected.


- Takes effect after age: 3

- Complexity: +3
- Metabolic efficiency: -2

- Effects:
	* Сhanges the endogenes of the target pawn to the endogenes of the caster.
	* Does not affect xenogenes.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant germline

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Post endo-implanter
defName: `WVC_ReimplanterNatural_RiseEndogenes` | geneClass: `WVC_XenotypesAndGenes.Gene_PostImplanter`

> Carriers of this gene can reimplant their genes into a corpse through a somewhat gross-looking injector organ. As a result, the dead man comes to life and receives a caster xenotype and a copy of the genes.


- Takes effect after age: 3

- Complexity: +3
- Metabolic efficiency: -2

- Effects:
	* The target can only be a human corpse.
	* Can't be absorbed forcly.
	* Сhanges the endogenes of the target pawn to the endogenes of the caster.
	* Does not affect xenogenes.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant germline (corpse)

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Post endo-implanter
defName: `WVC_ReimplanterArchite_RiseEndogenes` | geneClass: `WVC_XenotypesAndGenes.Gene_PostImplanter`

> Carriers of this gene can reimplant their genes into a corpse through a somewhat gross-looking injector organ. As a result, the dead man comes to life and receives a caster xenotype and a copy of the genes.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +1

- Effects:
	* The target can only be a human corpse.
	* Can't be absorbed forcly.
	* Сhanges the endogenes of the target pawn to the endogenes of the caster.
	* Does not affect xenogenes.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant germline (corpse)

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Reimplanter
defName: `WVC_NaturalReimplanter` | geneClass: `WVC_XenotypesAndGenes.Gene_Implanter`

> Carriers of this gene can implant a copy of their endo/xenogerm into another person through a somewhat gross-looking injector organ. Their own genetic material will then regrow very slowly. If they implant while their genes are regrowing, they will die.


- Takes effect after age: 3

- Complexity: +3
- Metabolic efficiency: -2

- Effects:
	* Completely changes the genes of the target pawn to the genes of the caster.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant genes

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Reimplanter
defName: `WVC_EndogermReimplanter` | geneClass: `WVC_XenotypesAndGenes.Gene_Implanter`

> Carriers of this gene can implant a copy of their endo/xenogerm into another person through a somewhat gross-looking injector organ. Their own genetic material will then regrow very slowly. If they implant while their genes are regrowing, they will die.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +1

- Effects:
	* Completely changes the genes of the target pawn to the genes of the caster.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant genes

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Post reimplanter
defName: `WVC_Reimplanter_RiseFromTheDead` | geneClass: `WVC_XenotypesAndGenes.Gene_PostImplanter`

> Carriers of this gene can reimplant their genes into a corpse through a somewhat gross-looking injector organ. As a result, the dead man comes to life and receives a caster xenotype and a copy of the genes.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +1

- Effects:
	* The target can only be a human corpse.
	* Can't be absorbed forcly.
	* Completely changes the genes of the target pawn to the genes of the caster.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant genes (corpse)

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Post reimplanter
defName: `WVC_NaturalReimplanter_RiseFromTheDead` | geneClass: `WVC_XenotypesAndGenes.Gene_PostImplanter`

> Carriers of this gene can reimplant their genes into a corpse through a somewhat gross-looking injector organ. As a result, the dead man comes to life and receives a caster xenotype and a copy of the genes.


- Takes effect after age: 3

- Complexity: +3
- Metabolic efficiency: -2

- Effects:
	* The target can only be a human corpse.
	* Can't be absorbed forcly.
	* Completely changes the genes of the target pawn to the genes of the caster.
	* Support post-implanter sub-genes.

- Gives ability:
	* Implant genes (corpse)

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Post-recruit
defName: `WVC_PostImplanterBrainwash` | geneClass: `WVC_XenotypesAndGenes.Gene_Implanter_Recruit`

> Carriers of this gene can instantly recruit pawns by implanter genes.

Tip: Use the genes settings gizmo to control the gene.


- Complexity: +2
- Metabolic efficiency: -1

- Effects:
	* Using a post-implanter or implanter is guaranteed to recruit the target.

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Post-convert
defName: `WVC_PostImplanter_Convert` | geneClass: `WVC_XenotypesAndGenes.Gene_Implanter_Convert`

> Carriers of this gene can instantly convert pawns by implanter genes.

Tip: Use the genes settings gizmo to control the gene.


- Complexity: +1
- Metabolic efficiency: -1

- Effects:
	* Using a post-implanter or implanter is guaranteed to convert the target.

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Post-regrow
defName: `WVC_PostImplanterInstantRegrow` | geneClass: `WVC_XenotypesAndGenes.Gene_Implanter_InstantRegrow`

> Carriers of this gene can regrow genes instantly after using the reimplanter by absorbing genes from the target, which increases the duration of gene regrowth in their victims.

Tip: Use the genes settings gizmo to control the gene.


- Complexity: +1
- Metabolic efficiency: -2
- Archite capsules: +2

- Effects:
	* Using a post-implanter or implanter removes genes regrowing, but increases the target's genes regrowing for the same amount of time.

**Selection weight (Genepack chance)**: 0.02% or 0.0002

**In use by**:
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)

# Hivemind
## Dormant drone
defName: `WVC_Hivemind_DormantDrone` | geneClass: `WVC_XenotypesAndGenes.Gene_DormantDrone`

> Carriers of this gene are dormant hivemind drones. If the hivemind calls them, they will respond.


- Complexity: +1

- Effects:
	* After hivemind synchronization, it may disconnect from hivemind. A drone resynchronizer is required for stabilization.
	* Pawns with this gene are considered part of the Hivemind.
	* Does not trigger hivemind synchronization.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
## Hivemind resyncer
defName: `WVC_Hivemind_Resyncer` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Resyncer`

> Carriers of this gene are able to awaken the dormant genes of potential hivemind drones.


- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* After hivemind synchronization, it awakens dormant drones, connecting them to the hivemind.
	* Pawns with this gene are considered part of the Hivemind.
	* Does not trigger hivemind synchronization.

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind dependency
defName: `WVC_HivemindDependency` | geneClass: `WVC_XenotypesAndGenes.Gene_HivemindDependency`

> Carriers of this gene are dependent on the hivemind; without the hive, their genetics slowly self-destruct, leading to a coma from time to time.


- Complexity: +1
- Metabolic efficiency: +3

- Effects:
	* Lifespan factor x50%
	* Immunity gain speed x80%
	* Psychic sensitivity x150%
	* After hivemind synchronization, it may disconnect from hivemind. A drone resynchronizer is required for stabilization.
	* Carrier falls into a coma every 9-15 days if not part of the hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind drone
defName: `WVC_HiveMind_Drone` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Drone`

> Carriers of this gene are part of the hivemind, but do not contribute any special effects to it.


- Complexity: +1
- Archite capsules: +1

- Effects:
	* Maintain synchronization with hivemind in hard-to-connect places (ex: holder, archiver, biosculptor, etc).
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Shared skills
defName: `WVC_HiveMind_Skills` | geneClass: `WVC_XenotypesAndGenes.Gene_HiveMind_Skills`

> Carriers of this gene can synchronize some of the experience accumulated by drones of the hivemind.


- Complexity: +5
- Metabolic efficiency: -4
- Archite capsules: +3

- Effects:
	* Affects all owners of any gene of the hivemind series.
	* Efficiency of sync- depends on the size of the hive.
	* From time to time, it synchronizes the skills levels.
	* If the skill level increases, the experience is reset.
	* Synchronizes to the higher value.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Shared thoughts
defName: `WVC_Hivemind_Thoughts` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Thoughts`

> Carriers of this gene can share the thoughts of hivemind drones, thus improving or worsening the overall mood of the entire hivemind.


- Complexity: +2
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Affects all owners of any gene of the hivemind series.
	* Efficiency of sync- depends on the size of the hive.
	* From time to time, shifts the mood of all hivemind pawns, relative to the total mood of all hivemind pawns.
	* Mood offset and duration depends on the psy-sensitivity of the entire hivemind.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Shared needs
defName: `WVC_HiveMind_Needs` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Needs`

> Carriers of this gene have a special influence on the hivemind, they are able to synchronize some of the needs of its drones.


- Complexity: +1
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Affects all owners of any gene of the hivemind series.
	* Efficiency of sync- depends on the size of the hive.
	* From time to time, it synchronizes needs.
	* Only recreation, comfort, outdoors, indoors, beauty are synchronized.
	* Synchronizes to the higher value.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Shared nutrients
defName: `WVC_Hivemind_SharedFood` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_SharedFood`

> Carriers of this gene have archites that can transfer nutrients between hivemind drones.


- Complexity: +1
- Metabolic efficiency: -5
- Archite capsules: +2

- Effects:
	* Affects all owners of any gene of the hivemind series.
	* Efficiency of sync- depends on the size of the hive.
	* Synchronizes food needs between hivemind drones.
	* Total nutrients depends on the psy-sensitivity of the entire hivemind.
	* Total nutrients is distributed among all drones. Some may not have enough.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind opinion
defName: `WVC_Hivemind_Opinion` | geneClass: `WVC_XenotypesAndGenes.Gene_HiveMind_Opinion`

> Carriers of this gene have a special psychic influence on the hivemind, significantly improving their relationships with its drones.


- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +2

- Effects:
	* Every day the hivemind pawns gets an opinion offset lasting about a day.
	* Affects the hive's opinion with the carrier and the carrier's opinion with the hive, without affecting the opinion between other pawns of the hive.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind mood
defName: `WVC_Hivemind_Mood` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Mood`

> Carriers of this gene have a special organ that secretes the hormone of happiness relative to the size of hivemind.


- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Mood depends on the hivemind size.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind depression
defName: `WVC_Hivemind_Depression` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Mood`

> Carriers of this gene experience the negative emotions of the hivemind; the more drones there are, the worse their mood.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Mood depends on the hivemind size (-3 * size).
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Sync node
defName: `WVC_Hivemind_SyncNode` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_SyncNode`

> Carriers of this gene have a special psychic organ used to synchronize the hive's drones. Thanks to this organ, the hive will always be able to better integrate new drones.

Tip: Use the genes settings gizmo to control the gene.


- Archite capsules: +1

- Effects:
	* Every day it synchronizes the hivemind and integrates new drones from among former prisoners or wanderers.
	* Displays the number of pawns in the hivemind in stats.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Ideo sync
defName: `WVC_Hivemind_IdeoSync` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Ideo`

> Carriers of this gene can change the ideological views of the hivemind at their own discretion.

Tip: Use the genes settings gizmo to control the gene.


- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Global certainty loss factor x0%
	* Allows to change the ideology of all hivemind pawns to any desired one.
	* Cooldown: 1 day.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Efficiency node
defName: `WVC_Hivemind_EfficiencyNode` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_EfficiencyNode`

> Carriers of this gene have a special organ that influences the efficiency of hivemind synchronization, optimizing it.


- Metabolic efficiency: -2
- Archite capsules: +2

- Effects:
	* Offsets the synchronization frequency of some hivemind genes, decreasing or increasing it.
	* Affects all hivemind pawns.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind study
defName: `WVC_Hivemind_Learning` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Hediff`

> Carriers of this gene learn skills better depending on the size of the hivemind.


- Complexity: +1
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Efficiency depends on hivemind synchronization.
	* The gene's effect appears some time after connecting with the hivemind. Disconnecting will reset the effect with the same delay.
	* Starting from -90%, increases learning by 18% for each hivemind pawn.
	* Pawns with this gene are considered part of the Hivemind.
	* Does not trigger hivemind synchronization.

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind beauty
defName: `WVC_Hivemind_Beauty` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Hediff`

> Carriers of this gene have archites that adjust the carrier's appearance based on information received from hivemind drones, creating a more beautiful image suitable for different tastes.


- Complexity: +1
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Efficiency depends on hivemind synchronization.
	* The gene's effect appears some time after connecting with the hivemind. Disconnecting will reset the effect with the same delay.
	* Starting from -3, increases beauty by 1 for each hivemind pawn.
	* Pawns with this gene are considered part of the Hivemind.
	* Does not trigger hivemind synchronization.

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind regeneration
defName: `WVC_Hivemind_Regeneration` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Regeneration`

> Carriers of this gene have archites that quickly regenerate damaged tissue. The effectiveness depends on the size of the hivemind.


- Complexity: +4
- Metabolic efficiency: -6
- Archite capsules: +2

- Effects:
	* Healing: 4 hp/day * hivemind pawns.
	* Affected by hivemind psy-sensitivity.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Psychically hivemind
defName: `WVC_PsychicAbility_Hivemind` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Drone`

> Carriers of this gene are significantly more psychically sensitive than most due to their hivemind bond.


- Complexity: +3
- Metabolic efficiency: -5
- Archite capsules: +2

- Effects:
	* Psychic sensitivity +80%
	* Meditation psyfocus gain +40% / day
	* Neural heat recovery rate +0.40
	* Pawns with this gene are considered part of the Hivemind.

- Mood:
	* Removes: Psychic soothe: +16

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind chain
defName: `WVC_Hivemind_DeathChain` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_DeathChain`

> Carriers of this gene bind the hivemind with a strong psychic bond, their death will kill the entire hivemind.


- Complexity: +1
- Metabolic efficiency: +3
- Archite capsules: +1

- Effects:
	* Death kills all hivemind pawns.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Traits copy
defName: `WVC_Hivemind_Traits` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Traits`

> Carriers of this gene can receive traits from other hivemind drones.


- Complexity: +1
- Metabolic efficiency: -3
- Archite capsules: +2

- Effects:
	* Copies the traits of all hivemind pawns from time to time.
	* Traits are copied as is, including conflicting ones that overlap.
	* Traits that have 0 commonality are ignored.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind telepathy
defName: `WVC_Hivemind_Telepathy` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Telepathy`

> Carriers of this gene create a telepathic network that allows hivemind drones to communicate over a distance.


- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* From time to time, hivemind drones may engage in random social interactions at a distance, regardless of psy-sensitivity and the presence of this gene.
	* Affected by hivemind psy-sensitivity.
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind metabolism
defName: `WVC_Hivemind_Metabolism` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Metabolism`

> Carriers of this gene have archites that link their metabolism to the hivemind. The stronger the hivemind's psy-protection, the stronger the metabolism.


- Complexity: +2
- Archite capsules: +2

- Effects:
	* Gene metabolism varies depending on hivemind size and its psy-sensitivity.
	* The lower the hivemind psy-sensitivity, the greater the multiplier to metabolism. Formula: size / psy-sens
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0
## Shared genes
defName: `WVC_Hivemind_ChimeraGenes` | geneClass: `WVC_XenotypesAndGenes.Gene_Chimera_HiveGeneline`

> Carriers of this gene have a hivemind geneline that allows them to implant genes collected by other chimeras.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +3

- Effects:
	* Allows to implant genes collected by other chimeras.
	* Pawns with this gene are considered part of the Hivemind.
	* Does not trigger hivemind synchronization.

**Selection weight (Genepack chance)**: 0% or 0

# Chimera
## Chimera
defName: `WVC_Chimera` | geneClass: `WVC_XenotypesAndGenes.Gene_Chimera`

> Carriers of this gene have archites that form a special organ that is capable of absorbing genetic information and then implementing it into the owner’s genetic code.


- Complexity: +6
- Archite capsules: +2

- Effects:
	* Chimera complexity +21
	* Using the bloodfeed, geneharvest and packharvest abilities, a random gene of the target is copied.
	* Copied genes can be implanted at any time as xenogenes with certain limits.
	* When eating raw corpses, there is a small chance to receive a random gene.
	* Can consumes archite capsules, hearts and embryos to increase the limit.
	* Special effects with devourer gene.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Xeno-nullify
defName: `WVC_Chimera_NullifiedLimit` | geneClass: `Verse.Gene`

> Carriers of this gene have zero genetic efficiency.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Metabolic efficiency: +16
- Archite capsules: +1

- Effects:
	* Chimera complexity x0%
	* Blocks chimera implantation.

**Selection weight (Genepack chance)**: 0% or 0
## Great xeno-decrease
defName: `WVC_Chimera_GreatlyDecreasedLimit` | geneClass: `Verse.Gene`

> Carriers of this gene have greatly decreased genetic efficiency of the chimera.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Metabolic efficiency: +12
- Archite capsules: +1

- Effects:
	* Chimera complexity -14

**Selection weight (Genepack chance)**: 0% or 0
## Xeno-decrease
defName: `WVC_Chimera_DecreasedLimit` | geneClass: `Verse.Gene`

> Carriers of this gene have decreased genetic efficiency of the chimera.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Metabolic efficiency: +6
- Archite capsules: +1

- Effects:
	* Chimera complexity -7

**Selection weight (Genepack chance)**: 0% or 0
## Great xeno-increased
defName: `WVC_Chimera_GreatlyIncreasedLimit` | geneClass: `Verse.Gene`

> Carriers of this gene have greatly increased genetic efficiency of the chimera.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Metabolic efficiency: -12
- Archite capsules: +1

- Effects:
	* Chimera complexity +24

**Selection weight (Genepack chance)**: 0% or 0
## Huge xeno-increased
defName: `WVC_Chimera_HugeIncreasedLimit` | geneClass: `Verse.Gene`

> Carriers of this gene have huge increased genetic efficiency of the chimera.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Metabolic efficiency: -8
- Archite capsules: +1

- Effects:
	* Chimera complexity +16

**Selection weight (Genepack chance)**: 0% or 0
## Xeno-increase
defName: `WVC_Chimera_IncreasedLimit` | geneClass: `Verse.Gene`

> Carriers of this gene have increased genetic efficiency of the chimera.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Metabolic efficiency: -4
- Archite capsules: +1

- Effects:
	* Chimera complexity +8

**Selection weight (Genepack chance)**: 0% or 0
## Bandwidth xeno-increased
defName: `WVC_Chimera_BandwidthLimit` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraBandwidth`

> Carriers of this gene have increased genetic efficiency relative to their bandwidth.

Tip: Use the genes settings gizmo to control the gene.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Archite capsules: +2

- Effects:
	* Chimera complexity -21
	* Xenogenes limit increases depending on the bandwidth.
	* Bandwidth spent on mechanoids is not taken into account.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
## Hive xeno-increased
defName: `WVC_HiveMind_ChimeraLimit` | geneClass: `WVC_XenotypesAndGenes.Gene_HiveMind_ChimeraLimit`

> Carriers of this gene have increased genetic efficiency depending on the size of the hivemind.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +1

- Effects:
	* Chimera complexity -20
	* Xenogenes limit increases depending on the hivemind size.
	* Pawns with this gene are considered part of the Hivemind.
	* Does not trigger hivemind synchronization.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
## Chimera cooldown
defName: `WVC_Chimera_Cooldown` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraCooldown`

> Carriers of this gene require time to restore the chimera's abilities.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: -3
- Metabolic efficiency: +3
- Archite capsules: +1

- Effects:
	* Chimera requires a cooldown.

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05

**In use by**:
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
## Low met-limit
defName: `WVC_Chimera_LowMetLimit` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraMetabolismLimit`

> Carriers of this gene cannot implant a geneset with a positive metabolism.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Chimera req. total metabolism from -999 to 0.

**Selection weight (Genepack chance)**: 0% or 0
## Zero met-limit
defName: `WVC_Chimera_ZeroMetLimit` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraMetabolismLimit`

> Carriers of this gene cannot implant a geneset with non-zero metabolism.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: +4
- Archite capsules: +1

- Effects:
	* Chimera req. total metabolism from 0 to 0.

**Selection weight (Genepack chance)**: 0% or 0
## High met-limit
defName: `WVC_Chimera_HighMetLimit` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraMetabolismLimit`

> Carriers of this gene cannot implant a geneset with a negative metabolism.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: +3
- Archite capsules: +1

- Effects:
	* Chimera req. total metabolism from 0 to +999.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
## Corpseharvest
defName: `WVC_Chimera_Corpseharvest` | geneClass: `Verse.Gene`

> Carriers of this gene can harvest genes from a dead target, resetting its xenotype to the baseliner.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -5
- Archite capsules: +1

- Effects:
	* Harvest all of the target's genes and reset its xenotype to baseliner.
	* The target can only be a human corpse.

- Gives ability:
	* Corpseharvest

**Selection weight (Genepack chance)**: 0% or 0
## Germharvest
defName: `WVC_Chimera_Germharvest` | geneClass: `Verse.Gene`

> Carriers of this gene have a special organ that allows them to extract genes from xenogerms.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: -3
- Archite capsules: +1

- Effects:
	* Copies all genes contained in the target xenogerm. Xenogerm is destroyed in the process.

- Gives ability:
	* Germharvest

**Selection weight (Genepack chance)**: 0% or 0
## Death mark harvest
defName: `WVC_Chimera_DeathMarkHarvest` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that allow them to infect a victim with the archite virus, which gradually collects a copy of the victim's genes, and after the victim's death, sends it to the caster.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -4
- Archite capsules: +1

- Effects:
	* Allows to mark a target pawn with a death mark.
	* The death mark lasts until the target dies, but does not contribute to it in any way.
	* The death mark slowly accumulates a copy of the target's genes, and after death sends them to the caster.
	* The chance of receiving the genes depends only on the caster's psi-sensitivity.

- Gives ability:
	* Death mark

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05
## Gene ripper
defName: `WVC_Chimera_GeneRipper` | geneClass: `Verse.Gene`

> Carriers of this gene are capable of ripping a random gene out of a target, causing significant damage in the process.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Allows to extract genes from a target, causing significant damage or killing them in the process.
	* The target loses the gene and will be very unhappy.

- Gives ability:
	* Gene ripper

**Selection weight (Genepack chance)**: 0% or 0
## Xenoharvest
defName: `WVC_Chimera_Xenoharvest` | geneClass: `Verse.Gene`

> Carriers of this gene can harvest the target's genes and reset its xenotype.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -5
- Archite capsules: +1

- Effects:
	* Harvest all of the target's genes and reset its xenotype to baseliner.

- Gives ability:
	* Xenoharvest

**Selection weight (Genepack chance)**: 0% or 0
## Gene digestor
defName: `WVC_Chimera_GeneDigestor` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraDigestorGen`

> Carriers of this gene have archites that slowly absorb the genes eaten by the chimera and create new ones.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +1

- Effects:
	* Destroys 1-3 absorbed genes every day.
	* Destroyed genes cannot be re-obtained or re-absorbed.
	* With some chance, for each destroyed gene it can give a random not received gene.

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05
## Packharvest
defName: `WVC_Chimera_Packharvest` | geneClass: `Verse.Gene`

> Carriers of this gene have a special organ that allows them to extract genes from genepacks.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Copies random gene contained in the target genepack. Genepack is destroyed in the process.

- Gives ability:
	* Packharvest

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05
## Geneharvest
defName: `WVC_Chimera_Geneharvest` | geneClass: `Verse.Gene`

> Carriers of this gene have a special organ that allows them to copy genes.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Copies a random gene from the target and adds it to the chimera.
	* After use it has a cooldown of 9 days.

- Gives ability:
	* Geneharvest

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05
## Mark harvest
defName: `WVC_Chimera_MarkHarvest` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that allow them to infect a victim with the archite virus, which gradually collects a copy of the victim's genes, and after copying is complete, send the genes to the caster.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: -5
- Archite capsules: +2

- Effects:
	* Allows to mark a target pawn with a gene mark.
	* The gene mark slowly accumulates a copy of the target's genes, and after death sends them to the caster.
	* The gene mark lasts until the target dies or all genes are copied.
	* The chance of receiving the genes depends only on the caster's psi-sensitivity.

- Gives ability:
	* Gene mark

**Selection weight (Genepack chance)**: 0% or 0
## Chimera purifier
defName: `WVC_Chimera_GenePurifier` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraDestroyGen`

> Carriers of this gene have archites that clear the chimera's memory, allowing it to re-obtain genes.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -3
- Archite capsules: +1

- Effects:
	* Purifies genes destroyed by the chimera every 2-3 days, allowing the chimera to gain them again.
	* With a small chance, during purification for every 20 genes it can (5%) produce one non-archite gene.

**Selection weight (Genepack chance)**: 0% or 0
## Chimera beautician
defName: `WVC_Chimera_CosmeticGen` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraCosmeticGen`

> Carriers of this gene have archites that generate cosmetic genes for the chimera.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Sometimes gives a random gene without gene stats.

**Selection weight (Genepack chance)**: 0% or 0
## Chimera genefier
defName: `WVC_Chimera_RandomGenesGen` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraGenesGen`

> Carriers of this gene have archites that generate random non-archite genes from time to time.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Sometimes gives a random non-archite gene.

**Selection weight (Genepack chance)**: 0% or 0
## Psychic geneharvest (lover)
defName: `WVC_Chimera_PsychicHarvester_Lover` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraPsychicHarvester_Lover`

> Carriers of this gene can copy the genes of pawns with whom they have a love affair.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* With a 7% chance, it can copy a random gene of pawns with whom the carrier has a love relationship.
	* Supported relations: Lover, fiance, spouse. And any other reflexive relationships.

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05
## Psychic geneharvest (friend)
defName: `WVC_Chimera_PsychicHarvester_Friend` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraPsychicHarvester_Friend`

> Carriers of this gene can copy the genes of those with whom they have friendly relations.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -3
- Archite capsules: +1

- Effects:
	* With a 4% chance, it can copy a random gene of pawns with whom the carrier has a friend relationship.
	* Supported relationships with opnion +40 for both sides

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05
## Psychic geneharvest (rival)
defName: `WVC_Chimera_PsychicHarvester_Rival` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraPsychicHarvester_Rival`

> Carriers of this gene can copy the genes of those with whom they have a rival relationship.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* With a 33% chance, it can copy a random gene of pawns with whom the carrier has a rival relationship.
	* Supported relationships with opnion -40 for both sides

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05
## Psychic geneharvest (family)
defName: `WVC_Chimera_PsychicHarvester_Family` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraPsychicHarvester_Family`

> Carriers of this gene can copy the genes of those with whom they have blood ties.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: +1
- Archite capsules: +1

- Effects:
	* With a 50% chance, it can copy a random gene of pawns with whom the carrier has a family relationship.
	* Supported any blood family relationships.

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05
## Gene network
defName: `WVC_Chimera_GeneNetwork` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraNetwork`

> Carriers of this gene have archites that create a genetic network, allowing the exchange of genetic information with participants.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +2

- Effects:
	* Target can be any pawn with this gene.
	* Every day one random collected gene is shared or copied.
	* Replaces genes absorbing with genes share.

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
## Chimera self-copying
defName: `WVC_Chimera_SelfCopy` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraSelfCopy`

> Carriers of this gene have archites that allow the chimera to copy the carrier's geneset.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Every 3 days the chimera copies one random gene from the carrier.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
## Chimera implanter
defName: `WVC_Chimera_Implanter` | geneClass: `Verse.Gene`

> Carriers of this gene can implant the chimera and its subgenes into another person through a somewhat gross-looking injector organ. Their own genetic material will then regrow very slowly.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +2

- Effects:
	* Implants all of the caster's chimera genes into the target pawn.
	* Can't be absorbed forcly.

- Gives ability:
	* Chimera implanter

**Selection weight (Genepack chance)**: 0% or 0
## Genetic armor
defName: `WVC_Chimera_GeneticArmor` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraHediff`

> Carriers of this gene are able to build up armor relative to the absorbed genes.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +1

- Effects:
	* Armor rating - Blunt +0.6% * absorbed genes count
	* Armor rating - Sharp +0.4% * absorbed genes count
	* Armor rating - Heat +0.7% * absorbed genes count

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05
## Fleshmass geneline
defName: `WVC_Chimera_GenelineFleshmass` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraGeneline`

> Carriers of this gene have a rigid geneline that limits their chimera evolution.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: -6
- Metabolic efficiency: +4
- Archite capsules: +1

- Effects:
	* Only geneline genes can be implanted.
	* Geneline genes are always available.

**Selection weight (Genepack chance)**: 0% or 0
## Hivemind geneline
defName: `WVC_Chimera_GenelineHiveMind` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraGeneline`

> Carriers of this gene have a rigid geneline that limits their chimera evolution.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: -6
- Archite capsules: +2

- Effects:
	* Only geneline genes can be implanted.
	* Geneline genes are always available.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)

# Morpher
## Switcher
defName: `WVC_Switcher` | geneClass: `WVC_XenotypesAndGenes.Gene_Switcher`

> Carriers of this gene are able to rewrite their genetic code to the closest similar one, allowing them to switch between specific xenotypes.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Metabolic efficiency: -2
- Archite capsules: +2

- Effects:
	* Allows to switch between xenotypes that have this gene.
	* Cooldown: ~15 days
	* Can only switch within its own heredity type (endogene/xenogene).
	* Does not store information about previous genes in any form.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Archiver
defName: `WVC_Archiver` | geneClass: `WVC_XenotypesAndGenes.Gene_Archiver`

> Carriers of this gene have archites that are capable of completely rewriting the carrier, creating an alternative version of it.


- Takes effect after age: 3

- Complexity: +4
- Archite capsules: +5

- Effects:
	* Morph is triggered only by sub-genes.
	* Sets are stored in the gene's memory and are called forms.
	* Creates a duplicate that can be used as a form.
	* For each form, all genes, clothing, relationships, etc. are separate.
	* Removing kills all saved duplicates.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Morpher
defName: `WVC_Morpher` | geneClass: `WVC_XenotypesAndGenes.Gene_Morpher`

> Carriers of this gene have archites, which, under certain conditions, can completely rewrite the owner's genetic code.


- Takes effect after age: 3

- Complexity: +4
- Archite capsules: +1

- Effects:
	* Morph is triggered only by sub-genes.
	* Sets are stored in the gene's memory and are called forms.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Death refusal trigger
defName: `WVC_MorphCondition_DeathRefusal` | geneClass: `WVC_XenotypesAndGenes.Gene_DeathRefusalMorph`

> Carriers of this gene can morph at the cost of death refusal attempts.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Allows morph using death refusal attempts.
	* Morph consumes 1 attempt per use.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Monolith trigger
defName: `WVC_MorphCondition_Monolith` | geneClass: `WVC_XenotypesAndGenes.Gene_MonolithMorph`

> Carriers of this gene can only morph when the monolith is embraced.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Allows morph when monolith is embraced.

**Selection weight (Genepack chance)**: 0% or 0
## Ability trigger
defName: `WVC_MorphCondition_Ability` | geneClass: `WVC_XenotypesAndGenes.Gene_AbilityMorph`

> Carriers of this gene can morph at will.


- Takes effect after age: 3

- Metabolic efficiency: -6
- Archite capsules: +3

- Effects:
	* Allows morph in any time.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Nocturnal trigger
defName: `WVC_MorphCondition_Nocturnal` | geneClass: `WVC_XenotypesAndGenes.Gene_NocturnalMorph`

> Carriers of this gene are subject to morphing in nocturnal time.


- Takes effect after age: 3

- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Allows morph in nocturnal time.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Diurnal trigger
defName: `WVC_MorphCondition_Diurnal` | geneClass: `WVC_XenotypesAndGenes.Gene_DiurnalMorph`

> Carriers of this gene are subject to morphing in diurnal time.


- Takes effect after age: 3

- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Allows morph in diurnal time.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Seasonal trigger
defName: `WVC_MorphCondition_Seasonal` | geneClass: `WVC_XenotypesAndGenes.Gene_SeasonalMorph`

> Carriers of this gene are subject to morphing with the changing seasons.


- Takes effect after age: 3

- Metabolic efficiency: +6
- Archite capsules: +1

- Effects:
	* Allows morph after season change.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Damage trigger
defName: `WVC_MorphCondition_Damage` | geneClass: `WVC_XenotypesAndGenes.Gene_DamageMorph`

> Carriers of this gene are susceptible to morphing when injured.


- Takes effect after age: 3

- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Allows morph if the pawn's health drops below 80%

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Deathless trigger
defName: `WVC_MorphCondition_Deathless` | geneClass: `WVC_XenotypesAndGenes.Gene_DeathlessMorph`

> Carriers of this gene can only morph in a fatal state.


- Takes effect after age: 3

- Archite capsules: +2

- Effects:
	* Allows morph if the pawn is in a deathless state on the verge of death.
	* Morph heals all wounds and illnesses. Including restoring lost organs and limbs.
	* Does not take into account other death-protective conditions.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Hemogen trigger
defName: `WVC_MorphCondition_Hemogen` | geneClass: `WVC_XenotypesAndGenes.Gene_HemogenMorph`

> Carriers of this gene can morph only with sufficient levels of hemogen.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Allows morph if the pawn's hemogen over 80%
	* Morphing consumes hemogen, dropping it to 10%.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Deathrest trigger
defName: `WVC_MorphCondition_Deathrest` | geneClass: `WVC_XenotypesAndGenes.Gene_DeathrestMorph`

> Carriers of this gene are only susceptible to morphing when sufficiently deathrested.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Allows morph if the pawn's need for deathrest over 80%
	* Morphing consumes deathrest need, dropping it to 10%.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Psyfocus trigger
defName: `WVC_MorphCondition_Psyfocus` | geneClass: `WVC_XenotypesAndGenes.Gene_PsyfocusMorph`

> Carriers of this gene can morph only with a sufficient level of psyfocus.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Allows morph if the pawn's psyfocus over 80%
	* Morphing consumes all psyfocus.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Hivemind trigger
defName: `WVC_MorphCondition_Hivemind` | geneClass: `WVC_XenotypesAndGenes.Gene_HivemindMorph`

> Carriers of this gene can morph if they are part of a hivemind.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Allows morph if the pawn is in a hivemind and the hivemind is synchronized.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Undead trigger
defName: `WVC_MorphCondition_Undead` | geneClass: `WVC_XenotypesAndGenes.Gene_UndeadMorph`

> Carriers of this gene can only morph after resurrection.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Allows morph after resurrection during resurrection sickness.
	* After morphing, extends resurrection sickness by 10 days.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Toxic trigger
defName: `WVC_MorphCondition_ToxBuildup` | geneClass: `WVC_XenotypesAndGenes.Gene_ToxicMorph`

> Carriers of this gene can only morph under severe toxin contamination.


- Takes effect after age: 3

- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Allows morph with toxic buildup 50% or higher.
	* Morphing removes toxic buildup.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Space trigger
defName: `WVC_MorphCondition_Space` | geneClass: `WVC_XenotypesAndGenes.Gene_SpaceMorph`

> Carriers of this gene can only morph while in a vacuum biome.


- Takes effect after age: 3

- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Allows morph in any space (vacuum) biome.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Targeted morph (undead)
defName: `WVC_MorphTargeter_Undead` | geneClass: `WVC_XenotypesAndGenes.Gene_MorpherXenotypeTargeter`

> Carriers of this gene can only morph into undead sub-xenotypes.


- Requires: [Morpher](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#morpher) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#morpher))
- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Limits the morph to 3 possible xenotypes: Resurgent, Feathered and Ashen.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Targeted morph (by match)
defName: `WVC_MorphTargeter_ByMatch` | geneClass: `WVC_XenotypesAndGenes.Gene_MorpherXenotypeTargeter_WithMatch`

> Carriers of this gene can only morph into matched xenotypes.


- Requires: [Morpher](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#morpher) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#morpher))
- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Limits the morph to 60% matched xenotypes.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Targeted morph (hivemind)
defName: `WVC_MorphTargeter_Hivemind` | geneClass: `WVC_XenotypesAndGenes.Gene_MorpherXenotypeTargeter_Hivemind`

> Carriers of this gene can only morph into xenotypes that are present in the hivemind.


- Requires: [Morpher](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#morpher) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#morpher))
- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Limits the morph to current hivemind xenotypes.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## One time morph
defName: `WVC_MorphEffects_OneTimeUse` | geneClass: `WVC_XenotypesAndGenes.Gene_MorpherOneTimeUse`

> Carriers of this gene can morph only once.


- Requires: [Morpher](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#morpher) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#morpher))
- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Morph removes the morpher and its subgenes after using the trigger gene.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Mutation morph
defName: `WVC_MorphEffects_Mutations` | geneClass: `WVC_XenotypesAndGenes.Gene_MorphMutations`

> Carriers of this gene are subject to flesh mutations during morph.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* After morph causes a random mutation.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05
## Archiver research
defName: `WVC_Archiver_AutoResearch` | geneClass: `WVC_XenotypesAndGenes.Gene_ArchiverResearch`

> Carriers of this gene can use the minds stored by the archiver for passive research.


- Requires: [Archiver](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#archiver) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#archiver))
- Takes effect after age: 13

- Archite capsules: +1

- Effects:
	* Research speed +20%
	* Passively generates research points.
	* Efficiency depends on the number of forms of the archiver gene.

**Selection weight (Genepack chance)**: 0% or 0
## Minds connection
defName: `WVC_Archiver_MindsConnection` | geneClass: `WVC_XenotypesAndGenes.Gene_ArchiverMindsConnection`

> Carriers of this gene have a strong connection with the minds preserved by the archiver and can communicate with them.


- Requires: [Archiver](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#archiver) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#archiver))
- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Triggers random social interactions with archiver forms.
	* Each such interaction increases recreation and has a small chance of giving a little experience for a random skill.

**Selection weight (Genepack chance)**: 0% or 0
## Integrator
defName: `WVC_Archiver_Integrator` | geneClass: `Verse.Gene`

> Carriers of this gene can "devour" other pawns, placing them in the archiver.


- Requires: [Archiver](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#archiver) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#archiver))
- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +2

- Effects:
	* Allows to put pawns into the archiver, ignoring the form limit.
	* Can only target a colonist with a positive opinion of caster +40 or downed.

- Gives ability:
	* Integrator

**Selection weight (Genepack chance)**: 0% or 0
## Skills archive
defName: `WVC_Archiver_Skills` | geneClass: `WVC_XenotypesAndGenes.Gene_Archiver_SkillsSync`

> Carriers of this gene can synchronize their skills with archived pawns.


- Requires: [Archiver](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#archiver) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#archiver))
- Takes effect after age: 3

- Complexity: +5
- Archite capsules: +3

- Effects:
	* Every day it synchronizes the archived pawns skills levels.
	* If the skill level increases, the experience is reset.
	* Synchronizes to the higher value.

**Selection weight (Genepack chance)**: 0% or 0
## Chimera form-copying
defName: `WVC_Chimera_ArchiverCopy` | geneClass: `WVC_XenotypesAndGenes.Gene_ChimeraArchiverCopy`

> Carriers of this gene can passively copy the genes of forms preserved by the archiver.


- Requires: [Chimera](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#chimera) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#chimera))
- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Every 3 days the chimera copies one random gene from random archiver form.

**Selection weight (Genepack chance)**: 0% or 0
## Switched implanter
defName: `WVC_Switcher_Implanter` | geneClass: `WVC_XenotypesAndGenes.Gene_PostImplanter`

> Carriers of this gene can resurrect and/or implant a xeno/germline into a person or corpse through a somewhat gross-looking injector organ.T he target gains the chosen xenotype, and the caster's genes begin to regrow.


- Requires: [Switcher](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#switcher) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#switcher))
- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +1

- Effects:
	* The target can only be a human or human corpse.
	* Can't be absorbed forcly.
	* Support post-implanter sub-genes.

- Gives ability:
	* Switched implanter

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)

# Scarifier
## Scarifier
defName: `WVC_Scarifier` | geneClass: `WVC_XenotypesAndGenes.Gene_Scarifier`

> Carriers of this gene, due to the instability of the epidermis, get naturally formed scars.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Scarifier scars +6.0
	* Adds a scarification every 4 days

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Perfect senescent
defName: `WVC_ArchitePerfectImmunity_DiseaseFree` | geneClass: `Verse.Gene`

> Carriers of this gene have almost perfect immunity and they never get chronic age-related diseases like cancer, bad back, cataracts, or dementia.


- Complexity: +6
- Archite capsules: +2

- Effects:
	* Scarifier scars +2.0

- Immune to:
	* Flu
	* Malaria
	* Sleeping sickness
	* Plague
	* Infection
	* Lung rot
	* Gut worms
	* Muscle parasites
	* Organ decay
	* Implanter fangs mark

- Immune to:
	* Carcinoma
	* Heart attack
	* Bad back
	* Frail
	* Cataract
	* Dementia
	* Alzheimer's
	* Asthma
	* Artery blockage

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Perfect senescent
defName: `WVC_PerfectImmunity_DiseaseFree` | geneClass: `Verse.Gene`

> Carriers of this gene have almost perfect immunity and they never get chronic age-related diseases like cancer, bad back, cataracts, or dementia.


- Complexity: +6
- Metabolic efficiency: -6

- Effects:
	* Scarifier scars +2.0

- Immune to:
	* Flu
	* Malaria
	* Sleeping sickness
	* Plague
	* Infection
	* Lung rot
	* Gut worms
	* Muscle parasites
	* Organ decay
	* Implanter fangs mark

- Immune to:
	* Carcinoma
	* Heart attack
	* Bad back
	* Frail
	* Cataract
	* Dementia
	* Alzheimer's
	* Asthma
	* Artery blockage

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Scarifier stability
defName: `WVC_Scarifier_GeneticStability` | geneClass: `WVC_XenotypesAndGenes.Gene_ScarifierStability`

> Carriers of this gene have a remarkably stable genetic code.


- Complexity: -8

- Effects:
	* Scarifier scars -2.0
	* Removes xenogerm replication effects after scarification with a scarifier or similar triggers.

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Habitual pain
defName: `WVC_Scarifier_Pain` | geneClass: `Verse.Gene`

> Carriers of this gene are less susceptible to mild pain, and pain itself is nothing more than a signal for them.


- Complexity: +2

- Effects:
	* Scarifier scars +1.0
	* Pain -20%

- Mood:
	* Removes: Minor pain: -5

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Scarifier clotting
defName: `WVC_Scarifier_Clotting` | geneClass: `WVC_XenotypesAndGenes.Gene_ScarifierClotting`

> Carriers of this gene have special coagulation factors in the blood, due to which wounds are treated on their own. However, because of this, there is a chance of scarring.


- Complexity: +4

- Effects:
	* Scarifier scars -2.0
	* Wounds will be automatically treated, but treating each wound has a 20% scar appearance.
	* With the "Scarifier" gene, the number of scars will be limited.

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Scarshield
defName: `WVC_Scarifier_Scarshield` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene become stronger when they receive scars.


- Complexity: +2
- Metabolic efficiency: -4

- Effects:
	* Scarifier scars -2.0
	* Incoming damage -15% per scar
	* Only ideological scars count.

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Scarstomach
defName: `WVC_Scarifier_Scarstomach` | geneClass: `WVC_XenotypesAndGenes.Gene_SuperMetabolism_AddOrRemoveHediff`

> Carriers of this gene receive more nutrients when ingesting, and they can get full from almost anything.


- Complexity: +3
- Metabolic efficiency: -6

- Effects:
	* Scarifier scars -2.0
	* Increases nutrition received from food by 5 times.
	* Max nutrition +0.2 per scar
	* Disables poisoning from genes: bloodeater, rechargeable, overrided stomach, etc.
	* Immune to food poisoning.

- Immune to:
	* Gut worms

- Mood:
	* Removes: Ate raw food: -7
	* Removes: Ate low-class food: -8

**Selection weight (Genepack chance)**: 0.025% or 0.00025
## Scarstomach
defName: `WVC_Scarifier_ArchiteScarstomach` | geneClass: `WVC_XenotypesAndGenes.Gene_SuperMetabolism_AddOrRemoveHediff`

> Carriers of this gene receive more nutrients when ingesting, and they can get full from almost anything.


- Complexity: +3
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Scarifier scars -2.0
	* Increases nutrition received from food by 5 times.
	* Max nutrition +0.2 per scar
	* Disables poisoning from genes: bloodeater, rechargeable, overrided stomach, etc.
	* Immune to food poisoning.

- Immune to:
	* Gut worms

- Mood:
	* Removes: Ate raw food: -7
	* Removes: Ate low-class food: -8

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Scarifier melee
defName: `WVC_Scarifier_StrongMelee` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene do more damage in close-quarters combat. Extra-strong fast-twitch muscle fibers make their strikes accurate and powerful. Scars greatly enhance this effect.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Melee damage factor x150%
	* Scarifier scars -2.0
	* Melee damage +5% per scar

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Temperature scarifier-tolerant
defName: `WVC_MinMaxTemp_Scarifier` | geneClass: `Verse.Gene`

> Carriers of this gene feel comfortable at almost any temperature.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Max comfortable temperature +14.0C
	* Min comfortable temperature -56.0C
	* Scarifier scars -2.0

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Scarifier study
defName: `WVC_Learning_Scarifier` | geneClass: `WVC_XenotypesAndGenes.Gene_Learning`

> Carriers of this gene do not remember and understand new ideas well, their memory is like torn flaps, but those fragments that were able to linger in their heads will never be lost.


- Complexity: +1
- Metabolic efficiency: +1

- Suppressed traits:
	* Too smart
	* Fast learner
	* Slow learner

- Effects:
	* Global learning factor x40%
	* Scarifier scars -2.0
	* Skills do not lose levels.

- Immune to:
	* Dementia
	* Alzheimer's

**Selection weight (Genepack chance)**: 0.172% or 0.00172

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)

# Resurgent
## Resurgent
defName: `WVC_ResurgentCells` | geneClass: `WVC_XenotypesAndGenes.Gene_Resurgent`

> Carriers of this gene, over time, accumulate a neural cellular resource called resurgent cells. This resource can be used for rapid regeneration, rejuvenation, strengthening immunity, etc.


- Complexity: +1
- Metabolic efficiency: -1

- Effects:
	* Accumulates cells that can be used by subgenes.

**Selection weight (Genepack chance)**: 0.11% or 0.0011

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Resurgent healing
defName: `WVC_ResurgentCells_TotalHealing` | geneClass: `WVC_XenotypesAndGenes.Gene_ResurgentRegeneration`

> Carriers of this gene have regeneration dependent on resurgent cells; the speed and effectiveness of their wound healing, including the regrowth of lost organs and limbs, directly depends on the number of accumulated cells.


- Requires: [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#resurgent) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#resurgent))

- Complexity: +4
- Metabolic efficiency: -3

- Effects:
	* Consumes cells passively.
	* Healing: cells hp/day
	* Resource offset: -3%/day

**Selection weight (Genepack chance)**: 0.09% or 0.0009

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Resurgent ageless
defName: `WVC_ResurgentCells_Ageless` | geneClass: `WVC_XenotypesAndGenes.Gene_ResurgentAgeless`

> Carriers of this gene completely stop aging after reaching the age of 18.


- Requires: [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#resurgent) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#resurgent))

- Complexity: +3
- Metabolic efficiency: -1

- Effects:
	* Consumes cells per action.
	* Carriers of the gene always spawn with age within 18.
	* The age of the gene carrier decreases by 1 year every 5-15 days, this continues until the resurgent cells run out or the carrier reaches the minimum adult age.
	* Requires 36 resurgent cells.
	* Resource offset: -36%/day

- Aging factors curve:
	* 13 years: x100%
	* 18 years: x0%

**Selection weight (Genepack chance)**: 0.09% or 0.0009

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Resurgent clotting
defName: `WVC_ResurgentCells_Clotting` | geneClass: `WVC_XenotypesAndGenes.Gene_ResurgentClotting`

> Carriers of this gene have resurgent cells in tissues throughout the body, allowing wounds to self-tend and blood to clot almost instantly.


- Requires: [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#resurgent) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#resurgent))

- Complexity: +2
- Metabolic efficiency: -1

- Effects:
	* Consumes cells per action.
	* Treat wounds from time to time.
	* Requires 11 resurgent cell for each wound.
	* Resource offset: -11%/day

- Immune to:
	* Infection

**Selection weight (Genepack chance)**: 0.09% or 0.0009

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Resurgent bleeding
defName: `WVC_ResurgentCells_Blood` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene have resurgent cells in the blood that help slow bleeding.


- Requires: [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#resurgent) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#resurgent))

- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Bleeding depends on the amount of accumulated resurgent cells.

- Immune to:
	* Blood rot

**Selection weight (Genepack chance)**: 0.09% or 0.0009
## Resurgent stomach
defName: `WVC_ResurgentCells_Stomach` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene have resurgent cells in the stomach that enhance nutrient acquisition and slow down their consumption through self-sacrifice.


- Requires: [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#resurgent) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#resurgent))

- Complexity: +1
- Metabolic efficiency: +3

- Effects:
	* Hunger rate factor depends on the amount of accumulated resurgent cells.

- Immune to:
	* Gut worms

**Selection weight (Genepack chance)**: 0.09% or 0.0009
## Resurgent sleep
defName: `WVC_ResurgentCells_Sleep` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene have resurgent cells that prevent the buildup of fatigue toxins, reducing the need for sleep.


- Requires: [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#resurgent) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#resurgent))

- Complexity: +1
- Metabolic efficiency: +3

- Effects:
	* Rest fall rate factor depends on the amount of accumulated resurgent cells.

**Selection weight (Genepack chance)**: 0.09% or 0.0009
## Resurgent immunity
defName: `WVC_ResurgentImmunity_PerfectImmunity` | geneClass: `WVC_XenotypesAndGenes.Gene_ResurgentOffset`

> Carriers of this gene have resurgent cells that provide almost perfect immunity.


- Requires: [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#resurgent) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#resurgent))

- Complexity: +3
- Metabolic efficiency: -2

- Effects:
	* Consumes cells passively.
	* Resource offset: -1%/day

- Immune to:
	* Flu
	* Malaria
	* Sleeping sickness
	* Plague
	* Infection
	* Lung rot
	* Gut worms
	* Muscle parasites
	* Organ decay
	* Implanter fangs mark

**Selection weight (Genepack chance)**: 0.005% or 5E-05

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Resurgent senescent
defName: `WVC_ResurgentDisease_DiseaseFree` | geneClass: `WVC_XenotypesAndGenes.Gene_ResurgentOffset`

> Carriers of this gene have resurgent cells that completely prevent chronic diseases.


- Requires: [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#resurgent) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#resurgent))

- Complexity: +3
- Metabolic efficiency: -1

- Effects:
	* Consumes cells passively.
	* Resource offset: -1%/day

- Immune to:
	* Carcinoma
	* Heart attack
	* Bad back
	* Frail
	* Cataract
	* Dementia
	* Alzheimer's
	* Asthma
	* Artery blockage

**Selection weight (Genepack chance)**: 0.005% or 5E-05

# Hemogen
## Hemogen gain
defName: `WVC_HemogenGain` | geneClass: `WVC_XenotypesAndGenes.Gene_HemogenOffset`

> Carriers gain an 12 hemogen per day from biological recovery.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: -4

- Effects:
	* Hemogen: +12 per day.

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
## Mechfeeder
defName: `WVC_Mechfeeder` | geneClass: `Verse.Gene`

> Carriers of this gene have small retractable fangs and an organ on the roof of the mouth which can extract mechanites from active mechanoids. The extracted mechanites are slowly processed into hemogen, giving a temporary noticeable increase.


- Requires: Hemogenic
- Takes effect after age: 3

- Metabolic efficiency: -1
- Archite capsules: +1

- Gives ability:
	* Mechfeed

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Corpsefeeder
defName: `WVC_Corpsefeeder` | geneClass: `Verse.Gene`

> Carriers of this gene have small retractable fangs and an organ on the roof of the mouth which can extract hemogen from fresh corpses. They can bite a dead person, suck the blood, and gain hemogen directly.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -3

- Gives ability:
	* Corpsefeed

**Selection weight (Genepack chance)**: 0.07% or 0.0007
## Hemofeeder
defName: `WVC_Hemofeeder` | geneClass: `Verse.Gene`

> Carriers of this gene have small retractable fangs and an organ on the roof of the mouth which can extract hemogen from hemogenic blood. They can bite an unresisting person, suck the blood, and gain hemogen directly.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -1

- Gives ability:
	* Hemofeed

**Selection weight (Genepack chance)**: 0.07% or 0.0007
## Animalfeeder
defName: `WVC_Animalfeeder` | geneClass: `WVC_XenotypesAndGenes.Gene_Animalfeeder`

> Carriers of this gene have small retractable fangs and an organ on the roof of the mouth which can extract hemogen from animal blood. They can bite an unresisting animal, suck the blood, and gain hemogen directly.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -2

- Gives ability:
	* Animalfeed

**Selection weight (Genepack chance)**: 0.07% or 0.0007
## Blood psylink
defName: `WVC_HemogenPsylink` | geneClass: `WVC_XenotypesAndGenes.Gene_HemogenDrain_Psylink`

> Carriers of this gene have a natural tendency towards psychic abilities.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -3
- Archite capsules: +1

- Effects:
	* Carriers of this gene have a chance of forming a psylink permanently.
	* Psyfocus is passively replenished relative to the hemogen level, at low values ​​it begins to consume psyfocus replenishing hemogen.
	* Bloodfeeding replenishes psyfocus.
	* Hemogen: -10 per day.

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Psyfeeder
defName: `WVC_Psyfeeder` | geneClass: `WVC_XenotypesAndGenes.Gene_Psyfeeder`

> Carriers of this gene can drain hemogen from the psychic field. However, it affects others, causing them to experience blood loss.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +1

- Effects:
	* Carriers can automatically, at any distance on the map, bloodfeed from other pawns in the colony.
	* Inherits all effects of the bloodfeed ability.
	* The target can only be a non-hemogenic colony pawn without blood loss and with psychic sensitivity.
	* The effect is triggered automatically if the carrier lacks hemogen and if hemogen auto ingestion disabled.

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Eternal hunger
defName: `WVC_EternalHunger` | geneClass: `WVC_XenotypesAndGenes.Gene_EternalHunger`

> Carriers of this gene have archites that synchronize hemogenic thirst with the body's nutrients. Because of this, carriers require a special diet or they will not be able to satisfy their hunger.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: +6
- Archite capsules: +1

- Effects:
	* Raw nutrition multiplier x300%
	* Max nutrition +5
	* Hunger rate factor 0%
	* Hunger is synchronized with hemogen in percentage terms.
	* Raw meat replenishes hemogen relative to nutrition.
	* Gene hemogen drain depends on the total metabolism.
	* Disables poisoning from genes: bloodeater, rechargeable, overrided stomach, etc.
	* Hemogen: -20 per day.
	* Immune to food poisoning.

- Mood:
	* Removes: Ate raw food: -7
	* Removes: Ate low-class food: -8

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Blood harvester
defName: `WVC_BloodHarvester` | geneClass: `WVC_XenotypesAndGenes.Gene_BloodHarvester`

> Carriers of this gene can, using psychic influence, extract hemogen from those around them. They crystallize hemogen in the target's blood and then use microscopic skip gates to extract it. This causes blood loss to the targets, but does not threaten their life.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +4
- Archite capsules: +2

- Effects:
	* All psi-sensitive non-hemogene pawns that are on the same map as the carrier spawns 1 hemogen pack every 3-5 days, but they lose blood.
	* The effect is triggered automatically if hemogen auto ingestion enabled.

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Bloody growths
defName: `WVC_BloodyGrowths` | geneClass: `WVC_XenotypesAndGenes.Gene_BloodyGrowths`

> Carriers of this gene have special sac-like growths in some parts of the body. If the amount of hemogen reaches a limit value, these growths are filled with hemogen, crystallize, and then separate.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: +3

- Effects:
	* When a pawn's hemogen reaches 92%, there is a chance that a hemogen pack will be spawned.
	* After the hemogen pack spawns, the owner will lose 16 hemogen.
	* Hemogen levels are checked once a day.
	* Hemogen: -2 per day.

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
## Bloodeater
defName: `WVC_Bloodeater` | geneClass: `WVC_XenotypesAndGenes.Gene_Bloodeater`

> Carriers of this gene cannot eat food; the only way for them to satisfy their hunger is to drink fresh blood.

Tip: Use the genes settings gizmo to control the gene.


- Requires: Bloodfeeder
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: +4

- Effects:
	* Carrier automatically uses the bloodfeeder ability when hungry.
	* Carrier gain more nutrients using the bloodfeeder (and similar) ability.
	* Carrier gets food poisoning from any non-fluid food sources.
	* Hemogen: +6 per day.

- Mood:
	* Removes: Ate low-class food: -8

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Hemogenic metabolism
defName: `WVC_HemogenicMetabolism` | geneClass: `WVC_XenotypesAndGenes.Gene_HemogenicMetabolism`

> Carriers of this gene can synthesize nutrients from hemogen. This significantly increases the bio-entropy of the hemogen, but allows the carriers to satisfy their hunger.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: +4

- Effects:
	* Increases hemogen consumption, but replenishes hunger.
	* The effect of the gene can be switched at any time.
	* Hemogen: -100 per day.

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
## Bloodcells
defName: `WVC_Bloodcells` | geneClass: `WVC_XenotypesAndGenes.Gene_Bloodcells`

> Carriers of this gene can replenish resurgent cells by bloodfeed.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -1

- Effects:
	* Using the bloodfeed ability also replenishes resurgent cells.
	* Hemogen: -8 per day.

**Selection weight (Genepack chance)**: 0.07% or 0.0007
## Implanter fangs
defName: `WVC_ImplanterFangs` | geneClass: `WVC_XenotypesAndGenes.Gene_ImplanterFang`

> Carriers of this gene have a small implantation organ in their mouth. By biting a victim, with some chance they can implant their set of genes into it.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: +1
- Archite capsules: +1

- Effects:
	* Using the bloodfeed (and similar) ability has some chance of implanting genes into the target.
	* The target's immunity directly affects the chance of gene implantation. The higher the immunity, the lower the chance.
	* Hemogen: +7 per day.

- Immune to:
	* Implanter fangs mark

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Implanter fang
defName: `WVC_ImplanterFang` | geneClass: `WVC_XenotypesAndGenes.Gene_ImplanterFang`

> Carriers of this gene have a small implantation organ in their mouth. By biting a victim, with some chance they can implant their set of genes into it.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: +3

- Effects:
	* Using the bloodfeed (and similar) ability has some chance of implanting genes into the target.
	* The target's immunity directly affects the chance of gene implantation. The higher the immunity, the lower the chance.
	* Hemogen: -6 per day.

- Immune to:
	* Implanter fangs mark

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
## Hemogenic scarless
defName: `WVC_HemogenScarless` | geneClass: `WVC_XenotypesAndGenes.Gene_HemogenScarless`

> Carriers of this gene have a special type of hemogenic cell which can heal old wounds and chronic illnesses like bad back.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +4
- Metabolic efficiency: -5

- Effects:
	* Every 15-30 days, one old wound or chronic illness is healed.
	* Hemogen is only consumed when the effect is triggered.
	* Hemogen: -8 per day.

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
## Hemogen wound healing
defName: `WVC_WoundHealing_Hemogen` | geneClass: `WVC_XenotypesAndGenes.Gene_HemogenRegeneration`

> Carriers of this gene have archites that, by consuming hemogen, regenerate wounds and lost body parts of the carrier.


- Requires: Hemogenic

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Injury healing factor x0%
	* Healing: 0-100 hp/day
	* Regen rate depends on the hemogen level.
	* Each regeneration tick consumes 1 hemogen.

**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Void hunger
defName: `WVC_VoidHunger` | geneClass: `WVC_XenotypesAndGenes.Gene_VoidHunger`

> Carriers of this gene must psychically draw hemogen from victims on a regular basis, otherwise their hemogen thirst will spiral out of control.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +4
- Metabolic efficiency: +2
- Archite capsules: +2

- Effects:
	* Target can be any pawn suitable for bloodfeeding psi-sensitive pawn.
	* After using the ability, the target gains void drain and loses consciousness until the effect is removed.
	* There can only be one void drain at a time; if cast again, the previous target will lose void drain.
	* If no target was assigned, then the daily consumption of hemogen increases by 5 each day.
	* Consumption increases without limit.
	* After creating void drain, the debuff is replaced by a fixed buff of 100 hemogen per day.

- Gives ability:
	* Void hunger

**Selection weight (Genepack chance)**: 0.07% or 0.0007

# Shapeshifter
## Fleshshaper
defName: `WVC_Fleshshaper` | geneClass: `WVC_XenotypesAndGenes.Gene_Fleshshaper`

> Carriers of this gene have archites that are capable of rewriting and editing their owners' genetic code within certain limits. Carriers can freely change their xenotype and edit their genes to a limited extent, but their xenogermline are subject to constant decay.


- Complexity: -5
- Archite capsules: +3

- Effects:
	* Mutations delay factor x150%
	* Allows to change the xenotype at any time.
	* Allows to edit xenogenes.
	* Removes 1 random xenogene each day and provides genetic material.
	* If there are no xenogenes, then it gives 4 genetic material and reduces xenogerm replication (genes regrowing) time by 5 days.
	* Genetic material can be used to implant unique genes, the list of which depends on endogenes.
	* Unlocked xenotypes shared between family by blood.
	* Birth quality offset: -5%

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Shapeshifter
defName: `WVC_Shapeshifter` | geneClass: `WVC_XenotypesAndGenes.Gene_Shapeshifter`

> Carriers of this gene have archites that can completely rearrange and rewrite the genetic code at the request of the carrier. Thanks to this, the xenotype of the carrier can be changed at any time, but the carriers completely lose the accumulated genetic information of the previous form.


- Complexity: +8
- Archite capsules: +3

- Effects:
	* Scarifier scars -3.0
	* Allows to change the xenotype at any time.
	* Guaranteed to be inherited in normal pregnancy.
	* Birth quality offset: +25%

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Energyshifter
defName: `WVC_Energyshifter` | geneClass: `WVC_XenotypesAndGenes.Gene_Energyshifter`

> Carriers of this gene have archites that are capable of rewriting and editing their owners' genetic code within certain limits, using the body's nutrients as energy.


- Complexity: +2
- Archite capsules: +3

- Effects:
	* Allows to change the xenotype at any time.
	* Offsets nutrients as a % of maximum. Dependent on active sub-genes and total metabolism.
	* The amount of endogenes affects the final post-process of offset. From x0.9 to x5.00
	* Allows to turn sub-genes on and off.
	* Allows override of energy and overrider genes at the cost of increased resource consumption.
	* If mechhive is active, then share the database with other genes.

**Selection weight (Genepack chance)**: 0.0044% or 4.4E-05

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Fleshshaped stomach
defName: `WVC_FleshshapedStomach` | geneClass: `WVC_XenotypesAndGenes.Gene_Fleshshaper_Metabolism`

> Carriers of this gene have archites that link the owners' metabolism with fleshshaper genes across the rimworld, via microscopic skip gates.


- Requires: [Fleshshaper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#fleshshaper) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#fleshshaper))

- Complexity: +3
- Archite capsules: +1

- Effects:
	* Slowly changes gene metabolism relative to all existing fleshshapers.

**Selection weight (Genepack chance)**: 0.025% or 0.00025
## Preshift healing
defName: `WVC_PostShapeshift_Regeneration` | geneClass: `WVC_XenotypesAndGenes.Gene_PostShapeshift_Regeneration`

> Carriers of this gene have archites that regenerate all wounds, even critical ones, before a shapeshift.


- Requires: [Shapeshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#shapeshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#shapeshifter))
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Injury healing factor x50%
	* Scarifier scars +1.0
	* If a pawn has this gene, it is guaranteed to heal all scars and regrow missing parts when using the shapeshfit ability.

**Selection weight (Genepack chance)**: 0.0094% or 9.4E-05

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Postshift scarred
defName: `WVC_PostShapeshift_Scarred` | geneClass: `WVC_XenotypesAndGenes.Gene_PostShapeshift_Scarred`

> Carriers of this gene become covered with scars after shapeshifting.


- Requires: [Shapeshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#shapeshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#shapeshifter))
- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Incoming damage multiplier x120%
	* Scarifier scars +3.0
	* When using the shapeshift ability, receiving this gene, the pawn receives 5 scars.
	* When shapeshifting to a form without this gene, the pawn loses all scars.
	* Pain x80%

**Selection weight (Genepack chance)**: 0% or 0
## True form
defName: `WVC_Shapeshift_TrueForm` | geneClass: `WVC_XenotypesAndGenes.Gene_Shapeshift_TrueForm`

> Carriers of this gene can always return to their true form at any time.


- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: +4
- Archite capsules: +1

- Effects:
	* Scarifier scars +3.0
	* Shapeshift into a xenotype with this gene does not require cd.
	* If at the moment of shapeshift the pawn was in recovery state, then bonuses from postshift genes will not be received.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## False form
defName: `WVC_Shapeshift_FalseForm` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that conflict with shapeshifter archites, making shapeshifting impossible.


- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +1

- Effects:
	* Shapeshifting into xenotypes that have this gene is impossible.

**Selection weight (Genepack chance)**: 0% or 0
## Generemover
defName: `WVC_Generemover` | geneClass: `WVC_XenotypesAndGenes.Gene_Generemover`

> Carriers of this gene have archites that can selectively destroy the carrier's genes.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +1

- Effects:
	* Scarifier scars -1.0
	* Allows to remove any genes from the current geneset.

**Selection weight (Genepack chance)**: 0% or 0
## Traitshifter
defName: `WVC_Traitshifter` | geneClass: `WVC_XenotypesAndGenes.Gene_Traitshifter`

> Carriers of this gene have archites that can influence their character, changing it at the will of the carrier.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +3

- Effects:
	* Scarifier scars -2.0
	* Allows to change traits.

**Selection weight (Genepack chance)**: 0% or 0
## Skillshifter
defName: `WVC_Skillshifter` | geneClass: `WVC_XenotypesAndGenes.Gene_Skillshifter`

> Carriers of this gene have archites that are able to change neural connections and create new ones. Which allows the carriers to redistribute the experience accumulated in skills.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +4
- Archite capsules: +1

- Effects:
	* Scarifier scars -3.0
	* Allows to redistribute experience in skills.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Energy-saving aging
defName: `WVC_Energyshifter_SlowAging` | geneClass: `WVC_XenotypesAndGenes.Gene_Energyshifter_SlowAging`

> Carriers of this gene age incredibly slowly.


- Requires: [Energyshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#energyshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#energyshifter))

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Resource offset: +12%/day

- Aging factors curve:
	* 0 years: x20%

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Shift rejuvenator
defName: `WVC_Energyshifter_Rejuvenator` | geneClass: `WVC_XenotypesAndGenes.Gene_Energyshifter_Ageless`

> Carriers of this gene have archites that stop aging and rejuvenate.


- Requires: [Energyshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#energyshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#energyshifter))

- Complexity: +2
- Archite capsules: +2

- Effects:
	* If enabled, it passively rejuvenates.
	* Resource offset: -7%/day

- Immune to:
	* Carcinoma
	* Heart attack
	* Bad back
	* Frail
	* Cataract
	* Dementia
	* Alzheimer's
	* Asthma
	* Artery blockage

- Aging factors curve:
	* 13 years: x100%
	* 18 years: x0%

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
## Shifted immunity
defName: `WVC_Energyshifter_Immunity` | geneClass: `WVC_XenotypesAndGenes.Gene_Energyshifter_SubGene`

> Carriers of this gene have incredible immunity.


- Requires: [Energyshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#energyshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#energyshifter))

- Complexity: +2
- Archite capsules: +2

- Effects:
	* Immunity gain speed x400%
	* Resource offset: -8%/day

- Immune to:
	* Flu
	* Malaria
	* Sleeping sickness
	* Plague
	* Infection
	* Lung rot
	* Gut worms
	* Muscle parasites
	* Organ decay
	* Implanter fangs mark

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Regenerator
defName: `WVC_Energyshifter_Regeneration` | geneClass: `WVC_XenotypesAndGenes.Gene_Energyshifter_Regen`

> Carriers of this gene have archites that regenerate damaged tissues and restore lost body parts incredibly quickly.


- Requires: [Energyshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#energyshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#energyshifter))

- Complexity: +3
- Archite capsules: +3

- Effects:
	* Healing: 100 hp/day
	* Resource offset: -15%/day

- Immune to:
	* Fibrous mechanites
	* Sensory mechanites

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
## Adaptive armor skin
defName: `WVC_Energyshifter_ArmoredSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_Energyshifter_SubGene`

> Carriers of this gene have very strong armored skin.


- Requires: [Energyshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#energyshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#energyshifter))

- Complexity: +3
- Archite capsules: +3

- Effects:
	* Armor - Blunt +25.0%
	* Armor - Sharp +25.0%
	* Armor - Heat +25.0%
	* Resource offset: -11%/day

**Selection weight (Genepack chance)**: 0% or 0
## Xenogenes editor
defName: `WVC_Energyshifter_XenogenesEditor` | geneClass: `WVC_XenotypesAndGenes.Gene_Energyshifter_XenogenesEditor`

> Carriers of this gene have archites that can freely edit the owner's xenogenes.

Tip: Use the genes settings gizmo to control the gene.


- Requires: [Energyshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#energyshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#energyshifter))

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Allows to edit xenogenes.
	* Slowly accumulates genetic material. The amount of genetic material can be seen on the gene label.
	* Complexity depends on the amount of accumulated genetic material, archites depend on the number of xenotypes researched, and metabolism has a limit from -5 to +5.
	* Adding new xenogenes consumes genetic material depending on the complexity of the genes.
	* Archite genes always consume all genetic material.
	* If genes regrowing then genetic material stops accumulating, instead the duration of genes regrowing decreases.
	* Resource offset: -6%/day

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
## TEST optional learning
defName: `WVC_Energyshifter_Learning` | geneClass: `WVC_XenotypesAndGenes.Gene_Energyshifter_Learning`

> Carriers of this gene cannot learn new skills.


- Requires: [Energyshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#energyshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#energyshifter))

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Global learning factor x0%
	* Resource offset: +10%/day

**Selection weight (Genepack chance)**: 0% or 0
## Xenotypes researcher
defName: `WVC_Energyshifter_XenotypesUnlocker` | geneClass: `WVC_XenotypesAndGenes.Gene_Energyshifter_XenotypesUnlocker`

> Carriers of this gene have archites that are able to collect genetic information from surrounding pawns.


- Requires: [Energyshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#energyshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#energyshifter))

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Slowly researching new xenotypes for the energyshifter gene.
	* Xenotypes are researched relative to encountered pawns.
	* Pawns and corpses are supported. Works for all maps.
	* Every few hours, one unknown gene is researched.
	* When a 70% set of genes is collected, a xenotype is unlocked.
	* Any xenotypes and genes that the energyshifter has not yet received will be researched, regardless of whether they are default.
	* Researched genes can be implanted with the xenogenes editor or similar gene.
	* Resource offset: -8%/day

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Energy-efficient runner
defName: `WVC_Energyshifter_SlowSpeed` | geneClass: `WVC_XenotypesAndGenes.Gene_Energyshifter_SubGene`

> Carriers of this gene move very slowly.


- Requires: [Energyshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#energyshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#energyshifter))

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Move speed -1.50
	* Resource offset: +16%/day

**Selection weight (Genepack chance)**: 0% or 0
## Solar charger
defName: `WVC_Energyshifter_SolarCharger` | geneClass: `WVC_XenotypesAndGenes.Gene_Energyshifter_SolarCharger`

> Carriers of this gene do not lose nutrients in bright light from the energyshifter gene, but they lose significantly more nutrients overall.


- Requires: [Energyshifter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#energyshifter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#energyshifter))

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Depending on sunlight, the resource offset changes by up to +60%
	* Triggers rechargeable sub-genes. Weak effect.
	* Resource offset: -20%/day

**Selection weight (Genepack chance)**: 0% or 0

# Gauranlen
## Dryad queen
defName: `WVC_DryadQueen` | geneClass: `WVC_XenotypesAndGenes.Gene_DryadQueen`

> Carriers of this gene have archites which transform them into a symbiotic organism similar to the dryad queen. The body of gene carriers undergoes a number of changes so that they can gestate dryads and maintain a brood. They lose the ability to reproduce, and they develop a special organ that accumulates nutrients for the brood. With the help of a psychic connection that is formed with each gestated dryad, they can partially control them.


- Takes effect after age: 13

- Complexity: +2
- Metabolic efficiency: +7
- Archite capsules: +2

- Effects:
	* Fertility x0%
	* Pruning speed +50%
	* Dryadbond +4
	* Carrier spawns dryads every 8-10 days.
	* Each dryad's caste is chosen manually, separately.
	* Dryads do not require food, and each dryad increases max nutrition and hunger rate by 0.1
	* Dryads always follow their queen.

**Selection weight (Genepack chance)**: 0.01% or 0.0001

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
## Gauranlen connection
defName: `WVC_GauranlenConnection` | geneClass: `WVC_XenotypesAndGenes.Gene_GauranlenConnection`

> Carriers of this gene can passively strengthen their connection with gauranlen trees.


- Takes effect after age: 13

- Complexity: +2
- Metabolic efficiency: -3

- Effects:
	* Pruning speed +10%
	* Dryadbond +1
	* Passively replenishes the connection level with all connected gauranlen trees.

**Selection weight (Genepack chance)**: 0.01% or 0.0001

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
## Dryads clotting
defName: `WVC_GauranlenDryads_Clotting` | geneClass: `WVC_XenotypesAndGenes.Gene_GauranlenDryads_Clotting`

> Carriers of this gene, with the help of psychic influences, accelerate blood clotting and healing of the wounds of their dryads.


- Requires: [Dryad queen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#dryad-queen) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#dryad-queen))
- Takes effect after age: 13

- Complexity: +1
- Metabolic efficiency: -1

- Effects:
	* Pruning speed +10%
	* Dryadbond +1
	* Dryad wounds are treated automatically every couple of hours.
	* Affects only gestated dryads.

**Selection weight (Genepack chance)**: 0.01% or 0.0001
## Dryads healing
defName: `WVC_GauranlenDryads_TotalHealing` | geneClass: `WVC_XenotypesAndGenes.Gene_GauranlenDryads_TotalHealing`

> Carriers of this gene, with the help of psychic influence, can force the restoration of lost organs and limbs of their dryads.


- Requires: [Dryad queen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#dryad-queen) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#dryad-queen))
- Takes effect after age: 13

- Complexity: +2
- Metabolic efficiency: -3

- Effects:
	* Pruning speed +10%
	* Dryadbond +1
	* Restores a missing body parts or heals scars every 2-5 days.
	* Affects only gestated dryads.

**Selection weight (Genepack chance)**: 0.01% or 0.0001
## Dryads tough
defName: `WVC_GauranlenDryads_Tough` | geneClass: `WVC_XenotypesAndGenes.Gene_GauranlenDryads_AddPermanentHediff`

> Carriers of this gene gestate more tough dryads.


- Requires: [Dryad queen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#dryad-queen) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#dryad-queen))
- Takes effect after age: 13

- Complexity: +3
- Metabolic efficiency: -1

- Effects:
	* Pruning speed +10%
	* Dryadbond +1
	* Gestated dryads incoming damage multiplier x50%

**Selection weight (Genepack chance)**: 0.01% or 0.0001

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
## Dryads armor skin
defName: `WVC_GauranlenDryads_ArmorSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_GauranlenDryads_AddPermanentHediff`

> Carriers of this gene gestate dryads with armored skin.


- Requires: [Dryad queen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#dryad-queen) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#dryad-queen))
- Takes effect after age: 13

- Complexity: +3
- Metabolic efficiency: -1

- Effects:
	* Pruning speed +10%
	* Dryadbond +1
	* Gestated dryads blunt and sharp armor +25%

**Selection weight (Genepack chance)**: 0.01% or 0.0001

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
## Waste dryads
defName: `WVC_GauranlenDryads_WasteDryads` | geneClass: `WVC_XenotypesAndGenes.Gene_GauranlenDryads_AddPermanentHediff`

> Carriers of this gene gestate dryads with toxic metabolism. These dryads produce wastepacks from time to time.


- Requires: [Dryad queen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#dryad-queen) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#dryad-queen))
- Takes effect after age: 13

- Complexity: +2
- Metabolic efficiency: +3

- Effects:
	* Pruning speed +10%
	* Dryadbond +1
	* Gestated dryads spawns 2 wastepacks each 6-12 days.

**Selection weight (Genepack chance)**: 0.01% or 0.0001
## Dryads damage
defName: `WVC_GauranlenDryads_MeleeDamageFactor` | geneClass: `WVC_XenotypesAndGenes.Gene_GauranlenDryads_AddPermanentHediff`

> Carriers of this gene gestate stronger dryads.


- Requires: [Dryad queen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#dryad-queen) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#dryad-queen))
- Takes effect after age: 13

- Complexity: +2
- Metabolic efficiency: -2

- Effects:
	* Pruning speed +10%
	* Dryadbond +1
	* Gestated dryads melee damage factor +50%

**Selection weight (Genepack chance)**: 0.01% or 0.0001
## Dryadbond enchanced
defName: `WVC_GauranlenDryads_DryadbondEnchanced` | geneClass: `Verse.Gene`

> Carriers of this gene can gestate more dryads.


- Requires: [Dryad queen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#dryad-queen) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#dryad-queen))
- Takes effect after age: 13

- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Pruning speed +10%
	* Dryadbond +6

**Selection weight (Genepack chance)**: 0.01% or 0.0001
## Dryadbond extreme
defName: `WVC_GauranlenDryads_DryadbondExtreme` | geneClass: `Verse.Gene`

> Carriers of this gene can gestate significantly more dryads.


- Requires: [Dryad queen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#dryad-queen) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#dryad-queen))
- Takes effect after age: 13

- Complexity: +2
- Metabolic efficiency: -4

- Effects:
	* Pruning speed +10%
	* Dryadbond +12

**Selection weight (Genepack chance)**: 0.01% or 0.0001
## Dryad petrifier
defName: `WVC_Golemlink_DryadPetrifier` | geneClass: `WVC_XenotypesAndGenes.Gene_Golemlink_DryadPetrifier`

> Carriers of this gene can transform their dryads into golems.


- Takes effect after age: 13

- Complexity: +2
- Metabolic efficiency: -3
- Archite capsules: +1

- Effects:
	* Pruning speed +10%
	* Dryadbond +1
	* Unlocks additional golem types for golemlink.
	* Slowly transforms gestated dryads into golems.

**Selection weight (Genepack chance)**: 0.01% or 0.0001

# Energy
## Rechargeable
defName: `WVC_MechaPowerSource_Stable` | geneClass: `WVC_XenotypesAndGenes.Gene_Rechargeable`

> Carriers of this gene have archites that, when given special electrical stimulation, replenish nutrients in the carrier's body.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Max nutrition +0.5
	* Сarrier can be charged at special recharging stations to replenish nutrition.
	* Charging in this way generates wastepacks.

- Mood:
	* Removes: Ate low-class food: -8

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Faulty rechargeable
defName: `WVC_MechaPowerSource_Unstable` | geneClass: `WVC_XenotypesAndGenes.Gene_Rechargeable`

> Carriers of this gene have archites that, when given special electrical stimulation, replenish nutrients in the carrier's body.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: +3
- Archite capsules: +1

- Effects:
	* Max nutrition +0.5
	* Сarrier can be charged at special recharging stations to replenish nutrition.
	* Charging in this way generates wastepacks.
	* Charging rate is lower than that of similar genes.

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
## Rechargeable stomach
defName: `WVC_MechaPowerSource_Tox` | geneClass: `WVC_XenotypesAndGenes.Gene_Rechargeable`

> Carriers of this gene have archites that, when given special electrical stimulation, replenish nutrients in the carrier's body.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: +5
- Archite capsules: +2

- Effects:
	* Max nutrition +1
	* Сarrier can be charged at special recharging stations to replenish nutrition.
	* Charging in this way generates wastepacks.
	* Downed carrier slowly replenishes nutrition to half.
	* Carrier gets food poisoning from any food sources.

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Hemogenic charge
defName: `WVC_HemogenicCharge` | geneClass: `WVC_XenotypesAndGenes.Gene_HemogenRecharge`

> Carriers of this gene have a special organ that, when stimulated by electricity, generates hemogen.

Tip: Use the genes settings gizmo to control the gene.


- Requires: Hemogenic
- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Recharging generates hemogen.
	* The carrier of the gene will automatically attempt to recharge when hemogen is low.
	* Any corresponding recharge gene is required for recharge.
	* Hemogen: -6 per day.

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## False mechlink
defName: `WVC_Dustogenic_Blesslink` | geneClass: `WVC_XenotypesAndGenes.Gene_Falselink`

> Carriers of this gene have a psychic signature that misleads mechanoids. They can take control of malfunctioning mechanoids and call upon their aid. However, because of this, they are completely unable to create new mechanoids.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -3
- Archite capsules: +1

- Effects:
	* Mech bandwidth x50%
	* Mech gestation speed x5%
	* Mech control groups +2
	* Carriers of this gene have a chance of forming a mechlink permanently.
	* Allows to toggle mechanoid summoning.
	* Summon mechs from 1 to 6 every 8-16 days.
	* Increases the gestation time of mechs by x20
	* Summon will fail if mechhive is deactivated.

**Selection weight (Genepack chance)**: 0.2% or 0.002
## Sleep research
defName: `WVC_SleepResearch` | geneClass: `WVC_XenotypesAndGenes.Gene_SleepResearch`

> Carriers of this gene have archites that form a special organ that allows the carrier to enter a meditative state and conduct research.


- Takes effect after age: 13

- Archite capsules: +1

- Effects:
	* Research speed +20%
	* Passively generates research points.
	* Pawn should be downed, sleep or deathresting.

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Genemaker
defName: `WVC_Genemaker` | geneClass: `WVC_XenotypesAndGenes.Gene_Genemaker`

> Carriers of this gene have archites that replicate their genetic code, and then form metallic growths on the body, recording a fragment of the code there. After some time, the growth detaches from the body, and the carrier experiences a short-term effect of xenogerm replication.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Archite capsules: +2

- Effects:
	* Every 5-9 days a genepack spawns containing one random gene of the carrier or a xenotype 80% similar to it.
	* After spawning, the carrier receives 4-6 days of genes regrowing.
	* Turns on manually.

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
## Telepathy network
defName: `WVC_MechaAI_PsychicDull` | geneClass: `WVC_XenotypesAndGenes.Gene_PsychicNetwork`

> Carriers of this gene have archites that create a psychic-telepathic network that allows the owners of the gene to communicate and exchange skills, and also provides some psychic protection.


- Metabolic efficiency: +2
- Archite capsules: +1

- Suppressed traits:
	* Psychically dull
	* Psychically deaf
	* Psychically sensitive
	* Psychically hypersensitive

- Effects:
	* Psychic sensitivity x50%
	* Bond chance factor x0%
	* Carrier can enter into social interaction with any psi-sensitive pawn on the map, if target have same gene.
	* Sometimes instead of social interaction, carrier can receive 10% exp from a random target skill.

- Mood:
	* Removes: Psychic soothe: +16

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Horror plating
defName: `WVC_MechaAI_SoftwareManipulation` | geneClass: `WVC_XenotypesAndGenes.Gene_HorrorPlating`

> Carriers of this gene have archites that create bioferrite muscle fibers, which improve physical parameters and form plate-like growths that improve armor.


- Complexity: +1
- Metabolic efficiency: +1
- Archite capsules: +1

- Effects:
	* Flammability x150%
	* Armor - Sharp +22.0%
	* Armor - Blunt +12.0%
	* Moving +20%
	* Manipulation +20%
	* Upon death, it spawns metalhorror and some bioferrite.

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
## Void mechlink
defName: `WVC_VoidMechlink` | geneClass: `WVC_XenotypesAndGenes.Gene_Voidlink`

> Carriers of this gene have corrupted archites that connect them to the void. They are able to skip mechanoids from different parts of the universe and take control of them.


- Takes effect after age: 3

- Complexity: -6
- Archite capsules: +4

- Effects:
	* Mech gestation speed x33%
	* Void mechs limit +12.0
	* Void damage chance +22%
	* Carriers of this gene have a chance of forming a mechlink permanently.
	* Allows to skip any mechanoids.
	* Bandwidth has a relative limit and increases with the number of mechanoids.
	* Each occupied bandwidth reduces social stats and the chance of a nervous breakdown
	* Resource gain is increased relative to skipped mechs.
	* Instead of mech, a nociosphere can be skipped. Each controlled mech increases this chance by 1%. Nociosphere will be immediately activated.
	* Any nociosphere presence prevent skipping.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Increased void limit
defName: `WVC_IncreasedVoidLimit` | geneClass: `WVC_XenotypesAndGenes.Gene_VoidlinkDependant`

> Carriers of this gene have archites that make the connection with the void more reliable, but less stable. Which leads to the fact that the chance of summoning a nociosphere becomes less, but the mechanoids are more likely to receive damage when summoned.


- Requires: [Void mechlink](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#void-mechlink) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#void-mechlink))
- Takes effect after age: 3

- Complexity: -2
- Archite capsules: +1

- Effects:
	* Void mechs limit +10.0
	* Void damage chance +25%

**Selection weight (Genepack chance)**: 0% or 0
## Decreased void limit
defName: `WVC_DecreasedVoidLimit` | geneClass: `WVC_XenotypesAndGenes.Gene_VoidlinkDependant`

> Carriers of this gene have archites that make the connection with the void more stable, but less reliable. Because of this, the number of mechanoids that can be safely summoned is smaller, as is the chance of them being damaged when summoned.


- Requires: [Void mechlink](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#void-mechlink) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#void-mechlink))
- Takes effect after age: 3

- Complexity: -2
- Archite capsules: +1

- Effects:
	* Void mechs limit -6.0
	* Void damage chance -20%

**Selection weight (Genepack chance)**: 0% or 0
## Void enery gain
defName: `WVC_VoidResourceGain` | geneClass: `WVC_XenotypesAndGenes.Gene_VoidlinkOffset`

> Carriers of this gene are better at accumulating the void energy needed to summon mechanoids.


- Requires: [Void mechlink](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#void-mechlink) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#void-mechlink))
- Takes effect after age: 3

- Metabolic efficiency: -5
- Archite capsules: +1

- Effects:
	* Generates an additional 4 energy per day.

**Selection weight (Genepack chance)**: 0% or 0
## Accurate summon
defName: `WVC_MaxVoidEnergy_AccurateSummon` | geneClass: `WVC_XenotypesAndGenes.Gene_VoidlinkDependant`

> Carriers of this gene have archites that help them more accurately distinguish mechanoids from nociospheres, but because of this, carriers have a more limited choice for summoning.


- Requires: [Void mechlink](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#void-mechlink) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#void-mechlink))
- Takes effect after age: 3

- Complexity: -3
- Archite capsules: +1

- Effects:
	* Max voidlink resource x20%
	* Void mechs limit +16.0

**Selection weight (Genepack chance)**: 0% or 0
## Void charger
defName: `WVC_Voidlink_MechCharging` | geneClass: `WVC_XenotypesAndGenes.Gene_Voidlink_MechCharging`

> Carriers of this gene can charge their controlled mechanoids by spending voidsence.

Tip: Use the genes settings gizmo to control the gene.


- Requires: [Void mechlink](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#void-mechlink) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#void-mechlink))
- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Charges each controlled mechanoid by 20% per day, spending the same amount of voidsence resource.

**Selection weight (Genepack chance)**: 0% or 0
## Overall adaptation
defName: `WVC_MecaBodyParts_Lung` | geneClass: `WVC_XenotypesAndGenes.Gene_OverOverridable`

> Carriers of this gene have complete immunity to environmental threats; they are not afraid of toxins or dangerous temperatures.


- Complexity: +2
- Archite capsules: +2

- Effects:
	* Toxic resistance +100%
	* Toxic environment resistance +100%
	* Max comfortable temperature +999.0C
	* Min comfortable temperature -999.0C
	* Vacuum resistance +100%
	* Tox gas immunity
	* This gene always overrides genes with which it is mutually exclusive.

- Immune to:
	* Lung rot
	* Rot stink exposure

- Mood:
	* Removes: Toxic fallout: -5
	* Removes: Acidic smog: -5

**Selection weight (Genepack chance)**: 0.15% or 0.0015

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Self-repair wound healing
defName: `WVC_WoundHealing_SelfRepair` | geneClass: `WVC_XenotypesAndGenes.Gene_SelfRepair`

> Carriers of this gene have archites that replace their body's natural regenerative system. They heal wounds and restore lost limbs and organs. However, for them to work, the carrier must focus part of their attention on their work, directing their actions.


- Complexity: +1
- Archite capsules: +1

- Effects:
	* Injury healing factor x0%
	* Global work speed x80%
	* Healing: 50 hp/day
	* If the pawn is downed, sleep or drafted the effect does not work.
	* Mechanitors and controlled mechs can repair the carrier if it is downed.
	* This gene always overrides genes with which it is mutually exclusive.

- Immune to:
	* Fibrous mechanites
	* Sensory mechanites

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Unnatural wound healing
defName: `WVC_WoundHealing_Unnatural` | geneClass: `WVC_XenotypesAndGenes.Gene_MachineWoundHealing`

> Carriers of this gene have archites that regenerate wounds and lost organs, but their natural regeneration leaves much to be desired.


- Complexity: +1
- Archite capsules: +1

- Effects:
	* Injury healing factor x50%
	* Healing: 25 hp/day
	* This gene always overrides genes with which it is mutually exclusive.

- Immune to:
	* Fibrous mechanites
	* Sensory mechanites

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
## Machine wound healing
defName: `WVC_MecaBodyParts_Kidney` | geneClass: `WVC_XenotypesAndGenes.Gene_MachineWoundHealing`

> Carriers of this gene have archites that regenerate wounds and lost organs, but they do not have natural regeneration.


- Complexity: +1
- Archite capsules: +2

- Effects:
	* Injury healing factor x0%
	* Healing: 100 hp/day
	* This gene always overrides genes with which it is mutually exclusive.

- Immune to:
	* Fibrous mechanites
	* Sensory mechanites

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
## Machine senescent
defName: `WVC_MecaBodyParts_Liver` | geneClass: `WVC_XenotypesAndGenes.Gene_MachineSenescent`

> Carriers of this gene have archites that provide them with very adaptive immunity and protect against chronic diseases.


- Complexity: +4
- Archite capsules: +2

- Effects:
	* Immunity gain speed x800%
	* When carrier infected with metalhorror, it will emerge after a while, preventing it from growing.
	* This gene always overrides genes with which it is mutually exclusive.

- Immune to:
	* Organ decay

- Immune to:
	* Carcinoma
	* Heart attack
	* Bad back
	* Frail
	* Cataract
	* Dementia
	* Alzheimer's
	* Asthma
	* Artery blockage

- Mood:
	* Removes: Sick: -5

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Regeneration sleep
defName: `WVC_MecaUpgrades_EnergySavingMode` | geneClass: `WVC_XenotypesAndGenes.Gene_RegenerationSleep`

> Carriers of this gene have archites that optimize metabolic processes, allowing clusters of neurons to sleep while the rest of the brain stays awake. They can also put the carrier into a regeneration coma or wake up from it at any time.

Tip: Use the genes settings gizmo to control the gene.


- Complexity: +3
- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Allows to put a pawn into or wake them up from a regeneration coma at any time.
	* This gene always overrides genes with which it is mutually exclusive.
	* Disables needs: Sleep, comfort

- Immune to:
	* Sleeping sickness

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Shielded drone
defName: `WVC_Hivemind_DeafDrone` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Drone`

> Carriers of this gene are shielded hivemind drones. They have no influence on the hivemind.

Tip: Hivemind drones with 0% psy- sensitivity cannot influence other hivemind drones.


- Complexity: +1
- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Psychic sensitivity x0%
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Skip holder
defName: `WVC_Holder_SkipGate` | geneClass: `WVC_XenotypesAndGenes.Gene_Holder_SkipGate`

> Carriers of this gene can act as a kind of beacon for skip gates leading to the mechanoid fleet's crypto-chamber.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +6
- Archite capsules: +3

- Effects:
	* Allows to hold pawns. Pawn must have the holded gene.
	* Time for held pawns progresses unevenly. Their illnesses can progress and their wounds can heal, but their intellectual abilities are completely frozen.
	* Holded pawns cannot die while they are in the gene. However, if their illnesses progress too much, they may die upon leaving the holder.
	* Pawns can be released at any time.
	* Mechhive dependant.

**Selection weight (Genepack chance)**: 0% or 0
## Sweet voice
defName: `WVC_MecaBodyParts_Jaw` | geneClass: `WVC_XenotypesAndGenes.Gene_SweetVoice`

> Carriers of this gene have archites that modify their voice so that it sounds perfect to everyone.


- Complexity: +3
- Archite capsules: +1

- Suppressed traits:
	* Annoying voice

- Effects:
	* Social impact x200%
	* Talking +20%
	* When interacting, it has a chance to temporarily improve the target's opinion by 100
	* Target must be psi-sensitive.
	* Opinion lasts 2 days and stacks up to 4 times.

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Binary voice
defName: `WVC_MechaAI_SoftwareNaturalEnemy` | geneClass: `WVC_XenotypesAndGenes.Gene_BinaryVoice`

> Carriers of this gene have a strange voice similar to binary signals, they are able to communicate with each other over a long distance, but communication with "others" and strangers is almost impossible for them.


- Archite capsules: +1

- Effects:
	* Trade price improvement x0%
	* Bond chance factor x0%
	* Talking Max: 0%
	* Carriers can initiate only random social interactions, and only with carriers of the gene and the same xenotype.
	* Ignores distance and has a small chance of attempting to recruit a prisoner with this gene.

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Void voice
defName: `WVC_VoidVoice` | geneClass: `WVC_XenotypesAndGenes.Gene_VoidVoice`

> Carriers of this gene have something mysterious in their voice. Their voice penetrates into the back of the mind of the interlocutor and sows the seed of void in it.


- Complexity: +1
- Archite capsules: +1

- Forced traits:
	* Disturbing

- Effects:
	* When interacting, it has a chance to inhumanize the target.

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Rejuvenator
defName: `WVC_Rejuvenator` | geneClass: `WVC_XenotypesAndGenes.Gene_Rejuvenator`

> Carriers of this gene have archites that stop aging and rejuvenate.

Tip: Use the genes settings gizmo to control the gene.


- Complexity: +3
- Archite capsules: +2

- Effects:
	* Passively rejuvenates to a specified age.

- Aging factors curve:
	* 13 years: x100%
	* 18 years: x0%

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)

# Overrider
## Overrided psychic
defName: `WVC_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_Overrider`

> Carriers of this gene have a wider range of metabolic possibilities.

Tip: Use the genes settings gizmo to control the gene.


- Archite capsules: +1

- Effects:
	* Decreases or increases psychic sensitivity for each overrided gene.
	* Allows the shapshifter to gain genetic material while charging.

**Selection weight (Genepack chance)**: 0% or 0
## Overrided pain
defName: `WVC_Pain_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_OverriderDependant`

> Carriers of this gene have archites that are able to nullify any pain.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Pain shock threshold +50%
	* This gene is not mutually exclusive with similar genes.
	* Pain x0%

**Selection weight (Genepack chance)**: 0% or 0
## Overrided healing
defName: `WVC_WoundHealing_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_SelfOverrider_Healing`

> Carriers of this gene have archites that significantly increase natural wound healing and regrow lost organs and limbs, but impair metabolism.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: -6
- Archite capsules: +1

- Effects:
	* Injury healing factor x400%
	* Healing: 40 hp/day
	* This gene is not mutually exclusive with similar genes.

**Selection weight (Genepack chance)**: 0% or 0
## Overrided immunity
defName: `WVC_PerfectImmunity_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_OverriderDependant`

> Carriers of this gene have archites that completely protect the carrier from diseases.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: -4
- Archite capsules: +1

- Effects:
	* Immunity gain speed x400%
	* This gene is not mutually exclusive with similar genes.

- Immune to:
	* Flu
	* Malaria
	* Sleeping sickness
	* Plague
	* Infection
	* Lung rot
	* Gut worms
	* Muscle parasites
	* Organ decay
	* Implanter fangs mark

- Immune to:
	* Carcinoma
	* Heart attack
	* Bad back
	* Frail
	* Cataract
	* Dementia
	* Alzheimer's
	* Asthma
	* Artery blockage

**Selection weight (Genepack chance)**: 0% or 0
## Overrided health
defName: `WVC_Health_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_OverriderDependant`

> Carriers of this gene have archites that significantly improve metabolism, completely nullifying immunity and tissue regeneration.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: +4
- Archite capsules: +1

- Effects:
	* Immunity gain speed x0%
	* Injury healing factor x0%
	* This gene is not mutually exclusive with similar genes.

**Selection weight (Genepack chance)**: 0% or 0
## Overrided adaptation
defName: `WVC_OverallAdaptation_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_OverriderDependant`

> Carriers of this gene have archites that completely protect the carrier from the environment.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: -5
- Archite capsules: +1

- Effects:
	* Toxic resistance +100%
	* Toxic environment resistance +100%
	* Max comfortable temperature +999.0C
	* Min comfortable temperature -999.0C
	* Vacuum resistance +100%
	* This gene is not mutually exclusive with similar genes.

- Immune to:
	* Lung rot
	* Rot stink exposure

**Selection weight (Genepack chance)**: 0% or 0
## Overrided stomach
defName: `WVC_Stomach_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_SelfOverrider_Stomach`

> Carriers of this gene have archites that process all the nutrients accumulated by the body at an incredible speed, which makes the carriers' stomachs practically bottomless.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: +4
- Archite capsules: +1

- Effects:
	* Max nutrition +12
	* If the pawn is not downed, deathrest or sleeping, then the hunger bar is spent on an additional 10% (from 10.00) per day. This happens regardless of the hunger multiplier.
	* Any ingestibles cause food poisoning.
	* This gene is not mutually exclusive with similar genes.

- Immune to:
	* Gut worms

**Selection weight (Genepack chance)**: 0% or 0
## Overrided tough
defName: `WVC_Tough_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_OverriderDependant`

> Carriers of this gene have archites that make them more resilient.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: -6
- Archite capsules: +1

- Effects:
	* Incoming damage multiplier x50%
	* Armor - Blunt +33.0%
	* Armor - Sharp +33.0%
	* Armor - Heat +33.0%
	* This gene is not mutually exclusive with similar genes.

**Selection weight (Genepack chance)**: 0% or 0
## Overrided wimp
defName: `WVC_Wimp_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_OverriderDependant`

> Carriers of this gene have archites which make them fragile.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: +4
- Archite capsules: +1

- Effects:
	* Armor - Blunt x50%
	* Armor - Sharp x50%
	* Armor - Heat x50%
	* Incoming damage multiplier +50%
	* This gene is not mutually exclusive with similar genes.

**Selection weight (Genepack chance)**: 0% or 0
## Overrided learning
defName: `WVC_Learning_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_SelfOverrider_Learning`

> Carriers of this gene have archites that comprehensively develop the carrier on a permanent basis.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: -6
- Archite capsules: +1

- Forced traits:
	* Perfect memory

- Effects:
	* Guaranteed to teach 1 level in each skill every 20 days.
	* This gene is not mutually exclusive with similar genes.

**Selection weight (Genepack chance)**: 0% or 0
## Overrided no-learning
defName: `WVC_NoLearning_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_SelfOverrider_NoLearning`

> Carriers of this gene have archites that prevent standard skill learning but increase metabolism and help the carrier to have passive fun.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: +4
- Archite capsules: +1

- Effects:
	* Global learning factor x0%
	* Recreation: 66 %/day
	* This gene is not mutually exclusive with similar genes.

**Selection weight (Genepack chance)**: 0% or 0
## Overrided ageless
defName: `WVC_Ageless_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_SelfOverrider_Ageless`

> Carriers of this gene have archites that stop aging and rejuvenate.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: -3
- Archite capsules: +1

- Effects:
	* If the pawn's age is above 18, it will begin to rejuvenate by 1 year every day.
	* This gene is not mutually exclusive with similar genes.

- Aging factors curve:
	* 13 years: x100%
	* 18 years: x0%

**Selection weight (Genepack chance)**: 0% or 0
## Overrided aging
defName: `WVC_Aging_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_OverriderDependant`

> Carriers of this gene have archites that improve metabolism but lead to rapid aging.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: +3
- Archite capsules: +1

- Effects:
	* Lifespan factor x20%
	* Cancer rate factor x800%
	* Lovin is triggered 12 times less often.
	* This gene is not mutually exclusive with similar genes.

- Aging factors curve:
	* 0 years: x800%

**Selection weight (Genepack chance)**: 0% or 0
## Overrided solar
defName: `WVC_Solar_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_SelfOverrider_Solar`

> Carriers of this gene have archites that can absorb sunlight to generate nutrients needed by the body.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* While in sunlight, slowly replenishes hunger bar.
	* Triggers subgenes of charger genes, as when using chargers.
	* This gene is not mutually exclusive with similar genes.

**Selection weight (Genepack chance)**: 0% or 0
## Overrided scars
defName: `WVC_Scars_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_OverriderDependant`

> Carriers of this gene have archites that enhance the scarifier potential.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: -3
- Archite capsules: +1

- Effects:
	* Scarifier scars +6.0
	* This gene is not mutually exclusive with similar genes.

**Selection weight (Genepack chance)**: 0% or 0
## Overrided implanter
defName: `WVC_Implanter_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_SelfOverrider_Implanter`

> Carriers of this gene have archites that allow them to reassemble a target into their own exact genetic copy.

Tip: Use the genes settings gizmo to control the gene.


- Metabolic efficiency: -5
- Archite capsules: +3

- Effects:
	* Allows to replace the target with a duplicate of the caster.
	* Target can be any human.
	* It is considered an execution.
	* Cooldown: 15 days
	* This gene is not mutually exclusive with similar genes.

- Gives ability:
	* Overrided implanter

**Selection weight (Genepack chance)**: 0% or 0
## Overrided hivemind
defName: `WVC_Hivemind_Overrider` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Overrider`

> Carriers of this gene can connect and disconnect themselves from the hivemind.

Tip: Use the genes settings gizmo to control the gene.


- Archite capsules: +1

- Effects:
	* Allows itself to be overridden at any time, which causes hivemind synchronization.
	* Self-override allows disconnecting and connecting to the hivemind.
	* Disconnecting from the hivemind is impossible if any active hivemind genes are present.
	* Cooldown: 12 days
	* Pawns with this gene are considered part of the Hivemind.

**Selection weight (Genepack chance)**: 0% or 0

# Xenogenes editors
## Genetic database
defName: `WVC_Chimera_GeneDatabase` | geneClass: `WVC_XenotypesAndGenes.Gene_XenogenesEditor_General`

> Carriers of this gene can implant any genes they wish.


- Takes effect after age: 3

- Complexity: +6
- Metabolic efficiency: -5
- Archite capsules: +7

- Effects:
	* Allows implant all genes without restrictions.

**Selection weight (Genepack chance)**: 0% or 0
## Fleshhive database
defName: `WVC_XenogenesEditor_FleshHive` | geneClass: `WVC_XenotypesAndGenes.Gene_XenogenesEditor_General`

> Carriers of this gene can freely change genes within a limited pattern.


- Takes effect after age: 3

- Complexity: +3
- Archite capsules: +1

- Effects:
	* Allows implantation of hivemind and fleshmass xenogenes.

**Selection weight (Genepack chance)**: 0% or 0
## Xenogenes mainframe
defName: `WVC_XenogenesEditor_Mainframe` | geneClass: `WVC_XenotypesAndGenes.Gene_XenogenesEditor_Mainframe`

> Carriers of this gene can freely change their genetic code and the genetic code of those who are connected to the cerebrex core.


- Takes effect after age: 3

- Complexity: +2
- Archite capsules: +2

- Effects:
	* Allows to edit xenogenes of pawns that have mechlink.
	* Complexity depends on free bandwidth, archites depend on the number of xenotypes researched, and metabolism has a limit from -5 to +5.

**Selection weight (Genepack chance)**: 0% or 0

# Health
## Non-senescent
defName: `WVC_NaturalDisease_DiseaseFree` | geneClass: `Verse.Gene`

> Carriers of this gene do not go through senescence in the normal way. They never get chronic age-related diseases like cancer, bad back, cataracts, or dementia.


- Complexity: +3
- Metabolic efficiency: -6

- Immune to:
	* Carcinoma
	* Heart attack
	* Bad back
	* Frail
	* Cataract
	* Dementia
	* Alzheimer's
	* Asthma
	* Artery blockage

**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Perfect immunity
defName: `WVC_NaturalImmunity_PerfectImmunity` | geneClass: `Verse.Gene`

> Carriers of this gene have almost perfect immunity.


- Complexity: +3
- Metabolic efficiency: -6

- Immune to:
	* Flu
	* Malaria
	* Sleeping sickness
	* Plague
	* Infection
	* Lung rot
	* Gut worms
	* Muscle parasites
	* Organ decay
	* Implanter fangs mark

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## No immunity
defName: `WVC_Immunity_Non` | geneClass: `Verse.Gene`

> Carriers of this gene have no immunity at all.


- Complexity: +1
- Metabolic efficiency: +6

- Effects:
	* Immunity gain speed x1%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
## Very weak immunity
defName: `WVC_Immunity_VeryWeak` | geneClass: `Verse.Gene`

> Carriers of this gene gain immunity to diseases dangerously slowly than normal. They are almost guaranteed to die from infections that others would survive.


- Complexity: +1
- Metabolic efficiency: +4

- Effects:
	* Immunity gain speed x70%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## No wound healing
defName: `WVC_WoundHealing_NoHealing` | geneClass: `Verse.Gene`

> Carriers of this gene can die from any injury, as their wounds do not heal.


- Complexity: +1
- Metabolic efficiency: +6

- Effects:
	* Injury healing factor x1%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Superslow wound healing
defName: `WVC_WoundHealing_SuperSlowHealing` | geneClass: `Verse.Gene`

> Carriers of this gene heal from wounds five times slower as normal.


- Complexity: +1
- Metabolic efficiency: +5

- Effects:
	* Injury healing factor x20%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
## Extremefast wound healing
defName: `WVC_WoundHealing_ExtremeFast` | geneClass: `Verse.Gene`

> Carriers of this gene heal from wounds six times as fast as normal.


- Complexity: +1
- Metabolic efficiency: -4

- Effects:
	* Injury healing factor x600%

**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Unrealfast wound healing
defName: `WVC_WoundHealing_UnrealFast` | geneClass: `WVC_XenotypesAndGenes.Gene_UnrealFastHealing`

> Carriers of this gene heal from wounds eight times as fast as normal.


- Complexity: +1
- Metabolic efficiency: -5

- Effects:
	* Injury healing factor x800%
	* Regenerates limbs, organs and wounds.

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Archite-clotting
defName: `WVC_MecaBodyParts_Heart` | geneClass: `WVC_XenotypesAndGenes.Gene_ClottingWithHediff`

> Carriers of this gene have archites that stabilize blood pressure, which helps to avoid bleeding.


- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Prevent bleeding.
	* Treat wounds from time to time.

- Immune to:
	* Infection

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Downed clotting
defName: `WVC_Dustogenic_Clotting` | geneClass: `WVC_XenotypesAndGenes.Gene_DownedClotting`

> Carriers of this gene have special blood cells that, when at rest or unconscious, treat wounds and stop bleeding.


- Complexity: +2

- Effects:
	* If a pawn is downed/sleep, its wounds will be automatically treated.
	* Quality varies from 20% to 100%.

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Blindness
defName: `WVC_NaturalBlindness` | geneClass: `Verse.Gene`

> Carriers of this gene are completely and irreversibly blind.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Psychic sensitivity +20%
	* Sight Max: 0%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Bleed stopper
defName: `WVC_BleedStopper` | geneClass: `WVC_XenotypesAndGenes.Gene_BleedStopper`

> Carriers of this gene recover very quickly from bleeding wounds. Wounds from cuts age almost instantly, causing them to stop bleeding.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* All bleeding wounds stop bleeding quite quickly, as if they had existed for 15 days.

**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Archite mute
defName: `WVC_MechaAI_SoftwareDisableTalking` | geneClass: `Verse.Gene`

> Carriers of this gene cannot talk, but have increased metabolic efficiency.


- Metabolic efficiency: +8
- Archite capsules: +1

- Effects:
	* Talking Max: 0%

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Speech inability
defName: `WVC_AgeDebuff_Social` | geneClass: `Verse.Gene`

> Carriers of this gene are completely and irreversibly mute.


- Complexity: +2
- Metabolic efficiency: +3

- Effects:
	* Talking Max: 0%

**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Natural ageless
defName: `WVC_NaturalAgeless` | geneClass: `WVC_XenotypesAndGenes.Gene_Ageless`

> Carriers of this gene completely stop aging after reaching the age of 18.


- Complexity: +3
- Metabolic efficiency: -3

- Effects:
	* If the gene is heritable, then the age of the pawn cannot be more than 18.

- Aging factors curve:
	* 13 years: x100%
	* 18 years: x0%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Very slow aging
defName: `WVC_ForeverYoung` | geneClass: `WVC_XenotypesAndGenes.Gene_ElfAging`

> Carriers of this gene mature very slowly, which is why they remain young for a very long time.


- Complexity: +2
- Metabolic efficiency: +4

- Aging factors curve:
	* 0 years: x20%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
## Slow aging
defName: `WVC_NaturalSlowAging` | geneClass: `Verse.Gene`

> Carriers of this gene age more slowly.


- Complexity: +1
- Metabolic efficiency: -1

- Aging factors curve:
	* 0 years: x50%

**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Stasis aging
defName: `WVC_StasisAging` | geneClass: `WVC_XenotypesAndGenes.Gene_ElfAging`

> Carriers of this gene age incredibly slowly.


- Complexity: -1
- Archite capsules: +1

- Aging factors curve:
	* 0 years: x20%

**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Feathered ageless
defName: `WVC_Dustogenic_Ageless` | geneClass: `WVC_XenotypesAndGenes.Gene_FeatheredAgeless`

> Carriers of this gene remain eternally young and form a special psychic connection with each other that allows them to evolve to a limited extent.

Tip: Use the genes settings gizmo to control the gene.


- Complexity: +3
- Metabolic efficiency: -3

- Effects:
	* Decreases bio-age by 1 year every 5 days, until 18.
	* Allows to implant health related genes from a small list.
	* Implantation requires meeting the combined bio-chronological age requirements.
	* All colonists with this gene are used for the calculation, regardless of psy-sensitivity.
	* Implantation of archite genes is only possible if the pawn has archite genes.

- Aging factors curve:
	* 13 years: x100%
	* 18 years: x0%

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Fast aging
defName: `WVC_NaturalFastAging` | geneClass: `Verse.Gene`

> Carriers of this gene age faster.


- Complexity: +1
- Metabolic efficiency: +2

- Aging factors curve:
	* 0 years: x200%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Fast growing
defName: `WVC_NaturalFastGrowing` | geneClass: `Verse.Gene`

> Carriers of this gene reach adulthood incredibly quickly.


- Complexity: +1
- Metabolic efficiency: +2

- Aging factors curve:
	* 0 years: x400%
	* 13 years: x400%
	* 13 years: x100%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Genetic stability
defName: `WVC_GeneticStability` | geneClass: `WVC_XenotypesAndGenes.Gene_GeneticStability`

> Carriers of this gene have a remarkably stable genetic code.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Occasionally removes the xenogerm replication effects from the carrier.

**Selection weight (Genepack chance)**: 0.012% or 0.00012

# Psychics
## Psychically deaf
defName: `WVC_PsychicAbility_Deaf` | geneClass: `Verse.Gene`

> Carriers of this gene are deaf to all psychic energy and influence outside their own minds. They cannot be affected by psychic influence, nor can they ever wield psychic power.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Psychic sensitivity x0%

**Selection weight (Genepack chance)**: 0.25% or 0.0025

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Psychically almost deaf
defName: `WVC_PsychicAbility_AlmostDeaf` | geneClass: `Verse.Gene`

> Carriers of this gene are almost deaf to all psychic energy and influence outside their own minds.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Psychic sensitivity x10%

**Selection weight (Genepack chance)**: 0.25% or 0.0025

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Psychically dull
defName: `WVC_PsychicAbility_Dull` | geneClass: `Verse.Gene`

> Carriers of this gene are less psychically-sensitive than others.


- Complexity: +1
- Metabolic efficiency: +1

- Effects:
	* Psychic sensitivity x50%

**Selection weight (Genepack chance)**: 0.25% or 0.0025

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
## Psychically human
defName: `WVC_PsychicAbility_Baseliner` | geneClass: `Verse.Gene`

> Carriers of this gene are baseline psychically-sensitive.



**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Archite psy-sensitive
defName: `WVC_PsychicAbility_Archite` | geneClass: `Verse.Gene`

> Carriers of this gene are significantly more psychically-sensitive than most.


- Complexity: +3
- Archite capsules: +1

- Suppressed traits:
	* Psychically dull
	* Psychically deaf

- Effects:
	* Psychic sensitivity +120%
	* Meditation psyfocus gain +60% / day
	* Neural heat recovery rate +0.60

- Mood:
	* Removes: Psychic soothe: +16

**Selection weight (Genepack chance)**: 0.25% or 0.0025

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Psychic dark sensitivity
defName: `WVC_NoUVSensitivity_Psychic` | geneClass: `Verse.Gene`

> Carriers of this gene have increased psi sensitivity when they are out of sunlight.


- Complexity: +2
- Metabolic efficiency: -1

- Effects:
	* Psychic sensitivity +50% (no sunlight)

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Psychic UV sensitivity
defName: `WVC_UVSensitivity_Psychic` | geneClass: `Verse.Gene`

> Carriers of this gene have increased psi sensitivity when they are in sunlight.


- Complexity: +2
- Metabolic efficiency: -1

- Effects:
	* Psychic sensitivity +50% (in sunlight)

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Psychic harem
defName: `WVC_PsychicHarem` | geneClass: `WVC_XenotypesAndGenes.Gene_PsychicHarem`

> Carriers of this gene are united by a psychic bond that forces them to sympathize with each other, and in which they involuntarily share their most intimate thoughts.


- Complexity: +2
- Metabolic efficiency: -1

- Effects:
	* Each pawn with this gene get a +999 to opinion about carriers of this gene.
	* Each carrier get a bonus to mood depending on the harem's mood + 5.
	* The death of any member of the harem will have a temporary negative effect on the pawns that were in the harem.

- Gives ability:
	* Psychic bond

**Selection weight (Genepack chance)**: 0.1% or 0.001
## Levitation
defName: `WVC_Wings_Levitation` | geneClass: `WVC_XenotypesAndGenes.Gene_Levitation`

> Carriers of this gene have a strong psychophysical connection with the psychic field. They can psychically influence their weight, which allows them to levitate.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Mass x0%
	* Move speed +0.40
	* Allows to toggle terrain ignore.
	* Does not work on psychic deaf pawns.

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## UV psychically dull
defName: `WVC_DebuffUV_StrongPsychicSensitivity` | geneClass: `Verse.Gene`

> Carriers of this gene partially lose psi-sensitivity when exposed to the sun.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Psychic sensitivity x50% (in sunlight)

**Selection weight (Genepack chance)**: 0.3% or 0.003
## UV psychically deaf
defName: `WVC_DebuffUV_ExtremePsychicSensitivity` | geneClass: `Verse.Gene`

> Carriers of this gene lose psi-sensitivity when exposed to the sun.


- Complexity: +2
- Metabolic efficiency: +3

- Effects:
	* Psychic sensitivity x0% (in sunlight)

**Selection weight (Genepack chance)**: 0.3% or 0.003
## UV psy-dependency deaf
defName: `WVC_DebuffNoUV_ExtremePsychicSensitivity` | geneClass: `Verse.Gene`

> Carriers of this gene lose psi-sensitivity when not under the sun.


- Complexity: +2
- Metabolic efficiency: +3

- Effects:
	* Psychic sensitivity x0% (no sunlight)

**Selection weight (Genepack chance)**: 0.3% or 0.003
## UV psy-dependency dull
defName: `WVC_DebuffNoUV_StrongPsychicSensitivity` | geneClass: `Verse.Gene`

> Carriers of this gene partially lose psi-sensitivity when not under the sun.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Psychic sensitivity x50% (no sunlight)

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Telepath
defName: `WVC_NaturalTelepathy` | geneClass: `WVC_XenotypesAndGenes.Gene_Telepathy`

> Carriers of this gene can communicate with others over a distance through psychic telepathy.


- Takes effect after age: 3

- Complexity: +3
- Metabolic efficiency: -2

- Effects:
	* Carrier can enter into social interaction with any psi-sensitive pawn on the map, at any distance.

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
## Telepath
defName: `WVC_ArchiteTelepathy` | geneClass: `WVC_XenotypesAndGenes.Gene_Telepathy`

> Carriers of this gene can communicate with others over a distance through psychic telepathy.


- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Carrier can enter into social interaction with any psi-sensitive pawn on the map, at any distance.

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Low mecha-sensitive
defName: `WVC_MechSensetivity_Low` | geneClass: `Verse.Gene`

> Carriers of this gene control mechanoids are much worse.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Mech work speed offset -25%

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Enchanced mecha-sensitive
defName: `WVC_MechSensetivity_Enchanced` | geneClass: `Verse.Gene`

> Carriers of this gene control mechanoids better.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Mech work speed offset +25%

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Extreme mecha-sensitive
defName: `WVC_MechSensetivity_Extreme` | geneClass: `Verse.Gene`

> Carriers of this gene control mechanoids much better.


- Complexity: +2
- Metabolic efficiency: -3

- Effects:
	* Mech work speed offset +50%

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Enchanced bandwidth
defName: `WVC_MechBandwidth_Enchanced` | geneClass: `Verse.Gene`

> Carriers of this gene control mechanoids better.


- Complexity: +2
- Metabolic efficiency: -2

- Effects:
	* Mech bandwidth +4.0
	* Mech control groups +1

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Extreme bandwidth
defName: `WVC_MechBandwidth_Extreme` | geneClass: `Verse.Gene`

> Carriers of this gene control mechanoids much better.


- Complexity: +3
- Metabolic efficiency: -3

- Effects:
	* Mech bandwidth +8.0
	* Mech control groups +2

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Enchanced golem-sensitive
defName: `WVC_GolemSensetivity_Enchanced` | geneClass: `Verse.Gene`

> Carriers of this gene control golems better.


- Complexity: +1
- Metabolic efficiency: -1

- Effects:
	* Golembond +8.0

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Extreme golem-sensitive
defName: `WVC_GolemSensetivity_Extreme` | geneClass: `Verse.Gene`

> Carriers of this gene control golems much better.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Golembond +16.0

**Selection weight (Genepack chance)**: 0.3% or 0.003

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)

# Movement
## Extreme slow runner
defName: `WVC_AgeDebuff_MoveSpeed` | geneClass: `Verse.Gene`

> Carriers of this gene move more very slowly than normal.


- Complexity: +1
- Metabolic efficiency: +5

- Effects:
	* Move speed -0.80

**Selection weight (Genepack chance)**: 0.25% or 0.0025

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)

# Mood
## Emotionless
defName: `WVC_Emotionless` | geneClass: `Verse.Gene`

> Carriers of this gene do not experience emotions.


- Complexity: +5
- Metabolic efficiency: -4

- Forced traits:
	* Abrasive

- Suppressed traits:
	* Tortured artist
	* Gourmand
	* Pyromaniac
	* Greedy
	* Jealous
	* Iron-willed
	* Steadfast
	* Nervous
	* Volatile
	* Neurotic
	* Very neurotic

- Effects:
	* Mental break threshold x50%
	* Bond chance factor x0%
	* Social impact x10%

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Unshakable
defName: `WVC_EmotionlessUnshakable` | geneClass: `Verse.Gene`

> Carriers of this gene very rare experience nervous breakdowns.


- Complexity: +2
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Mental break threshold x50%

**Selection weight (Genepack chance)**: 0.105% or 0.00105

**In use by**:
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
## Human mood
defName: `WVC_EmotionReset` | geneClass: `Verse.Gene`

> Carriers of this gene have the baseliner mood.



**Selection weight (Genepack chance)**: 0.25% or 0.0025

# Temperature
## Cold super-weakness
defName: `WVC_MinTemp_LargeIncrease` | geneClass: `Verse.Gene`

> Carriers of this gene are significantly less comfortable in cold temperatures.


- Complexity: +1
- Metabolic efficiency: +4

- Effects:
	* Min comfortable temperature +20.0C

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Cold archite-tolerant
defName: `WVC_MinTemp_ArchiteDecrease` | geneClass: `Verse.Gene`

> Carriers of this gene are much more comfortable in very cold temperatures.


- Complexity: +1
- Archite capsules: +1

- Effects:
	* Min comfortable temperature -999.0C

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
## Temperature super-tolerant
defName: `WVC_MinMaxTemp_Natural` | geneClass: `Verse.Gene`

> Carriers of this gene feel comfortable in any temperature.


- Complexity: +1
- Metabolic efficiency: -6

- Effects:
	* Max comfortable temperature +222.0C
	* Min comfortable temperature -222.0C

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Temperature archite-tolerant
defName: `WVC_MinMaxTemp_Archite` | geneClass: `Verse.Gene`

> Carriers of this gene feel comfortable in any temperature.


- Complexity: +1
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Max comfortable temperature +999.0C
	* Min comfortable temperature -999.0C

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
## Heat archite-tolerant
defName: `WVC_MaxTemp_ArchiteIncrease` | geneClass: `Verse.Gene`

> Carriers of this gene are more comfortable in very hot temperatures.


- Complexity: +1
- Archite capsules: +1

- Effects:
	* Max comfortable temperature +999.0C

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)

# Resistance and sensitivity
## Archite-tox immunity
defName: `WVC_ToxResist_Archite` | geneClass: `Verse.Gene`

> Carriers of this gene are totally immune to toxic buildup from all sources including polluted terrain, toxic fallout, tox gas, and direct attacks with venom or injected poison. They are also not bothered by acidic smog.

The carrier's biochemical pathways are modified to route around interference from nearly all known toxins. Along with enhancements to the kidneys and liver, this keeps carriers comfortable in even the most toxic of environments.


- Complexity: +2
- Archite capsules: +1

- Effects:
	* Toxic resistance +100%
	* Toxic environment resistance +100%
	* Tox gas immunity

- Mood:
	* Removes: Toxic fallout: -5
	* Removes: Acidic smog: -5

**Selection weight (Genepack chance)**: 0.15% or 0.0015

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Super-tox immunity
defName: `WVC_ToxResist_Total` | geneClass: `Verse.Gene`

> Carriers of this gene are totally immune to toxic buildup from all sources including polluted terrain, toxic fallout, tox gas, and direct attacks with venom or injected poison. They are also not bothered by acidic smog.

The carrier's biochemical pathways are modified to route around interference from nearly all known toxins. Along with enhancements to the kidneys and liver, this keeps carriers comfortable in even the most toxic of environments.


- Complexity: +2
- Metabolic efficiency: -5

- Effects:
	* Toxic resistance +100%
	* Toxic environment resistance +100%
	* Tox gas immunity

- Mood:
	* Removes: Toxic fallout: -5
	* Removes: Acidic smog: -5

**Selection weight (Genepack chance)**: 0.15% or 0.0015

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Human UV sensitivity
defName: `WVC_UVSensitivity_Baseliner` | geneClass: `Verse.Gene`

> Carriers of this gene have baseliner UV sensitivity.



**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Unpleasant UV sensitivity
defName: `WVC_DebuffUV_StrongInjuryHealing` | geneClass: `Verse.Gene`

> Carriers of this gene have special biological compounds in their skin that react to UV radiation. When exposed to sunlight, their reactions are impaired and they find it difficult to move.


- Complexity: +1
- Metabolic efficiency: +5

- Effects:
	* Move speed x80% (in sunlight)
	* Melee cooldown +150% (in sunlight)

**Selection weight (Genepack chance)**: 0.17% or 0.0017
## Noctol light sensitivity
defName: `WVC_DebuffUV_ExtremeInjuryHealing` | geneClass: `Verse.Gene`

> Carriers of this gene have special biological compounds in their skin that react to any light. Even the slightest exposure to light causes great discomfort to the carrier, slowing it and weakening its attacks.


- Complexity: +1
- Metabolic efficiency: +6

- Effects:
	* Move speed x50% (in light)
	* Melee cooldown +200% (in light)

**Selection weight (Genepack chance)**: 0.17% or 0.0017

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
## Deadly UV sensitivity
defName: `WVC_UVSensitivity_Deadly` | geneClass: `WVC_XenotypesAndGenes.Gene_DeadlyUVSensitivity`

> Carriers of this gene have biological compounds in their skin that react very dangerously to UV radiation. They get burned when exposed to sunlight, and prolonged exposure can be fatal.


- Complexity: +2
- Metabolic efficiency: +6

- Effects:
	* Move speed x60% (in sunlight)
	* If a pawn is not fully covered by clothing, then it regularly receives burns and a stacking mood debuff. Burns deal damage to armor.
	* Debuff lasts a little less than half a day, and the stack's effectiveness is halved for each.

- Mood:
	* Removes: Want {TITLE_label}-specific apparel: -4

**Selection weight (Genepack chance)**: 0.17% or 0.0017

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)

# Random
## Unstable psychic sensitivity
defName: `WVC_RandomPsychicAbility` | geneClass: `WVC_XenotypesAndGenes.Gene_SeverityHediff`

> Carriers of this gene have an unstable neural mutation, which can either improve or worsen over generations.


- Complexity: +1

- Effects:
	* Psychic sensitivity x0%
	* Psychic sensitivity x50%
	* Psychic sensitivity x100%
	* Psychic sensitivity x150%
	* Psychic sensitivity x200%

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Genetic speciality
defName: `WVC_RandomGeneticSpeciality` | geneClass: `WVC_XenotypesAndGenes.Gene_SeverityHediff`

> Carriers of this gene have a certain predisposition that can change from generation to generation.


- Archite capsules: +1

- Effects:
	* Mech control groups +1
	* Mech bandwidth x2
	* -or-
	* Immunity gain speed +50%
	* Injury healing factor +50%
	* Mental break threshold x80%
	* -or-
	* Armor rating - Blunt +35%
	* Armor rating - Sharp +35%
	* Armor rating - Heat +55%
	* -or-
	* Incoming damage factor x50%
	* Melee dodge chance x150%
	* -or-
	* Hemogen gain factor +100%
	* Psychic sensitivity +100%

**Selection weight (Genepack chance)**: 0.022% or 0.00022

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
## Unstable metabolism
defName: `WVC_RandomMetabolism` | geneClass: `WVC_XenotypesAndGenes.Gene_SeverityHediff`

> Carriers of this gene have an unstable metabolism, which can either improve or worsen over generations.


- Complexity: +1

- Effects:
	* Hunger rate factor x50%
	* Hunger rate factor x75%
	* Hunger rate factor x100%
	* Hunger rate factor x150%
	* Hunger rate factor x200%

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Unstable immunity
defName: `WVC_RandomImmunity` | geneClass: `WVC_XenotypesAndGenes.Gene_SeverityHediff`

> Carriers of this gene have an unstable immunity, which can either improve or worsen over generations.


- Complexity: +1

- Effects:
	* Immunity gain speed x50%
	* Immunity gain speed x75%
	* Immunity gain speed x100%
	* Immunity gain speed x150%
	* Immunity gain speed x200%

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Unstable wound healing
defName: `WVC_RandomWoundHealing` | geneClass: `WVC_XenotypesAndGenes.Gene_SeverityHediff`

> Carriers of this gene have an unstable wound healing, which can either improve or worsen over generations.


- Complexity: +1

- Effects:
	* Injury healing factor x20%
	* Injury healing factor x50%
	* Injury healing factor x100%
	* Injury healing factor x150%
	* Injury healing factor x200%

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Unstable hands
defName: `WVC_RandomHands` | geneClass: `WVC_XenotypesAndGenes.Gene_SeverityHediff`

> Carriers of this gene have an unstable hands mutation, which can either improve or worsen over generations.


- Complexity: +1

- Effects:
	* Work speed global x75%
	* Work speed global x84%
	* Work speed global x100%
	* Work speed global x112%
	* Work speed global x125%

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Unstable learning
defName: `WVC_RandomLearning` | geneClass: `WVC_XenotypesAndGenes.Gene_SeverityHediff`

> Carriers of this gene have an unstable neural mutation, which can either improve or worsen over generations.


- Complexity: +1

- Effects:
	* Global learning factor x50%
	* Global learning factor x75%
	* Global learning factor x100%
	* Global learning factor x125%
	* Global learning factor x150%

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Unstable runner
defName: `WVC_RandomMoveSpeed` | geneClass: `WVC_XenotypesAndGenes.Gene_SeverityHediff`

> Carriers of this gene have an unstable muscule mutation, which can either improve or worsen over generations.


- Complexity: +1

- Effects:
	* Move speed -0.4
	* Move speed -0.2
	* Move speed +0
	* Move speed +0.2
	* Move speed +0.4

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)

# Violence
## Striking power
defName: `WVC_MecaBodyParts_Arm` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that have formed special neural connections that expand the capabilities of the carrier's brain.


- Archite capsules: +1

- Effects:
	* Melee damage factor +50%

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Combat mode
defName: `WVC_MecaUpgrades_CombatMode` | geneClass: `Verse.Gene`

> Carriers of this gene have archites which increase the strength of the carrier's skin in case of danger.


- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Armor - Blunt +35.0% (drafted)
	* Armor - Sharp +25.0% (drafted)
	* Armor - Heat +50.0% (drafted)
	* Move speed -2.50 (drafted)

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Slightly wild
defName: `WVC_FurskinInstincts_LightWildness` | geneClass: `Verse.Gene`

> Carriers of this gene are very close to the animal world.


- Complexity: +2
- Metabolic efficiency: +2

- Effects:
	* Mental break threshold x110%
	* Bond chance factor x110%
	* Social impact x80%

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Medium wild
defName: `WVC_FurskinInstincts_MediumWildness` | geneClass: `Verse.Gene`

> Carriers of this gene are very close to the animal world.


- Complexity: +2
- Metabolic efficiency: +4

- Effects:
	* Mental break threshold x120%
	* Bond chance factor x120%
	* Social impact x60%
	* Non-medium wild romance chance x80%

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Very wild
defName: `WVC_FurskinInstincts_HighWildness` | geneClass: `Verse.Gene`

> Carriers of this gene are very close to the animal world.


- Complexity: +2
- Metabolic efficiency: +6

- Effects:
	* Mental break threshold x130%
	* Bond chance factor x150%
	* Social impact x40%
	* Non-very wild romance chance x60%

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Animal-like wild
defName: `WVC_FurskinInstincts_ExtremeWildness` | geneClass: `Verse.Gene`

> Carriers of this gene are very close to the animal world.


- Complexity: +2
- Metabolic efficiency: +8

- Effects:
	* Mental break threshold x150%
	* Bond chance factor x200%
	* Social impact x20%
	* Non-animal-like wild romance chance x40%

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Natural instincts
defName: `WVC_FurskinInstincts_Base` | geneClass: `Verse.Gene`

> Carriers of this gene have natural animal-like instincts that help them.


- Complexity: +4
- Metabolic efficiency: -2

- Aptitudes:
	* Animals +4

- Effects:
	* Manipulation +10%
	* Eating +20%

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Restlessness
defName: `WVC_FurskinInstincts_Restlessness` | geneClass: `Verse.Gene`

> Carriers of this gene concentrate poorly and are constantly distracted by something.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Move speed +4.00

- Disabled work:
	* Cook, construct, grow, mine, plant cut, smith, tailor, craft
	* Skilled labor

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Keen eye
defName: `WVC_FurskinInstincts_KeenEye` | geneClass: `Verse.Gene`

> Carriers of this gene are very attentive.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Shooting accuracy +0.2
	* Aiming time -10%

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Predator sense
defName: `WVC_FurskinInstincts_PredatorSense` | geneClass: `Verse.Gene`

> Carriers of this gene have an excellent sense of smell.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Trap spring chance x50%
	* Food poison chance x50%

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
## Night hunter
defName: `WVC_FurskinInstincts_NightHunter` | geneClass: `Verse.Gene`

> Carriers of this gene are excellent night hunters. They easily navigate in the dark and always know when the enemy is most vulnerable.


- Complexity: +1
- Metabolic efficiency: -3

- Effects:
	* Melee hit chance +15.0 (no sunlight)
	* Melee dodge chance +5.0 (no sunlight)
	* Hunting stealth +100% (no sunlight)

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
## Bad hunter
defName: `WVC_BadHunter` | geneClass: `Verse.Gene`

> Carriers of this gene are bad hunters.


- Complexity: +1
- Metabolic efficiency: +1

- Effects:
	* Hunting stealth -25%

**Selection weight (Genepack chance)**: 0.15% or 0.0015
## Silent hunter
defName: `WVC_SilentHunter` | geneClass: `Verse.Gene`

> Carriers of this gene are born hunters.


- Complexity: +1
- Metabolic efficiency: -1

- Effects:
	* Hunting stealth +25%

**Selection weight (Genepack chance)**: 0.15% or 0.0015
## Armor skin
defName: `WVC_ClothedArmor` | geneClass: `Verse.Gene`

> Carriers of this gene have very strong skin.


- Complexity: +2
- Metabolic efficiency: -5

- Effects:
	* Armor - Blunt +30.0% (clothed)
	* Armor - Sharp +30.0% (clothed)
	* Armor - Heat +30.0% (clothed)
	* Armor - Blunt +10.0% (unclothed)
	* Armor - Sharp +10.0% (unclothed)
	* Armor - Heat +10.0% (unclothed)

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Nude armor skin
defName: `WVC_UnClothedArmor` | geneClass: `Verse.Gene`

> Carriers of this gene have very strong skin, but friction with clothing makes it soft.


- Complexity: +2
- Metabolic efficiency: -2

- Effects:
	* Armor - Blunt -5.0% (clothed)
	* Armor - Sharp -5.0% (clothed)
	* Armor - Heat -5.0% (clothed)
	* Armor - Blunt +30.0% (unclothed)
	* Armor - Sharp +30.0% (unclothed)
	* Armor - Heat +30.0% (unclothed)

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Light armor skin
defName: `WVC_ArmoredSkin_Stone` | geneClass: `Verse.Gene`

> Carriers of this gene have strong skin.


- Complexity: +2
- Metabolic efficiency: -2

- Effects:
	* Armor - Blunt +7.0%
	* Armor - Sharp +7.0%
	* Armor - Heat +7.0%

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Medium armor skin
defName: `WVC_ArmoredSkin_Steel` | geneClass: `Verse.Gene`

> Carriers of this gene have strong skin.


- Complexity: +2
- Metabolic efficiency: -3

- Effects:
	* Armor - Blunt +17.0%
	* Armor - Sharp +17.0%
	* Armor - Heat +17.0%

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Heavy armor skin
defName: `WVC_ArmoredSkin_Plasteel` | geneClass: `Verse.Gene`

> Carriers of this gene have strong skin.


- Complexity: +2
- Metabolic efficiency: -4

- Effects:
	* Armor - Blunt +27.0%
	* Armor - Sharp +27.0%
	* Armor - Heat +27.0%

**Selection weight (Genepack chance)**: 0.3% or 0.003

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
## Fortress armor skin
defName: `WVC_ArmoredSkin_Fortress` | geneClass: `Verse.Gene`

> Carriers of this gene have strong skin.


- Complexity: +2
- Metabolic efficiency: -5

- Effects:
	* Armor - Blunt +37.0%
	* Armor - Sharp +37.0%
	* Armor - Heat +37.0%

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Submissive
defName: `WVC_SlaveSuppression_Submissive` | geneClass: `Verse.Gene`

> Carriers of this gene are weak and naive.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Slave suppression fall rate -50% per day
	* Will never prison break.

**Selection weight (Genepack chance)**: 0.15% or 0.0015

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
## Unruly
defName: `WVC_SlaveSuppression_Unruly` | geneClass: `Verse.Gene`

> Carriers of this gene are very disobedient and freedom-loving.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Slave suppression fall rate +50% per day
	* Prison break interval factor x20%

**Selection weight (Genepack chance)**: 0.15% or 0.0015

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)

# Sleep
## Never rest
defName: `WVC_Neversleep` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique metabolic process which allows clusters of neurons to sleep while the rest of the brain stays awake. They never need to sleep.


- Complexity: +3
- Archite capsules: +1

- Effects:
	* Disables needs: Sleep, comfort

- Mood:
	* Removes: Undignified bedroom: -6
	* Removes: No personal bedroom: -6

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
## Day sleep
defName: `WVC_DaySleep` | geneClass: `WVC_XenotypesAndGenes.Gene_DaySleep`

> Carriers of this gene are unable to stay awake during the day. As soon as day comes, they instantly get tired.


- Complexity: +3
- Metabolic efficiency: +3


**Selection weight (Genepack chance)**: 0.025% or 0.00025

# Pain
## Very fragile
defName: `WVC_Glass` | geneClass: `Verse.Gene`

> Carriers of this gene take greater injuries than others from the same damage. They have thin, brittle bones and less binding molecules in joints and flesh.


- Complexity: +1
- Metabolic efficiency: +6

- Suppressed traits:
	* Delicate
	* Tough

- Effects:
	* Incoming damage multiplier x200%

**Selection weight (Genepack chance)**: 0.25% or 0.0025

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Fragile
defName: `WVC_Fragile` | geneClass: `Verse.Gene`

> Carriers of this gene take greater injuries than others from the same damage. They have thin, brittle bones and less binding molecules in joints and flesh.


- Complexity: +1
- Metabolic efficiency: +4

- Suppressed traits:
	* Delicate
	* Tough

- Effects:
	* Incoming damage multiplier x150%

**Selection weight (Genepack chance)**: 0.25% or 0.0025

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Delicate
defName: `WVC_Delicate` | geneClass: `Verse.Gene`

> Carriers of this gene take greater injuries than others from the same damage. They have thin, brittle bones and less binding molecules in joints and flesh.


- Complexity: +1
- Metabolic efficiency: +3

- Suppressed traits:
	* Tough

- Effects:
	* Incoming damage multiplier x120%

**Selection weight (Genepack chance)**: 0.25% or 0.0025

**In use by**:
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
## Tough
defName: `WVC_Tough` | geneClass: `Verse.Gene`

> Carriers of this gene take much less injuries than others from the same damage. They have thickened, densified bones, nearly-solid ribcages, and strengthened binding factors in joints and flesh.


- Complexity: +1
- Metabolic efficiency: -3

- Suppressed traits:
	* Delicate

- Effects:
	* Incoming damage multiplier x50%

**Selection weight (Genepack chance)**: 0.25% or 0.0025

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Unbreakable
defName: `WVC_Unbreakable` | geneClass: `Verse.Gene`

> Carriers of this gene take much less injuries than others from the same damage. They have thickened, densified bones, nearly-solid ribcages, and strengthened binding factors in joints and flesh.


- Complexity: +1
- Metabolic efficiency: -4

- Suppressed traits:
	* Delicate
	* Wimp

- Effects:
	* Incoming damage multiplier x30%

**Selection weight (Genepack chance)**: 0.25% or 0.0025

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Invulnerable
defName: `WVC_GrayGooSkin` | geneClass: `Verse.Gene`

> Carriers of this archite gene take much less injuries than others from the same damage. They have thickened, densified bones, nearly-solid ribcages, and strengthened binding factors in joints and flesh.


- Complexity: +1
- Metabolic efficiency: -4
- Archite capsules: +1

- Suppressed traits:
	* Delicate
	* Wimp
	* Tough

- Effects:
	* Incoming damage multiplier x10%

**Selection weight (Genepack chance)**: 0.035% or 0.00035
## Extra pain
defName: `WVC_Pain_Extra` | geneClass: `Verse.Gene`

> Carriers of this gene feel more pain than others given the same injuries. Neuron activity in the brain's nociception center is amplified, so pain feels extra-intense and fiery. This can be protective, but overall it's considered a negative and makes it hard to push through difficult situations.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Pain shock threshold x50%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Passive pain
defName: `WVC_Pain_Passive` | geneClass: `Verse.Gene`

> Carriers of this gene are significantly less sensitive to pain, but they constantly experience mild pain, and they like it.


- Complexity: +2

- Forced traits:
	* Masochist

- Effects:
	* Pain x1%
	* Pain +20%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Nullified pain
defName: `WVC_Pain_Nullified` | geneClass: `Verse.Gene`

> Carriers of this gene do not feel pain at all. This can be advantageous sometimes, and dangerous other times.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Pain x0%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

# Reproduction
## Monogender (Disabled)
defName: `WVC_Monogender_Disabled` | geneClass: `Verse.Gene`

> Carriers of this gene can be either male or female.


- Effects:
	* Disable monogender genes.
	* In some cases, this gene may have no effect.

**Selection weight (Genepack chance)**: 0.1% or 0.001
## Monogender (Male)
defName: `WVC_MaleOnly` | geneClass: `WVC_XenotypesAndGenes.Gene_Gender`

> Carriers of this gene may only be male.


- Metabolic efficiency: +1

- Effects:
	* Changes the gender of a pawn to male.

**Selection weight (Genepack chance)**: 0.5% or 0.005
## Monogender (Female)
defName: `WVC_FemaleOnly` | geneClass: `WVC_XenotypesAndGenes.Gene_Gender`

> Carriers of this gene may only be female.


- Metabolic efficiency: +1

- Effects:
	* Changes the gender of a pawn to female.

**Selection weight (Genepack chance)**: 0.5% or 0.005

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Incest lover
defName: `WVC_IncestLover` | geneClass: `WVC_XenotypesAndGenes.Gene_IncestLover`

> Carriers of this gene have a strange attraction to their blood relatives.


- Complexity: +1

- Effects:
	* Significantly increases the chance of romance with blood relatives.
	* Non-incest lover romance chance x50%

**Selection weight (Genepack chance)**: 0.11% or 0.0011

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Extreme low fertility
defName: `WVC_AgeDebuff_Sterile` | geneClass: `Verse.Gene`

> Carriers of this gene have very low fertility.


- Complexity: +1
- Metabolic efficiency: +1

- Effects:
	* Fertility x10%

**Selection weight (Genepack chance)**: 0.02% or 0.0002

**In use by**:
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Human fertility
defName: `WVC_BaselinerFertility` | geneClass: `Verse.Gene`

> Carriers of this gene have a normal chance of becoming pregnant or impregnating others.



**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Ovipositor
defName: `WVC_Ovipositor` | geneClass: `WVC_XenotypesAndGenes.Gene_Ovipositor`

> Carriers of this gene can lay eggs instead of giving live birth. Eggs need time and correct conditions to hatch.


- Complexity: +2
- Metabolic efficiency: -1

- Effects:
	* Allows the pawn to lay eggs instead of a live birth.
	* An egg can be laid 3 days after the pregnancy begins.
	* If the pawn does not lay an egg within 5 days, the pregnancy will proceed as normal.
	* Destroying the egg counts as miscarriage.
	* The pawn will attempt to lay the egg in a egg box.

**Selection weight (Genepack chance)**: 0.1% or 0.001
## Budding
defName: `WVC_Budding` | geneClass: `WVC_XenotypesAndGenes.Gene_Budding`

> Carriers of this gene can carry children in cancerous fleshmass buds on their bodies.


- Complexity: +2
- Archite capsules: +1

- Effects:
	* Turns pregnancy into cancer bud 3 days after it starts.
	* Bud will not prevent pregnancy.
	* Each subsequent pregnancy increases the litter size for max 5.
	* Geneset of a bud is determined by the first pregnancy and does not change until hatching.
	* Bud can be destroyed by damage.

**Selection weight (Genepack chance)**: 0.1% or 0.001

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Gender morph
defName: `WVC_GenderMorph` | geneClass: `WVC_XenotypesAndGenes.Gene_GenderMorph`

> Carriers of this gene can change their gender to their preferred one.

Tip: Use the genes settings gizmo to control the gene.


- Archite capsules: +1

- Effects:
	* Allows to select preferred gender for pawn.
	* Once a day, changes the gender of the pawn if it does not match the chosen one.

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
## Xenotype gestator
defName: `WVC_XenotypeGestator` | geneClass: `WVC_XenotypesAndGenes.Gene_XenotypeGestator`

> Carriers of this gene have a built-in gestator that can produce new life.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 13

- Complexity: +3
- Archite capsules: +1

- Effects:
	* Fertility x0%
	* Can gestate a baby of any xenotype.
	* The duration of gestation depends on the complexity of the xenotype.
	* A xenotype can be selected if carrier has at least 40% matching genes.

**Selection weight (Genepack chance)**: 0.02% or 0.0002

**In use by**:
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
## Hivemind gestator
defName: `WVC_Hivemind_Gestator` | geneClass: `WVC_XenotypesAndGenes.Gene_Hivemind_Gestator`

> Carriers of this gene can gestate a child of any xenotype as a hivemind drone.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 13

- Complexity: +3
- Archite capsules: +1

- Effects:
	* Fertility x0%
	* Can gestate a baby of any xenotype as hivemind drone.
	* The duration of gestation depends on the complexity of the xenotype.
	* A xenotype can be selected if total hivemind pawns genes has 100% matching.
	* Pawns with this gene are considered part of the Hivemind.
	* Does not trigger hivemind synchronization.

**Selection weight (Genepack chance)**: 0% or 0
## Storage gestator
defName: `WVC_StorageGestator` | geneClass: `WVC_XenotypesAndGenes.Gene_StorageGestator`

> Carriers of this gene have a built-in gestator that can produce new life.

Tip: Use the genes settings gizmo to control the gene.


- Requires: [Storage implanter](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-DUMP#storage-implanter) ([Genes-WIP](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#storage-implanter))
- Takes effect after age: 13

- Complexity: +1
- Archite capsules: +1

- Effects:
	* Fertility x0%
	* Allows to gestate a pawn with a geneset saved by a storage implanter.

**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Gestator
defName: `WVC_StartGestation` | geneClass: `WVC_XenotypesAndGenes.Gene_SimpleGestator`

> Carriers of this gene have a built-in gestator that can produce new life.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 13

- Complexity: +3
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Fertility x0%
	* Spawns a baby-pawn with similar genes 5 days after the ability is activated.

**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Selection
defName: `WVC_SameBloodSameXenotype` | geneClass: `WVC_XenotypesAndGenes.Gene_Opinion`

> Carriers of this gene have almost invisible habits that have a significant psychological impact on individuals with similar habits.


- Complexity: +1

- Effects:
	* Opinion updated every day and lasts 5 days.
	* Opinion can stack up to 4 times.
	* Only affects colony pawns and prisoners.
	* Slowly improves relations with any pawn of the same xenotype.

**Selection weight (Genepack chance)**: 0.22% or 0.0022

# Beauty
## Metal beauty
defName: `WVC_MechaAI_SoftwareMoving` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that change them, creating a frightening, cold, unhuman appearance. They lose their sense of beauty, and their behavioral habits are creepy to others.


- Archite capsules: +1

- Effects:
	* Beauty -10.0
	* Disables need: Beauty
	* Non-metal beauty romance chance x0%

**Selection weight (Genepack chance)**: 0.09% or 0.0009

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Bloodfeeder beauty
defName: `WVC_BloodfeederBeauty` | geneClass: `WVC_XenotypesAndGenes.Gene_BloodfeederBeauty`

> Carriers of this gene secrete a special hormone when bloodfeed. Everyone they bite begins to sympathize with them.


- Requires: Bloodfeeder

- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Each bloodfeed on the same target increases the target's opinion by 10
	* Maximum stack per target is 4
	* The effect lasts 5 days.

**Selection weight (Genepack chance)**: 0.07% or 0.0007

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
## Demon beauty
defName: `WVC_DemonBeauty` | geneClass: `WVC_XenotypesAndGenes.Gene_DemonBeauty`

> Carriers of this gene can unconsciously influence how others see them. Their brain emits neuronal psychic waves that cause those around them who are susceptible to psychic influence to hate them.


- Complexity: +3
- Archite capsules: +1

- Effects:
	* Beauty +2.0
	* Opinion updated every day and lasts 5 days.
	* Opinion can stack up to 4 times.
	* Only affects colony pawns and prisoners.
	* All psychic sensitivity pawns without this gene get -40 opinion towards gene carrier.
	* All psychic sensitivity pawns with same xenotype get +40 opinion towards gene carrier.

**Selection weight (Genepack chance)**: 0.11% or 0.0011
## Perfect shape
defName: `WVC_MecaUpgrades_PerfectShape` | geneClass: `Verse.Gene`

> Archites modify the shape of the carrier, making them almost perfect.


- Metabolic efficiency: -1
- Archite capsules: +1

- Suppressed traits:
	* Beautiful
	* Pretty
	* Ugly
	* Staggeringly ugly

- Effects:
	* Beauty +2.0 (clothed)
	* Beauty +4.0 (unclothed)

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Abominationally ugly
defName: `WVC_Beauty_AbominationallyUgly` | geneClass: `WVC_XenotypesAndGenes.Gene_AbominationallyUgly`

> Carriers of this gene have an asymmetrical facial structure, rough skin, and an awkward figure. Their deformity is almost impossible to correct. But they find it attractive in each other.


- Complexity: +1
- Metabolic efficiency: +3

- Effects:
	* Beauty -6.0
	* Adds an additional -40 opinion without taking into account beauty.
	* Carriers ignore the beauty stat and have +40 opinion to each other.

**Selection weight (Genepack chance)**: 0.09% or 0.0009

**In use by**:
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Artificial beauty
defName: `WVC_Dustogenic_AngelBeauty` | geneClass: `WVC_XenotypesAndGenes.Gene_ArtificialBeauty`

> Carriers of this gene have an artificially non-human beauty. Their appearance is attractive to everyone without exception.


- Complexity: +2
- Metabolic efficiency: -1
- Archite capsules: +1

- Effects:
	* Beauty +4.0
	* Adds an additional +40 opinion without taking into account beauty.

**Selection weight (Genepack chance)**: 0.09% or 0.0009

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Angel beauty
defName: `WVC_AngelBeauty` | geneClass: `WVC_XenotypesAndGenes.Gene_Opinion`

> Carriers of this gene can unconsciously influence how others see them. Their brain emits neuronal psychic waves that cause those around them who are susceptible to psychic influence to deify them.


- Complexity: +1
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Beauty +2.0
	* Opinion updated every day and lasts 5 days.
	* Opinion can stack up to 4 times.
	* Only affects colony pawns and prisoners.
	* All psychic sensitivity pawns get +40 opinion towards gene carrier.

**Selection weight (Genepack chance)**: 0.11% or 0.0011

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Moonlight beauty
defName: `WVC_SunlightBeauty_Moon` | geneClass: `Verse.Gene`

> Carriers of this gene, due to a special enzyme, lose a significant portion of their attractiveness when exposed to sunlight.


- Complexity: +1

- Effects:
	* Beauty -2.0 (in sunlight)
	* Beauty +2.0 (no sunlight)

**Selection weight (Genepack chance)**: 0.09% or 0.0009
## Sunlight beauty
defName: `WVC_SunlightBeauty_Sun` | geneClass: `Verse.Gene`

> Carriers of this gene, due to a special enzyme, are only attractive under sunlight.


- Complexity: +1

- Effects:
	* Beauty +2.0 (in sunlight)
	* Beauty -2.0 (no sunlight)

**Selection weight (Genepack chance)**: 0.09% or 0.0009

# Cosmetic - Xenotypes and Genes
## Chameleon
defName: `WVC_Chameleon` | geneClass: `WVC_XenotypesAndGenes.Gene_Chameleon`

> Carriers of this gene can change certain aspects of their appearance at will at any time.

Tip: Use the genes settings gizmo to control the gene.


- Complexity: +2

- Effects:
	* Allows to use the style menu at any time.

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Hair colored skin
defName: `WVC_HairColoredSkin` | geneClass: `Verse.Gene`

> Carriers of this gene have skin the color of their hair.



**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Colorful eyes
defName: `WVC_Eyes_Colorful` | geneClass: `WVC_XenotypesAndGenes.Gene_Eyes`

> Carriers of this gene have a special iris in the eye that can change color in response to certain chemical compounds.

Tip: Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.


- Effects:
	* Eyes can be recolored using eyedye pills.

**Selection weight (Genepack chance)**: 0.0009999999% or 1E-05

**In use by**:
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Dead eyes
defName: `WVC_Eyes_Boneskin` | geneClass: `WVC_XenotypesAndGenes.Gene_Eyes`

> Carriers of this gene have creepy glowing eyes.

Tip: Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.


- Effects:
	* Eyes can be recolored using eyedye pills.

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Holoeyes
defName: `WVC_Eyes_Holoeyes` | geneClass: `WVC_XenotypesAndGenes.Gene_Holoface`

> Carriers of this gene have archites that create a holographic projection over their face that can change color at the will of the carrier.

Tips:
  - Use the genes settings gizmo to control the gene.
  - Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.


- Archite capsules: +1

- Effects:
	* Social impact +10.00%

**Selection weight (Genepack chance)**: 0.0009999999% or 1E-05

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
## Toughspike
defName: `WVC_Toughspike` | geneClass: `Verse.Gene`

> Carriers of this gene grow two spiked limbs that help a little in combat.


- Takes effect after age: 3

- Complexity: +2

- Effects:
	* Melee damage factor +5%

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
## Human spine
defName: `WVC_Wings_Baseliner` | geneClass: `Verse.Gene`

> Carriers of this gene have regular human spine.



**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Tentacle wings
defName: `WVC_Wings_TentacleWings` | geneClass: `WVC_XenotypesAndGenes.Gene_TentacleWings`

> Carriers of this gene grow large, wing-like tentacle-like growths on their backs. With their help, the carriers can hover above the ground to a limited extent, and although the growths themselves are not real wings, flight is provided by the psychic abilities that these growths provide.

Tips:
  - Use the genes settings gizmo to control the gene.
  - Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.


- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Manipulation +15%
	* Allows to toggle terrain ignore.
	* Does not work on psychic deaf pawns.
	* Non-tentacle wings romance chance x70%

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Feathered wings
defName: `WVC_Wings_FeatheredWings` | geneClass: `WVC_XenotypesAndGenes.Gene_Wings`

> Carriers of this gene grow luxurious feathered wings.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Move speed +0.15
	* Min comfortable temperature -12.0C
	* Allows to toggle terrain ignore.

- Gives ability:
	* Wing jump

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Bone wings
defName: `WVC_Wings_BoneWings` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that grow bony wings.


- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: +3
- Archite capsules: +1

- Effects:
	* Move speed +0.07
	* Arrest success chance +20.00%
	* Melee damage factor +15%
	* Non-bone wings romance chance x80%

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Membranous wings
defName: `WVC_Wings_MembranousWings` | geneClass: `WVC_XenotypesAndGenes.Gene_Wings`

> Carriers of this gene grow impressive membranous wings.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: -1

- Effects:
	* Move speed +0.15
	* Max comfortable temperature +4.0C
	* Min comfortable temperature -4.0C
	* Allows to toggle terrain ignore.

- Gives ability:
	* Wing jump

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Head tentacles
defName: `WVC_HeadTentacles0c` | geneClass: `WVC_XenotypesAndGenes.Gene_CustomSkinHair`

> Carriers of this gene grow tentacles on their heads instead of hair.

Tips:
  - Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.
  - Supports changing style on styling station.


- Complexity: +1
- Metabolic efficiency: -1

- Effects:
	* Manipulation +10%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Tribal-haired
defName: `WVC_Hair_TribalOnly` | geneClass: `Verse.Gene`

> Carriers of this gene grow hair on the head is a bit weird.



**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Never bald
defName: `WVC_Hair_NonBald` | geneClass: `Verse.Gene`

> Carriers of this gene never go bald.


- Effects:
	* Pawn can have any hairstyle except bald and balding.

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Punk-haired
defName: `WVC_Hair_PunkOnly` | geneClass: `Verse.Gene`

> Carriers of this gene grow hair on the head is a bit weird.



**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Short elf ears
defName: `WVC_Ears_PointedB` | geneClass: `Verse.Gene`

> Carriers of this gene have short elf ears.



**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Double ears
defName: `WVC_Ears_DoublePointedA` | geneClass: `Verse.Gene`

> Carriers of this gene have short double ears.


- Effects:
	* Hearing +2%

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
## Headspikes
defName: `WVC_Mecha_RedFormerSpikesDouble` | geneClass: `WVC_XenotypesAndGenes.Gene_Attachments`

> Carriers of this gene grow 2 to 4 mechalike spikes on their heads.

Tip: Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Armor - Heat +27.0%

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
## Elf ears
defName: `WVC_Ears_PointedA` | geneClass: `WVC_XenotypesAndGenes.Gene_Attachments`

> Carriers of this gene have short elf ears.

Tip: Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.



**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
## Head antenna
defName: `WVC_Mecha_YellowFormerAntennaDouble` | geneClass: `WVC_XenotypesAndGenes.Gene_Attachments`

> Carriers of this gene grow 2 to 4 mechalike antenna on their heads.

Tip: Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Mech control groups +4

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Cat ears
defName: `WVC_Mecha_EarsCat` | geneClass: `WVC_XenotypesAndGenes.Gene_Attachments`

> Carriers of this gene have mechanoid cat-like ears. Additional audio sensors in the ears improve hearing.

Tip: Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.


- Archite capsules: +1

- Effects:
	* Hearing +25%

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
## Spikelike ears
defName: `WVC_FoxEarsA` | geneClass: `Verse.Gene`

> Carriers of this gene have spike-like ears.


- Complexity: +1

- Effects:
	* Hearing +2%

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Cat ears
defName: `WVC_CatEarsA` | geneClass: `Verse.Gene`

> Carriers of this gene have cat-like ears.


- Complexity: +1

- Effects:
	* Hearing +2%

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Spikelike ears
defName: `WVC_Mecha_RedFormerEarsDouble` | geneClass: `Verse.Gene`

> Carriers of this gene have mechanoid spike-like ears. Additional audio sensors in the ears improve hearing.


- Archite capsules: +1

- Effects:
	* Hearing +25%

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Bighorns
defName: `WVC_HeadBoneBighorns` | geneClass: `Verse.Gene`

> Carriers of this gene grow two horns protruding from the forehead.


- Takes effect after age: 3


**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Curved horns
defName: `WVC_HeadBoneCurveHorns` | geneClass: `Verse.Gene`

> Carriers of this gene grow two horns protruding from the forehead.


- Takes effect after age: 3


**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Double horn
defName: `WVC_HeadBoneDoubleHorn` | geneClass: `Verse.Gene`

> Carriers of this gene grow two horns protruding from the forehead.


- Takes effect after age: 3


**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Skin horns
defName: `WVC_HeadSkinHorns` | geneClass: `Verse.Gene`

> Carriers of this gene grow two large horns the color of their skin.


- Takes effect after age: 3


**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Horns
defName: `WVC_HeadBoneHorns` | geneClass: `WVC_XenotypesAndGenes.Gene_Attachments`

> Carriers of this gene grow two horns protruding from the forehead.

Tip: Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.


- Takes effect after age: 3


**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
## Single mini horn
defName: `WVC_HeadSkinHornB` | geneClass: `Verse.Gene`

> Carriers of this gene grow one small horn the color of their skin.


- Takes effect after age: 3


**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Chest fur
defName: `WVC_ChestFur` | geneClass: `Verse.Gene`

> Carriers of this gene grow fur on their chest.


- Takes effect after age: 13

- Complexity: +1

- Effects:
	* Min comfortable temperature -5.0C

**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Halfbone
defName: `WVC_HalfBone` | geneClass: `WVC_XenotypesAndGenes.Gene_BoneSkin`

> Carriers of this gene have bone growths on their bodies.


- Takes effect after age: 13

- Metabolic efficiency: +1
- Archite capsules: +1

- Effects:
	* Meat amount x90%
	* Armor - Sharp +12.0%
	* Standard, thin and hulk bodies only.

**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Body tentacles
defName: `WVC_BodyTentacles` | geneClass: `WVC_XenotypesAndGenes.Gene_TentacleSkin`

> Carriers of this gene grow numerous tentacles all over their bodies; they greatly assist in manual work but are not capable of replacing hands.


- Takes effect after age: 13

- Complexity: +1
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Manipulation +20%
	* Regenerates missing arms.
	* Non-body tentacles romance chance x12%

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Feathers
defName: `WVC_FeatherSkin` | geneClass: `Verse.Gene`

> Carriers of this gene grow feathers on some parts of the body.


- Takes effect after age: 13

- Complexity: +1
- Metabolic efficiency: -1

- Effects:
	* Min comfortable temperature -4.0C
	* Non-feathers romance chance x95%

**Selection weight (Genepack chance)**: 0.185% or 0.00185

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Metalskin
defName: `WVC_MechaSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_Bodyparts`

> Carriers of this gene have archites that completely transform the external appearance of the body, making it look like a mechanoid one.

Tip: Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.


- Complexity: +3
- Archite capsules: +1

- Effects:
	* Max comfortable temperature +14.0C
	* Min comfortable temperature -46.0C
	* Armor - Blunt +17.0%
	* Armor - Sharp +17.0%
	* Armor - Heat +21.0%
	* Non-metalskin romance chance x75%

- Immune to:
	* Muscle parasites

- Mood:
	* Removes: Naked: -6
	* Removes: Uncovered groin: -4
	* Removes: Uncovered groin: -4
	* Removes: Uncovered groin/chest: -4
	* Removes: Uncovered groin/chest: -4
	* Removes: Uncovered groin/chest/hair: -4
	* Removes: Uncovered groin/chest/hair: -4
	* Removes: Uncovered any body part: -4
	* Removes: Uncovered any body part: -4

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Flesh-eye skin
defName: `WVC_FleshmassSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_FleshEyesSkin`

> Carriers of this gene have a frightening, abnormal body. Their skin is covered with cancerous flesh scars and half-eyes. These eye growths are connected to the nerves of the carrier's eyes and can see with some limitations.


- Complexity: +1
- Archite capsules: +1

- Effects:
	* Melee dodge chance +15.0 (unclothed)
	* Melee hit chance +12.0 (unclothed)
	* Shooting accuracy +12.0 (unclothed)
	* Trap spring chance -90% (unclothed)
	* Incoming damage multiplier +10% (unclothed)
	* Sight +50%
	* Regenerates missing eyes.
	* Non-flesh-eye skin romance chance x5%
	* Work speed is unaffected by darkness.

- Mood:
	* Removes: Darkness: -5

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Stoneskin
defName: `WVC_StoneSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_Exoskin`

> The body of carriers of this gene is all covered with stone-like growths.


- Complexity: +4
- Metabolic efficiency: -3

- Effects:
	* Flammability x20%
	* Golembond +12.0
	* Armor - Blunt +22.0%
	* Armor - Sharp +12.0%
	* Armor - Heat +11.0%
	* Disable tattoos.
	* Non-stoneskin romance chance x10%

**Selection weight (Genepack chance)**: 0.185% or 0.00185

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
## Runeskin
defName: `WVC_RuneSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_Exoskin`

> The body of carriers of this gene is covered with birthmarks resembling scars, these spots are hard to the touch and a bit like a stone.


- Complexity: +2
- Metabolic efficiency: -1

- Effects:
	* Golembond +6.0
	* Armor - Blunt +22.0%
	* Non-runeskin romance chance x65%

**Selection weight (Genepack chance)**: 0.185% or 0.00185

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
## Shiftskin
defName: `WVC_ShapeshiftSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_ScarsSkin`

> Carriers of this gene have unnatural-looking scars all over their bodies, as if they were cut and the wounds healed over and over again.


- Complexity: +2

- Effects:
	* Scarifier scars +3.0
	* Scarifications of the scarifier provide genetic material for the shapeshifter.
	* Non-shiftskin romance chance x60%

**Selection weight (Genepack chance)**: 0.185% or 0.00185

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Transkin
defName: `WVC_TransparentSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_Exoskin`

> Carriers of this gene have a translucent body. Their insides and skeleton can be easily seen, which looks somewhat repulsive.


- Complexity: +1

- Effects:
	* Beauty -1.0
	* Non-transkin romance chance x10%

**Selection weight (Genepack chance)**: 0.185% or 0.00185

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
## Eyeless
defName: `WVC_NodeSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_Eyeless`

> Carriers of this gene have a translucent organic plate on their face. This plate closes the eyes but does not interfere with vision at all.


- Complexity: +2

- Effects:
	* Non-eyeless romance chance x50%

**Selection weight (Genepack chance)**: 0.185% or 0.00185

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Gauntskin
defName: `WVC_GauntSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_GauntSkin`

> Carriers of this gene do not store body fat well, which is why their bodies are very thin and anorexic.


- Complexity: +1
- Metabolic efficiency: -1

- Effects:
	* Meat amount x40%
	* Standard and thin bodies only.
	* Non-gauntskin romance chance x80%

**Selection weight (Genepack chance)**: 0.185% or 0.00185
## Semifurskin
defName: `WVC_SemifurSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_Exoskin`

> Carriers of this gene have short fur covering most of the body.


- Complexity: +1
- Metabolic efficiency: -1

- Effects:
	* Min comfortable temperature -6.0C
	* Disable tattoos.
	* Non-semifurskin romance chance x80%

- Mood:
	* Removes: Naked: -6
	* Removes: Uncovered groin: -4
	* Removes: Uncovered groin: -4
	* Removes: Uncovered groin/chest: -4
	* Removes: Uncovered groin/chest: -4
	* Removes: Uncovered groin/chest/hair: -4
	* Removes: Uncovered groin/chest/hair: -4
	* Removes: Uncovered any body part: -4
	* Removes: Uncovered any body part: -4

**Selection weight (Genepack chance)**: 0.185% or 0.00185

**In use by**:
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Patchskin
defName: `WVC_PatchSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_Exoskin`

> Carriers of this gene have unevenly developed skin. Some areas are younger, some noticeably older, which makes it feel like patches sewn together.


- Complexity: +1

- Effects:
	* Non-patchskin romance chance x85%

**Selection weight (Genepack chance)**: 0.185% or 0.00185

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Ghoulskin
defName: `WVC_GhoulSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_Exoskin`

> Carriers of this gene have a withered, corpse-like body.


- Complexity: +1

- Effects:
	* Meat amount x80%
	* Non-ghoulskin romance chance x40%

**Selection weight (Genepack chance)**: 0.185% or 0.00185
## Syntskin
defName: `WVC_SyntSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_StandardBody`

> Carriers of this gene have subcutaneous plasteel plates that make them more resilient. The joints between these plates create a mechanical appearance, which can be off-putting to others.


- Complexity: +1
- Archite capsules: +1

- Effects:
	* Meat amount x90%
	* Armor - Blunt +8.0%
	* Armor - Sharp +12.0%
	* Standard bodies only.
	* Non-syntskin romance chance x80%

**Selection weight (Genepack chance)**: 0.185% or 0.00185

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
## Boneskin
defName: `WVC_BoneSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_BoneSkin`

> Carriers of this gene have disgusting skin and bone growths all over their bodies, making them look like a walking pile of bones.


- Complexity: +1
- Metabolic efficiency: +3
- Archite capsules: +2

- Effects:
	* Meat amount x70%
	* Armor - Blunt +7.0%
	* Armor - Sharp +42.0%
	* Standard, thin and hulk bodies only.
	* Non-boneskin romance chance x10%

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Dryadskin
defName: `WVC_DryadSkin` | geneClass: `WVC_XenotypesAndGenes.Gene_Feminine`

> Carriers of this gene always have very feminine appearance, and their skin resembles that of dryads.


- Complexity: +1
- Metabolic efficiency: -3

- Effects:
	* Beauty +1.0
	* Armor - Blunt +10.0%
	* Armor - Sharp +10.0%
	* Dryadbond +2
	* Female body only.
	* Non-dryadskin romance chance x90%

- Mood:
	* Removes: Wearing {0} apparel: -5

**Selection weight (Genepack chance)**: 0.185% or 0.00185
## Double cat tail
defName: `WVC_CatTailB` | geneClass: `Verse.Gene`

> Carriers of this gene grow a double cat tail.


- Takes effect after age: 3

- Complexity: +1


**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Tentacle tail
defName: `WVC_TentacleTail` | geneClass: `Verse.Gene`

> Carriers of this gene grow a flexible, muscular tail capable of deftly manipulating objects.


- Takes effect after age: 3

- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Melee damage factor +5%
	* Manipulation +20%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
## Long tentacle tail
defName: `WVC_LongTentacleTail` | geneClass: `Verse.Gene`

> Carriers of this gene grow a flexible, long, muscular tail capable of deftly manipulating objects.


- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: -2

- Effects:
	* Melee damage factor +10%
	* Manipulation +25%

**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
## Segmented tail
defName: `WVC_Mecha_AntennaTail` | geneClass: `WVC_XenotypesAndGenes.Gene_SegmentedTail`

> Carriers of this gene have archites that form a long, segmented bandwidth amplifier that resembles a tail.


- Takes effect after age: 3

- Archite capsules: +1

- Effects:
	* Mech bandwidth +12.0
	* Has a small chance of occasionally summoning a random light mechanoid.

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
## Skinny tail
defName: `WVC_SkinnyTailA` | geneClass: `Verse.Gene`

> Carriers of this gene grow a sleek tail.


- Takes effect after age: 3

- Complexity: +1


**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
## Short spiked tail
defName: `WVC_LizardTailA` | geneClass: `Verse.Gene`

> Carriers of this gene grow a short spiked tail.


- Takes effect after age: 3

- Complexity: +1


**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Cat-like tail
defName: `WVC_CatTailA` | geneClass: `Verse.Gene`

> Carriers of this gene grow a catlike tail.


- Takes effect after age: 3

- Complexity: +1


**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Bone tail
defName: `WVC_BoneTailA` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that grow a bony tail.


- Takes effect after age: 3

- Metabolic efficiency: +2
- Archite capsules: +1

- Effects:
	* Melee damage factor +10%
	* Non-bone tail romance chance x80%

**Selection weight (Genepack chance)**: 0% or 0

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Human tailbone
defName: `WVC_Mecha_NoTail` | geneClass: `Verse.Gene`

> Carriers of this gene have regular human tailbone.



**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
## Demon tail
defName: `WVC_DemonTailA` | geneClass: `Verse.Gene`

> Carriers of this gene grow a sleek long tail.


- Takes effect after age: 3

- Complexity: +1


**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Spiked tail
defName: `WVC_DragonTailA` | geneClass: `Verse.Gene`

> Carriers of this gene grow a long spiked tail.


- Takes effect after age: 3

- Complexity: +1


**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
## Scythe tail
defName: `WVC_Mecha_ScytheTail` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene grow two tails with scythe-like blades at the end.


- Takes effect after age: 3

- Complexity: +1
- Archite capsules: +1

- Aptitudes:
	* Plants +6

- Effects:
	* Plant work speed +50%
	* Adds a deadly tail attack.

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
## Connector tail
defName: `WVC_Mecha_ConnectorTail` | geneClass: `Verse.Gene`

> Carriers of this gene grow a sleek long tail with several connectors at the end.


- Takes effect after age: 3

- Archite capsules: +1

- Aptitudes:
	* Crafting +3

- Effects:
	* Mech bandwidth +2.0
	* Mech repair speed +100%

**Selection weight (Genepack chance)**: 0.125% or 0.00125

# Cosmetic - voices
## Clawer voice
defName: `WVC_VoiceDryadClawer` | geneClass: `Verse.Gene`

> Carriers of this gene have animal-like vocal chords.



**Selection weight (Genepack chance)**: 0.003% or 3E-05
## Basic dryad voice
defName: `WVC_VoiceDryadBasic` | geneClass: `Verse.Gene`

> Carriers of this gene have animal-like vocal chords.



**Selection weight (Genepack chance)**: 0.003% or 3E-05
## Woodmaker voice
defName: `WVC_VoiceDryadWoodmaker` | geneClass: `Verse.Gene`

> Carriers of this gene have animal-like vocal chords.



**Selection weight (Genepack chance)**: 0.003% or 3E-05
## Carrier voice
defName: `WVC_VoiceDryadCarrier` | geneClass: `Verse.Gene`

> Carriers of this gene have animal-like vocal chords.



**Selection weight (Genepack chance)**: 0.003% or 3E-05
## Berrymaker voice
defName: `WVC_VoiceDryadBerrymaker` | geneClass: `Verse.Gene`

> Carriers of this gene have animal-like vocal chords.



**Selection weight (Genepack chance)**: 0.003% or 3E-05
## Medicinemaker voice
defName: `WVC_VoiceDryadMedicinemaker` | geneClass: `Verse.Gene`

> Carriers of this gene have animal-like vocal chords.



**Selection weight (Genepack chance)**: 0.003% or 3E-05
## Barkskin voice
defName: `WVC_VoiceDryadBarkskin` | geneClass: `Verse.Gene`

> Carriers of this gene have animal-like vocal chords.



**Selection weight (Genepack chance)**: 0.003% or 3E-05
## Gaumaker voice
defName: `WVC_VoiceDryadGaumaker` | geneClass: `Verse.Gene`

> Carriers of this gene have animal-like vocal chords.



**Selection weight (Genepack chance)**: 0.003% or 3E-05
## Tunneler voice
defName: `WVC_VoiceMechaTunneler` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Termite voice
defName: `WVC_VoiceMechaTermite` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Militor voice
defName: `WVC_VoiceMechaMilitor` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075

**In use by**:
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
## Lifter voice
defName: `WVC_VoiceMechaLifter` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Constructoid voice
defName: `WVC_VoiceMechaConstructoid` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Agrihand voice
defName: `WVC_VoiceMechaAgrihand` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Fabricor voice
defName: `WVC_VoiceMechaFabricor` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Cleansweeper voice
defName: `WVC_VoiceMechaCleansweeper` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Urchin voice
defName: `WVC_VoiceMechaUrchin` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Legionary voice
defName: `WVC_VoiceMechaLegionary` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Tesseron voice
defName: `WVC_VoiceMechaTesseron` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
## Centipede voice
defName: `WVC_VoiceMechaCentipede` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Centurion voice
defName: `WVC_VoiceMechaCenturion` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Queen voice
defName: `WVC_VoiceMechaWarqueen` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Diabolus voice
defName: `WVC_VoiceMechaDiabolus` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Paramedic voice
defName: `WVC_VoiceMechaParamedic` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Scyther voice
defName: `WVC_VoiceMechaScyther` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Apocriton voice
defName: `WVC_VoiceMechaApocriton` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Scorcher voice
defName: `WVC_VoiceMechaScorcher` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Pikeman voice
defName: `WVC_VoiceMechaPikeman` | geneClass: `Verse.Gene`

> Carriers of this gene have cool mechanoid-like voice.



**Selection weight (Genepack chance)**: 0.075% or 0.00075
## Big cat voice
defName: `WVC_VoiceAnimals_BigCat` | geneClass: `Verse.Gene`

> Carriers of this gene have animal-like vocal chords.



**Selection weight (Genepack chance)**: 0.003% or 3E-05

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Cat voice
defName: `WVC_VoiceAnimals_Cat` | geneClass: `Verse.Gene`

> Carriers of this gene have animal-like vocal chords.



**Selection weight (Genepack chance)**: 0.003% or 3E-05

# Cosmetic - body type
## Small size
defName: `WVC_BodySize_Small` | geneClass: `Verse.Gene`

> Carriers of this gene are smaller than baseline humans.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Move speed +0.20

**Selection weight (Genepack chance)**: 0.3% or 0.003

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Average size
defName: `WVC_BodySize_Average` | geneClass: `Verse.Gene`

> Carriers of this gene have a normal baseline human size.



**Selection weight (Genepack chance)**: 0.3% or 0.003
## Large size
defName: `WVC_BodySize_Large` | geneClass: `Verse.Gene`

> Carriers of this gene are larger than baseline humans.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Move speed -0.20

**Selection weight (Genepack chance)**: 0.3% or 0.003
## Feminine body
defName: `WVC_Feminine` | geneClass: `WVC_XenotypesAndGenes.Gene_Feminine`

> Carriers of this gene are all very feminine.


- Effects:
	* Female body only.

- Mood:
	* Removes: Wearing {0} apparel: -5

**Selection weight (Genepack chance)**: 0.5% or 0.005

**In use by**:
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)

# Cosmetic - hair
## Bright orange hair
defName: `WVC_HairColor_ffdcb4_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002

**In use by**:
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Bright pink hair
defName: `WVC_HairColor_ffb4dc_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Coral hair
defName: `WVC_HairColor_Coral` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Undead hair
defName: `WVC_HairColor_Undead` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Sand hair
defName: `WVC_HairColor_Sand` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Glacial hair
defName: `WVC_HairColor_GlacialIce` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Marble hair
defName: `WVC_HairColor_Marble` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Granite hair
defName: `WVC_HairColor_Granite` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Limestone hair
defName: `WVC_HairColor_Limestone` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Sandstone hair
defName: `WVC_HairColor_Sandstone` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Slate hair
defName: `WVC_HairColor_Slate` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Anomaly green hair
defName: `WVC_HairColor_Anomaly` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Bright green hair
defName: `WVC_HairColor_c8ffb4_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Bright yellow hair
defName: `WVC_HairColor_fffab4_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Bright red hair
defName: `WVC_HairColor_ffb4b4_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Bright purple hair
defName: `WVC_HairColor_c8b4ff_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Bright blue hair
defName: `WVC_HairColor_b4c8ff_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
## Bright cian hair
defName: `WVC_HairColor_b4fff0_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a particular hair color. With multiple hair color genes, one is randomly selected.



**Selection weight (Genepack chance)**: 0.02% or 0.0002

# Cosmetic - skin
## Colorful skin
defName: `WVC_SkinColor_Any` | geneClass: `WVC_XenotypesAndGenes.Gene_SkinColor`

> Carriers of this gene can change their skin color at will.

Tips:
  - Use the genes settings gizmo to control the gene.
  - Style can be changed using the shapeshifter, fleshshaper, energyshifter, chimera, or chameleon genes.


- Effects:
	* Allows to change the skin color to any available one.

**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Bright orange skin
defName: `WVC_SkinColor_ffdcb4_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
## Coral skin
defName: `WVC_SkinColor_Coral` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Glacial skin
defName: `WVC_SkinColor_GlacialIce` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Bright pink skin
defName: `WVC_SkinColor_ffb4dc_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Marble skin
defName: `WVC_SkinColor_Marble` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
## Slate skin
defName: `WVC_SkinColor_Slate` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Limestone skin
defName: `WVC_SkinColor_Limestone` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
## Demonic red skin
defName: `WVC_SkinColor_DemonRed` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Bright cian skin
defName: `WVC_SkinColor_b4fff0_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Bright red skin
defName: `WVC_SkinColor_ffb4b4_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Dark blue skin
defName: `WVC_SkinColor_DarkBlue` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
## Flesh red skin
defName: `WVC_SkinColor_FleshRed` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Beholdkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#beholdkind)
## Flesh pink skin
defName: `WVC_SkinColor_FleshPink` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
## Old bones skin
defName: `WVC_SkinColor_OldBones` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Milk white skin
defName: `WVC_SkinColor_MilkWhite` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Sandstone skin
defName: `WVC_SkinColor_Sandstone` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
## Rusted skin
defName: `WVC_SkinColor_Rusted` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Granite skin
defName: `WVC_SkinColor_Granite` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
## Old-metal skin
defName: `WVC_SkinColor_Metal` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Undead skin
defName: `WVC_SkinColor_Undead` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Sand skin
defName: `WVC_SkinColor_Sand` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Bright blue skin
defName: `WVC_SkinColor_b4c8ff_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Bright purple skin
defName: `WVC_SkinColor_c8b4ff_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Bright green skin
defName: `WVC_SkinColor_c8ffb4_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Bright yellow skin
defName: `WVC_SkinColor_fffab4_HEX` | geneClass: `Verse.Gene`

> Carriers of this gene have a unique skin color.



**Selection weight (Genepack chance)**: 0.05% or 0.0005

# Miscellaneous - Xenotypes and Genes
## Not tasty
defName: `WVC_PredatorPrey_NotTasty` | geneClass: `WVC_XenotypesAndGenes.Gene_PredatorRepellent`

> Carriers of this gene have very unnutritious and tasteless flesh, and the almost imperceptible smell repels most predators.


- Complexity: +1

- Effects:
	* Meat amount x20%
	* Predators do not prey on carriers of this gene.

**Selection weight (Genepack chance)**: 0.05% or 0.0005

**In use by**:
 - [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent)
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
 - [Undead](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#undead)
## Tasty
defName: `WVC_PredatorPrey_Tasty` | geneClass: `Verse.Gene`

> Carriers of this gene have very nutritious flesh.


- Complexity: +1

- Effects:
	* Meat amount x160%

**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Traitless
defName: `WVC_Traitless` | geneClass: `WVC_XenotypesAndGenes.Gene_Traitless`

> Carriers of this gene do not have any distinctive character traits; they are all very similar to each other.


- Complexity: +1

- Effects:
	* All non-genetic traits will fade over time.

**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Bottomless belly
defName: `WVC_Dustogenic` | geneClass: `WVC_XenotypesAndGenes.Gene_BottomlessBelly`

> Carriers of this gene cannot get full from food, no matter how much they eat, they want more.


- Complexity: +1
- Metabolic efficiency: +2

- Effects:
	* Max nutrition +3
	* Reduces the effectiveness of food by 2 times.
	* Disables poisoning from genes: bloodeater, rechargeable, overrided stomach, etc.
	* Immune to food poisoning.

- Mood:
	* Removes: Ate low-class food: -8

**Selection weight (Genepack chance)**: 0.12% or 0.0012

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Stone stomach
defName: `WVC_StoneStomach` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene move extremely slowly, but they require very little food.


- Complexity: +1
- Metabolic efficiency: +1

- Effects:
	* Move speed x40%
	* Golembond +4.0
	* Moving Max: 100%
	* Hunger rate factor x20%

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Golemkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golemkind)
## Sleepy stomach
defName: `WVC_SleepyStomach` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene get tired very quickly due to their slow metabolism, but they require very little food.


- Complexity: +1
- Metabolic efficiency: +1

- Effects:
	* Sleep fall rate x200%
	* Rest rate multiplier x50%
	* Hunger rate factor x20%

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Golyad](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#golyad)
## Rest stomach
defName: `WVC_RestStomach` | geneClass: `WVC_XenotypesAndGenes.Gene_RestStomach`

> Carriers of this gene have archites that generate nutrients relative to their vigor.


- Complexity: +2
- Archite capsules: +2

- Effects:
	* Hunger rate factor x0%
	* Food bar is a percentage dependent on the rest bar.
	* If the food bar or rest bar is off, the gene is disabled.

**Selection weight (Genepack chance)**: 0.025% or 0.00025
## By blood
defName: `WVC_FamilyByBlood_Basic` | geneClass: `WVC_XenotypesAndGenes.Gene_Opinion`

> Carriers of this gene become more attached to blood relatives.


- Complexity: +1

- Effects:
	* Opinion updated every day and lasts 6 days.
	* Opinion can stack up to 4 times.
	* Only affects colony pawns and prisoners.
	* Cumulative +5 opinion about family members.

**Selection weight (Genepack chance)**: 0.11% or 0.0011
## Human-centric
defName: `WVC_HumanCentric` | geneClass: `WVC_XenotypesAndGenes.Gene_Recluse`

> Carriers of this gene cannot get along with non-intelligent creatures; they feel disgust for everything that is not a tool or a person.


- Metabolic efficiency: +4

- Effects:
	* Decreases mood if there is any non-humans (ex: animals, mutants, mechs) in the colony.
	* Ignores quest pawns.

**Selection weight (Genepack chance)**: 0.022% or 0.00022
## One-man army
defName: `WVC_OneManArmy` | geneClass: `WVC_XenotypesAndGenes.Gene_Recluse`

> Carriers of this gene are natural recluse. They have a hard time fitting into society and cope much better when they are completely alone.


- Metabolic efficiency: +4

- Effects:
	* Decreases mood if there is more than 1 pawn in the colony.
	* Ignores all quest, prisoner, anomaly mutant and deathresting pawns.

- Mood:
	* Removes: Denied joining: -3
	* Removes: Colonist banished: -3
	* Removes: Colonist banished to death: -6
	* Removes: Prisoner banished to death: -4

**Selection weight (Genepack chance)**: 0.022% or 0.00022

**In use by**:
 - [Nociokin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#nociokin)
## Mechabolism
defName: `WVC_MecaBodyParts_Stomach` | geneClass: `Verse.Gene`

> Carriers of this gene have archites in the stomach which significantly improve metabolism.


- Metabolic efficiency: +1
- Archite capsules: +1

- Effects:
	* Max nutrition x200%
	* Digestion +20%
	* Disables poisoning from genes: bloodeater, rechargeable, overrided stomach, etc.
	* Immune to food poisoning.

- Immune to:
	* Gut worms

- Mood:
	* Removes: Ate raw food: -7

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
## Photosynthetic metabolism
defName: `WVC_Dustogenic_Metabolism` | geneClass: `WVC_XenotypesAndGenes.Gene_Photosynthesis`

> Carriers of this gene can photosynthesize nutrients from sunlight, but obtain significantly less nutrients from food.


- Takes effect after age: 3

- Complexity: +2
- Metabolic efficiency: +6

- Effects:
	* Max nutrition +0.5
	* While in sunlight, slowly replenishes hunger bar.
	* Any non-nudist clothing blocks this effect.
	* Decreases the nutritional value of consumed food by 30%

- Mood:
	* Removes: Want {TITLE_label}-specific apparel: -4

**Selection weight (Genepack chance)**: 0.09% or 0.0009

**In use by**:
 - [Bloodeater](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#bloodeater)
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Super stomach
defName: `WVC_SuperStomach` | geneClass: `WVC_XenotypesAndGenes.Gene_SuperMetabolism`

> Carriers of this gene receive more nutrients when ingesting, and they can get full from almost anything.


- Complexity: +3
- Metabolic efficiency: -3

- Effects:
	* Increases nutrition received from food by 5 times.
	* Disables poisoning from genes: bloodeater, rechargeable, overrided stomach, etc.
	* Immune to food poisoning.

- Immune to:
	* Gut worms

- Mood:
	* Removes: Ate raw food: -7
	* Removes: Ate low-class food: -8

**Selection weight (Genepack chance)**: 0.025% or 0.00025
## Healing stomach
defName: `WVC_HealingStomach` | geneClass: `WVC_XenotypesAndGenes.Gene_HealingStomach`

> Carriers of this gene have archites that synthesize nutrients during the regeneration.


- Complexity: +3
- Archite capsules: +1

- Effects:
	* Slowly regenerates wounds regardless of the pawn's healing factor.
	* For each wound and each regenerated point, replenishes the hunger bar by 0.01

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Chimerkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#chimerkin)
## Arrested study
defName: `WVC_NoLearning` | geneClass: `WVC_XenotypesAndGenes.Gene_BackstoryChanger`

> Carriers of this gene have deficient long-term memories and don't understand new ideas. They cannot learn new skills and knowledge.


- Complexity: +1
- Metabolic efficiency: +6

- Effects:
	* Global learning factor x1%

**Selection weight (Genepack chance)**: 0.172% or 0.00172
## Meaningless study
defName: `WVC_Learning_ExtremeSlow` | geneClass: `WVC_XenotypesAndGenes.Gene_BackstoryChanger`

> Carriers of this gene have deficient long-term memories and don't understand new ideas. They practically cannot learn new skills and knowledge.


- Complexity: +1
- Metabolic efficiency: +4

- Effects:
	* Global learning factor x20%

**Selection weight (Genepack chance)**: 0.172% or 0.00172

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
## Stubborn study
defName: `WVC_Learning_SlowNoSkillDecay` | geneClass: `WVC_XenotypesAndGenes.Gene_Learning`

> Carriers of this gene have deficient long-term memories and don't understand new ideas. But if they manage to learn something, they do not forget it.


- Complexity: +1
- Metabolic efficiency: +1

- Suppressed traits:
	* Too smart
	* Fast learner
	* Slow learner

- Effects:
	* Global learning factor x40%
	* Skills do not lose levels.

- Immune to:
	* Dementia
	* Alzheimer's

**Selection weight (Genepack chance)**: 0.172% or 0.00172
## No skill loss
defName: `WVC_MechaAI_Base` | geneClass: `WVC_XenotypesAndGenes.Gene_Learning`

> Carriers of this gene never forget their skills.


- Complexity: +1
- Archite capsules: +1

- Effects:
	* Skills do not lose levels.

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Experience equalizer
defName: `WVC_ExpEqualizer` | geneClass: `WVC_XenotypesAndGenes.Gene_ExpEqualizer`

> Carriers of this gene have archites that average out the experience gained through passive mini-simulations and special brain stimulation.


- Complexity: +2
- Archite capsules: +1

- Effects:
	* Every few hours, transfers 10%  of experience from the highest skill to the lowest.

**Selection weight (Genepack chance)**: 0.12% or 0.0012
## Telepath study
defName: `WVC_Learning_Telepath` | geneClass: `WVC_XenotypesAndGenes.Gene_LearningTelepath`

> Carriers of this gene are unable to learn on their own; instead, they gain skills from the experiences of those around them.


- Complexity: +1
- Archite capsules: +1

- Suppressed traits:
	* Too smart
	* Fast learner
	* Slow learner

- Effects:
	* Global learning factor x1%
	* Every 1-2 days, the carrier gains experience relative to the experience of other pawns in the colony.
	* The target can be any psi-sensitive pawn.
	* The carrier receives 20% experience from each skill of the target.
	* If the carrier's skill level is higher than, equal to, or 1 level lower than the target's skill level, no experience will be gained.
	* Aptitude is taken into account for the carrier, but not for the target.

**Selection weight (Genepack chance)**: 0.122% or 0.00122

**In use by**:
 - [Lilif](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#lilif)
## Stasis study
defName: `WVC_Learning_Stasis` | geneClass: `WVC_XenotypesAndGenes.Gene_Trait`

> Carriers of this gene cannot learn skills, but they also do not lose their knowledge of them.


- Complexity: +1
- Metabolic efficiency: -1
- Archite capsules: +1

- Forced traits:
	* Perfect memory

- Effects:
	* Global learning factor x0%

**Selection weight (Genepack chance)**: 0.172% or 0.00172

**In use by**:
 - [Mechamata](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechamata)
 - [Sacrifice](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sacrifice)
## Cyclically self-learning
defName: `WVC_CyclicallySelfLearning` | geneClass: `WVC_XenotypesAndGenes.Gene_CyclicallySelfLearning`

> Carriers of this gene have archites that cyclically improve the carriers' skills by creating complex simulations in their minds of possible situations in which they could be used.


- Complexity: +1
- Archite capsules: +3

- Effects:
	* Global learning factor x1%
	* Every 2 days increases the experience of one random skill by 60%.
	* Skills related to passion have a higher priority regardless of aptitudes.

**Selection weight (Genepack chance)**: 0.122% or 0.00122

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Sound analyzer
defName: `WVC_MecaBodyParts_Ear` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that enhance hearing and, by analyzing sounds, help carriers navigate even in complete darkness.


- Archite capsules: +1

- Effects:
	* Global work speed +12%
	* Hearing +5%
	* Work speed is unaffected by darkness.

- Immune to:
	* Hearing loss

- Mood:
	* Removes: Darkness: -5

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Visual analyzer
defName: `WVC_MecaBodyParts_Eye` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that significantly enhance their vision.


- Archite capsules: +1

- Effects:
	* Global work speed +12%
	* Sight +5%
	* Work speed is unaffected by darkness.

- Immune to:
	* Cataract

- Mood:
	* Removes: Darkness: -5

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Chemical analyzer
defName: `WVC_MecaBodyParts_Nose` | geneClass: `Verse.Gene`

> Carriers of this gene have archites that enhance their sense of smell and analyze surrounding odors.


- Archite capsules: +1

- Effects:
	* Food poison chance x0%
	* Global work speed +5%
	* Work speed is unaffected by darkness.

- Mood:
	* Removes: Darkness: -5

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
## Shared metabolism
defName: `WVC_SharedMetabolism` | geneClass: `WVC_XenotypesAndGenes.Gene_SharedMetabolism`

> Carriers of this gene have archites that connect with other carriers of this gene via micro skip gates and jointly improve the carriers' metabolism.


- Archite capsules: +1

- Effects:
	* The metabolism of this gene depends on the total metabolism of pawns with this gene divided by their number.

**Selection weight (Genepack chance)**: 0.025% or 0.00025

**In use by**:
 - [Deadcat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#deadcat)
 - [Leper](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#leper)
## Parthenogenesis
defName: `WVC_Dustogenic_ImmaculateConception` | geneClass: `WVC_XenotypesAndGenes.Gene_Parthenogenesis`

> Carriers of this gene do not require a partner for reproduction. Pregnancy occurs only at the request of the mother.

Tip: Use the genes settings gizmo to control the gene.


- Takes effect after age: 13

- Complexity: +3
- Archite capsules: +1

- Effects:
	* Allows to start pregnancy at any time.
	* Childs always receive all mother germline genes.
	* Birth quality offset: +10%

**Selection weight (Genepack chance)**: 0.09% or 0.0009

**In use by**:
 - [Feathered](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#feathered)
## Savant
defName: `WVC_GeneSavant` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene has an exceptional condition. The brain has developed extreme abilities in some areas, while losing the ability to speak.


- Complexity: +1
- Metabolic efficiency: +2


**Selection weight (Genepack chance)**: 0.22% or 0.0022
## Darkness adaptation
defName: `WVC_DarknessExposure` | geneClass: `WVC_XenotypesAndGenes.Gene_DarknessExposure`

> Carriers of this gene have a special organ that reacts to unnatural darkness. When exposed to darkness for a long time, it begins to produce a special smell that repels creatures hiding in it.


- Complexity: +1
- Archite capsules: +1

- Effects:
	* Grants immunity to damage from darkness exposure.

- Mood:
	* Removes: Swallowed by darkness: -10

**Selection weight (Genepack chance)**: 0.022% or 0.00022

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
## Inhuman
defName: `WVC_Inhumanized` | geneClass: `WVC_XenotypesAndGenes.Gene_Inhumanized`

> Carriers of this gene are dominated by the psychic patterns of the void. They are completely disconnected from human concerns of family, friendship, and love. Their experience of reality is distant and muted, guided by the psychic rhythm of a dark hyperintelligence.


- Complexity: +1


**Selection weight (Genepack chance)**: 0.022% or 0.00022

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Rehuman
defName: `WVC_Rehumanized` | geneClass: `WVC_XenotypesAndGenes.Gene_Inhumanized_Switch`

> Carriers of this gene are able to accept the psychic patterns of the void or cut them off at will.

Tip: Use the genes settings gizmo to control the gene.


- Archite capsules: +1

- Effects:
	* Allows to inhumanize/rehumanize at any time.

**Selection weight (Genepack chance)**: 0.002% or 2E-05

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Dangerous cell instability
defName: `WVC_AgeDebuff_Timeless` | geneClass: `Verse.Gene`

> Carriers of this gene need much less metabolic energy to stay alive, at the cost of greatly-reduced stability in their cell-replication machinery.


- Complexity: +1
- Metabolic efficiency: +6

- Effects:
	* Lifespan factor x40%
	* Cancer rate factor x700%
	* Immunity gain speed x88%

**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Super endurance
defName: `WVC_MecaBodyParts_Spine` | geneClass: `Verse.Gene`

> Carriers of this gene have strong skeletal structure.


- Complexity: +2
- Metabolic efficiency: -1

- Effects:
	* Carrying capacity x150%
	* Armor - Blunt +15.0%

**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Lightweight
defName: `WVC_MecaBodyParts_Leg` | geneClass: `Verse.Gene`

> Carriers of this gene have a lighter body than baseliners.


- Complexity: +2
- Metabolic efficiency: -1

- Effects:
	* Meat amount x80%
	* Leather amount x80%
	* Mass x80%
	* Move speed +0.10

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ferrkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ferrkind)
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
 - [Metalkin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#metalkin)
 - [Rustkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#rustkind)
## Ghoul metabolism
defName: `WVC_ResurgentCells_AnomalyStability` | geneClass: `WVC_XenotypesAndGenes.Gene_GhoulMetabolism`

> Carriers of this gene have an increased metabolism, but upon death they turn into ghouls.


- Takes effect after age: 13

- Complexity: +2
- Metabolic efficiency: +4
- Archite capsules: +1

- Effects:
	* Fertility x120%
	* Immunity gain speed x120%
	* Carriers of this gene turn into ghouls upon death.

**Selection weight (Genepack chance)**: 0.02% or 0.0002

**In use by**:
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Very weak hands
defName: `WVC_AgeDebuff_Manipulation` | geneClass: `Verse.Gene`

> Carriers of this gene have very weak hands, which makes it difficult for them to cope with all manual work.


- Complexity: +1
- Metabolic efficiency: +3

- Effects:
	* Manipulation x50%

**Selection weight (Genepack chance)**: 0.025% or 0.00025
## Extreme weak hands
defName: `WVC_AgeDebuff_Armless` | geneClass: `Verse.Gene`

> Carriers of this gene have very weak hands, which makes it difficult for them to cope with all manual work.


- Complexity: +1
- Metabolic efficiency: +6

- Effects:
	* Manipulation x10%

**Selection weight (Genepack chance)**: 0.025% or 0.00025
## Tentacle hands
defName: `WVC_TentacleHands` | geneClass: `Verse.Gene`

> Carriers of this gene have flexible, tentacle-like fingers that they can dexterously manipulate.


- Complexity: +1
- Metabolic efficiency: -2

- Effects:
	* Manipulation x120%

**Selection weight (Genepack chance)**: 0.08% or 0.0008

**In use by**:
 - [Fleshkind](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#fleshkind)
## Archite claws
defName: `WVC_MecaBodyParts_Claws` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene grow sharp claws that can serve as natural weapons.


- Complexity: +2
- Metabolic efficiency: -2
- Archite capsules: +1


**Selection weight (Genepack chance)**: 0.05% or 0.0005
## Kitty claws
defName: `WVC_NaturalBodyParts_Claws` | geneClass: `WVC_XenotypesAndGenes.Gene_AddOrRemoveHediff`

> Carriers of this gene grow sharp claws that can serve as natural weapons.


- Complexity: +2
- Metabolic efficiency: -1


**Selection weight (Genepack chance)**: 0.22% or 0.0022

**In use by**:
 - [Sandycat](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#sandycat)
## Bioferrite tentacles
defName: `WVC_BioferriteGrowths` | geneClass: `WVC_XenotypesAndGenes.Gene_Spawner`

> Carriers of this gene have bioferrite tentacles all over their bodies, which peel off over time, and then new ones grow.


- Complexity: +1
- Metabolic efficiency: -2
- Archite capsules: +1

- Effects:
	* Flammability x120%
	* Melee damage factor +2%
	* Armor - Sharp +11.0%
	* Armor - Blunt +6.0%
	* Manipulation +2%
	* Spawns 32 (xMet) biofferite every 8 days.

**Selection weight (Genepack chance)**: 0.02% or 0.0002
## Sandstone molt
defName: `WVC_StoneChunkSpawner_Sandstone` | geneClass: `WVC_XenotypesAndGenes.Gene_Spawner`

> Carriers of this gene have tough and rough skin, causing the carrier to shed in stone chunks.


- Takes effect after age: 3

- Complexity: +2

- Effects:
	* Golembond +6.0
	* Spawns stonechunk every 10-15 days.

**Selection weight (Genepack chance)**: 0.41% or 0.0041
## Slate molt
defName: `WVC_StoneChunkSpawner_Slate` | geneClass: `WVC_XenotypesAndGenes.Gene_Spawner`

> Carriers of this gene have tough and rough skin, causing the carrier to shed in stone chunks.


- Takes effect after age: 3

- Complexity: +2

- Effects:
	* Golembond +6.0
	* Spawns stonechunk every 10-15 days.

**Selection weight (Genepack chance)**: 0.41% or 0.0041
## Marble molt
defName: `WVC_StoneChunkSpawner_Marble` | geneClass: `WVC_XenotypesAndGenes.Gene_Spawner`

> Carriers of this gene have tough and rough skin, causing the carrier to shed in stone chunks.


- Takes effect after age: 3

- Complexity: +2

- Effects:
	* Golembond +6.0
	* Spawns stonechunk every 10-15 days.

**Selection weight (Genepack chance)**: 0.41% or 0.0041
## Limestone molt
defName: `WVC_StoneChunkSpawner_Limestone` | geneClass: `WVC_XenotypesAndGenes.Gene_Spawner`

> Carriers of this gene have tough and rough skin, causing the carrier to shed in stone chunks.


- Takes effect after age: 3

- Complexity: +2

- Effects:
	* Golembond +6.0
	* Spawns stonechunk every 10-15 days.

**Selection weight (Genepack chance)**: 0.41% or 0.0041
## Granite molt
defName: `WVC_StoneChunkSpawner_Granite` | geneClass: `WVC_XenotypesAndGenes.Gene_Spawner`

> Carriers of this gene have tough and rough skin, causing the carrier to shed in stone chunks.


- Takes effect after age: 3

- Complexity: +2

- Effects:
	* Golembond +6.0
	* Spawns stonechunk every 10-15 days.

**Selection weight (Genepack chance)**: 0.41% or 0.0041
## Pack mentality
defName: `WVC_PackMentality` | geneClass: `WVC_XenotypesAndGenes.Gene_PackMentality`

> Carriers of this gene are capable of forming tightly knit communities, and become happier the stronger their community is.


- Complexity: +1
- Metabolic efficiency: -1

- Effects:
	* Each pawn with this gene get a +50 to opinion about carriers of this gene.
	* Each carrier get a bonus to mood, the size of which is the number of pawns in the pack.

**Selection weight (Genepack chance)**: 0.1% or 0.001

# Aptitudes - archite and overbalanced
## Great equalizer
defName: `WVC_Aptitudes_GreatEqualizer` | geneClass: `Verse.Gene`

> Carriers of this gene have archites which nullify all aptitudes. Aptitude acts like an offset on skill level.


- Archite capsules: +1

- Effects:
	* Conflicts with all aptitudes.

**Selection weight (Genepack chance)**: 0.025% or 0.00025

# Aptitudes - pattern
## Pattern aptitude (green)
defName: `WVC_MechaAI_FirmwareGreenMachine` | geneClass: `Verse.Gene`

> Carriers of this gene have a predetermined pattern aptitude. Pattern aptitude acts like an offset on all skills, giving significant advantages in some skills and disadvantages in others. Does not affect passion.


- Complexity: +2
- Archite capsules: +1

- Aptitudes:
	* Construction -12
	* Intellectual -16
	* Crafting -6
	* Artistic -16
	* Mining -4
	* Shooting -12
	* Melee -12
	* Plants +12
	* Cooking +6
	* Animals +12
	* Social +12
	* Medical +6


**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Pattern aptitude (war)
defName: `WVC_MechaAI_FirmwareWarMachine` | geneClass: `Verse.Gene`

> Carriers of this gene have a predetermined pattern aptitude. Pattern aptitude acts like an offset on all skills, giving significant advantages in some skills and disadvantages in others. Does not affect passion.


- Complexity: +2
- Archite capsules: +1

- Aptitudes:
	* Construction -8
	* Intellectual -16
	* Crafting -14
	* Artistic -18
	* Mining +12
	* Shooting +16
	* Melee +16
	* Plants -4
	* Cooking -6
	* Animals -2
	* Social -12
	* Medical +6


**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Pattern aptitude (rogue)
defName: `WVC_MechaAI_FirmwareRogueMachine` | geneClass: `Verse.Gene`

> Carriers of this gene have a predetermined pattern aptitude. Pattern aptitude acts like an offset on all skills, giving significant advantages in some skills and disadvantages in others. Does not affect passion.


- Complexity: +2
- Archite capsules: +1

- Aptitudes:
	* Construction -6
	* Intellectual +4
	* Crafting -4
	* Artistic -18
	* Mining -10
	* Shooting 0
	* Melee +8
	* Plants -6
	* Cooking -6
	* Animals -6
	* Social +8
	* Medical +6


**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Duplicator](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#duplicator)
## Pattern aptitude (propaganda)
defName: `WVC_MechaAI_FirmwarePropagandaMachine` | geneClass: `Verse.Gene`

> Carriers of this gene have a predetermined pattern aptitude. Pattern aptitude acts like an offset on all skills, giving significant advantages in some skills and disadvantages in others. Does not affect passion.


- Complexity: +2
- Archite capsules: +1

- Aptitudes:
	* Construction -14
	* Intellectual +12
	* Crafting -6
	* Artistic -18
	* Mining -16
	* Shooting -12
	* Melee -6
	* Plants -2
	* Cooking +6
	* Animals +2
	* Social +18
	* Medical +6


**Selection weight (Genepack chance)**: 0.125% or 0.00125
## Pattern aptitude (mechanitor)
defName: `WVC_MechaAI_FirmwareMechanitorMachine` | geneClass: `Verse.Gene`

> Carriers of this gene have a predetermined pattern aptitude. Pattern aptitude acts like an offset on all skills, giving significant advantages in some skills and disadvantages in others. Does not affect passion.


- Complexity: +2
- Archite capsules: +1

- Aptitudes:
	* Construction +8
	* Intellectual +6
	* Crafting +14
	* Artistic -6
	* Mining -16
	* Shooting +6
	* Melee +6
	* Plants -12
	* Cooking -12
	* Animals -14
	* Social -16
	* Medical +6


**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Mechakin](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#mechakin)
## Pattern aptitude (shapeshifter)
defName: `WVC_PatternAptitude_Shapeshifter` | geneClass: `Verse.Gene`

> Carriers of this gene have a predetermined pattern aptitude. Pattern aptitude acts like an offset on all skills, giving significant advantages in some skills and disadvantages in others. Does not affect passion.


- Complexity: -5
- Metabolic efficiency: +8
- Archite capsules: +1

- Aptitudes:
	* Construction -6
	* Intellectual -6
	* Crafting -6
	* Artistic -6
	* Mining -6
	* Shooting -6
	* Melee -6
	* Plants -6
	* Cooking -6
	* Animals -6
	* Social -6
	* Medical -6

- Effects:
	* Scarifier scars +4.0

**Selection weight (Genepack chance)**: 0.125% or 0.00125

**In use by**:
 - [Ashen](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#ashen)
## Pattern aptitude (creator)
defName: `WVC_MechaAI_FirmwareCreatorMachine` | geneClass: `Verse.Gene`

> Carriers of this gene have a predetermined pattern aptitude. Pattern aptitude acts like an offset on all skills, giving significant advantages in some skills and disadvantages in others. Does not affect passion.


- Complexity: +2
- Archite capsules: +1

- Aptitudes:
	* Construction +8
	* Intellectual +16
	* Crafting +14
	* Artistic +4
	* Mining -16
	* Shooting -10
	* Melee -6
	* Plants -10
	* Cooking -6
	* Animals -14
	* Social -16
	* Medical +6


**Selection weight (Genepack chance)**: 0.125% or 0.00125