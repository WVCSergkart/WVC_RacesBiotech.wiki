# Compatibility Filter
A special def that is needed for compatibility with other mods.

```
  <WVC_XenotypesAndGenes.XenotypesAndGenesListDef>
	<defName>AnyDefName</defName>
	<!-- Keywords that allow you to filter out defNames of xenotypes. -->
	<!-- Xenotypes containing these words will not spawn in serums. Any string -->
	<blackListedXenotypesForSerums>
		<li>Baseliner</li>
	</blackListedXenotypesForSerums>
	<!-- List of xenotypes that can be in the resurrection serum. Any xenotype defs -->
	<!-- It is combined with the usual list, it is only necessary to determine which of the prohibited xenotypes are allowed specifically for these purposes. -->
	<whiteListedXenotypesForResurrectorSerums>
		<!-- <li>WVC_Undead</li> -->
	</whiteListedXenotypesForResurrectorSerums>
	<!-- Xenotypes for xenotype filter. Needed to determine default xenotypes for serums. Any string -->
	<!-- In addition to this filter, there are several more filtering stages.  -->
	<!-- All of them are in C# code and cannot be changed via XML. However, this filter takes precedence. -->
	<whiteListedXenotypesForFilter>
		<!-- <li>Pigskin</li> -->
	</whiteListedXenotypesForFilter>
	<!-- List of backstories that will not be overridden by the backstory changer. Required backstory defNames -->
	<blackListedBackstoryForChanger>
		<!-- <li>Colonist</li> -->
	</blackListedBackstoryForChanger>
	<!-- Undead gene does not work in the presence of these hediffs. Required hediff defNames -->
	<hediffsThatPreventUndeadResurrection>
		<!-- <li>ResurrectionSickness</li> -->
	</hediffsThatPreventUndeadResurrection>
	<!-- Words that should not be in the defName of Mechanoids. Used to random summon mechanoids. Required any string -->
	<mechDefNameShouldNotContain>
		<!-- <li>Zombie_</li> -->
	</mechDefNameShouldNotContain>
	<!-- Work only for WVC -XaG CompSpawnSubplant. Required thing defNames -->
	<!-- WVC_XenotypesAndGenes.CompSpawnOnDeath_Subplants or WVC_XenotypesAndGenes.CompSpawnSubplantDuration -->
	<plantsToNotOverwrite_SpawnSubplant>
		<!-- <li>GauranlenTree</li> -->
	</plantsToNotOverwrite_SpawnSubplant>
  </WVC_XenotypesAndGenes.XenotypesAndGenesListDef>
```

# `GeneExtension_General`
Mod extension
```
<li Class="WVC_XenotypesAndGenes.GeneExtension_General">
	<canBePredatorPrey>true</canBePredatorPrey>
</li>
```

`<canBePredatorPrey>true</canBePredatorPrey>` - if `false`, then animals will not be able to hunt the carrier of the gene.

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

# Furskin is skin
Allows you to create a furskin gene with visible tattoos and a mask.

Please note that the "Disable mecha/node/rune/stone(skin) graphic" option disables this mechanic.

```
  <modExtensions>
	<li Class="WVC_XenotypesAndGenes.GeneExtension_Graphic">
		<furIsSkin>true</furIsSkin>
		<furIsSkinWithHair>false</furIsSkinWithHair>
	</li>
  </modExtensions>
```

`furIsSkin` - If true, then the furskin will replace the pawn skin.

`furIsSkinWithHair` - If true, then the furskin will replace the pawn skin and use a mask. Red for skin color, green for hair color.

```
  <FurDef>
	<defName>WVC_StoneSkin</defName>
	<bodyTypeGraphicPaths>
	  <Male>WVC/Bodies/StoneGene_Body/Naked_Male</Male>
	  <Female>WVC/Bodies/StoneGene_Body/Naked_Female</Female>
	  <Hulk>WVC/Bodies/StoneGene_Body/Naked_Hulk</Hulk>
	  <Fat>WVC/Bodies/StoneGene_Body/Naked_Fat</Fat>
	  <Thin>WVC/Bodies/StoneGene_Body/Naked_Thin</Thin>
	  <Child>Things/Pawn/Humanlike/Bodies/Naked_Child</Child>
	  <Baby>Things/Pawn/Humanlike/Bodies/Naked_Child</Baby>
	</bodyTypeGraphicPaths>
	<modExtensions>
		<li Class="WVC_XenotypesAndGenes.GeneExtension_Graphic">
			<furIsSkin>true</furIsSkin>
		</li>
	</modExtensions>
  </FurDef>
```

# `Gene_Spawner`
Allows you to create a spawner gene for any item.
```
  <GeneDef>
	<defName>SteelSpawner</defName>
	<label>steel spawner</label>
	<description>Spawn steel.</description>
	<geneClass>WVC_XenotypesAndGenes.Gene_Spawner</geneClass>
	<iconPath>WVC/UI/Genes/Gene_Spawner</iconPath>
	<customEffectDescriptions>
		<li>Spawns steel every (*DateTime)2-3 days(/DateTime).</li>
		<li>Stack count increases or decreases relative to metabolism.</li>
	</customEffectDescriptions>
	<exclusionTags>
	  <li>ResourceSpawner</li>
	</exclusionTags>
	<modExtensions>
		<li Class="WVC_XenotypesAndGenes.GeneExtension_Spawner">
			<thingDefToSpawn>Steel</thingDefToSpawn>
			<stackCount>22</stackCount>
			<spawnIntervalRange><min>120000</min><max>360000</max></spawnIntervalRange>
		</li>
	</modExtensions>
  </GeneDef>
```

# ThrallDef

The thrall mechanic allows the player to transform corpses into obedient servants of the colony.

New types of thralls can be easily added via ThrallDef.

```
  <WVC_XenotypesAndGenes.ThrallDef>
	<defName>NewThrall</defName>
	<label>thrall</label>
	<description>Information specifically about this thrall.</description>
	<generalDesc>General information about thralls.</generalDesc>
	<xenotypeIconDef>WVC_Thrall_x1c</xenotypeIconDef>
	<genes>
		<li>WVC_GauntSkin</li>
		<li>Hair_DarkBlack</li>
		<li>WVC_SkinColor_Granite</li>
		<li>WVC_SkinColor_Limestone</li>
		<li>WVC_SkinColor_Marble</li>
		<li>WVC_SkinColor_Slate</li>
		<li>WVC_GeneSavant</li>
		<li>ToxicEnvironmentResistance_Total</li>
		<li>Aggression_DeadCalm</li>
		<li>WVC_NoLearning</li>
		<li>WVC_PredatorPrey_NotTasty</li>
	</genes>
  </WVC_XenotypesAndGenes.ThrallDef>
```