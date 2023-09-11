## Summary

Magic systems can be added to a pawn via traits and genes by adding ModExtension_SchemaAddition to their respective defs. This method works whether a trait or gene is added in-game or through a PawnKindDef.

## Examples

```XML
  <TraitDef>
    <defName>ISFE_MindBlessed</defName>
    <modExtensions>
      <li Class="ItsSorceryFramework.ModExtension_SchemaAddition">
        <schema>ISFE_LogosExperimentia</schema>
      </li>
    </modExtensions>
    <commonality>0.1</commonality>
    <degreeDatas>
      <li>
        <label>mind blessed</label>
        <description>{PAWN_nameDef} has an certain type of intellect. {PAWN_pronoun} is innately predisposed to curiosity and scientific endeavors.</description>
        <degree>0</degree>
      </li>
    </degreeDatas>
  </TraitDef>

  <GeneCategoryDef MayRequire = "Ludeon.RimWorld.Biotech">
    <defName>ISFE_SchemaGene</defName>
    <label>schema</label>
    <displayPriorityInXenotype>-1000</displayPriorityInXenotype>
  </GeneCategoryDef>

  <GeneDef MayRequire = "Ludeon.RimWorld.Biotech">
    <defName>ISFE_CoomerInstinct</defName>
    <label>coomer instinct</label>
    <labelShortAdj>coomer</labelShortAdj>
    <description>Carriers of this gene, while not necessarily pleasure-seeking, are predisposed to becoming terminal milk drinkers.</description>
    
    <iconPath>UI/Icons/Genes/Gene_FoamSpray</iconPath>
    <displayCategory>ISFE_SchemaGene</displayCategory>
    <displayOrderInCategory>60</displayOrderInCategory>
    
    <modExtensions>
      <li Class="ItsSorceryFramework.ModExtension_SchemaAddition">
        <schema>ISFE_Coomsumerism</schema>
      </li>
    </modExtensions>
    <biostatMet>-1</biostatMet>
    <symbolPack>
      <prefixSymbols>
        <li><symbol>coom</symbol></li>
      </prefixSymbols>
    </symbolPack>
  </GeneDef>
```