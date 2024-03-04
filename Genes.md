# Main (WIP)
The mod contains more than 400 genes. From very simple to quite complex with new mechanics.

# Shapeshifter
![Gene_Shapeshifter_v0](https://github.com/WVCSergkart/WVC_RacesBiotech/assets/114881826/f89e608c-6b4f-4a6f-ab77-f73cd67c8221)

Shapeshifter is one of the genes with the most complex mechanics. This gene allows you to change the xenotype of the gene carrier to any existing one in the game. All xenotypes are supported, including those from mods, with the only exception being custom ones.

After use, the pawn loses consciousness for 2 days and the ability goes into cooldown. CD can be reset using "gene restoration serum".

The coma effect can be “turned off” using a special serum. This has a permanent effect, with some exceptions.

![Gene_Shapeshifter_XenoMenu_v0](https://github.com/WVCSergkart/WVC_RacesBiotech/assets/114881826/6cb78e25-6356-4da3-8d5c-9471a2301d9a)

The colors of xenotype icons are determined by the number of genes in these xenotypes.
Gray - 0+, Green - 7+, Blue - 14+, Purple - 21+, Orange - 24+. Pink - xenotypes with non-standard classes (Standard xenotypes have the class XenotypeDef).

Some genes and mechanics can remove the Shapeshifer gene, in which case the gene tries to revert itself back. By default, this only affects shapeshift via the menu; in the mod settings you can switch it to “undeletable” mode. In this mode, the gene will add itself back every time it is deleted (Please note that the gene inherits parameters after deletion only through the menu).

### Shiftphobe trait
Pawns with this trait cannot use the gene ability.

![Gene_Shapeshifter_XenoMenu_Shifphobe_v0](https://github.com/WVCSergkart/WVC_RacesBiotech/assets/114881826/3ca167fa-d267-4be0-a9d8-303f0f45bc60)

This trait is very rare and can only spawn on pawns with this gene, provided that they received the gene before spawning.

### Duplicate mode
![Gene_Shapeshifter_XenoMenu_DuplicateMode_v0](https://github.com/WVCSergkart/WVC_RacesBiotech/assets/114881826/d886f6bc-833d-4cf3-8e54-64a82e74138a)

In this state, the pawn cannot use shapeshift, but instead the pawn can create "clones" of itself of the chosen xenotype. Clones inherit some traits, skill levels, gender, hairstyle, age and some other small details.

Clones are considered the "children" of the original.

### Trusted xenotypes
Since the gene has rather specific mechanics, a special list of tested xenotypes has been added for it. This list contains xenotypes that have been tested in combination with this gene.

However, in theory, all xenotypes should be fully compatible with this gene. The only xenotypes you should be careful with are those marked pink.