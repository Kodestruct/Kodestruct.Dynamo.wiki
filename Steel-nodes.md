Structural steel nodes allow you to perform calculations in accordance with **AISC 360-10** standard.
The following rules general rules apply to all steel nodes:
* All calculations use **LRFD** format
* All calculations are performed in **kip, in, ksi units**. Please pay attention to consistency of units, especially when specifying lengths of members (they need to be converted to inches).

Below is the list of available nodes:


# General
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Recommended material selection |Steel.SteelMaterial]]</sub>|<sub>Selection of material and grade for structural steel</sub>|
<sub> [[Material mechanical properties|Steel.MaterialMechanicalProperties]]</sub>|<sub>Yield and ultimate stress for slected steel material as well as modulus of elasticity and shear modulus</sub>|
# Tension
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Tensile strength |Steel.TensileStrength]]</sub>|<sub>Member tensile strength </sub>|
<sub> [[Shear lag case selection|Steel.ShearLagCase]]</sub>|<sub>Selection of case for calculation of shear lag factor</sub>|
<sub> [[Shear lag factor|Steel.ShearLagFactor]]</sub>|<sub>Shear lag factor</sub>|
<sub> [[Effective net area |Steel.EffectiveNetArea]]</sub>|<sub>Effective area for tensile strength</sub>|
# Compression
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[FlexuralBucklingStrength|Steel.FlexuralBucklingStrength]]</sub>|<sub>Flexural buckling strength</sub>|
<sub> [[TorsionalAndFlexuralTorsionalBucklingStrength|Steel.TorsionalAndFlexuralTorsionalBucklingStrength]]</sub>|<sub>Torsional and flexural torsional buckling strength</sub>|
# Flexure
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Buckling modification factor|Steel.BucklingModificationFactor]]</sub>|<sub>Buckling modification factor</sub>|
<sub> [[Flexural yielding|Steel.FlexuralYielding]]</sub>|<sub>Flexural yielding</sub>|
<sub> [[Limiting length for flexural yielding|Steel.LimitingLengthForFlexuralYielding]]</sub>|<sub>Limiting length for flexural yielding</sub>|
<sub> [[Limiting length for flexural inelastic buckling|Steel.LimitingLengthForFlexuralInelasticBuckling]]</sub>|<sub>Limiting length for flexural inelastic buckling</sub>|
<sub> [[Flexural lateral-torsional buckling|Steel.FlexuralLateralTorsionalBuckling]]</sub>|<sub>Flexural lateral-torsional buckling</sub>|
<sub> [[Flexural  flange local buckling |Steel.FlexuralFlangeLocalBuckling]]</sub>|<sub>Flexural  flange local buckling </sub>|
<sub> [[Flexural compression flange yielding |Steel.FlexuralCompressionFlangeYielding]]</sub>|<sub>Flexural compression flange yielding </sub>|
<sub> [[Flexural tension flange yielding |Steel.FlexuralTensionFlangeYielding]]</sub>|<sub>Flexural tension flange yielding </sub>|
<sub> [[Flexural web or wall local buckling|Steel.FlexuralWebOrWallLocalBuckling]]</sub>|<sub>Flexural web or wall local buckling</sub>|
<sub> [[Flexural leg or stem local buckling|Steel.FlexuralLegOrStemLocalBuckling]]</sub>|<sub>Flexural leg or stem local buckling</sub>|
# Shear
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Shear case selection for noncircular member|Steel.ShearCaseNonCircular]]</sub>|<sub>RHS shear section properties</sub>|
<sub> [[Shear strength noncircular member|Steel.ShearStrengthNonCircular]]</sub>|<sub>Shear case noncircular</sub>|
<sub> [[Shear strength noncircular member|Steel.ShearStrengthNonCircular]]</sub>|<sub>Shear strength noncircular member</sub>|
<sub> [[Shear strength circular member|Steel.ShearStrengthCircular]]</sub>|<sub>Shear strength circular member</sub>|
# Combination
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Combined forces member type selection|Steel.CombinationCaseId]]</sub>|<sub>Combined forces member type selection</sub>|
<sub> [[Interaction ratio|Steel.InteractionRatio]]</sub>|<sub>Interaction ratio for the combination of forces</sub>|
# Composite
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Beam effective slab width|Steel.BeamEffectiveSlabWidth]]</sub>|<sub>Beam effective slab width</sub>|
<sub> [[Deck condition selection|Steel.DeckConditionSelection]]</sub>|<sub>Strength of headed  anchor</sub>|
<sub> [[Headed anchor position and group factors|Steel.HeadedAnchorPositionAndGroupFactors]]</sub>|<sub>Strength of headed stud anchor</sub>|
<sub> [[Headed anchor weld case selection|Steel.HeadedAnchorWeldCaseSelection]]</sub>|<sub>Strength of headed stud anchor</sub>|
<sub> [[Shear strength of headed anchor|Steel.ShearStrengthOfHeadedAnchor]]</sub>|<sub>Shear strength of headed  anchor</sub>|
<sub> [[Tensile strength of headed anchor|Steel.TensileStrengthOfHeadedAnchor]]</sub>|<sub>Tensile strength of headed  anchor</sub>|
<sub> [[Sum of anchor strength for beam design|Steel.DesignSumOfAnchorStrengths]]</sub>|<sub>Strength of headed stud anchor</sub>|
<sub> [[Lower-bound moment of inertia|Steel.LowerBoundMomentOfInertia]]</sub>|<sub>Lower-bound moment of inertia</sub>|
<sub> [[Positive moment flexural strength |Steel.PositiveMomentFlexuralStrength]]</sub>|<sub>Positive moment flexural strength </sub>|
<sub> [[Composite steel I shape from shape Id|Steel.FromShapeId]]</sub>|<sub>Composite steel I shape from shape Id</sub>|
<sub> [[Composite steel I shape from shape from geometry|Steel.FromGeometry]]</sub>|<sub>Composite steel I shape from shape from geometry</sub>|
<sub> [[Composite steel general shape|Steel.FromShape]]</sub>|<sub>Composite steel general shape</sub>|
# Connections 
## General
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Beam cope case selection|Steel.BeamCopeCase]]</sub>|<sub>Beam cope case selection</sub>|
<sub> [[Bearing bolt combined tension and shear|Steel.ModifiedBoltShearStrength]]</sub>|<sub>Bearing bolt combined tension and shear</sub>|
<sub> [[Bearing bolt shear strength|Steel.BearingBoltShearStrength]]</sub>|<sub>Bearing bolt shear strength</sub>|
<sub> [[Bearing strength at bolt hole|Steel.BearingStrengthAtBoltHole]]</sub>|<sub>Bearing strength at bolt hole</sub>|
<sub> [[Block shear strength|Steel.BlockShearStrength]]</sub>|<sub>Block shear strength</sub>|
<sub> [[Bolt diameter selection|Steel.BoltDiameter]]</sub>|<sub>Selection of bolt diameter</sub>|
<sub> [[Bolt faying surface selection|Steel.BoltFayingSurfaceClass]]</sub>|<sub>Bolt faying surface selection</sub>|
<sub> [[Bolt filler case selection|Steel.BoltFillerCaseSelection]]</sub>|<sub>Bolt filler case selection</sub>|
<sub> [[Bolt hole deformation selection|Steel.DeformationAtTheBoltHoleAtServiceLoad]]</sub>|<sub>Bolt hole deformation</sub>|
<sub> [[Bolt hole type selection|Steel.TypeOfBoltHole]]</sub>|<sub>Bolt hole type</sub>|
<sub> [[Bolt minimum edge distance|Steel.MinimumBoltEdgeDistance]]</sub>|<sub>Bolt minimum edge distance</sub>|
<sub> [[Bolt clear distance|Steel.BoltClearDistance]]</sub>|<sub>Bolt minimum edge distance</sub>|
<sub> [[Bolt nominal hole dimension|Steel.BoltHoleSize]]</sub>|<sub>Bolt nominal hole dimension</sub>|
<sub> [[Bolt nominal shear stress|Steel.BearingBoltNominalShearStress]]</sub>|<sub>Bolt nominal shear stress from AISC Table J3.2</sub>|
<sub> [[Bolt nominal tensile stress|Steel.BoltNominalTensileStress]]</sub>|<sub>Bolt nominal tensile stress from AISC Table J3.2</sub>|
<sub> [[Bolt tensile strength|Steel.BoltTensileStrength]]</sub>|<sub>Bolt tensile strength</sub>|
<sub> [[Bolt thread inclusion selection|Steel.ThreadCase]]</sub>|<sub>Bolt thread inclusion selection</sub>|
<sub> [[Concentrated force flange local bending|Steel.FlangeLocalBending]]</sub>|<sub>Concentrated force flange local bending</sub>|
<sub> [[Concentrated force web compression buckling|Steel.WebCompressionBuckling]]</sub>|<sub>Concentrated force web compression buckling</sub>|
<sub> [[Concentrated force web local crippling |Steel.WebLocalCrippling]]</sub>|<sub>Concentrated force web local crippling </sub>|
<sub> [[Concentrated force web local yielding|Steel.WebLocalYielding]]</sub>|<sub>Concentrated force web local yielding</sub>|
<sub> [[Concentrated force web panel zone shear|Steel.WebPanelZoneShear]]</sub>|<sub>Concentrated force web panel zone shear</sub>|
<sub> [[Concentrated force web sidesway buckling |Steel.WebSideswayBuckling]]</sub>|<sub>Concentrated force web sidesway buckling </sub>|
<sub> [[Plate strength in compression |Steel.PlateStrengthInCompression]]</sub>|<sub>Connected element strength in compression </sub>|
<sub> [[Connected element strength in flexure |Steel.ConnectedElementStrengthInFlexure]]</sub>|<sub>Connected element strength in flexure </sub>|
<sub> [[Connected element strength in shear |Steel.ConnectedElementStrengthInShear]]</sub>|<sub>Connected element strength in shear </sub>|
<sub> [[Connected element strength in tension |Steel.ConnectedElementStrengthInTension]]</sub>|<sub>Connected element strength in tension </sub>|
<sub> [[Coped section strength in flexure|Steel.CopedSectionStrengthInFlexure]]</sub>|<sub>Coped section strength in flexure</sub>|
<sub> [[Eccentrically loaded bolt group coefficient|Steel.BoltGroupCoefficient]]</sub>|<sub>Eccentrically loaded bolt group coefficient</sub>|
<sub> [[Eccentrically loaded bolt group strength|Steel.BoltGroupStrength]]</sub>|<sub>Eccentrically loaded bolt group strength</sub>|
<sub> [[Eccentrically loaded weld group coefficient|Steel.FilletWeldGroupCoefficient]]</sub>|<sub>Eccentrically loaded weld group coefficient</sub>|
<sub> [[Eccentrically loaded fillet weld group strength|Steel.FilletWeldGroupEccentricLoadStrength]]</sub>|<sub>Eccentrically loaded fillet weld group strength</sub>|
<sub> [[Concentrically loaded fillet weld group strength|Steel.FilletWeldGroupConcentricLoadStrength]]</sub>|<sub>Concentrically loaded fillet weld group strength</sub>|
<sub> [[Weld load type and direction|Steel.TypeOfLoadOnWeld]]</sub>|<sub>Load type and direction for weld</sub>|
<sub> [[Prying action maximum tension force|Steel.MaximumTensileForceWithEffectsOfPryingAction]]</sub>|<sub>Prying action maximum tension force</sub>|
<sub> [[Prying action minimum plate thickness|Steel.MinimumPlateThicknessEffectsOfPryingAction]]</sub>|<sub>Prying action minimum plate thickness</sub>|
<sub> [[Slip-critical bolt combined tension and shear|Steel.SlipCriticalBoltCombinedTensionAndShear]]</sub>|<sub>Modified shear strength slip-critical bolt combined tension and shear </sub>|
<sub> [[Slip-critical bolt shear strength|Steel.SlipCriticalBoltShearStrength]]</sub>|<sub>Slip-critical bolt shear strength</sub>|
<sub> [[Stress distribution selection|Steel.ConnectionStressDistribution]]</sub>|<sub>Stress distribution selection</sub>|
<sub> [[Weld group pattern selection|Steel.WeldGroupType]]</sub>|<sub>Weld group pattern selection</sub>|
<sub> [[Weld minimum size|Steel.MinimumWeldSize]]</sub>|<sub>Weld minimum size</sub>|
<sub> [[Weld strength|Steel.WeldStrength]]</sub>|<sub>Weld strength</sub>|
<sub> [[Weld type selection|Steel.TypeOfWeld]]</sub>|<sub>Weld type selection</sub>|
<sub> [[Shear area case selection|Steel.ShearAreaCaseSelection]]</sub>|<sub>Case selection for shear area calculations in affected elements in connections (block shear, shear yielding, shear rupture).</sub>|
<sub> [[Bolt group shear and tension areas|Steel.BoltGroupShearAndTensionAreas]]</sub>|<sub>Net and gross shear and tension areas for block shear, shear yielding and shear rupture calculations</sub>|
<sub> [[Bolt group bearing strength|Steel.BoltGroupBearingStrength]]</sub>|<sub>Strength of bolt group for the bearing on base material limit state</sub>|
<sub> [[Whitmore section width|Steel.WhitmoreSectionWidth]]</sub>|<sub>Width of Whitmore section</sub>|
<sub> [[Extended single plate maximum plate thickness|Steel.ExtendedSinglePlateMaxPlateThickness]]</sub>|<sub>Extended single plate maximum plate thickness</sub>|
<sub> [[Extended single plate shear strength without stabilizer|Steel.ExtendedSinglePlateShearStrengthWithoutStabilizer]]</sub>|<sub>Extended single plate shear strength if no stabilizer plates are added</sub>|
<sub> [[Stabilized extended single plate torsional moment|Steel.StabilizedExtendedSinglePlateTorsionalMoment]]</sub>|<sub>Extended single plate design moment, to be compared with flexural strength of stabilized single plate</sub>|
<sub> [[Stabilized extended single plate torsional strength|Steel.StabilizedExtendedSinglePlateTorsionalStrength]]</sub>|<sub>Torsional strength of extended single plate per AISC SCM Chapter 10</sub>|
<sub> [[Extended single plate flexural buckling strength|Steel.ExtendedSinglePlateFlexuralBucklingStrength]]</sub>|<sub>Flexural strength of extended single plate</sub>|
<sub> [[Weld strength for outstanding legs of back to back angles|Steel.WeldStrengthForOutstandingLegsOfBacktoBackAngles]]</sub>|<sub>Weld strength for outstanding legs of back to back angles</sub>|
<sub> [[Weld strength for vertical legs of seat|Steel.WeldStrengthForVerticalLegsOfSeat]]</sub>|<sub>Weld strength for vertical legs of seat</sub>|
<sub> [[Triangular seat stiffener plate thickness to preclude buckling|Steel.TriangularSeatStiffenerPlateThicknessToPrecludeBuckling]]</sub>|<sub>Triangular seat stiffener plate thickness to preclude buckling</sub>|
<sub> [[Triangular seat stiffener forces|Steel.TriangularSeatStiffenerForces]]</sub>|<sub>Triangular seat stiffener forces</sub>|
<sub> [[Triangular seat stiffener strength|Steel.TriangularSeatStiffenerStrength]]</sub>|<sub>Triangular seat stiffener strength</sub>|
<sub> [[Gusset plate configuration selection|Steel.GussetPlateConfigurationId]]</sub>|<sub>Gusset plate configuration selection</sub>|
<sub> [[Gusset plate configuration compactness|Steel.GussetPlateConfigurationCompactness]]</sub>|<sub>Gusset plate configuration compactness</sub>|
<sub> [[GussetPlateEffectiveCompressionLength|Steel.GussetPlateEffectiveCompressionLength]]</sub>|<sub>Gusset plate effective compression length</sub>|
<sub> [[Minimum thickness of material supporting fillet weld|Steel.MinimumThicknessOfMaterialSupportingFilletWeld]]</sub>|<sub>Gusset plate effective compression length</sub>|
<sub> [[Alpha ideal (gusset to column connection)|Steel.GussetToColumnConnectionAlphaIdeal]]</sub>|<sub>Distance from the face of the column flange or web to the ideal centroid of the gusset-to-beam connection for brace connection.</sub>|
<sub> [[Beta ideal (gusset  to beam  connection)|Steel.GussetToBeamConnectionBetaIdeal]]</sub>|<sub>Distance from the face of the beam flange to the ideal centroid of the gusset-to-column connection for brace connection.</sub>|
<sub> [[UFM  forces no moments at interfaces|Steel.UFMForcesNoMomentsAtInterfaces]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when ideal gusset proportions (for distances alpha and beta) are satisfied and no moments are present at gusset interfaces. </sub>|
<sub> [[UFM forces moment at beam gusset interface|Steel.UFMForcesMomentAtBeamGussetInterface]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when moment is present at BEAM-to-gusset interface. </sub>|
<sub> [[UFM forces moment at column gusset interface|Steel.UFMForcesMomentAtColumnGussetInterface]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when moment is present at COLUMN-to-gusset interface. </sub>|
<sub> [[UFM forces special case 1|Steel.UFMForcesSpecialCase1]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Non concentric connection case, when when the line of brace force goes through point with coordinate offsets x_brace, y_brace.</sub>|
<sub> [[UFM forces special case 2|Steel.UFMForcesSpecialCase2]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when beam shear reaction contribution is reduced by a force  DeltaV_b.</sub>|
<sub> [[UFM forces special case 3|Steel.UFMForcesSpecialCase3]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when gusset is connected to beam only.</sub>|
<sub> [[Base plate bearing strength|Steel.BasePlateBearingStrength]]</sub>|<sub>Base plate bearing strength</sub>|
<sub> [[Concentrically loaded  base plate minimum thickness|Steel.ConcentricallyLoadedBasePlateMinimumThickness]]</sub>|<sub>Concentrically loaded  base plate minimum thickness</sub>|
<sub> [[Eccentrically  loaded  base plate minimum thickness|Steel.EccentricallyLoadedBasePlateMinimumThickness]]</sub>|<sub>Eccentrically  loaded  base plate minimum thickness</sub>|
<sub> [[Tension loaded base plate minimum thickness|Steel.TensionLoadedBasePlateMinimumThickness]]</sub>|<sub>Tension loaded base plate minimum thickness</sub>|
<sub> [[Base plate supporting a I-shaped column|Steel.FromGeometry]]</sub>|<sub>Base plate supporting a I-shaped column</sub>|
<sub> [[Base plate supporting a Rectangular HSS (RHS) column|Steel.FromGeometry]]</sub>|<sub>Base plate supporting a Rectangular HSS (RHS) column</sub>|
<sub> [[Base plate supporting a Circular HSS (CHS) column|Steel.FromGeometry]]</sub>|<sub>Base plate supporting a Circular HSS (CHS) column</sub>|
## HSS Connections
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Branch punching strength|Steel.BranchPunchingStrength]]</sub>|<sub>Branch punching strength</sub>|
<sub> [[Branch yielding from uneven load distribution strength|Steel.BranchYieldingFromUnevenLoadDistributionStrength]]</sub>|<sub>Branch yielding from uneven load distribution strength</sub>|
<sub> [[Chord sidewall local crippling strength|Steel.ChordSidewallLocalCripplingStrength]]</sub>|<sub>Chord sidewall local crippling strength</sub>|
<sub> [[Chord sidewall local yielding strength|Steel.ChordSidewallLocalYieldingStrength]]</sub>|<sub>Chord sidewall local yielding strength</sub>|
<sub> [[Chord sidewall shear strength|Steel.ChordSidewallShearStrength]]</sub>|<sub>Chord sidewall shear strength</sub>|
<sub> [[Chord wall plastification strength|Steel.ChordWallPlastificationStrength]]</sub>|<sub>Chord wall plastification strength</sub>|
<sub> [[HSS connection member type selection|Steel.HssConnectionMemberType]]</sub>|<sub>HSS connection member type selection</sub>|
<sub> [[HSS truss connection classification selection|Steel.HssTrussConnectionClassification]]</sub>|<sub>HSS truss connection classification selection</sub>|
<sub> [[HSS cap plate connection strength|Steel.HssCapPlateLocalYieldingOrCripplingOfHss]]</sub>|<sub>Strength of plate welded to cap plate</sub>|
<sub> [[HSS to longitudinal plate wall plastification of member|Steel.HssToLongitudinalPlateWallPlastification]]</sub>|<sub>Strength of HSS to longitudinal plate wall plastification strength</sub>|
<sub> [[HSS to longitudinal plate maximum plate thickness|Steel.HssToLongitudinalPlateMaximumPlateThicknessForShear]]</sub>|<sub>Maximum plate thickness for shear load</sub>|
<sub> [[HSS to transverse plate connection local crippling and yielding  of member|Steel.HssToTransversePlateLocalCripplingAndYieldingStrengthOfHss]]</sub>|<sub>Strength of plate welded to cap plate</sub>|
<sub> [[HSS to transverse plate connection  local punching of plate|Steel.HssToTransversePlateLocalPunchingStrengthOfPlate]]</sub>|<sub>Strength of plate welded to cap plate</sub>|
<sub> [[HSS to transverse plate connection local yielding of plate|Steel.HssToTransversePlateLocalYieldingStrengthOfPlate]]</sub>|<sub>Strength of plate welded to cap plate</sub>|
<sub> [[HSS transverse plate type|Steel.HSS transverse plate type]]</sub>|<sub>Hss transverse plate type</sub>|
## Beam Vibrations
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Beam frequency single|Steel.BeamFrequencySingle]]</sub>|<sub>Beam frequency single</sub>|
<sub> [[Combined beam-girder system frequency|Steel.BeamSystemFrequencyCombined]]</sub>|<sub>Combined beam-girder system frequency</sub>|
<sub> [[Beam location selection|Steel.BeamLocation]]</sub>|<sub>Beam location selection</sub>|
<sub> [[Joist to girder connection type selection|Steel.JoistToGirderConnectionType]]</sub>|<sub>Joist to girder connection type selection</sub>|
<sub> [[Joist effective panel width|Steel.JoistEffectivePanelWidth]]</sub>|<sub>Joist effective panel width</sub>|
<sub> [[Girder effective panel width|Steel.GirderEffectivePanelWidth]]</sub>|<sub>Girder effective panel width</sub>|
<sub> [[Joist mode effective weight|Steel.JoistModeEffectiveWeight]]</sub>|<sub>Joist mode effective weight</sub>|
<sub> [[Girder mode effective weight|Steel.GirderModeEffectiveWeight]]</sub>|<sub>Girder mode effective weight</sub>|
<sub> [[Combined mode effective weight|Steel.CombinedModeEffectiveWeight]]</sub>|<sub>Combined mode effective weight</sub>|
<sub> [[Floor occupancy type for vibration|Steel.FloorOccupancyTypeForVibration]]</sub>|<sub>Floor occupancy type for vibration</sub>|
<sub> [[Floor damping component selection|Steel.FloorDampingComponent]]</sub>|<sub>Floor damping component selection</sub>|
<sub> [[Modal damping|Steel.ModalDamping]]</sub>|<sub>Modal damping</sub>|
<sub> [[Floor acceleration limit|Steel.FloorAccelerationLimit]]</sub>|<sub>Floor acceleration limit</sub>|
<sub> [[Floor predicted acceleration|Steel.FloorPredictedAcceleration]]</sub>|<sub>Floor predicted acceleration</sub>|
<sub> [[Adjacent span weight increase type|Steel.AdjacentSpanWeightIncreaseType]]</sub>|<sub>Adjacent span weight increase type</sub>|
## Web Openings
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Composite I-Beam web opening shear strength|Steel.CompositeIBeamWebOpeningShearStrength]]</sub>|<sub>Composite I-Beam web opening shear strength</sub>|
<sub> [[Steel I-Beam web opening shear strength|Steel.SteelIBeamWebOpeningShearStrength]]</sub>|<sub>Steel I-Beam web opening shear strength</sub>|


