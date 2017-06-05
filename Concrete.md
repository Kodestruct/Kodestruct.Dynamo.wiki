Reinforced concrete nodes allow you to perform calculations based on ACI 318-14 standard.

The following rules general rules apply to all steel nodes:
* All calculations use **LRFD** format
* All calculations are performed in **kip, in, ksi units**. Please pay attention to the consistency of units, especially when specifying lengths of members (they need to be converted to inches).

Below is the list of available nodes:

# General
##  Concrete
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Concrete material by strength and weight type|NodeConcreteByStrengthAndWeightType]]</sub>|<sub>Rebar material</sub>|
<sub> [[Concrete material by strength and weight|NodeConcreteByStrengthAndWeight]]</sub>|<sub>Rebar material</sub>|
<sub> [[Concrete material weight selection|NodeConcreteConcreteMaterialWeightSelection]]</sub>|<sub>Concrete material weight selection</sub>|
<sub> [[Lightweight concrete type selection|NodeConcreteLightweightConcreteTypeSelection]]</sub>|<sub>Lightweight concrete type selection</sub>|
##  Rebar
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Rebar material|NodeConcreteByRebarSpecificationId]]</sub>|<sub>Rebar material</sub>|
<sub> [[Rebar size selection|NodeConcreteRebarSizeSelection]]</sub>|<sub>Rebar size selection</sub>|
<sub> [[Bar area and diameter|NodeConcreteBarAreaAndDiameter]]</sub>|<sub>Bar area and diameter</sub>|
<sub> [[Rebar area by Id and number of bars|NodeConcreteRebarAreaByIdAndNumberOfBars]]</sub>|<sub>Rebar area by number of bars</sub>|
<sub> [[Rebar area by element width and Id and spacing|NodeConcreteRebarAreaByElementWidthAndIdAndSpacing]]</sub>|<sub>Rebar area by width and spacing</sub>|
<sub> [[Rebar string by Id and number of bars|NodeConcreteRebarStringByIdAndNumberOfBars]]</sub>|<sub>Rebar string by number of bars</sub>|
<sub> [[Rebar string by element width and Id and spacing|NodeConcreteRebarStringByElementWidthAndIdAndSpacing]]</sub>|<sub>Rebar string by width and spacing</sub>|
<sub> [[Confinement type selection|NodeConcreteConfinementReinforcementTypeSelection]]</sub>|<sub>Type of confinement reinforcement</sub>|
<sub> [[Rebar coating selection |NodeConcreteRebarCoatingSelection]]</sub>|<sub>Rebar material specification selection </sub>|
<sub> [[Rebar material|NodeConcreteRebarMaterial]]</sub>|<sub>Rebar material by specification Id</sub>|
<sub> [[Rebar material by yield stress|NodeConcreteRebarMaterial]]</sub>|<sub>Rebar material by yield stress</sub>|
<sub> [[Rebar material properties|NodeConcreteRebarMaterialProperties]]</sub>|<sub>Rebar material properties</sub>|
# Section
##  SectionTypes
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Boundary zone by RebarSize and Spacing|NodeConcreteByRebarSizeAndSpacing]]</sub>|<sub>Boundary zone by RebarSize and Spacing</sub>|
<sub> [[Boundary zone by width RebarSize and spacing|NodeConcreteByWidthAndRebarSizeAndSpacing]]</sub>|<sub>Boundary zone by width RebarSize and spacing</sub>|
<sub> [[Shear wall|NodeConcreteByWallGeometryAndBoundaryZones]]</sub>|<sub>Rectangular section singly reinforced</sub>|
<sub> [[Rectangular section singly reinforced|NodeConcreteByWidthHeigthAndReinforcementArea]]</sub>|<sub>Rectangular section singly reinforced</sub>|
<sub> [[Rectangular section doubly reinforced|NodeConcreteRectangularSectionDoublyReinforced]]</sub>|<sub>Rectangular section doubly reinforced</sub>|
<sub> [[Rectangular section arbitrary reinforcement|NodeConcreteRectangularSectionFourSideReinforced]]</sub>|<sub>Rectangular section arbitrary reinforcement</sub>|
##  FlexureAndAxialForce
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Flexural strength|NodeConcreteFlexuralStrength]]</sub>|<sub>Flexural strength</sub>|
<sub> [[Minimum non-prestressed beam flexural reinforcement area|NodeConcreteMinimumNonPrestressedBeamFlexuralReinforcementArea]]</sub>|<sub>Minimum non-prestressed beam flexural reinforcement area</sub>|
<sub> [[Cracked moment of inertia|NodeConcreteCrackedMomentOfInertia]]</sub>|<sub>Cracked moment of inertia</sub>|
<sub> [[Cracking moment|NodeConcreteCrackingMoment]]</sub>|<sub>Cracking moment</sub>|
<sub> [[Effective moment of inertia|NodeConcreteEffectiveMomentOfInertia]]</sub>|<sub>Effective moment of inertia</sub>|
<sub> [[Minimum beam transverse rebar area for shear|NodeConcreteMinimumTransverseRebarAreaShear]]</sub>|<sub>Minimum beam transverse rebar area for shear</sub>|
<sub> [[Maximum compressive strength|NodeConcreteMaximumCompressiveStrength]]</sub>|<sub>Maximum compressive strength</sub>|
<sub> [[Moment strength with axial force|NodeConcreteMaximumMomentFromAxialForce]]</sub>|<sub>Moment strength with axial force</sub>|
##  General
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Reinforcement ratio|NodeConcreteReinforcementRatio]]</sub>|<sub>Reinforcement ratio</sub>|
##  ShearAndTorsion
###  OneWay
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[One way  shear strength provided by concrete|NodeConcreteOneWayShearStrengthProvidedByConcrete]]</sub>|<sub>One way  shear strength provided by concrete</sub>|
<sub> [[One way  shear strength provided by rebar|NodeConcreteOneWayShearStrengthProvidedByRebar]]</sub>|<sub>One way  shear strength provided by rebar</sub>|
<sub> [[Total one way  shear strength|NodeConcreteTotalOneWayShearStrength]]</sub>|<sub>Total one way  shear strength</sub>|
<sub> [[Required one way shear reinforcement|NodeConcreteRequiredOneWayShearReinforcement]]</sub>|<sub>Required one way shear reinforcement</sub>|
<sub> [[Upper limint on one way shear strength|NodeConcreteUpperLimitOnShearStrength]]</sub>|<sub>Maximum one way shear strength interaction</sub>|
###  ShearFriction
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Shear friction contact surface selection|NodeConcreteShearFrictionContactSurfaceSelection]]</sub>|<sub>Shear friction contact surface selection</sub>|
<sub> [[Shear friction strength|NodeConcreteShearFrictionStrength]]</sub>|<sub>Shear friction strength</sub>|
###  TwoWayShear
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Punching shear perimeter configuration type selection|NodeConcretePunchingPerimeterConfigurationSelection]]</sub>|<sub>Punching shear perimeter configuration type selection</sub>|
<sub> [[Shear perimeter by type|NodeConcreteByColumnType]]</sub>|<sub>Shear perimeter by type</sub>|
<sub> [[Shear perimeter from lines|NodeConcreteByLineGeometry]]</sub>|<sub>Shear perimeter from lines</sub>|
<sub> [[Two way shear  stress from concentric  load|NodeConcreteTwoWayShearStressFromConcentricLoad]]</sub>|<sub>Two way shear  stress from concentric  load</sub>|
<sub> [[Two way shear stress from moment and shear|NodeConcreteTwoWayShearStressFromMomentAndShear]]</sub>|<sub>Two way shear stress from moment</sub>|
<sub> [[Two-way shear strength provided by unreinforced concrete|NodeConcreteTwoWayShearStrengthProvidedByConcrete]]</sub>|<sub>Two-way shear strength provided by unreinforced concrete</sub>|
<sub> [[Two-way shear strength provided by reinforced concrete|NodeConcreteTwoWayShearStrengthProvidedByConcrete]]</sub>|<sub>Two-way shear strength provided by unreinforced concrete</sub>|
###  Torsion
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Treshold torsion|NodeConcreteThresholdTorsion]]</sub>|<sub>Treshold torsion</sub>|
<sub> [[Required longitudinal torsion rebar|NodeConcreteRequiredLongitudinalTorsionRebar]]</sub>|<sub>Required longitudinal torsion rebar</sub>|
<sub> [[Required transverse torsion rebar|NodeConcreteRequiredTransverseTorsionAndShearRebar]]</sub>|<sub>Required transverse torsion rebar</sub>|
<sub> [[Maximum torsional and shear strength interaction|NodeConcreteMaximumTorsionalAndShearStrengthInteraction]]</sub>|<sub>Maximum torsional and shear strength interaction</sub>|
# Details
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Rebar splice class|NodeConcreteRebarSpliceClass]]</sub>|<sub>Rebar splice class</sub>|
<sub> [[Rebar casting position|NodeConcreteRebarCastingPosition]]</sub>|<sub>Rebar casting position</sub>|
<sub> [[Rebar hook type|NodeConcreteRebarHookType]]</sub>|<sub>Rebar hook type</sub>|
<sub> [[Rebar coating type|NodeConcreteRebarCoatingType]]</sub>|<sub>Rebar coating type</sub>|
<sub> [[Enclosing rebar direction|NodeConcreteEnclosingRebarDirection]]</sub>|<sub>Enclosing rebar direction</sub>|
<sub> [[Tension development length (basic)|NodeConcreteStraightBarTensionDevelopmentLengthBasic]]</sub>|<sub>Tension development length (basic)</sub>|
<sub> [[Tension development length (detailed)|NodeConcreteStraightBarTensionDevelopmentLengthDetailed]]</sub>|<sub>Tension development length (detailed)</sub>|
<sub> [[Tension lap splice length (basic)|NodeConcreteStraightBarTensionLapSpliceLengthBasic]]</sub>|<sub>Tension lap splice length (basic)</sub>|
<sub> [[Tension lap splice length (detailed)|NodeConcreteStraightBarTensionLapSpliceLengthDetailed]]</sub>|<sub>Tension lap splice length (detailed)</sub>|
<sub> [[Standard hook tension development length (basic)|NodeConcreteStandardHookTensionDevelopmentLengthBasic]]</sub>|<sub>Standard hook tension development length</sub>|
<sub> [[Standard hook tension development length (detailed)|NodeConcreteStandardHookTensionDevelopmentLengthDetailed]]</sub>|<sub>Standard hook tension development length</sub>|
<sub> [[Compression development length (basic)|NodeConcreteCompressionDevelopmentLengthBasic]]</sub>|<sub>Compression development length Basic</sub>|
<sub> [[Compression development length (detailed)|NodeConcreteCompressionDevelopmentLengthDetailed]]</sub>|<sub>Compression development length Detailed</sub>|
<sub> [[Compression lap splice length|NodeConcreteCompressionLapSpliceLength]]</sub>|<sub>Compression lap splice length Basic</sub>|
<sub> [[Bar clear cover|NodeConcreteBarClearCover]]</sub>|<sub>Bar clear cover</sub>|
<sub> [[Tendon clear cover|NodeConcreteTendonClearCover]]</sub>|<sub>Tendon clear cover</sub>|
<sub> [[Clear cover case selection|NodeConcreteClearCoverCaseSelection]]</sub>|<sub>Rebar material specification selection </sub>|
<sub> [[Cover to reinforcement centroid|NodeConcreteCoverToRebarCentroid]]</sub>|<sub>Cover to reinforcement centroid</sub>|
