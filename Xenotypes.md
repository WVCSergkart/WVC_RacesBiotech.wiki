# Xenotypes
**Blankind** - Blankinds require very little food, but this is compensated by their increased sleepiness. They don't experience nervous breakdowns, but they can't do any work at all. They do not age and grow very fast, and their health is very poor. The only thing for which they can be suitable is for experiments.

**Mechakin** - Mechakins need a lot of food, can regrow lost limbs, have excellent armor, never experience a nervous breakdown, are immune to toxins, and have an innate mechlink. They are most often a sub-xenotype of the Blankinds and inherit many of their flaws from them. Most skills are practically not available to them and the best role for them is a combat mechanitor.

**Throwex** - Throwex needs a lot of food, they move fast, have the ability to put out emergency fires, and can also produce mechapacks. They are very poorly suited for combat and will be quite useful as crafters, gardeners or ideological leaders. They cannot reproduce normally and have a special ability to do so.

**Rogkind** - Rogkinds have gene that determine their strengths. Vitality, regeneration, psi abilities, hunger, etc. Their skills are largely fixed, for example, cooking is not their forte. They are not prone to disease, do not age, are vulnerable to the sun, are not tolerant of those who are different, and most importantly, they can reimplant their genes. They are also excellent fighters or psycasters.

**Runeex** - Runeex require very little food but a lot of sleep, they have good immunity and can never be in danger of food poisoning. They move very slowly and are completely useless in combat. But they have the ability to summon and control golems, which completely neutralize the weaknesses of the xenotype.

**Golemkind** - Golemkinds are very slow, eat very little, and can take a lot of damage. They are immune to most diseases, do not age, but have poor health regeneration and weak psi-sensitivity. Usually golemkinds are a sub-xenotype of Runeex, which rethinks the approach to controlling golems a bit.

**Undead** - Undead have 7 genes that are always randomized. Their hunger, immunity, movement speed, regeneration and work efficiency are always random. Common to all representatives is incredible fragility, they are very vulnerable in battle. All this is compensated by their partial immortality. They can also reanimate the dead by turning them into their own kind.

## Blankind
![Blankind](https://steamuserimages-a.akamaihd.net/ugc/2143209976949333158/83A0C114E830764EE36FE51C37F983EE53B1D724/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)
## Mechakin
![Mechakin](https://steamuserimages-a.akamaihd.net/ugc/2307595172314339240/D47D999F9996A2337099E5A2E9C2F9C6A9DACB87/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)
## Throwex
![Throwex](https://steamuserimages-a.akamaihd.net/ugc/2307595172314339918/59CBAA1ECED88A99F93CAC98AF535B5E203BC5FE/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)
## Rogkind
![Rogkind](https://steamuserimages-a.akamaihd.net/ugc/2143209976949337504/3654AF14957F00215C582FEF8E5B8D753EB38BC3/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)
## Runeex
![Runeex](https://steamuserimages-a.akamaihd.net/ugc/2307595172314339551/F067433AB438ECAE39A401061EBA2CFF4D890E46/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)
## Golemkind
![Golemkind](https://steamuserimages-a.akamaihd.net/ugc/2307595172314338930/15C7EB8B63854EAF1EAB8643F3E18C00D5E0E070/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)
## Undead
![Undead](https://steamuserimages-a.akamaihd.net/ugc/2143209976949339199/20C4ADAA8C055E23FD52538089DF542D0D4FBC23/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)
### Resurgent
![Resurgent](https://steamuserimages-a.akamaihd.net/ugc/2143209976949336956/CAA2BFDBB0D414543829CFC445D9210823F8136C/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)
### Featherdust
![Featherdust](https://steamuserimages-a.akamaihd.net/ugc/2143209976949334271/033D49116D2502F51F1B67F2AFFA38C3C14C519D/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)

## For modders
Mechanics of hybrid sub-xenotypes.

A hybrid xenotype is created from several things.

From the vanilla double xenotype mechanics:
```
<doubleXenotypeChances>
	<WVC_Undead>1.0</WVC_Undead>
</doubleXenotypeChances>
```
And gene: `WVC_XenotypesAndGenes_SubXenotypeShapeshifter`

You also need modExtension:
```
<modExtensions>
	<li Class="WVC_XenotypesAndGenes.XenotypeExtension_XenotypeShapeShift">
		<subXenotypeDef>WVC_DustAngel</subXenotypeDef>
	</li>
</modExtensions>
```

When added, a `WVC_XenotypesAndGenes_SubXenotypeShapeshifter` takes information about genes from the sub-xenotype. Removes unnecessary ones and adds necessary ones. But this only happens with endogens. Xenogens are added relative to the xenotype itself.

This is how the Featherdust and Resurgent xenotypes were created. Screenshots can be found above.

```
  <XenotypeDef ParentName="WVC_XenotypesAndGenes_UndeadSubXenotypes_Base">
	<defName>WVC_Featherdust</defName>
	<genes>
		<li>WVC_Dustogenic</li>
		<li>WVC_Dustogenic_WoundHealing</li>
		<li>WVC_Dustogenic_Ageless</li>
		<li>WVC_Dustogenic_Metabolism</li>
		<li>WVC_Dustogenic_Blesslink</li>
		<li>WVC_Dustogenic_AngelBeauty</li>
		<li>WVC_Dustogenic_GeneticStability</li>
		<li>WVC_Dustogenic_ImmaculateConception</li>
		<li>WVC_Dustogenic_Clotting</li>
		<li>WVC_Dustogenic_FeatherBlades</li>
		<li>WVC_Wings_FeatheredWings</li>
		<li>WVC_FamilyByBlood_Dustogenic</li>
		<li>WVC_Hands_Angel</li>
		<li>Aggression_HyperAggressive</li>
		<li>WVC_SlaveSuppression_Unruly</li>
		<!-- = -->
		<li>WVC_XenotypesAndGenes_SubXenotypeShapeshifter</li>
	</genes>
	<modExtensions>
		<li Class="WVC_XenotypesAndGenes.XenotypeExtension_XenotypeShapeShift">
			<subXenotypeDef>WVC_DustAngel</subXenotypeDef>
		</li>
	</modExtensions>
  </XenotypeDef>

  <WVC_XenotypesAndGenes.SubXenotypeDef ParentName="WVC_XenotypesAndGenes_SubXenotypeDef_Undead">
	<defName>WVC_DustAngel</defName>
	<selectionWeight>0.7</selectionWeight>
	<!-- If any genes need to be removed, they can be listed here. -->
	<!-- The code is run in this order: removeGenes -> endogenes -> xenogenes -->
	<removeGenes>
		<li>WVC_RandomLearning</li>
		<li>WVC_RandomHands</li>
		<li>WVC_RandomWoundHealing</li>
		<li>WVC_RandomImmunity</li>
		<li>WVC_RandomMetabolism</li>
		<li>WVC_RandomMoveSpeed</li>
		<li>WVC_RandomPsychicAbility</li>
		<!-- = -->
		<li>StrongStomach</li>
		<!-- <li>ToxResist_Total</li> -->
		<li>WVC_MildGeneticInstability</li>
		<li>WVC_AgeDebuff_Sterile</li>
		<li>WVC_SkinColor_Undead</li>
		<li>Hair_Grayless</li>
		<li>WVC_PatchSkin</li>
	</removeGenes>
	<!-- endogenes are always added to the germline of the main xenotype. -->
	<endogenes>
		<!-- <li>WVC_ToxResist_Total</li> -->
		<li>WVC_FeatherSkin</li>
		<li>WVC_BodySize_Small</li>
		<!-- <li>WVC_SameBloodSameXenotype</li> -->
		<li>WVC_Pain_Extra</li>
		<li>WVC_Learning_SlowNoSkillDecay</li>
		<li>Skin_SheerWhite</li>
		<li>WVC_NaturalDisease_DiseaseFree</li>
		<li>WVC_NaturalImmunity_PerfectImmunity</li>
		<li>WVC_HeadBoneHorns</li>
	</endogenes>
	<!-- Xenogenes currently used for information only. -->
	<xenogenes>
		<li>WVC_Dustogenic</li>
		<li>WVC_Dustogenic_WoundHealing</li>
		<li>WVC_Dustogenic_Ageless</li>
		<li>WVC_Dustogenic_Metabolism</li>
		<li>WVC_Dustogenic_Blesslink</li>
		<li>WVC_Dustogenic_AngelBeauty</li>
		<li>WVC_Dustogenic_GeneticStability</li>
		<li>WVC_Dustogenic_ImmaculateConception</li>
		<li>WVC_Dustogenic_Clotting</li>
		<li>WVC_Dustogenic_FeatherBlades</li>
		<li>WVC_Wings_FeatheredWings</li>
		<li>WVC_FamilyByBlood_Dustogenic</li>
		<li>WVC_Hands_Angel</li>
		<!-- = -->
		<li>Aggression_HyperAggressive</li>
		<li>WVC_SlaveSuppression_Unruly</li>
	</xenogenes>
  </WVC_XenotypesAndGenes.SubXenotypeDef>
```