Reinforced concrete nodes allow you to perform calculations based on ACI 318-14 standard.

The following rules general rules apply to all steel nodes:
* All calculations use **LRFD** format
* All calculations are performed in **kip, in, ksi units**. Please pay attention to consistency of units, especially when specifying lengths of members (they need to be converted to inches).

Below is the list of available nodes:

# General
##  Concrete
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Concrete material by strength and weight type|NodeWoodByStrengthAndWeightType]]</sub>|<sub>Rebar material</sub>|
<sub> [[Concrete material by strength and weight|NodeWoodByStrengthAndWeight]]</sub>|<sub>Rebar material</sub>|
<sub> [[Concrete material weight selection|NodeWoodConcreteMaterialWeightSelection]]</sub>|<sub>Concrete material weight selection</sub>|
<sub> [[Lightweight concrete type selection|NodeWoodLightweightConcreteTypeSelection]]</sub>|<sub>Lightweight concrete type selection</sub>|
##  Rebar
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Rebar material|NodeWoodByRebarSpecificationId]]</sub>|<sub>Rebar material</sub>|
<sub> [[Rebar size selection|NodeWoodRebarSizeSelection]]</sub>|<sub>Rebar size selection</sub>|
<sub> [[Bar area and diameter|NodeWoodBarAreaAndDiameter]]</sub>|<sub>Bar area and diameter</sub>|
<sub> [[Rebar area by Id and number of bars|NodeWoodRebarAreaByIdAndNumberOfBars]]</sub>|<sub>Rebar area by number of bars</sub>|
<sub> [[Rebar area by element width and Id and spacing|NodeWoodRebarAreaByElementWidthAndIdAndSpacing]]</sub>|<sub>Rebar area by width and spacing</sub>|
<sub> [[Rebar string by Id and number of bars|NodeWoodRebarStringByIdAndNumberOfBars]]</sub>|<sub>Rebar string by number of bars</sub>|
<sub> [[Rebar string by element width and Id and spacing|NodeWoodRebarStringByElementWidthAndIdAndSpacing]]</sub>|<sub>Rebar string by width and spacing</sub>|
<sub> [[Confinement type selection|NodeWoodConfinementReinforcementTypeSelection]]</sub>|<sub>Type of confinement reinforcement</sub>|
<sub> [[Rebar coating selection |NodeWoodRebarCoatingSelection]]</sub>|<sub>Rebar material specification selection </sub>|
<sub> [[Rebar material|NodeWoodRebarMaterial]]</sub>|<sub>Rebar material by specification Id</sub>|
<sub> [[Rebar material by yield stress|NodeWoodRebarMaterial]]</sub>|<sub>Rebar material by yield stress</sub>|
<sub> [[Rebar material properties|NodeWoodRebarMaterialProperties]]</sub>|<sub>Rebar material properties</sub>|
# Section
##  SectionTypes
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Boundary zone by RebarSize and Spacing|NodeWoodByRebarSizeAndSpacing]]</sub>|<sub>Boundary zone by RebarSize and Spacing</sub>|
<sub> [[Boundary zone by width RebarSize and spacing|NodeWoodByWidthAndRebarSizeAndSpacing]]</sub>|<sub>Boundary zone by width RebarSize and spacing</sub>|
<sub> [[Shear wall|NodeWoodByWallGeometryAndBoundaryZones]]</sub>|<sub>Rectangular section singly reinforced</sub>|
<sub> [[Rectangular section singly reinforced|NodeWoodByWidthHeigthAndReinforcementArea]]</sub>|<sub>Rectangular section singly reinforced</sub>|
<sub> [[Rectangular section doubly reinforced|NodeWoodRectangularSectionDoublyReinforced]]</sub>|<sub>Rectangular section doubly reinforced</sub>|
<sub> [[Rectangular section arbitrary reinforcement|NodeWoodRectangularSectionFourSideReinforced]]</sub>|<sub>Rectangular section arbitrary reinforcement</sub>|
##  FlexureAndAxialForce
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Flexural strength|NodeWoodFlexuralStrength]]</sub>|<sub>Flexural strength</sub>|
<sub> [[Minimum non-prestressed beam flexural reinforcement area|NodeWoodMinimumNonPrestressedBeamFlexuralReinforcementArea]]</sub>|<sub>Minimum non-prestressed beam flexural reinforcement area</sub>|
<sub> [[Cracked moment of inertia|NodeWoodCrackedMomentOfInertia]]</sub>|<sub>Cracked moment of inertia</sub>|
<sub> [[Cracking moment|NodeWoodCrackingMoment]]</sub>|<sub>Cracking moment</sub>|
<sub> [[Effective moment of inertia|NodeWoodEffectiveMomentOfInertia]]</sub>|<sub>Effective moment of inertia</sub>|
<sub> [[Minimum beam transverse rebar area for shear|NodeWoodMinimumTransverseRebarAreaShear]]</sub>|<sub>Minimum beam transverse rebar area for shear</sub>|
<sub> [[Maximum compressive strength|NodeWoodMaximumCompressiveStrength]]</sub>|<sub>Maximum compressive strength</sub>|
<sub> [[Moment strength with axial force|NodeWoodMaximumMomentFromAxialForce]]</sub>|<sub>Moment strength with axial force</sub>|
##  General
<sub> [[Reinforcement ratio|NodeWoodReinforcementRatio]]</sub>|<sub>Reinforcement ratio</sub>|
##  ShearAndTorsion
###  OneWay
<sub> [[One way  shear strength provided by concrete|NodeWoodOneWayShearStrengthProvidedByConcrete]]</sub>|<sub>One way  shear strength provided by concrete</sub>|
<sub> [[One way  shear strength provided by rebar|NodeWoodOneWayShearStrengthProvidedByRebar]]</sub>|<sub>One way  shear strength provided by rebar</sub>|
<sub> [[Total one way  shear strength|NodeWoodTotalOneWayShearStrength]]</sub>|<sub>Total one way  shear strength</sub>|
<sub> [[Required one way shear reinforcement|NodeWoodRequiredOneWayShearReinforcement]]</sub>|<sub>Required one way shear reinforcement</sub>|
<sub> [[Upper limint on one way shear strength|NodeWoodUpperLimitOnShearStrength]]</sub>|<sub>Maximum one way shear strength interaction</sub>|
###  ShearFriction
<sub> [[Shear friction contact surface selection|NodeWoodShearFrictionContactSurfaceSelection]]</sub>|<sub>Shear friction contact surface selection</sub>|
<sub> [[Shear friction strength|NodeWoodShearFrictionStrength]]</sub>|<sub>Shear friction strength</sub>|
###  TwoWayShear
<sub> [[Punching shear perimeter configuration type selection|NodeWoodPunchingPerimeterConfigurationSelection]]</sub>|<sub>Punching shear perimeter configuration type selection</sub>|
<sub> [[Shear perimeter by type|NodeWoodByColumnType]]</sub>|<sub>Shear perimeter by type</sub>|
<sub> [[Shear perimeter from lines|NodeWoodByLineGeometry]]</sub>|<sub>Shear perimeter from lines</sub>|
<sub> [[Two way shear  stress from concentric  load|NodeWoodTwoWayShearStressFromConcentricLoad]]</sub>|<sub>Two way shear  stress from concentric  load</sub>|
<sub> [[Two way shear stress from moment and shear|NodeWoodTwoWayShearStressFromMomentAndShear]]</sub>|<sub>Two way shear stress from moment</sub>|
<sub> [[Two-way shear strength provided by unreinforced concrete|NodeWoodTwoWayShearStrengthProvidedByConcrete]]</sub>|<sub>Two-way shear strength provided by unreinforced concrete</sub>|
<sub> [[Two-way shear strength provided by reinforced concrete|NodeWoodTwoWayShearStrengthProvidedByConcrete]]</sub>|<sub>Two-way shear strength provided by unreinforced concrete</sub>|
###  Torsion
<sub> [[Treshold torsion|NodeWoodThresholdTorsion]]</sub>|<sub>Treshold torsion</sub>|
<sub> [[Required longitudinal torsion rebar|NodeWoodRequiredLongitudinalTorsionRebar]]</sub>|<sub>Required longitudinal torsion rebar</sub>|
<sub> [[Required transverse torsion rebar|NodeWoodRequiredTransverseTorsionAndShearRebar]]</sub>|<sub>Required transverse torsion rebar</sub>|
<sub> [[Maximum torsional and shear strength interaction|NodeWoodMaximumTorsionalAndShearStrengthInteraction]]</sub>|<sub>Maximum torsional and shear strength interaction</sub>|
# Details
<sub> [[Rebar splice class|NodeWoodRebarSpliceClass]]</sub>|<sub>Rebar splice class</sub>|
<sub> [[Rebar casting position|NodeWoodRebarCastingPosition]]</sub>|<sub>Rebar casting position</sub>|
<sub> [[Rebar hook type|NodeWoodRebarHookType]]</sub>|<sub>Rebar hook type</sub>|
<sub> [[Rebar coating type|NodeWoodRebarCoatingType]]</sub>|<sub>Rebar coating type</sub>|
<sub> [[Enclosing rebar direction|NodeWoodEnclosingRebarDirection]]</sub>|<sub>Enclosing rebar direction</sub>|
<sub> [[Tension development length (basic)|NodeWoodStraightBarTensionDevelopmentLengthBasic]]</sub>|<sub>Tension development length (basic)</sub>|
<sub> [[Tension development length (detailed)|NodeWoodStraightBarTensionDevelopmentLengthDetailed]]</sub>|<sub>Tension development length (detailed)</sub>|
<sub> [[Tension lap splice length (basic)|NodeWoodStraightBarTensionLapSpliceLengthBasic]]</sub>|<sub>Tension lap splice length (basic)</sub>|
<sub> [[Tension lap splice length (detailed)|NodeWoodStraightBarTensionLapSpliceLengthDetailed]]</sub>|<sub>Tension lap splice length (detailed)</sub>|
<sub> [[Standard hook tension development length (basic)|NodeWoodStandardHookTensionDevelopmentLengthBasic]]</sub>|<sub>Standard hook tension development length</sub>|
<sub> [[Standard hook tension development length (detailed)|NodeWoodStandardHookTensionDevelopmentLengthDetailed]]</sub>|<sub>Standard hook tension development length</sub>|
<sub> [[Compression development length (basic)|NodeWoodCompressionDevelopmentLengthBasic]]</sub>|<sub>Compression development length Basic</sub>|
<sub> [[Compression development length (detailed)|NodeWoodCompressionDevelopmentLengthDetailed]]</sub>|<sub>Compression development length Detailed</sub>|
<sub> [[Compression lap splice length|NodeWoodCompressionLapSpliceLength]]</sub>|<sub>Compression lap splice length Basic</sub>|
<sub> [[Bar clear cover|NodeWoodBarClearCover]]</sub>|<sub>Bar clear cover</sub>|
<sub> [[Tendon clear cover|NodeWoodTendonClearCover]]</sub>|<sub>Tendon clear cover</sub>|
<sub> [[Clear cover case selection|NodeWoodClearCoverCaseSelection]]</sub>|<sub>Rebar material specification selection </sub>|
<sub> [[Cover to reinforcement centroid|NodeWoodCoverToRebarCentroid]]</sub>|<sub>Cover to reinforcement centroid</sub>|
