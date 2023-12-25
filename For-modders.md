# `GeneExtension_General`
## General
```
<li Class="WVC_XenotypesAndGenes.GeneExtension_General">
	<canBePredatorPrey>true</canBePredatorPrey>
	<noSkillDecay>false</noSkillDecay>
	<geneIsAngelBeauty>false</geneIsAngelBeauty>
	<inheritableGeneDefs>
	  <li>PerfectImmunity</li>
	  <li>DiseaseFree</li>
	</inheritableGeneDefs>
</li>
```

`<canBePredatorPrey>true</canBePredatorPrey>` - if `false`, then animals will not be able to hunt the carrier of the gene.

`<noSkillDecay>false</noSkillDecay>` - if `true`, then the carrier of the gene does not lose skills.

`<geneIsAngelBeauty>false</geneIsAngelBeauty>` - if `true` then all psi-sensitive pawns receive +500 opinions about gene carrier.

## Gene stats inheritance
Mod extension
```
<li Class="WVC_XenotypesAndGenes.GeneExtension_General">
	<inheritableGeneDefs>
	  <li>PerfectImmunity</li>
	  <li>DiseaseFree</li>
	</inheritableGeneDefs>
</li>
```
allows genes to inherit different stats from other genes.

For example, the "Perfect senescent" gene inherits immunity from the vanilla "Perfect immunity" and "Non-senescent" genes.

![inheritableGeneDefs1_v0](https://github.com/WVCSergkart/WVC_RacesBiotech/assets/114881826/b2517dbf-30f6-4634-814a-ad3957b702d2)

Currently inherited: `exclusionTags`, `makeImmuneTo`, `hediffGiversCannotGive`, `suppressedTraits`, `forcedTraits`, `conditionalStatAffecters`, `statFactors`, `statOffsets`, `symbolPack`.

# `GeneExtension_Background`
Allows you to set a custom background for genes. Bypasses the VEF hardcode.

![Background1_v0](https://github.com/WVCSergkart/WVC_RacesBiotech/assets/114881826/4bce66d6-36fa-4dd3-ad1f-8241189cb93f)

```
<li Class="WVC_XenotypesAndGenes.GeneExtension_Background">
	<backgroundPathEndogenes>WVC/UI/Genes/GeneBackground_Endogene</backgroundPathEndogenes>
	<backgroundPathXenogenes>WVC/UI/Genes/GeneBackground_Xenogene</backgroundPathXenogenes>
	<backgroundPathEndoArchite>WVC/UI/Genes/GeneBackground_ArchiteGene</backgroundPathEndoArchite>
	<backgroundPathXenoArchite>WVC/UI/Genes/GeneBackground_XenoArchiteGene</backgroundPathXenoArchite>
</li>
```

# Serums
There are two variants of XenotypeForcer:

`CompProperties_UseEffect_XenotypeForcer `- Basic, in the mod it is used when generating serums.

`CompProperties_UseEffect_XenotypeForcer_II `- Random, used only for a few serums.

## Basic

`<xenotypeForcerType>Base</xenotypeForcerType>`

Can have one of 4 values, each of which is responsible for how the xenotype will be applied.

* Base
* Hybrid
* Custom
* CustomHybrid

**Base** - applies only one of the xenotypes, depending on whether it is inherited or not.

**Hybrid** - applies 2 xenotypes at once, necessarily of different heritability.

**Custom** - like Base only for custom xenotypes.

**CustomHybrid** - appropriately hybrid.

`<removeEndogenes>true</removeEndogenes>` and `<removeXenogenes>true</removeXenogenes>` - Responsible for whether genes will be removed before applying the xenotype.

`<xenotypeDef>Baseliner</xenotypeDef>` - The xenotype that will be applied. For the hybrid type, you can choose only 1 of the two xenotypes. The second one is always random. If not specified, a random one will be selected.

```
<li Class="WVC_XenotypesAndGenes.CompProperties_UseEffect_XenotypeForcer">
	<xenotypeForcerType>Base</xenotypeForcerType>
	<xenotypeDef>Baseliner</xenotypeDef>
	<removeEndogenes>true</removeEndogenes>
	<removeXenogenes>true</removeXenogenes>
</li>
```
## Random

`<xenotypeType>Base</xenotypeType>` - Type of xenotype, there are two of them. Basic and Archite.

* Base
* Archite

```
<li Class="WVC_XenotypesAndGenes.CompProperties_UseEffect_XenotypeForcer_II">
	<xenotypeType>Base</xenotypeType>
	<removeEndogenes>false</removeEndogenes>
	<removeXenogenes>true</removeXenogenes>
</li>
```

# Sub-Xenotype
Mechanics of hybrid sub-xenotypes.

A hybrid xenotype is created from several things.

From the vanilla double xenotype mechanics:
```
<doubleXenotypeChances>
	<WVC_Undead>1.0</WVC_Undead>
</doubleXenotypeChances>
```
And class: `Class="WVC_XenotypesAndGenes.SubXenotypeDef"`

```
  <XenotypeDef Class="WVC_XenotypesAndGenes.SubXenotypeDef">
	<defName>WVC_Featherdust</defName>
	<label>featherdust</label>
	<iconPath>WVC/UI/Mecha_Icons/Gene_DustAngel_v0</iconPath>
	<selectionWeight>0.7</selectionWeight>
        <doubleXenotypeChances>
	  <WVC_Undead>1.0</WVC_Undead>
        </doubleXenotypeChances>
	<!-- If any genes need to be removed, they can be listed here. -->
	<!-- The code is run in this order: double xenotype -> genes -> removeGenes -> endogenes -->
        <!-- removeGenes removes genes from the double xenotype -->
        <!-- Please note that if a gene is in removeGenes, it cannot be added to endogens -->
	<removeGenes>
		<li>WVC_RandomLearning</li>
		<li>WVC_RandomHands</li>
		<li>WVC_RandomWoundHealing</li>
		<li>WVC_RandomImmunity</li>
		<li>WVC_RandomMetabolism</li>
		<li>WVC_RandomMoveSpeed</li>
		<li>WVC_RandomPsychicAbility</li>
		<li>StrongStomach</li>
		<li>WVC_MildGeneticInstability</li>
		<li>WVC_AgeDebuff_Sterile</li>
		<li>WVC_SkinColor_Undead</li>
		<li>Hair_Grayless</li>
		<li>WVC_PatchSkin</li>
	</removeGenes>
	<!-- endogenes are always added to the germline -->
	<endogenes>
		<li>WVC_FeatherSkin</li>
		<li>WVC_BodySize_Small</li>
		<li>WVC_Pain_Extra</li>
		<li>WVC_Learning_SlowNoSkillDecay</li>
		<li>Skin_SheerWhite</li>
		<li>WVC_NaturalDisease_DiseaseFree</li>
		<li>WVC_NaturalImmunity_PerfectImmunity</li>
		<li>WVC_HeadBoneHorns</li>
	</endogenes>
	<!-- genes are always added to the xenogenes -->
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
	</genes>
  </XenotypeDef>
```

This is how the [Featherdust](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#featherdust) and [Resurgent](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Xenotypes#resurgent) xenotypes were created. Screenshots can be found above.