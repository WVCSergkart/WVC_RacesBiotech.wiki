# Compatibility Filter
A special def that is needed for compatibility with other mods.

```xml
  <WVC_XenotypesAndGenes.XenotypesAndGenesListDef>
	<defName>NewListDef</defName>
	<!-- List of backstories that will not be overridden by the backstory changer. Required backstory defNames -->
	<blackListedBackstoryForChanger>
	  <!-- <li>Newborn7999999</li> -->
	</blackListedBackstoryForChanger>
	<!-- Words that should not be in the defName of Mechanoids. Used to random summon mechanoids. Required any string -->
	<mechDefNameShouldNotContain>
	  <li>MYTESTMECH</li>
	</mechDefNameShouldNotContain>
	<!-- Work only for WVC -XaG CompSpawnSubplant. Required thing defNames -->
	<!-- WVC_XenotypesAndGenes.CompSpawnOnDeath_Subplants or WVC_XenotypesAndGenes.CompSpawnSubplantDuration -->
	<plantsToNotOverwrite_SpawnSubplant>
	  <!-- <li>Any_ThingDef</li> -->
	</plantsToNotOverwrite_SpawnSubplant>
	<!-- XaG genes that will work with mutants. Required any GeneDefs -->
	<anomalyXenoGenesExceptions>
	  <!-- <li>GeneDef</li> -->
	</anomalyXenoGenesExceptions>
	<!-- Ignored mutants. Required any MutantDefs -->
	<xenoGenesMutantsExceptions>
	  <!-- <li>MutantDef</li> -->
	</xenoGenesMutantsExceptions>
	<!-- Ignored dryad modes by dryad queen gene. Required any GauranlenTreeModeDefs -->
	<ignoredGauranlenTreeModeDefs>
	  <!-- <li>GauranlenTreeModeDef</li> -->
	</ignoredGauranlenTreeModeDefs>
	<!-- Xenotypes ignored by the mod's base filter.  -->
	<!-- Used to filter out xenotypes that are not xenotypes in the standard sense. -->
	<!-- Required any XenotypeDefs -->
	<devXenotypeDefs>
	  <!-- <li>XenotypeDef</li> -->
	</devXenotypeDefs>
	<!-- Required any GeneDefs. Used by Chimera gene for general human genes filter. -->
	<humanGeneDefs>
	  <!-- <li>GeneDef</li> -->
	</humanGeneDefs>
	<!-- Required any Android genes (string). Genes with these defNames will be considered flags for the filter. Pawns and xenotypes with these genes will not be considered humans. -->
	<androidGenes>
	  <!-- <li>VREA_SyntheticBody</li> -->
	  <!-- <li>PMP_PersonaMechanoid</li> -->
	</androidGenes>
	<!-- Hivemind geneDefs. Any string -->
	<hivemindGenes>
	  <!-- <li>MOD_SomeHivemindGeneDef</li> -->
	</hivemindGenes>
	<!-- Hivemind geneClasses. Any gene Type (Class) -->
	<hivemindGeneTypes>
	  <!-- <li>SomeMode.SomeGeneClass</li> -->
	</hivemindGeneTypes>
  </WVC_XenotypesAndGenes.XenotypesAndGenesListDef>
```

# Duplicator outcomes
Outcomes that can be added via xml.

Affects only [Duplicator gene](https://github.com/WVCSergkart/WVC_RacesBiotech/wiki/Genes-(WIP)#duplicator)

## Gene giver
A gene can only be obtained if the pawn does not have the gene and the gene's prerequisites have been met.

```xml
  <WVC_XenotypesAndGenes.DuplicatorOutcomeDef>
	<defName>MySpecialOutcomeGene</defName>
	<!-- currently not used -->
	<label>any label name</label>
	<!-- gene giver support any genes and can be used by xml modders -->
	<workerClass>WVC_XenotypesAndGenes.DuplicatorOutcome_GeneGiver</workerClass>
	<!-- this outcome chance (weight) -->
	<basicChance>0.5</basicChance>
	<!-- one is chosen at random from list -->
	<geneDefs>
	  <li>AnyGeneDef1</li>
	  <li>AnyGeneDef2</li>
	</geneDefs>
  </WVC_XenotypesAndGenes.DuplicatorOutcomeDef>
```