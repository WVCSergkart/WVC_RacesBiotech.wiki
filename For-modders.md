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
		<li>StrongStomach</li>
		<li>WVC_MildGeneticInstability</li>
		<li>WVC_AgeDebuff_Sterile</li>
		<li>WVC_SkinColor_Undead</li>
		<li>Hair_Grayless</li>
		<li>WVC_PatchSkin</li>
	</removeGenes>
	<!-- endogenes are always added to the germline of the main xenotype. -->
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
		<li>Aggression_HyperAggressive</li>