# Creating Robot Modifications

This guide explains how to create new modifications for robots in the Crimson Grid Framework.

## Overview

A modification consists of four key components:
1. **HediffDef** - The actual modification effect applied to the robot
2. **ThingDef** - The physical item that can be crafted and installed
3. **RecipeDef** - The surgery recipe that installs the modification
4. **WorkGiverDef** - Allows colonists to perform the surgery on robots

## Step 1: Create the HediffDef

The HediffDef defines what the modification does when installed. Here's the basic structure:

```xml
<HediffDef ParentName="AddedBodyPartBase">
    <defName>CGF_PsychicWarcallReactor</defName>
    <label>psychic warcall reactor</label>
    <labelNoun>a psychic warcall reactor</labelNoun>
    <description>An installed psychic warcall reactor modification...</description>
    
    <descriptionHyperlinks>
        <ThingDef>CGF_PsychicWarcallReactor</ThingDef>
    </descriptionHyperlinks>
    
    <spawnThingOnRemoved>CGF_PsychicWarcallReactor</spawnThingOnRemoved>
    
    <addedPartProps>
        <solid>true</solid>
        <partEfficiency>1.15</partEfficiency>
        <betterThanNatural>true</betterThanNatural>
    </addedPartProps>
    
    <!-- Grant abilities -->
    <abilities>
        <li>AnimalWarcall</li>
    </abilities>
    
    <!-- Visual modification (see below) -->
    <renderNodeProperties>
        <!-- ... -->
    </renderNodeProperties>
</HediffDef>
```

## Step 2: Add Visual Effects with RenderNodeProperties

Modifications can add visual overlays to robots. This uses RimWorld's render node system.

### Basic Structure

```xml
<renderNodeProperties>
    <li>
        <nodeClass>CrimsonGridFramework.PawnRenderNode_HediffAttachment</nodeClass>
        <workerClass>PawnRenderNodeWorker</workerClass>
        <texPath>robot_antenna</texPath>
        <shaderTypeDef>CutoutComplex</shaderTypeDef>
        <drawSize>(0.6, 0.6)</drawSize>
        <parentTagDef>Head</parentTagDef>
        <drawData>
            <defaultData>
                <layer>48</layer>
                <offset>(0, 0, 0.3)</offset>
            </defaultData>
        </drawData>
        <rotDrawMode>Fresh, Rotting</rotDrawMode>
        <pawnType>Any</pawnType>
    </li>
</renderNodeProperties>
```

### RenderNodeProperties Reference

| Property | Description | Example Values |
|----------|-------------|----------------|
| `nodeClass` | The C# class that handles rendering | `CrimsonGridFramework.PawnRenderNode_HediffAttachment` |
| `workerClass` | Worker class for render logic | `PawnRenderNodeWorker` |
| `texPath` | Path to texture in Textures folder | `robot_antenna` |
| `shaderTypeDef` | Visual shader to use | `CutoutComplex`, `Cutout` |
| `drawSize` | Size of the graphic (x, y) | `(1.0, 1.0)` |
| `parentTagDef` | Where to attach the graphic | `Body`, `Head` |
| `rotDrawMode` | When to draw | `Fresh, Rotting` |
| `pawnType` | What pawns can use this | `Any`, `HumanlikeOnly`, `NonHumanlikeOnly` |

### Understanding Layers

Layers control rendering order (higher = drawn on top):

**Body Hierarchy:**
- 0: Body base
- 3: Wounds
- 5: Custom modifications (good default)
- 10: Firefoam

### Positioning with DrawData

DrawData controls position, rotation, and layer for each facing direction:

```xml
<drawData>
    <!-- Default applies to all directions unless overridden -->
    <defaultData>
        <layer>48</layer>
        <offset>(0, 0, 0.3)</offset>
    </defaultData>
    
    <!-- Direction-specific overrides -->
    <dataSouth>
        <layer>48</layer>
        <offset>(0, 0, 0.3)</offset>
    </dataSouth>
    
    <dataNorth>
        <layer>48</layer>
        <offset>(0, 0, -0.15)</offset>
    </dataNorth>
    
    <dataEast>
        <layer>48</layer>
        <offset>(0.2, 0, 0.2)</offset>
    </dataEast>
    
    <!-- dataWest mirrors dataEast automatically -->
</drawData>
```

**Offset Format:** `(x, y, z)`
- **x**: Left/right offset (negative = left, positive = right)
- **y**: Altitude offset (usually 0)
- **z**: Forward/back offset (negative = back, positive = forward)

### Texture Requirements

Place your texture file at: `YourMod/Textures/[texPath].png`

For multi-directional graphics, create:
- `texture_south.png`
- `texture_north.png`
- `texture_east.png`

The texture should:
- Be transparent PNG
- Have appropriate size (256x256 or 512x512 recommended)
- Use alpha channel for transparency

## Step 3: Create the ThingDef

The ThingDef represents the physical modification item:

```xml
<ThingDef ParentName="BodyPartBionicBase">
    <defName>CGF_PsychicWarcallReactor</defName>
    <label>psychic warcall reactor</label>
    <description>An advanced reactor modification...</description>
    
    <descriptionHyperlinks>
        <RecipeDef>CGF_InstallPsychicWarcallReactor</RecipeDef>
    </descriptionHyperlinks>
    
    <graphicData>
        <texPath>Things/Item/Health/HealthItem</texPath>
        <graphicClass>Graphic_Single</graphicClass>
        <drawSize>0.80</drawSize>
        <color>(150, 100, 255)</color>
    </graphicData>
    
    <costList>
        <Plasteel>25</Plasteel>
        <ComponentSpacer>6</ComponentSpacer>
        <Uranium>10</Uranium>
    </costList>
    
    <statBases>
        <Mass>3</Mass>
        <WorkToMake>35000</WorkToMake>
    </statBases>
    
    <recipeMaker>
        <workSpeedStat>GeneralLaborSpeed</workSpeedStat>
        <workSkill>Crafting</workSkill>
        <effectWorking>Smith</effectWorking>
        <soundWorking>Recipe_Smith</soundWorking>
        <unfinishedThingDef>UnfinishedHealthItemBionic</unfinishedThingDef>
        <skillRequirements>
            <Crafting>12</Crafting>
            <Intellectual>8</Intellectual>
        </skillRequirements>
        <recipeUsers>
            <li>FabricationBench</li>
        </recipeUsers>
        <displayPriority>350</displayPriority>
    </recipeMaker>
</ThingDef>
```

## Step 4: Create the RecipeDef

The RecipeDef defines the installation surgery:

```xml
<RecipeDef ParentName="SurgeryAndroid">
    <defName>CGF_InstallPsychicWarcallReactor</defName>
    <label>install psychic warcall reactor</label>
    <description>Install a psychic warcall reactor modification...</description>
    
    <descriptionHyperlinks>
        <ThingDef>CGF_PsychicWarcallReactor</ThingDef>
        <HediffDef>CGF_PsychicWarcallReactor</HediffDef>
    </descriptionHyperlinks>
    
    <jobString>Installing psychic warcall reactor.</jobString>
    <workAmount>5000</workAmount>
    
    <skillRequirements>
        <Medicine>8</Medicine>
        <Intellectual>6</Intellectual>
    </skillRequirements>
    
    <ingredients>
        <li>
            <filter>
                <thingDefs>
                    <li>CGF_PsychicWarcallReactor</li>
                </thingDefs>
            </filter>
            <count>1</count>
        </li>
    </ingredients>
    
    <fixedIngredientFilter>
        <thingDefs>
            <li>CGF_PsychicWarcallReactor</li>
        </thingDefs>
    </fixedIngredientFilter>
    
    <appliedOnFixedBodyParts>
        <li>Reactor</li>
    </appliedOnFixedBodyParts>
    
    <addsHediff>CGF_PsychicWarcallReactor</addsHediff>
    
    <recipeUsers>
        <li>Robot_Test_With_Turret_Light</li>
    </recipeUsers>
</RecipeDef>
```
## Step 5: Update WorkGiverDef

**Important:** For colonists to be able to perform surgeries on your robots, you must add the robot's defName to the WorkGiverDef's `fixedBillGiverDefs` list.

If you already have a WorkGiverDef for robot operations, simply add your new robot to the list:

```xml
<WorkGiverDef>
    <defName>CGF_DoBillsRobotOperation</defName>
    <label>operate on mechs</label>
    <giverClass>WorkGiver_DoBill</giverClass>
    <workType>Crafting</workType>
    <priorityInType>70</priorityInType>
    <verb>work on</verb>
    <gerund>operating on</gerund>
    <requiredCapacities>
        <li>Manipulation</li>
    </requiredCapacities>
    <prioritizeSustains>true</prioritizeSustains>
    <fixedBillGiverDefs>
        <li>Robot_Test</li>
        <li>Robot_Test_With_Turret_Light</li>
        <li>Robot_Test_With_Turret_Medium</li>
        <!-- Add your new robot here -->
    </fixedBillGiverDefs>
</WorkGiverDef>
```

If you don't have a WorkGiverDef yet, create one with all your robot types:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
    <WorkGiverDef>
        <defName>CGF_DoBillsRobotOperation</defName>
        <label>operate on mechs</label>
        <giverClass>WorkGiver_DoBill</giverClass>
        <workType>Crafting</workType>
        <priorityInType>70</priorityInType>
        <verb>work on</verb>
        <gerund>operating on</gerund>
        <requiredCapacities>
            <li>Manipulation</li>
        </requiredCapacities>
        <prioritizeSustains>true</prioritizeSustains>
        <fixedBillGiverDefs>
            <li>Robot_Test</li>
            <li>Robot_Test_With_Turret_Light</li>
        </fixedBillGiverDefs>
    </WorkGiverDef>
</Defs>
```

**Note:** Every robot type that should be operable must be listed in `fixedBillGiverDefs`. If you forget this step, colonists won't be able to install modifications on that robot type.

## Complete Example

Here's a complete example for an antenna modification:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
    <!-- The Hediff (effect when installed) -->
    <HediffDef ParentName="AddedBodyPartBase">
        <defName>CGF_CommunicationAntenna</defName>
        <label>communication antenna</label>
        <labelNoun>a communication antenna</labelNoun>
        <description>An installed communication antenna that extends radio range.</description>
        <descriptionHyperlinks>
            <ThingDef>CGF_CommunicationAntenna</ThingDef>
        </descriptionHyperlinks>
        <spawnThingOnRemoved>CGF_CommunicationAntenna</spawnThingOnRemoved>
        <addedPartProps>
            <solid>true</solid>
            <partEfficiency>1.10</partEfficiency>
        </addedPartProps>
        <renderNodeProperties>
            <li>
                <nodeClass>CrimsonGridFramework.PawnRenderNode_HediffAttachment</nodeClass>
                <workerClass>PawnRenderNodeWorker</workerClass>
                <texPath>Modifications/antenna</texPath>
                <drawSize>(0.5, 0.5)</drawSize>
                <parentTagDef>Head</parentTagDef>
                <drawData>
                    <defaultData>
                        <layer>48</layer>
                        <offset>(0, 0, 0.25)</offset>
                    </defaultData>
                </drawData>
                <rotDrawMode>Fresh, Rotting</rotDrawMode>
                <pawnType>Any</pawnType>
            </li>
        </renderNodeProperties>
    </HediffDef>

    <!-- The Item -->
    <ThingDef ParentName="BodyPartBionicBase">
        <defName>CGF_CommunicationAntenna</defName>
        <label>communication antenna</label>
        <description>A compact antenna array that can be installed on robots.</description>
        <descriptionHyperlinks>
            <RecipeDef>CGF_InstallCommunicationAntenna</RecipeDef>
        </descriptionHyperlinks>
        <costList>
            <Steel>15</Steel>
            <ComponentIndustrial>2</ComponentIndustrial>
        </costList>
        <statBases>
            <Mass>1</Mass>
            <WorkToMake>8000</WorkToMake>
        </statBases>
    </ThingDef>

    <!-- The Installation Recipe -->
    <RecipeDef ParentName="SurgeryAndroid">
        <defName>CGF_InstallCommunicationAntenna</defName>
        <label>install communication antenna</label>
        <description>Install a communication antenna.</description>
        <descriptionHyperlinks>
            <ThingDef>CGF_CommunicationAntenna</ThingDef>
            <HediffDef>CGF_CommunicationAntenna</HediffDef>
        </descriptionHyperlinks>
        <jobString>Installing communication antenna.</jobString>
        <workAmount>3000</workAmount>
        <ingredients>
            <li>
                <filter>
                    <thingDefs>
                        <li>CGF_CommunicationAntenna</li>
                    </thingDefs>
                </filter>
                <count>1</count>
            </li>
        </ingredients>
        <fixedIngredientFilter>
            <thingDefs>
                <li>CGF_CommunicationAntenna</li>
            </thingDefs>
        </fixedIngredientFilter>
        <appliedOnFixedBodyParts>
            <li>Reactor</li>
        </appliedOnFixedBodyParts>
        <addsHediff>CGF_CommunicationAntenna</addsHediff>
        <recipeUsers>
            <li>Robot_Test</li>
        </recipeUsers>
    </RecipeDef>
</Defs>
```