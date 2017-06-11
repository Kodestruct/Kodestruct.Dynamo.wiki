Reinforced concrete nodes allow you to perform calculations based on ACI 318-14 standard.

The following rules general rules apply to all steel nodes:
* All calculations use **LRFD** format
* All calculations are performed in **kip, in, ksi units**. Please pay attention to the consistency of units, especially when specifying lengths of members (they need to be converted to inches).

Below is the list of available nodes:

# General
##  Concrete
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Concrete material by strength and weight type|Concrete.ByStrengthAndWeightType]]</sub>|<sub>Rebar material</sub>|
<sub> [[Concrete material by strength and weight|Concrete.ByStrengthAndWeight]]</sub>|<sub>Rebar material</sub>|
<sub> [[Concrete material weight selection|Concrete.ConcreteMaterialWeightSelection]]</sub>|<sub>Concrete material weight selection</sub>|
<sub> [[Lightweight concrete type selection|Concrete.LightweightConcreteTypeSelection]]</sub>|<sub>Lightweight concrete type selection</sub>|
##  Rebar
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Rebar material|Concrete.ByRebarSpecificationId]]</sub>|<sub>Rebar material</sub>|
<sub> [[Rebar size selection|Concrete.RebarSizeSelection]]</sub>|<sub>Rebar size selection</sub>|
<sub> [[Bar area and diameter|Concrete.BarAreaAndDiameter]]</sub>|<sub>Bar area and diameter</sub>|
<sub> [[Rebar area by Id and number of bars|Concrete.RebarAreaByIdAndNumberOfBars]]</sub>|<sub>Rebar area by number of bars</sub>|
<sub> [[Rebar area by element width and Id and spacing|Concrete.RebarAreaByElementWidthAndIdAndSpacing]]</sub>|<sub>Rebar area by width and spacing</sub>|
<sub> [[Rebar string by Id and number of bars|Concrete.RebarStringByIdAndNumberOfBars]]</sub>|<sub>Rebar string by number of bars</sub>|
<sub> [[Rebar string by element width and Id and spacing|Concrete.RebarStringByElementWidthAndIdAndSpacing]]</sub>|<sub>Rebar string by width and spacing</sub>|
<sub> [[Confinement type selection|Concrete.ConfinementReinforcementTypeSelection]]</sub>|<sub>Type of confinement reinforcement</sub>|
<sub> [[Rebar coating selection |Concrete.RebarCoatingSelection]]</sub>|<sub>Rebar material specification selection </sub>|
<sub> [[Rebar material|Concrete.RebarMaterial]]</sub>|<sub>Rebar material by specification Id</sub>|
<sub> [[Rebar material by yield stress|Concrete.RebarMaterial]]</sub>|<sub>Rebar material by yield stress</sub>|
<sub> [[Rebar material properties|Concrete.RebarMaterialProperties]]</sub>|<sub>Rebar material properties</sub>|
# Section
##  SectionTypes
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Boundary zone by RebarSize and Spacing|Concrete.ByRebarSizeAndSpacing]]</sub>|<sub>Boundary zone by RebarSize and Spacing</sub>|
<sub> [[Boundary zone by width RebarSize and spacing|Concrete.ByWidthAndRebarSizeAndSpacing]]</sub>|<sub>Boundary zone by width RebarSize and spacing</sub>|
<sub> [[Shear wall|Concrete.ByWallGeometryAndBoundaryZones]]</sub>|<sub>Rectangular section singly reinforced</sub>|
<sub> [[Rectangular section singly reinforced|Concrete.ByWidthHeigthAndReinforcementArea]]</sub>|<sub>Rectangular section singly reinforced</sub>|
<sub> [[Rectangular section doubly reinforced|Concrete.RectangularSectionDoublyReinforced]]</sub>|<sub>Rectangular section doubly reinforced</sub>|
<sub> [[Rectangular section arbitrary reinforcement|Concrete.RectangularSectionFourSideReinforced]]</sub>|<sub>Rectangular section arbitrary reinforcement</sub>|
##  FlexureAndAxialForce
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Flexural strength|Concrete.FlexuralStrength]]</sub>|<sub>Flexural strength</sub>|
<sub> [[Minimum non-prestressed beam flexural reinforcement area|Concrete.MinimumNonPrestressedBeamFlexuralReinforcementArea]]</sub>|<sub>Minimum non-prestressed beam flexural reinforcement area</sub>|
<sub> [[Cracked moment of inertia|Concrete.CrackedMomentOfInertia]]</sub>|<sub>Cracked moment of inertia</sub>|
<sub> [[Cracking moment|Concrete.CrackingMoment]]</sub>|<sub>Cracking moment</sub>|
<sub> [[Effective moment of inertia|Concrete.EffectiveMomentOfInertia]]</sub>|<sub>Effective moment of inertia</sub>|
<sub> [[Minimum beam transverse rebar area for shear|Concrete.MinimumTransverseRebarAreaShear]]</sub>|<sub>Minimum beam transverse rebar area for shear</sub>|
<sub> [[Maximum compressive strength|Concrete.MaximumCompressiveStrength]]</sub>|<sub>Maximum compressive strength</sub>|
<sub> [[Moment strength with axial force|Concrete.MaximumMomentFromAxialForce]]</sub>|<sub>Moment strength with axial force</sub>|
##  General
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Reinforcement ratio|Concrete.ReinforcementRatio]]</sub>|<sub>Reinforcement ratio</sub>|
##  ShearAndTorsion
###  OneWay
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[One way  shear strength provided by concrete|Concrete.OneWayShearStrengthProvidedByConcrete]]</sub>|<sub>One way  shear strength provided by concrete</sub>|
<sub> [[One way  shear strength provided by rebar|Concrete.OneWayShearStrengthProvidedByRebar]]</sub>|<sub>One way  shear strength provided by rebar</sub>|
<sub> [[Total one way  shear strength|Concrete.TotalOneWayShearStrength]]</sub>|<sub>Total one way  shear strength</sub>|
<sub> [[Required one way shear reinforcement|Concrete.RequiredOneWayShearReinforcement]]</sub>|<sub>Required one way shear reinforcement</sub>|
<sub> [[Upper limint on one way shear strength|Concrete.UpperLimitOnShearStrength]]</sub>|<sub>Maximum one way shear strength interaction</sub>|
###  ShearFriction
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Shear friction contact surface selection|Concrete.ShearFrictionContactSurfaceSelection]]</sub>|<sub>Shear friction contact surface selection</sub>|
<sub> [[Shear friction strength|Concrete.ShearFrictionStrength]]</sub>|<sub>Shear friction strength</sub>|
###  TwoWayShear
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Punching shear perimeter configuration type selection|Concrete.PunchingPerimeterConfigurationSelection]]</sub>|<sub>Punching shear perimeter configuration type selection</sub>|
<sub> [[Shear perimeter by type|Concrete.ByColumnType]]</sub>|<sub>Shear perimeter by type</sub>|
<sub> [[Shear perimeter from lines|Concrete.ByLineGeometry]]</sub>|<sub>Shear perimeter from lines</sub>|
<sub> [[Two way shear  stress from concentric  load|Concrete.TwoWayShearStressFromConcentricLoad]]</sub>|<sub>Two way shear  stress from concentric  load</sub>|
<sub> [[Two way shear stress from moment and shear|Concrete.TwoWayShearStressFromMomentAndShear]]</sub>|<sub>Two way shear stress from moment</sub>|
<sub> [[Two-way shear strength provided by unreinforced concrete|Concrete.TwoWayShearStrengthProvidedByConcrete]]</sub>|<sub>Two-way shear strength provided by unreinforced concrete</sub>|
<sub> [[Two-way shear strength provided by reinforced concrete|Concrete.TwoWayShearStrengthProvidedByConcrete]]</sub>|<sub>Two-way shear strength provided by unreinforced concrete</sub>|
###  Torsion
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Treshold torsion|Concrete.ThresholdTorsion]]</sub>|<sub>Treshold torsion</sub>|
<sub> [[Required longitudinal torsion rebar|Concrete.RequiredLongitudinalTorsionRebar]]</sub>|<sub>Required longitudinal torsion rebar</sub>|
<sub> [[Required transverse torsion rebar|Concrete.RequiredTransverseTorsionAndShearRebar]]</sub>|<sub>Required transverse torsion rebar</sub>|
<sub> [[Maximum torsional and shear strength interaction|Concrete.MaximumTorsionalAndShearStrengthInteraction]]</sub>|<sub>Maximum torsional and shear strength interaction</sub>|
# Details
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Rebar splice class|Concrete.RebarSpliceClass]]</sub>|<sub>Rebar splice class</sub>|
<sub> [[Rebar casting position|Concrete.RebarCastingPosition]]</sub>|<sub>Rebar casting position</sub>|
<sub> [[Rebar hook type|Concrete.RebarHookType]]</sub>|<sub>Rebar hook type</sub>|
<sub> [[Rebar coating type|Concrete.RebarCoatingType]]</sub>|<sub>Rebar coating type</sub>|
<sub> [[Enclosing rebar direction|Concrete.EnclosingRebarDirection]]</sub>|<sub>Enclosing rebar direction</sub>|
<sub> [[Tension development length (basic)|Concrete.StraightBarTensionDevelopmentLengthBasic]]</sub>|<sub>Tension development length (basic)</sub>|
<sub> [[Tension development length (detailed)|Concrete.StraightBarTensionDevelopmentLengthDetailed]]</sub>|<sub>Tension development length (detailed)</sub>|
<sub> [[Tension lap splice length (basic)|Concrete.StraightBarTensionLapSpliceLengthBasic]]</sub>|<sub>Tension lap splice length (basic)</sub>|
<sub> [[Tension lap splice length (detailed)|Concrete.StraightBarTensionLapSpliceLengthDetailed]]</sub>|<sub>Tension lap splice length (detailed)</sub>|
<sub> [[Standard hook tension development length (basic)|Concrete.StandardHookTensionDevelopmentLengthBasic]]</sub>|<sub>Standard hook tension development length</sub>|
<sub> [[Standard hook tension development length (detailed)|Concrete.StandardHookTensionDevelopmentLengthDetailed]]</sub>|<sub>Standard hook tension development length</sub>|
<sub> [[Compression development length (basic)|Concrete.CompressionDevelopmentLengthBasic]]</sub>|<sub>Compression development length Basic</sub>|
<sub> [[Compression development length (detailed)|Concrete.CompressionDevelopmentLengthDetailed]]</sub>|<sub>Compression development length Detailed</sub>|
<sub> [[Compression lap splice length|Concrete.CompressionLapSpliceLength]]</sub>|<sub>Compression lap splice length Basic</sub>|
<sub> [[Bar clear cover|Concrete.BarClearCover]]</sub>|<sub>Bar clear cover</sub>|
<sub> [[Tendon clear cover|Concrete.TendonClearCover]]</sub>|<sub>Tendon clear cover</sub>|
<sub> [[Clear cover case selection|Concrete.ClearCoverCaseSelection]]</sub>|<sub>Rebar material specification selection </sub>|
<sub> [[Cover to reinforcement centroid|Concrete.CoverToRebarCentroid]]</sub>|<sub>Cover to reinforcement centroid</sub>|
