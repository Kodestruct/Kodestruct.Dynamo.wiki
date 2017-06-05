Aluminum design nodes allow you to perform calculations in accordance with **AA-2015** standard (Aluminum Design Guide 2015 Edition).
The following rules general rules apply to all steel nodes:
* All calculations use **LRFD** format
* All calculations are performed in **kip, in, ksi units**. Please pay attention to consistency of units, especially when specifying lengths of members (they need to be converted to inches).

Below is the list of available nodes:

# General
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Material selection |NodeAluminumMaterialSelection]]</sub>|<sub>Material selection </sub>|
<sub> [[Aluminum material|NodeAluminumAluminumMaterial]]</sub>|<sub>Aluminum material</sub>|
<sub> [[Material mechanical properties|NodeAluminumMaterialMechanicalProperties]]</sub>|<sub>Material mechanical properties</sub>|
<sub> [[Material weld case selection|NodeAluminumMaterialWeldCaseSelection]]</sub>|<sub>Material weld case selection</sub>|
<sub> [[Stress type selection|NodeAluminumStressTypeSelection]]</sub>|<sub>Stress type selection</sub>|
<sub> [[Section subelement type selection|NodeAluminumSectionSubelementTypeSelection]]</sub>|<sub>Section subelement type selection</sub>|
<sub> [[Lateral support type selection|NodeAluminumLateralSupportTypeSelection]]</sub>|<sub>Lateral support type selection</sub>|
<sub> [[Buckling constants|NodeAluminumBucklingConstants]]</sub>|<sub>Buckling constants</sub>|
# Flexure
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Flexural local buckling critical stress|NodeAluminumFlexuralLocalBucklingCriticalStress]]</sub>|<sub>Buckling modification factor</sub>|
<sub> [[Flexural local buckling|NodeAluminumFlexuralLocalBuckling]]</sub>|<sub>Flexural local buckling</sub>|
<sub> [[Flexural yielding and rupture|NodeAluminumFlexuralYieldingAndRupture]]</sub>|<sub>Flexural yielding and rupture</sub>|
