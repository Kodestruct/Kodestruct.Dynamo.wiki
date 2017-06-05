Structural steel nodes allow you to perform calculations in accordance with **AISC 360-10** standard.
The following rules general rules apply to all steel nodes:
* All calculations use **LRFD** format
* All calculations are performed in **kip, in, ksi units**. Please pay attention to consistency of units, especially when specifying lengths of members (they need to be converted to inches).

Below is the list of available nodes:


# General
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Recommended material selection |NodeSteelSteelMaterial]]</sub>|<sub>Selection of material and grade for structural steel</sub>|
<sub> [[Material mechanical properties|NodeSteelMaterialMechanicalProperties]]</sub>|<sub>Yield and ultimate stress for slected steel material as well as modulus of elasticity and shear modulus</sub>|
# Tension
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Tensile strength |NodeSteelTensileStrength]]</sub>|<sub>Member tensile strength </sub>|
<sub> [[Shear lag case selection|NodeSteelShearLagCase]]</sub>|<sub>Selection of case for calculation of shear lag factor</sub>|
<sub> [[Shear lag factor|NodeSteelShearLagFactor]]</sub>|<sub>Shear lag factor</sub>|
<sub> [[Effective net area |NodeSteelEffectiveNetArea]]</sub>|<sub>Effective area for tensile strength</sub>|
# Compression
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[FlexuralBucklingStrength|NodeSteelFlexuralBucklingStrength]]</sub>|<sub>Flexural buckling strength</sub>|
<sub> [[TorsionalAndFlexuralTorsionalBucklingStrength|NodeSteelTorsionalAndFlexuralTorsionalBucklingStrength]]</sub>|<sub>Torsional and flexural torsional buckling strength</sub>|
# Flexure
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Buckling modification factor|NodeSteelBucklingModificationFactor]]</sub>|<sub>Buckling modification factor</sub>|
<sub> [[Flexural yielding|NodeSteelFlexuralYielding]]</sub>|<sub>Flexural yielding</sub>|
<sub> [[Limiting length for flexural yielding|NodeSteelLimitingLengthForFlexuralYielding]]</sub>|<sub>Limiting length for flexural yielding</sub>|
<sub> [[Limiting length for flexural inelastic buckling|NodeSteelLimitingLengthForFlexuralInelasticBuckling]]</sub>|<sub>Limiting length for flexural inelastic buckling</sub>|
<sub> [[Flexural lateral-torsional buckling|NodeSteelFlexuralLateralTorsionalBuckling]]</sub>|<sub>Flexural lateral-torsional buckling</sub>|
<sub> [[Flexural  flange local buckling |NodeSteelFlexuralFlangeLocalBuckling]]</sub>|<sub>Flexural  flange local buckling </sub>|
<sub> [[Flexural compression flange yielding |NodeSteelFlexuralCompressionFlangeYielding]]</sub>|<sub>Flexural compression flange yielding </sub>|
<sub> [[Flexural tension flange yielding |NodeSteelFlexuralTensionFlangeYielding]]</sub>|<sub>Flexural tension flange yielding </sub>|
<sub> [[Flexural web or wall local buckling|NodeSteelFlexuralWebOrWallLocalBuckling]]</sub>|<sub>Flexural web or wall local buckling</sub>|
<sub> [[Flexural leg or stem local buckling|NodeSteelFlexuralLegOrStemLocalBuckling]]</sub>|<sub>Flexural leg or stem local buckling</sub>|
# Shear
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Shear case selection for noncircular member|NodeSteelShearCaseNonCircular]]</sub>|<sub>RHS shear section properties</sub>|
<sub> [[Shear strength noncircular member|NodeSteelShearStrengthNonCircular]]</sub>|<sub>Shear case noncircular</sub>|
<sub> [[Shear strength noncircular member|NodeSteelShearStrengthNonCircular]]</sub>|<sub>Shear strength noncircular member</sub>|
<sub> [[Shear strength circular member|NodeSteelShearStrengthCircular]]</sub>|<sub>Shear strength circular member</sub>|
# Combination
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Combined forces member type selection|NodeSteelCombinationCaseId]]</sub>|<sub>Combined forces member type selection</sub>|
<sub> [[Interaction ratio|NodeSteelInteractionRatio]]</sub>|<sub>Interaction ratio for the combination of forces</sub>|
# Composite
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Beam effective slab width|NodeSteelBeamEffectiveSlabWidth]]</sub>|<sub>Beam effective slab width</sub>|
<sub> [[Deck condition selection|NodeSteelDeckConditionSelection]]</sub>|<sub>Strength of headed  anchor</sub>|
<sub> [[Headed anchor position and group factors|NodeSteelHeadedAnchorPositionAndGroupFactors]]</sub>|<sub>Strength of headed stud anchor</sub>|
<sub> [[Headed anchor weld case selection|NodeSteelHeadedAnchorWeldCaseSelection]]</sub>|<sub>Strength of headed stud anchor</sub>|
<sub> [[Shear strength of headed anchor|NodeSteelShearStrengthOfHeadedAnchor]]</sub>|<sub>Shear strength of headed  anchor</sub>|
<sub> [[Tensile strength of headed anchor|NodeSteelTensileStrengthOfHeadedAnchor]]</sub>|<sub>Tensile strength of headed  anchor</sub>|
<sub> [[Sum of anchor strength for beam design|NodeSteelDesignSumOfAnchorStrengths]]</sub>|<sub>Strength of headed stud anchor</sub>|
<sub> [[Lower-bound moment of inertia|NodeSteelLowerBoundMomentOfInertia]]</sub>|<sub>Lower-bound moment of inertia</sub>|
<sub> [[Positive moment flexural strength |NodeSteelPositiveMomentFlexuralStrength]]</sub>|<sub>Positive moment flexural strength </sub>|
<sub> [[Composite steel I shape from shape Id|NodeSteelFromShapeId]]</sub>|<sub>Composite steel I shape from shape Id</sub>|
<sub> [[Composite steel I shape from shape from geometry|NodeSteelFromGeometry]]</sub>|<sub>Composite steel I shape from shape from geometry</sub>|
<sub> [[Composite steel general shape|NodeSteelFromShape]]</sub>|<sub>Composite steel general shape</sub>|
# Connections 
## General
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Beam cope case selection|NodeSteelBeamCopeCase]]</sub>|<sub>Beam cope case selection</sub>|
<sub> [[Bearing bolt combined tension and shear|NodeSteelModifiedBoltShearStrength]]</sub>|<sub>Bearing bolt combined tension and shear</sub>|
<sub> [[Bearing bolt shear strength|NodeSteelBearingBoltShearStrength]]</sub>|<sub>Bearing bolt shear strength</sub>|
<sub> [[Bearing strength at bolt hole|NodeSteelBearingStrengthAtBoltHole]]</sub>|<sub>Bearing strength at bolt hole</sub>|
<sub> [[Block shear strength|NodeSteelBlockShearStrength]]</sub>|<sub>Block shear strength</sub>|
<sub> [[Bolt diameter selection|NodeSteelBoltDiameter]]</sub>|<sub>Selection of bolt diameter</sub>|
<sub> [[Bolt faying surface selection|NodeSteelBoltFayingSurfaceClass]]</sub>|<sub>Bolt faying surface selection</sub>|
<sub> [[Bolt filler case selection|NodeSteelBoltFillerCaseSelection]]</sub>|<sub>Bolt filler case selection</sub>|
<sub> [[Bolt hole deformation selection|NodeSteelDeformationAtTheBoltHoleAtServiceLoad]]</sub>|<sub>Bolt hole deformation</sub>|
<sub> [[Bolt hole type selection|NodeSteelTypeOfBoltHole]]</sub>|<sub>Bolt hole type</sub>|
<sub> [[Bolt minimum edge distance|NodeSteelMinimumBoltEdgeDistance]]</sub>|<sub>Bolt minimum edge distance</sub>|
<sub> [[Bolt clear distance|NodeSteelBoltClearDistance]]</sub>|<sub>Bolt minimum edge distance</sub>|
<sub> [[Bolt nominal hole dimension|NodeSteelBoltHoleSize]]</sub>|<sub>Bolt nominal hole dimension</sub>|
<sub> [[Bolt nominal shear stress|NodeSteelBearingBoltNominalShearStress]]</sub>|<sub>Bolt nominal shear stress from AISC Table J3.2</sub>|
<sub> [[Bolt nominal tensile stress|NodeSteelBoltNominalTensileStress]]</sub>|<sub>Bolt nominal tensile stress from AISC Table J3.2</sub>|
<sub> [[Bolt tensile strength|NodeSteelBoltTensileStrength]]</sub>|<sub>Bolt tensile strength</sub>|
<sub> [[Bolt thread inclusion selection|NodeSteelThreadCase]]</sub>|<sub>Bolt thread inclusion selection</sub>|
<sub> [[Concentrated force flange local bending|NodeSteelFlangeLocalBending]]</sub>|<sub>Concentrated force flange local bending</sub>|
<sub> [[Concentrated force web compression buckling|NodeSteelWebCompressionBuckling]]</sub>|<sub>Concentrated force web compression buckling</sub>|
<sub> [[Concentrated force web local crippling |NodeSteelWebLocalCrippling]]</sub>|<sub>Concentrated force web local crippling </sub>|
<sub> [[Concentrated force web local yielding|NodeSteelWebLocalYielding]]</sub>|<sub>Concentrated force web local yielding</sub>|
<sub> [[Concentrated force web panel zone shear|NodeSteelWebPanelZoneShear]]</sub>|<sub>Concentrated force web panel zone shear</sub>|
<sub> [[Concentrated force web sidesway buckling |NodeSteelWebSideswayBuckling]]</sub>|<sub>Concentrated force web sidesway buckling </sub>|
<sub> [[Plate strength in compression |NodeSteelPlateStrengthInCompression]]</sub>|<sub>Connected element strength in compression </sub>|
<sub> [[Connected element strength in flexure |NodeSteelConnectedElementStrengthInFlexure]]</sub>|<sub>Connected element strength in flexure </sub>|
<sub> [[Connected element strength in shear |NodeSteelConnectedElementStrengthInShear]]</sub>|<sub>Connected element strength in shear </sub>|
<sub> [[Connected element strength in tension |NodeSteelConnectedElementStrengthInTension]]</sub>|<sub>Connected element strength in tension </sub>|
<sub> [[Coped section strength in flexure|NodeSteelCopedSectionStrengthInFlexure]]</sub>|<sub>Coped section strength in flexure</sub>|
<sub> [[Eccentrically loaded bolt group coefficient|NodeSteelBoltGroupCoefficient]]</sub>|<sub>Eccentrically loaded bolt group coefficient</sub>|
<sub> [[Eccentrically loaded bolt group strength|NodeSteelBoltGroupStrength]]</sub>|<sub>Eccentrically loaded bolt group strength</sub>|
<sub> [[Eccentrically loaded weld group coefficient|NodeSteelFilletWeldGroupCoefficient]]</sub>|<sub>Eccentrically loaded weld group coefficient</sub>|
<sub> [[Eccentrically loaded fillet weld group strength|NodeSteelFilletWeldGroupEccentricLoadStrength]]</sub>|<sub>Eccentrically loaded fillet weld group strength</sub>|
<sub> [[Concentrically loaded fillet weld group strength|NodeSteelFilletWeldGroupConcentricLoadStrength]]</sub>|<sub>Concentrically loaded fillet weld group strength</sub>|
<sub> [[Weld load type and direction|NodeSteelTypeOfLoadOnWeld]]</sub>|<sub>Load type and direction for weld</sub>|
<sub> [[Prying action maximum tension force|NodeSteelMaximumTensileForceWithEffectsOfPryingAction]]</sub>|<sub>Prying action maximum tension force</sub>|
<sub> [[Prying action minimum plate thickness|NodeSteelMinimumPlateThicknessEffectsOfPryingAction]]</sub>|<sub>Prying action minimum plate thickness</sub>|
<sub> [[Slip-critical bolt combined tension and shear|NodeSteelSlipCriticalBoltCombinedTensionAndShear]]</sub>|<sub>Modified shear strength slip-critical bolt combined tension and shear </sub>|
<sub> [[Slip-critical bolt shear strength|NodeSteelSlipCriticalBoltShearStrength]]</sub>|<sub>Slip-critical bolt shear strength</sub>|
<sub> [[Stress distribution selection|NodeSteelConnectionStressDistribution]]</sub>|<sub>Stress distribution selection</sub>|
<sub> [[Weld group pattern selection|NodeSteelWeldGroupType]]</sub>|<sub>Weld group pattern selection</sub>|
<sub> [[Weld minimum size|NodeSteelMinimumWeldSize]]</sub>|<sub>Weld minimum size</sub>|
<sub> [[Weld strength|NodeSteelWeldStrength]]</sub>|<sub>Weld strength</sub>|
<sub> [[Weld type selection|NodeSteelTypeOfWeld]]</sub>|<sub>Weld type selection</sub>|
<sub> [[Shear area case selection|NodeSteelShearAreaCaseSelection]]</sub>|<sub>Case selection for shear area calculations in affected elements in connections (block shear, shear yielding, shear rupture).</sub>|
<sub> [[Bolt group shear and tension areas|NodeSteelBoltGroupShearAndTensionAreas]]</sub>|<sub>Net and gross shear and tension areas for block shear, shear yielding and shear rupture calculations</sub>|
<sub> [[Bolt group bearing strength|NodeSteelBoltGroupBearingStrength]]</sub>|<sub>Strength of bolt group for the bearing on base material limit state</sub>|
<sub> [[Whitmore section width|NodeSteelWhitmoreSectionWidth]]</sub>|<sub>Width of Whitmore section</sub>|
<sub> [[Extended single plate maximum plate thickness|NodeSteelExtendedSinglePlateMaxPlateThickness]]</sub>|<sub>Extended single plate maximum plate thickness</sub>|
<sub> [[Extended single plate shear strength without stabilizer|NodeSteelExtendedSinglePlateShearStrengthWithoutStabilizer]]</sub>|<sub>Extended single plate shear strength if no stabilizer plates are added</sub>|
<sub> [[Stabilized extended single plate torsional moment|NodeSteelStabilizedExtendedSinglePlateTorsionalMoment]]</sub>|<sub>Extended single plate design moment, to be compared with flexural strength of stabilized single plate</sub>|
<sub> [[Stabilized extended single plate torsional strength|NodeSteelStabilizedExtendedSinglePlateTorsionalStrength]]</sub>|<sub>Torsional strength of extended single plate per AISC SCM Chapter 10</sub>|
<sub> [[Extended single plate flexural buckling strength|NodeSteelExtendedSinglePlateFlexuralBucklingStrength]]</sub>|<sub>Flexural strength of extended single plate</sub>|
<sub> [[Weld strength for outstanding legs of back to back angles|NodeSteelWeldStrengthForOutstandingLegsOfBacktoBackAngles]]</sub>|<sub>Weld strength for outstanding legs of back to back angles</sub>|
<sub> [[Weld strength for vertical legs of seat|NodeSteelWeldStrengthForVerticalLegsOfSeat]]</sub>|<sub>Weld strength for vertical legs of seat</sub>|
<sub> [[Triangular seat stiffener plate thickness to preclude buckling|NodeSteelTriangularSeatStiffenerPlateThicknessToPrecludeBuckling]]</sub>|<sub>Triangular seat stiffener plate thickness to preclude buckling</sub>|
<sub> [[Triangular seat stiffener forces|NodeSteelTriangularSeatStiffenerForces]]</sub>|<sub>Triangular seat stiffener forces</sub>|
<sub> [[Triangular seat stiffener strength|NodeSteelTriangularSeatStiffenerStrength]]</sub>|<sub>Triangular seat stiffener strength</sub>|
<sub> [[Gusset plate configuration selection|NodeSteelGussetPlateConfigurationId]]</sub>|<sub>Gusset plate configuration selection</sub>|
<sub> [[Gusset plate configuration compactness|NodeSteelGussetPlateConfigurationCompactness]]</sub>|<sub>Gusset plate configuration compactness</sub>|
<sub> [[GussetPlateEffectiveCompressionLength|NodeSteelGussetPlateEffectiveCompressionLength]]</sub>|<sub>Gusset plate effective compression length</sub>|
<sub> [[Minimum thickness of material supporting fillet weld|NodeSteelMinimumThicknessOfMaterialSupportingFilletWeld]]</sub>|<sub>Gusset plate effective compression length</sub>|
<sub> [[Alpha ideal (gusset to column connection)|NodeSteelGussetToColumnConnectionAlphaIdeal]]</sub>|<sub>Distance from the face of the column flange or web to the ideal centroid of the gusset-to-beam connection for brace connection.</sub>|
<sub> [[Beta ideal (gusset  to beam  connection)|NodeSteelGussetToBeamConnectionBetaIdeal]]</sub>|<sub>Distance from the face of the beam flange to the ideal centroid of the gusset-to-column connection for brace connection.</sub>|
<sub> [[UFM  forces no moments at interfaces|NodeSteelUFMForcesNoMomentsAtInterfaces]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when ideal gusset proportions (for distances alpha and beta) are satisfied and no moments are present at gusset interfaces. </sub>|
<sub> [[UFM forces moment at beam gusset interface|NodeSteelUFMForcesMomentAtBeamGussetInterface]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when moment is present at BEAM-to-gusset interface. </sub>|
<sub> [[UFM forces moment at column gusset interface|NodeSteelUFMForcesMomentAtColumnGussetInterface]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when moment is present at COLUMN-to-gusset interface. </sub>|
<sub> [[UFM forces special case 1|NodeSteelUFMForcesSpecialCase1]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Non concentric connection case, when when the line of brace force goes through point with coordinate offsets x_brace, y_brace.</sub>|
<sub> [[UFM forces special case 2|NodeSteelUFMForcesSpecialCase2]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when beam shear reaction contribution is reduced by a force  DeltaV_b.</sub>|
<sub> [[UFM forces special case 3|NodeSteelUFMForcesSpecialCase3]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when gusset is connected to beam only.</sub>|
<sub> [[Base plate bearing strength|NodeSteelBasePlateBearingStrength]]</sub>|<sub>Base plate bearing strength</sub>|
<sub> [[Concentrically loaded  base plate minimum thickness|NodeSteelConcentricallyLoadedBasePlateMinimumThickness]]</sub>|<sub>Concentrically loaded  base plate minimum thickness</sub>|
<sub> [[Eccentrically  loaded  base plate minimum thickness|NodeSteelEccentricallyLoadedBasePlateMinimumThickness]]</sub>|<sub>Eccentrically  loaded  base plate minimum thickness</sub>|
<sub> [[Tension loaded base plate minimum thickness|NodeSteelTensionLoadedBasePlateMinimumThickness]]</sub>|<sub>Tension loaded base plate minimum thickness</sub>|
<sub> [[Base plate supporting a I-shaped column|NodeSteelFromGeometry]]</sub>|<sub>Base plate supporting a I-shaped column</sub>|
<sub> [[Base plate supporting a Rectangular HSS (RHS) column|NodeSteelFromGeometry]]</sub>|<sub>Base plate supporting a Rectangular HSS (RHS) column</sub>|
<sub> [[Base plate supporting a Circular HSS (CHS) column|NodeSteelFromGeometry]]</sub>|<sub>Base plate supporting a Circular HSS (CHS) column</sub>|
## HSS Connections
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Branch punching strength|NodeSteelBranchPunchingStrength]]</sub>|<sub>Branch punching strength</sub>|
<sub> [[Branch yielding from uneven load distribution strength|NodeSteelBranchYieldingFromUnevenLoadDistributionStrength]]</sub>|<sub>Branch yielding from uneven load distribution strength</sub>|
<sub> [[Chord sidewall local crippling strength|NodeSteelChordSidewallLocalCripplingStrength]]</sub>|<sub>Chord sidewall local crippling strength</sub>|
<sub> [[Chord sidewall local yielding strength|NodeSteelChordSidewallLocalYieldingStrength]]</sub>|<sub>Chord sidewall local yielding strength</sub>|
<sub> [[Chord sidewall shear strength|NodeSteelChordSidewallShearStrength]]</sub>|<sub>Chord sidewall shear strength</sub>|
<sub> [[Chord wall plastification strength|NodeSteelChordWallPlastificationStrength]]</sub>|<sub>Chord wall plastification strength</sub>|
<sub> [[HSS connection member type selection|NodeSteelHssConnectionMemberType]]</sub>|<sub>HSS connection member type selection</sub>|
<sub> [[HSS truss connection classification selection|NodeSteelHssTrussConnectionClassification]]</sub>|<sub>HSS truss connection classification selection</sub>|
<sub> [[HSS cap plate connection strength|NodeSteelHssCapPlateLocalYieldingOrCripplingOfHss]]</sub>|<sub>Strength of plate welded to cap plate</sub>|
<sub> [[HSS to longitudinal plate wall plastification of member|NodeSteelHssToLongitudinalPlateWallPlastification]]</sub>|<sub>Strength of HSS to longitudinal plate wall plastification strength</sub>|
<sub> [[HSS to longitudinal plate maximum plate thickness|NodeSteelHssToLongitudinalPlateMaximumPlateThicknessForShear]]</sub>|<sub>Maximum plate thickness for shear load</sub>|
<sub> [[HSS to transverse plate connection local crippling and yielding  of member|NodeSteelHssToTransversePlateLocalCripplingAndYieldingStrengthOfHss]]</sub>|<sub>Strength of plate welded to cap plate</sub>|
<sub> [[HSS to transverse plate connection  local punching of plate|NodeSteelHssToTransversePlateLocalPunchingStrengthOfPlate]]</sub>|<sub>Strength of plate welded to cap plate</sub>|
<sub> [[HSS to transverse plate connection local yielding of plate|NodeSteelHssToTransversePlateLocalYieldingStrengthOfPlate]]</sub>|<sub>Strength of plate welded to cap plate</sub>|
<sub> [[HSS transverse plate type|NodeSteelHSS transverse plate type]]</sub>|<sub>Hss transverse plate type</sub>|
## Beam Vibrations
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Beam frequency single|NodeSteelBeamFrequencySingle]]</sub>|<sub>Beam frequency single</sub>|
<sub> [[Combined beam-girder system frequency|NodeSteelBeamSystemFrequencyCombined]]</sub>|<sub>Combined beam-girder system frequency</sub>|
<sub> [[Beam location selection|NodeSteelBeamLocation]]</sub>|<sub>Beam location selection</sub>|
<sub> [[Joist to girder connection type selection|NodeSteelJoistToGirderConnectionType]]</sub>|<sub>Joist to girder connection type selection</sub>|
<sub> [[Joist effective panel width|NodeSteelJoistEffectivePanelWidth]]</sub>|<sub>Joist effective panel width</sub>|
<sub> [[Girder effective panel width|NodeSteelGirderEffectivePanelWidth]]</sub>|<sub>Girder effective panel width</sub>|
<sub> [[Joist mode effective weight|NodeSteelJoistModeEffectiveWeight]]</sub>|<sub>Joist mode effective weight</sub>|
<sub> [[Girder mode effective weight|NodeSteelGirderModeEffectiveWeight]]</sub>|<sub>Girder mode effective weight</sub>|
<sub> [[Combined mode effective weight|NodeSteelCombinedModeEffectiveWeight]]</sub>|<sub>Combined mode effective weight</sub>|
<sub> [[Floor occupancy type for vibration|NodeSteelFloorOccupancyTypeForVibration]]</sub>|<sub>Floor occupancy type for vibration</sub>|
<sub> [[Floor damping component selection|NodeSteelFloorDampingComponent]]</sub>|<sub>Floor damping component selection</sub>|
<sub> [[Modal damping|NodeSteelModalDamping]]</sub>|<sub>Modal damping</sub>|
<sub> [[Floor acceleration limit|NodeSteelFloorAccelerationLimit]]</sub>|<sub>Floor acceleration limit</sub>|
<sub> [[Floor predicted acceleration|NodeSteelFloorPredictedAcceleration]]</sub>|<sub>Floor predicted acceleration</sub>|
<sub> [[Adjacent span weight increase type|NodeSteelAdjacentSpanWeightIncreaseType]]</sub>|<sub>Adjacent span weight increase type</sub>|
## Web Openings
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Composite I-Beam web opening shear strength|NodeSteelCompositeIBeamWebOpeningShearStrength]]</sub>|<sub>Composite I-Beam web opening shear strength</sub>|
<sub> [[Steel I-Beam web opening shear strength|NodeSteelSteelIBeamWebOpeningShearStrength]]</sub>|<sub>Steel I-Beam web opening shear strength</sub>|


