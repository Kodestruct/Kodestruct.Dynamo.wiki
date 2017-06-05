Wood design nodes allow you to perform calculations in accordance with **NDS-2015** standard.
The following rules general rules apply to all steel nodes:
* All calculations use **LRFD** format
* All calculations are performed in **kip, in, ksi units**. Please pay attention to consistency of units, especially when specifying lengths of members (they need to be converted to inches).

Below is the list of available nodes:

# General
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Wood member type|NodeWoodWoodMemberType]]</sub>|<sub>Wood member type</sub>|
<sub> [[Load combination type|NodeWoodLoadCombinationType]]</sub>|<sub>Load combination type</sub>|
<sub> [[Reference design value type|NodeWoodReferenceDesignValueType]]</sub>|<sub>Reference design value type</sub>|
<sub> [[Service moisture condition|NodeWoodServiceMoistureCondition]]</sub>|<sub>Service moisture condition</sub>|
<sub> [[Wood species|NodeWoodWoodSpeciesAndGrade]]</sub>|<sub>Wood species</sub>|
<sub> [[Wood commercial grade|NodeWoodWoodCommercialGrade]]</sub>|<sub>Wood commercial grade</sub>|
<sub> [[ReferenceValues|NodeWoodReferenceValues]]</sub>|<sub>ReferenceValues</sub>|
# Adjustment factors
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Column stability factor|NodeWoodColumnStabilityFactor]]</sub>|<sub>Column stability factor</sub>|
<sub> [[Flat use factor|NodeWoodFlatUseFactor]]</sub>|<sub>Flat use factor</sub>|
<sub> [[Incising factor|NodeWoodIncisingFactor]]</sub>|<sub>Incising factor</sub>|
<sub> [[Repetitive member factor|NodeWoodRepetitiveMemberFactor]]</sub>|<sub>Repetitive member factor</sub>|
<sub> [[Size factor|NodeWoodSizeFactor]]</sub>|<sub>Size factor</sub>|
<sub> [[Temperature factor|NodeWoodTemperatureFactor]]</sub>|<sub>Temperature factor</sub>|
<sub> [[Time effect factor|NodeWoodTimeEffectFactor]]</sub>|<sub>Time effect factor</sub>|
<sub> [[Beam stability factor|NodeWoodBeamStabilityFactor]]</sub>|<sub>Beam stability factor</sub>|
<sub> [[Bearing  area factor|NodeWoodBearingAreaFactor]]</sub>|<sub>Bearing  area factor</sub>|
<sub> [[Wet service factor|NodeWoodWetServiceFactor]]</sub>|<sub>Wet service factor</sub>|
# Design values
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Adjusted bending design value|NodeWoodColumnStabilityFactor]]</sub>|<sub>Column stability factor</sub>|
<sub> [[Adjusted compression design value|NodeWoodFlatUseFactor]]</sub>|<sub>Flat use factor</sub>|
<sub> [[Adjusted shear design value|NodeWoodIncisingFactor]]</sub>|<sub>Incising factor</sub>|
<sub> [[Adjusted tension design value|NodeWoodRepetitiveMemberFactor]]</sub>|<sub>Repetitive member factor</sub>|
<sub> [[Adjusted modulus of elasticity|NodeWoodSizeFactor]]</sub>|<sub>Size factor</sub>|
<sub> [[Adjusted minimum modulus of elasticity|NodeWoodTemperatureFactor]]</sub>|<sub>Temperature factor</sub>|
# Connections
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Dowel bearing strength|NodeWoodBeamStabilityFactor]]</sub>|<sub>Beam stability factor</sub>|
<sub> [[Bearing  area factor|NodeWoodBearingAreaFactor]]</sub>|<sub>Bearing  area factor</sub>|
<sub> [[Wet service factor|NodeWoodWetServiceFactor]]</sub>|<sub>Wet service factor</sub>|
