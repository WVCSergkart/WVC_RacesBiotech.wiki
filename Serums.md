# Serums
In total, the mod contains 4 types of possible xenotype serums. Basic, hybrid, custom and hybrid custom.

**Xenotype serum (_name_)** - This is a basic serum, it changes the xenotype in accordance with the one indicated in the name. If the xenotype is not inherited, then the germline is not overwritten and you can thus create a hybrid xenotype.

**Hybrid serum (_name_)** - This is a hybrid serum, hybrid serum give 2 xenotypes, for germline and xeno respectively. The name indicates a guaranteed xenotype.

**Xenotype serum (custom)** - This is a custom serum that gives a random xenotype that you have created yourself. Note that if there is no suitable xenotype, then the base serum rule will be used.

**Hybrid serum (custom)** - This is a hybrid serum that gives two xenotypes, for germline and for xenogenes. Xenotypes are selected from those that were created by you. Please note that two suitable xenotypes must exist at the same time. One is inheritable, the other is not.

Whether a xenotype is considered suitable is affected by the modlist and game version. Please note that when you change the modlist or update the game, be sure to re-save custom xenotypes.

_There are also several additional serums with slightly different mechanics:_

**Gene restoration serum** - After using the serum, it removes from the user the effect associated with the reimplantation of genes.

**Xenotype nullifier serum** - Removes all genes and resets the xenotype to the baseliner.

**Xenotype resurrector serum (any_xenotype)** - Resurrects a fresh human corpse and changes its xenotype. The xenotype is indicated in the name of the serum.

***

![SerumsPage](https://steamuserimages-a.akamaihd.net/ugc/2050874769600026319/CE440F3930A5DF48C989D7FA8F76FEB4BA65705A/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)

## For modders
There are two variants of XenotypeForcer:

`CompProperties_UseEffect_XenotypeForcer `- Basic, in the mod it is used when generating serums.

`CompProperties_UseEffect_XenotypeForcer_II `- Random, used only for a few serums.

### Basic

`<xenotypeForcerType>Base</xenotypeForcerType>`

Can have one of 4 values, each of which is responsible for how the xenotype will be applied.

* Base
* Hybrid
* Custom
* CustomHybrid

**Base **- applies only one of the xenotypes, depending on whether it is inherited or not.

**Hybrid **- applies 2 xenotypes at once, necessarily of different heritability.

**Custom **- like Base only for custom xenotypes.

**CustomHybrid **- appropriately hybrid.

`<removeEndogenes>true</removeEndogenes>` and `<removeXenogenes>true</removeXenogenes>` - Responsible for whether genes will be removed before applying the xenotype.

`<xenotypeDef>Baseliner</xenotypeDef>` - The xenotype that will be applied. For the hybrid type, you can choose only 1 of the two xenotypes. The second one is always random.

```
<li Class="WVC_XenotypesAndGenes.CompProperties_UseEffect_XenotypeForcer">
	<xenotypeForcerType>Base</xenotypeForcerType>
	<xenotypeDef>Baseliner</xenotypeDef>
	<removeEndogenes>true</removeEndogenes>
	<removeXenogenes>true</removeXenogenes>
</li>
```
### Random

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