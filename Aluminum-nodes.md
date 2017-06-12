Aluminum design nodes allow you to perform calculations in accordance with **AA-2015** standard (Aluminum Design Guide 2015 Edition).
The following rules general rules apply to all steel nodes:
* All calculations use **LRFD** format
* All calculations are performed in **kip, in, ksi units**. Please pay attention to consistency of units, especially when specifying lengths of members (they need to be converted to inches).

Below is the list of available nodes:

# General
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Material selection |Aluminum.MaterialSelection]]</sub>|<sub>Material selection </sub>|
<sub> [[Aluminum material|Aluminum.AluminumMaterial]]</sub>|<sub>Aluminum material</sub>|
<sub> [[Material mechanical properties|Aluminum.MaterialMechanicalProperties]]</sub>|<sub>Material mechanical properties</sub>|
<sub> [[Material weld case selection|Aluminum.MaterialWeldCaseSelection]]</sub>|<sub>Material weld case selection</sub>|
<sub> [[Stress type selection|Aluminum.StressTypeSelection]]</sub>|<sub>Stress type selection</sub>|
<sub> [[Section subelement type selection|Aluminum.SectionSubelementTypeSelection]]</sub>|<sub>Section subelement type selection</sub>|
<sub> [[Lateral support type selection|Aluminum.LateralSupportTypeSelection]]</sub>|<sub>Lateral support type selection</sub>|
<sub> [[Buckling constants|Aluminum.BucklingConstants]]</sub>|<sub>Buckling constants</sub>|
# Flexure
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Flexural local buckling critical stress|Aluminum.FlexuralLocalBucklingCriticalStress]]</sub>|<sub>Buckling modification factor</sub>|
<sub> [[Flexural local buckling|Aluminum.FlexuralLocalBuckling]]</sub>|<sub>Flexural local buckling</sub>|
<sub> [[Flexural yielding and rupture|Aluminum.FlexuralYieldingAndRupture]]</sub>|<sub>Flexural yielding and rupture</sub>|
<sub> [[Flexural lateral-torsional buckling|Aluminum.FlexuralLateralTorsionalBuckling]]</sub>|<sub>Flexural lateral-torsional buckling</sub>|
<sub> [[Compressive critical stress|Aluminum.CompressiveCriticalStress]]</sub>|<sub>Buckling modification factor</sub>|
<sub> [[Compression local buckling|Aluminum.CompressionLocalBuckling]]</sub>|<sub></sub>|
<sub> [[Compression flexural buckling|Aluminum.CompressionFlexuralBuckling]]</sub>|<sub>Compression flexural buckling</sub>|
<sub> [[Shear yielding and rupture|Aluminum.ShearYieldingAndRupture]]</sub>|<sub>Shear yielding and rupture</sub>|
