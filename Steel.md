Structural steel nodes allow you to perform calculations in accordance with **AISC 360-10** standard.
The following rules general rules apply to all steel nodes:
* All calculations use **LRFD** format
* All calculations are performed in **kip, in, ksi units**. Please pay attention to consistency of units, especially when specifying lengths of members (they need to be converted to inches).

Below is the list of available nodes:

# General

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Recommended material selection |Steel.AISC.General.SteelMaterial]]</sub>|<sub>Selection of material and grade for structural steel</sub>|
<sub> [[Material mechanical properties|Steel.AISC.General.MaterialProperties.MaterialMechanicalProperties]]</sub>|<sub>Yield and ultimate stress for slected steel material as well as modulus of elasticity and shear modulus</sub>|


# Tension

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Tensile strength |Steel.AISC.Tension.TensileStrength]]</sub>|<sub>Member tensile strength </sub>|
<sub> [[Shear lag case selection|Steel.AISC.Tension.ShearLagCase]]</sub>|<sub>Selection of case for calculation of shear lag factor</sub>|
<sub> [[Shear lag factor|Steel.AISC.Tension.ShearLagFactor]]</sub>|<sub>Shear lag factor</sub>|
<sub> [[Effective net area |Steel.AISC.Tension.EffectiveNetArea]]</sub>|<sub>Effective area for tensile strength</sub>|

# Compression

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[FlexuralBucklingStrength|Steel.AISC.Compression.FlexuralBucklingStrength]]</sub>|<sub>Flexural buckling strength</sub>|
<sub> [[TorsionalAndFlexuralTorsionalBucklingStrength|Steel.AISC.Compression.TorsionalAndFlexuralTorsionalBucklingStrength]]</sub>|<sub>Torsional and flexural torsional buckling strength</sub>|



# Flexure

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Buckling modification factor|Steel.AISC.Flexure.GeneralParameters.BucklingModificationFactor]]</sub>|<sub>Buckling modification factor</sub>|
<sub> [[Buckling modification factor by Beam Case Id|Steel.AISC.Flexure.GeneralParameters.BucklingModificationFactorByBeamCaseId]]</sub>|<sub>Buckling modification factor</sub>|
<sub> [[Flexural yielding|Steel.AISC.Flexure.FlexuralYielding]]</sub>|<sub>Flexural yielding</sub>|
<sub> [[Limiting length for flexural yielding|Steel.AISC.Flexure.LimitingLengthForFlexuralYielding]]</sub>|<sub>Limiting length for flexural yielding</sub>|
<sub> [[Limiting length for flexural inelastic buckling|Steel.AISC.Flexure.LimitingLengthForFlexuralInelasticBuckling]]</sub>|<sub>Limiting length for flexural inelastic buckling</sub>|
<sub> [[Flexural lateral-torsional buckling|Steel.AISC.Flexure.FlexuralLateralTorsionalBuckling]]</sub>|<sub>Flexural lateral-torsional buckling</sub>|
<sub> [[Flexural  flange local buckling |Steel.AISC.Flexure.FlexuralFlangeLocalBuckling]]</sub>|<sub>Flexural  flange local buckling </sub>|
<sub> [[Flexural compression flange yielding |Steel.AISC.Flexure.FlexuralCompressionFlangeYielding]]</sub>|<sub>Flexural compression flange yielding </sub>|
<sub> [[Flexural tension flange yielding |Steel.AISC.Flexure.FlexuralTensionFlangeYielding]]</sub>|<sub>Flexural tension flange yielding </sub>|
<sub> [[Flexural web or wall local buckling|Steel.AISC.Flexure.FlexuralWebOrWallLocalBuckling]]</sub>|<sub>Flexural web or wall local buckling</sub>|
<sub> [[Flexural leg or stem local buckling|Steel.AISC.Flexure.FlexuralLegOrStemLocalBuckling]]</sub>|<sub>Flexural leg or stem local buckling</sub>|

# Shear

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Shear case selection for noncircular member|Steel.AISC.Shear.ShearCaseNonCircular]]</sub>|<sub>Shear case noncircular</sub>|
<sub> [[Shear strength noncircular member|Steel.AISC.Shear.ShearStrengthNonCircular]]</sub>|<sub>Shear strength noncircular member</sub>|
<sub> [[Shear strength circular member|Steel.AISC.Shear.ShearStrengthCircular]]</sub>|<sub>Shear strength circular member</sub>|


# Combination

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Combined forces member type selection|Steel.AISC.Combination.CombinationCaseId]]</sub>|<sub>Combined forces member type selection</sub>|
<sub> [[Interaction ratio|Steel.AISC.Combination.InteractionRatio]]</sub>|<sub>Interaction ratio for the combination of forces</sub>|

# Composite

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Beam effective slab width|Steel.AISC.Composite.Flexure.BeamEffectiveSlabWidth]]</sub>|<sub>Beam effective slab width</sub>|
<sub> [[Deck condition selection|Steel.AISC.Composite.Anchor.DeckConditionSelection]]</sub>|<sub>Strength of headed  anchor</sub>|
<sub> [[Headed anchor position and group factors|Steel.AISC.Composite.Anchor.HeadedAnchorPositionAndGroupFactors]]</sub>|<sub>Strength of headed stud anchor</sub>|
<sub> [[Headed anchor weld case selection|Steel.AISC.Composite.Anchor.HeadedAnchorWeldCaseSelection]]</sub>|<sub>Strength of headed stud anchor</sub>|
<sub> [[Shear strength of headed anchor|Steel.AISC.Composite.Anchor.ShearStrengthOfHeadedAnchor]]</sub>|<sub>Shear strength of headed  anchor</sub>|
<sub> [[Tensile strength of headed anchor|Steel.AISC.Composite.Anchor.TensileStrengthOfHeadedAnchor]]</sub>|<sub>Tensile strength of headed  anchor</sub>|
<sub> [[Sum of anchor strength for beam design|Steel.AISC.Composite.Anchor.DesignSumOfAnchorStrengths]]</sub>|<sub>Strength of headed stud anchor</sub>|
<sub> [[Lower-bound moment of inertia|Steel.AISC.Composite.Flexure.LowerBoundMomentOfInertia]]</sub>|<sub>Lower-bound moment of inertia</sub>|
<sub> [[Positive moment flexural strength |Steel.AISC.Composite.Flexure.PositiveMomentFlexuralStrength]]</sub>|<sub>Positive moment flexural strength </sub>|
<sub> [[Composite steel I shape from shape Id|Steel.AISC.Composite.Sections.CompositeSectionI.FromShapeId]]</sub>|<sub>Composite steel I shape from shape Id</sub>|
<sub> [[Composite steel I shape from shape from geometry|Steel.AISC.Composite.Sections.CompositeSectionI.FromGeometry]]</sub>|<sub>Composite steel I shape from shape from geometry</sub>|
<sub> [[Composite steel general shape|Steel.AISC.Composite.Sections.CompositeSectionGeneral.FromShape]]</sub>|<sub>Composite steel general shape</sub>|

# Connection

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Beam cope case selection|Steel.AISC.Connection.AffectedElements.BeamCopeCase]]</sub>|<sub>Beam cope case selection</sub>|
<sub> [[Bearing bolt combined tension and shear|Steel.AISC.Connection.Bolted.ModifiedBoltShearStrength]]</sub>|<sub>Bearing bolt combined tension and shear</sub>|
<sub> [[Bearing bolt shear strength|Steel.AISC.Connection.Bolted.BearingBoltShearStrength]]</sub>|<sub>Bearing bolt shear strength</sub>|
<sub> [[Bearing strength at bolt hole|Steel.AISC.Connection.Bolted.BearingStrengthAtBoltHole]]</sub>|<sub>Bearing strength at bolt hole</sub>|
<sub> [[Block shear strength|Steel.AISC.Connection.AffectedElements.BlockShearStrength]]</sub>|<sub>Block shear strength</sub>|
<sub> [[Bolt diameter selection|Steel.AISC.Connection.BoltDiameter]]</sub>|<sub>Selection of bolt diameter</sub>|
<sub> [[Bolt faying surface selection|Steel.AISC.Connection.BoltFayingSurfaceClass]]</sub>|<sub>Bolt faying surface selection</sub>|
<sub> [[Bolt filler case selection|Steel.AISC.Connection.BoltFillerCaseSelection]]</sub>|<sub>Bolt filler case selection</sub>|
<sub> [[Bolt hole deformation selection|Steel.AISC.Connection.DeformationAtTheBoltHoleAtServiceLoad]]</sub>|<sub>Bolt hole deformation</sub>|
<sub> [[Bolt hole type selection|Steel.AISC.Connection.TypeOfBoltHole]]</sub>|<sub>Bolt hole type</sub>|
<sub> [[Bolt minimum edge distance|Steel.AISC.Connection.Bolted.MinimumBoltEdgeDistance]]</sub>|<sub>Bolt minimum edge distance</sub>|
<sub> [[Bolt clear distance|Steel.AISC.Connection.Bolted.BoltClearDistance]]</sub>|<sub>Bolt minimum edge distance</sub>|
<sub> [[Bolt nominal hole dimension|Steel.AISC.Connection.Bolted.BoltHoleSize]]</sub>|<sub>Bolt nominal hole dimension</sub>|
<sub> [[Bolt nominal shear stress|Steel.AISC.Connection.Bolted.BearingBoltNominalShearStress]]</sub>|<sub>Bolt nominal shear stress from AISC Table J3.2</sub>|
<sub> [[Bolt nominal tensile stress|Steel.AISC.Connection.Bolted.BoltNominalTensileStress]]</sub>|<sub>Bolt nominal tensile stress from AISC Table J3.2</sub>|
<sub> [[Bolt tensile strength|Steel.AISC.Connection.Bolted.BoltTensileStrength]]</sub>|<sub>Bolt tensile strength</sub>|
<sub> [[Bolt thread inclusion selection|Steel.AISC.Connection.ThreadCase]]</sub>|<sub>Bolt thread inclusion selection</sub>|
<sub> [[Concentrated force flange local bending|Steel.AISC.Connection.AffectedElements.FlangeLocalBending]]</sub>|<sub>Concentrated force flange local bending</sub>|
<sub> [[Concentrated force web compression buckling|Steel.AISC.Connection.AffectedElements.WebCompressionBuckling]]</sub>|<sub>Concentrated force web compression buckling</sub>|
<sub> [[Concentrated force web local crippling |Steel.AISC.Connection.AffectedElements.WebLocalCrippling]]</sub>|<sub>Concentrated force web local crippling </sub>|
<sub> [[Concentrated force web local yielding|Steel.AISC.Connection.AffectedElements.WebLocalYielding]]</sub>|<sub>Concentrated force web local yielding</sub>|
<sub> [[Concentrated force web panel zone shear|Steel.AISC.Connection.AffectedElements.WebPanelZoneShear]]</sub>|<sub>Concentrated force web panel zone shear</sub>|
<sub> [[Concentrated force web sidesway buckling |Steel.AISC.Connection.AffectedElements.WebSideswayBuckling]]</sub>|<sub>Concentrated force web sidesway buckling </sub>|
<sub> [[Plate strength in compression |Steel.AISC.Connection.AffectedElements.PlateStrengthInCompression]]</sub>|<sub>Connected element strength in compression </sub>|
<sub> [[Connected element strength in flexure |Steel.AISC.Connection.AffectedElements.ConnectedElementStrengthInFlexure]]</sub>|<sub>Connected element strength in flexure </sub>|
<sub> [[Connected element strength in shear |Steel.AISC.Connection.AffectedElements.ConnectedElementStrengthInShear]]</sub>|<sub>Connected element strength in shear </sub>|
<sub> [[Connected element strength in tension |Steel.AISC.Connection.AffectedElements.ConnectedElementStrengthInTension]]</sub>|<sub>Connected element strength in tension </sub>|
<sub> [[Coped section strength in flexure|Steel.AISC.Connection.AffectedElements.CopedSectionStrengthInFlexure]]</sub>|<sub>Coped section strength in flexure</sub>|
<sub> [[Eccentrically loaded bolt group coefficient|Steel.AISC.Connection.Bolted.BoltGroupCoefficient]]</sub>|<sub>Eccentrically loaded bolt group coefficient</sub>|
<sub> [[Eccentrically loaded bolt group strength|Steel.AISC.Connection.Bolted.BoltGroupStrength]]</sub>|<sub>Eccentrically loaded bolt group strength</sub>|
<sub> [[Eccentrically loaded weld group coefficient|Steel.AISC.Connection.Welded.FilletWeldGroupCoefficient]]</sub>|<sub>Eccentrically loaded weld group coefficient</sub>|
<sub> [[Eccentrically loaded fillet weld group strength|Steel.AISC.Connection.Welded.FilletWeldGroupEccentricLoadStrength]]</sub>|<sub>Eccentrically loaded fillet weld group strength</sub>|
<sub> [[Concentrically loaded fillet weld group strength|Steel.AISC.Connection.Welded.FilletWeldGroupConcentricLoadStrength]]</sub>|<sub>Concentrically loaded fillet weld group strength</sub>|
<sub> [[Weld load type and direction|Steel.AISC.Connection.TypeOfLoadOnWeld]]</sub>|<sub>Load type and direction for weld</sub>|
<sub> [[Prying action maximum tension force|Steel.AISC.Connection.Bolted.MaximumTensileForceWithEffectsOfPryingAction]]</sub>|<sub>Prying action maximum tension force</sub>|
<sub> [[Prying action minimum plate thickness|Steel.AISC.Connection.Bolted.MinimumPlateThicknessEffectsOfPryingAction]]</sub>|<sub>Prying action minimum plate thickness</sub>|
<sub> [[Slip-critical bolt combined tension and shear|Steel.AISC.Connection.Bolted.SlipCriticalBoltCombinedTensionAndShear]]</sub>|<sub>Modified shear strength slip-critical bolt combined tension and shear </sub>|
<sub> [[Slip-critical bolt shear strength|Steel.AISC.Connection.Bolted.SlipCriticalBoltShearStrength]]</sub>|<sub>Slip-critical bolt shear strength</sub>|
<sub> [[Stress distribution selection|Steel.AISC.Connection.ConnectionStressDistribution]]</sub>|<sub>Stress distribution selection</sub>|
<sub> [[Weld group pattern selection|Steel.AISC.Connection.WeldGroupType]]</sub>|<sub>Weld group pattern selection</sub>|
<sub> [[Weld minimum size|Steel.AISC.Connection.Welded.MinimumWeldSize]]</sub>|<sub>Weld minimum size</sub>|
<sub> [[Weld strength|Steel.AISC.Connection.Welded.WeldStrength]]</sub>|<sub>Weld strength</sub>|
<sub> [[Weld type selection|Steel.AISC.Connection.TypeOfWeld]]</sub>|<sub>Weld type selection</sub>|
<sub> [[Shear area case selection|Steel.AISC.Connection.ShearAreaCaseSelection]]</sub>|<sub>Case selection for shear area calculations in affected elements in connections (block shear, shear yielding, shear rupture).</sub>|
<sub> [[Bolt group shear and tension areas|Steel.AISC.Connection.AffectedElements.BoltGroupShearAndTensionAreas]]</sub>|<sub>Net and gross shear and tension areas for block shear, shear yielding and shear rupture calculations</sub>|
<sub> [[Bolt group bearing strength|Steel.AISC.Connection.AffectedElements.BoltGroupBearingStrength]]</sub>|<sub>Strength of bolt group for the bearing on base material limit state</sub>|
<sub> [[Whitmore section width|Steel.AISC.Connection.AffectedElements.WhitmoreSectionWidth]]</sub>|<sub>Width of Whitmore section</sub>|
<sub> [[Extended single plate maximum plate thickness|Steel.AISC.Connection.SpecialCase.ExtendedSinglePlate.ExtendedSinglePlateMaxPlateThickness]]</sub>|<sub>Extended single plate maximum plate thickness</sub>|
<sub> [[Extended single plate shear strength without stabilizer|Steel.AISC.Connection.SpecialCase.ExtendedSinglePlate.ExtendedSinglePlateShearStrengthWithoutStabilizer]]</sub>|<sub>Extended single plate shear strength if no stabilizer plates are added</sub>|
<sub> [[Stabilized extended single plate torsional moment|Steel.AISC.Connection.SpecialCase.ExtendedSinglePlate.StabilizedExtendedSinglePlateTorsionalMoment]]</sub>|<sub>Extended single plate design moment, to be compared with flexural strength of stabilized single plate</sub>|
<sub> [[Stabilized extended single plate torsional strength|Steel.AISC.Connection.SpecialCase.ExtendedSinglePlate.StabilizedExtendedSinglePlateTorsionalStrength]]</sub>|<sub>Torsional strength of extended single plate per AISC SCM Chapter 10</sub>|
<sub> [[Extended single plate flexural buckling strength|Steel.AISC.Connection.SpecialCase.ExtendedSinglePlate.ExtendedSinglePlateFlexuralBucklingStrength]]</sub>|<sub>Flexural strength of extended single plate</sub>|
<sub> [[Weld strength for outstanding legs of back to back angles|Steel.AISC.Connection.SpecialCase.DoubleAngle.WeldStrengthForOutstandingLegsOfBacktoBackAngles]]</sub>|<sub>Weld strength for outstanding legs of back to back angles</sub>|
<sub> [[Weld strength for vertical legs of seat|Steel.AISC.Connection.SpecialCase.Seated.WeldStrengthForVerticalLegsOfSeat]]</sub>|<sub>Weld strength for vertical legs of seat</sub>|
<sub> [[Triangular seat stiffener plate thickness to preclude buckling|Steel.AISC.Connection.SpecialCase.Seated.TriangularSeatStiffenerPlateThicknessToPrecludeBuckling]]</sub>|<sub>Triangular seat stiffener plate thickness to preclude buckling</sub>|
<sub> [[Triangular seat stiffener forces|Steel.AISC.Connection.SpecialCase.Seated.TriangularSeatStiffenerForces]]</sub>|<sub>Triangular seat stiffener forces</sub>|
<sub> [[Triangular seat stiffener strength|Steel.AISC.Connection.SpecialCase.Seated.TriangularSeatStiffenerStrength]]</sub>|<sub>Triangular seat stiffener strength</sub>|
<sub> [[Gusset plate configuration selection|Steel.AISC.Connection.GussetPlateConfigurationId]]</sub>|<sub>Gusset plate configuration selection</sub>|
<sub> [[Gusset plate configuration compactness|Steel.AISC.Connection.AffectedElements.GussetPlateConfigurationCompactness]]</sub>|<sub>Gusset plate configuration compactness</sub>|
<sub> [[GussetPlateEffectiveCompressionLength|Steel.AISC.Connection.AffectedElements.GussetPlateEffectiveCompressionLength]]</sub>|<sub>Gusset plate effective compression length</sub>|
<sub> [[Minimum thickness of material supporting fillet weld|Steel.AISC.Connection.AffectedElements.MinimumThicknessOfMaterialSupportingFilletWeld]]</sub>|<sub>Gusset plate effective compression length</sub>|
<sub> [[Alpha ideal (gusset to column connection)|Steel.AISC.Connection.UniformForceMethod.GussetToColumnConnectionAlphaIdeal]]</sub>|<sub>Distance from the face of the column flange or web to the ideal centroid of the gusset-to-beam connection for brace connection.</sub>|
<sub> [[Beta ideal (gusset  to beam  connection)|Steel.AISC.Connection.UniformForceMethod.GussetToBeamConnectionBetaIdeal]]</sub>|<sub>Distance from the face of the beam flange to the ideal centroid of the gusset-to-column connection for brace connection.</sub>|
<sub> [[UFM  forces no moments at interfaces|Steel.AISC.Connection.UniformForceMethod.UFMForcesNoMomentsAtInterfaces]]</sub>|<sub></sub>|
<sub> [[UFM forces moment at beam gusset interface|Steel.AISC.Connection.UniformForceMethod.UFMForcesMomentAtBeamGussetInterface]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when moment is present at BEAM-to-gusset interface. </sub>|
<sub> [[UFM forces moment at column gusset interface|Steel.AISC.Connection.UniformForceMethod.UFMForcesMomentAtColumnGussetInterface]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when moment is present at COLUMN-to-gusset interface. </sub>|
<sub> [[UFM forces special case 1|Steel.AISC.Connection.UniformForceMethod.UFMForcesSpecialCase1]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Non concentric connection case, when when the line of brace force goes through point with coordinate offsets x_brace, y_brace.</sub>|
<sub> [[UFM forces special case 2|Steel.AISC.Connection.UniformForceMethod.UFMForcesSpecialCase2]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when beam shear reaction contribution is reduced by a force  DeltaV_b.</sub>|
<sub> [[UFM forces special case 3|Steel.AISC.Connection.UniformForceMethod.UFMForcesSpecialCase3]]</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when gusset is connected to beam only.</sub>|
<sub> [[Base plate|Steel.AISC.Connection.BasePlateShape.BasePlateShape]]</sub>|<sub>Base plate object required for calculations of minimum thickness etc.</sub>|
<sub> [[Base plate bearing strength|Steel.AISC.Connection.BasePlate.BasePlateBearingStrength]]</sub>|<sub>Base plate bearing strength</sub>|
<sub> [[Concentrically loaded  base plate minimum thickness|Steel.AISC.Connection.BasePlate.ConcentricallyLoadedBasePlateMinimumThickness]]</sub>|<sub>Concentrically loaded  base plate minimum thickness</sub>|
<sub> [[Eccentically  loaded  base plate minimum thickness|Steel.AISC.Connection.BasePlate.EccenticallyLoadedBasePlateMinimumThickness]]</sub>|<sub>Eccentically  loaded  base plate minimum thickness</sub>|
<sub> [[Tension loaded base plate minimum thickness|Steel.AISC.Connection.BasePlate.TensionLoadedBasePlateMinimumThickness]]</sub>|<sub>Tension loaded base plate minimum thickness</sub>|




