Creating a race that does not rely on biotech's xenotypes is relatively simple within Vine. For the purposes of this guide, we will be re-creating the Avali from our mod, RimVali: Far From Avalon.

Please not this guide will _not_ go over creating vanilla XML defs, such as BodyPartDefs, BodyTypeDefs, Stats, etc. To learn more about those, please refer to the Data/Core/Defs folder in your Rimworld install.

We will start with a template pawn, that has no data other than stats, a label, a description, and a defName added to it yet:
```xml
<Defs>
    <ThingDef  ParentName="BasePawn">
          	<defName>RVFFA_Avali</defName>
		<label>Avali</label>
		<description>Cute, fluffy raptors with highly advanced tech. The primary solvent in avali biology is ammonia, making them mostly incompatible with humans. Avali don't like being hot, as their blood boils at a much lower temp than a human's blood, but they can survive in the cold no problem.</description>
		<statBases>
			<MarketValue>1750</MarketValue>
			<MoveSpeed>4.6</MoveSpeed>
			<ComfyTemperatureMin>-30</ComfyTemperatureMin>
			<ComfyTemperatureMax>10</ComfyTemperatureMax>
			<LeatherAmount>75</LeatherAmount>
			<RoyalFavorValue>3</RoyalFavorValue>
			<Wildness>0.86</Wildness>
		</statBases>
    </ThingDef>
</Defs>
```

We recommend using `ParentName="BasePawn"` or `ParentName="Human"` to get the best results for compatibility with other mods. In RimValiFFA and Vine, we write defNames as `[Mod]_[Thing]', eg- `RVFFA_Avali`, `Vine_ThoughtDidntCare`, etc. There is no need to follow this yourself, but for the purposes of this guide that is what we will be doing.


## Optional Pawn features
This section is about custom features Vine allows on Pawns. To keep things focused, most parameters not relevant to each section (eg. other comps, stats, race properties) are not shown.

### The RVCP Comp
This comp handles various tasks under the hood, and is needed for automatically adding human surgeries and aiding in handling `renderableDefs`.

```xml
<Defs>
    <ThingDef  ParentName="BasePawn">
          	<defName>RVFFA_Avali</defName>
		<label>Avali</label>
		<description>Cute, fluffy raptors with highly advanced tech. The primary solvent in avali biology is ammonia, making them mostly incompatible with humans. Avali don't like being hot, as their blood boils at a much lower temp than a human's blood, but they can survive in the cold no problem.</description>
                <comps>
                   <li Class="RVCRestructured.RVRCP">
                        <linkHumanRecipes>true</linkHumanRecipes>
                   </li>
               </comps>
    </ThingDef>
</Defs>
```
The only field within this comp is `linkHumanRecipes`, which is always true by default if **not** written in XML. Setting this to false will disable automatically collecting human surgeries.


### Custom Cannibalism Thoughts
We will be attaching a `ThingComp` to this race to influence it's reaction to cannibalism.

```xml
<Defs>
    <ThingDef  ParentName="BasePawn">
          	<defName>RVFFA_Avali</defName>
		<label>Avali</label>
		<description>Cute, fluffy raptors with highly advanced tech. The primary solvent in avali biology is ammonia, making them mostly incompatible with humans. Avali don't like being hot, as their blood boils at a much lower temp than a human's blood, but they can survive in the cold no problem.</description>
                <comps>
                   <li Class="RVCRestructured.RVRCannibalismComp">
	                <thoughts>
		             <li>
			         <race>RVFFA_Avali</race>
			         <rawEatenThought>RVFFA_AteAvaliLikeMeatDirect</rawEatenThought>
			         <rawCannibalThought>RVFFA_AteAvaliLikeMeatDirectCannibal</rawCannibalThought>
			         <cookedEatenThought>RVFFA_AteAvalilikeMeatAsIngredient</cookedEatenThought>
			         <cookedCannibalThought>RVFFA_AteAvalilikeMeatAsIngredientCannibal</cookedCannibalThought>
		             </li>
	                 </thoughts>
	                 <caresAboutUndefinedRaces>false</caresAboutUndefinedRaces>
                   </li>
               </comps>
    </ThingDef>
</Defs>
```

`thoughts` is a list of races that the pawn should care about. `race` is the def of the race we should care about, and the various thought parameters define what thoughts are given for eating that race. **All** thoughts must be filled out, otherwise Null Reference Errors may occur. `caresAboutUndefinedRaces` determines if a pawn cares about races that are not on this list.

### Bodytype Limitations
To continue, we will limit the avali to only use a specific set of bodytypes (in this case one, but more are allowed).

```xml
<Defs>
    <ThingDef  ParentName="BasePawn">
          	<defName>RVFFA_Avali</defName>
		<label>Avali</label>
		<description>Cute, fluffy raptors with highly advanced tech. The primary solvent in avali biology is ammonia, making them mostly incompatible with humans. Avali don't like being hot, as their blood boils at a much lower temp than a human's blood, but they can survive in the cold no problem.</description>
                <comps>
                   <li Class="RVCRestructured.RVRBodyGetterComp">
	              <allowedBodyTypes>
		           <li>RVFFA_Avali</li>
	              </allowedBodyTypes>
                   </li>
               </comps>
    </ThingDef>
</Defs>
```
`allowedBodyTypes` is a list of all bodyTypeDefs the pawn can generate. Note: the pawn can **only** have these bodytypes, so only use this when you need extreme restrictions.
