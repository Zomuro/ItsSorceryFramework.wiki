## Summary
Pawns can be generated with SorcerySchemas using ModExtension_PawnGenSchemaSet on PawnKindDefs. The extension allows modders to set magic systems on pawnkinds, and to create schemaMappings- in a sense, different "preset" magic systems that can be randomly chosen from.

This extension is useful to specifically define the following:

1. Which SorcerySchemas a pawn should have and what level / skill points they should have at minimum.
2. The probability of different SorcerySchemas and presets on a pawn.
3. What skill nodes (and thus abilities, hediff, and stat adjustments) should be done for said Schemas, and how they are "completed".

## Example
```XML
<PawnKindDef ParentName="BasePlayerPawnKind">
    <defName>ISFE_Colonist_PawnGen</defName>
    <label>colonist (schema pawngen example)</label>
    
    <modExtensions>
      <li Class="ItsSorceryFramework.ModExtension_PawnGenSchemaSet">
        <schemaSets>
          <li>
            <schemaMappings>
              <li>
                <schema>ISFE_LogosExperimentia</schema>
                <requiredNodes>
                  <li><nodeDef>ISFE_Node_Logos_BirdBees</nodeDef><forceHediff>False</forceHediff><forceSkill>True</forceSkill></li>
                  <li><nodeDef>ISFE_Node_Logos_Mediocrity</nodeDef><forceHediff>False</forceHediff><forceSkill>True</forceSkill></li>
                  <li><nodeDef>ISFE_Node_Logos_Tools</nodeDef><forceHediff>False</forceHediff><forceSkill>False</forceSkill></li>
                  <li><nodeDef>ISFE_Node_Logos_Design</nodeDef><forceHediff>False</forceHediff><forceSkill>False</forceSkill></li>
                </requiredNodes>
              </li>
            </schemaMappings>
          </li>
          <li>
            <schemaMappings>
              <li>
                <schema>ISFE_Coomsumerism</schema>
                <weight>1</weight>
                <forceLevel>True</forceLevel>
                <level>5</level>
                <requiredNodes>
                  <li><nodeDef>ISFE_Node_Coomsumerism_SeedFound</nodeDef><forceHediff>False</forceHediff><forceSkill>False</forceSkill></li>
                  <li><nodeDef>ISFE_Node_Coomsumerism_SeedPlanting</nodeDef><forceHediff>False</forceHediff><forceSkill>False</forceSkill></li>
                  <li><nodeDef>ISFE_Node_Coomsumerism_SeedGerm</nodeDef><forceHediff>False</forceHediff><forceSkill>False</forceSkill></li>
                  <li><nodeDef>ISFE_Node_Coomsumerism_SeedPurchase</nodeDef><forceHediff>False</forceHediff><forceSkill>False</forceSkill></li>
                </requiredNodes>
              </li>
              <li>
                <schema>ISFE_Coomsumerism</schema>
                <weight>1</weight>
                <forceLevel>True</forceLevel>
                <level>3</level>
                <forcePoints>True</forcePoints>
                <points>5</points>
                <requiredNodes>
                  <li><nodeDef>ISFE_Node_Coomsumerism_SeedFound</nodeDef><forceHediff>False</forceHediff><forceSkill>False</forceSkill></li>
                  <li><nodeDef>ISFE_Node_Coomsumerism_SeedPlanting</nodeDef><forceHediff>False</forceHediff><forceSkill>False</forceSkill></li>
                  <li><nodeDef>ISFE_Node_Coomsumerism_SeedGerm</nodeDef><forceHediff>False</forceHediff><forceSkill>False</forceSkill></li>
                </requiredNodes>
              </li>
            </schemaMappings>
          </li>
        </schemaSets>
      </li>
    </modExtensions>
    
    <defaultFactionType>PlayerColony</defaultFactionType>
    <backstoryCryptosleepCommonality>1</backstoryCryptosleepCommonality>
    <chemicalAddictionChance>0.06</chemicalAddictionChance>
    <initialResistanceRange>13~21</initialResistanceRange>
    
    <apparelTags>
      <li>IndustrialBasic</li>
    </apparelTags>
    <apparelAllowHeadgearChance>0</apparelAllowHeadgearChance>
    <apparelMoney>350~600</apparelMoney>
    <techHediffsChance>0.03</techHediffsChance>
    <techHediffsMoney>50~800</techHediffsMoney>
    <techHediffsTags>
      <li>Poor</li>
      <li>Simple</li>
      <li>ImplantEmpireCommon</li>
    </techHediffsTags>
    <techHediffsDisallowTags>
      <li>PainCauser</li>
    </techHediffsDisallowTags>
  </PawnKindDef>
```