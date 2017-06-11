Wood design nodes allow you to perform calculations in accordance with **NDS-2015** standard.
The following rules general rules apply to all steel nodes:
* All calculations use **LRFD** format
* All calculations are performed in **kip, in, ksi units**. Please pay attention to consistency of units, especially when specifying lengths of members (they need to be converted to inches).

Below is the list of available nodes:

# General
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Wood member type|Wood.WoodMemberType]]</sub>|<sub>Wood member type</sub>|
<sub> [[Load combination type|Wood.LoadCombinationType]]</sub>|<sub>Load combination type</sub>|
<sub> [[Reference design value type|Wood.ReferenceDesignValueType]]</sub>|<sub>Reference design value type</sub>|
<sub> [[Service moisture condition|Wood.ServiceMoistureCondition]]</sub>|<sub>Service moisture condition</sub>|
<sub> [[Wood species|Wood.WoodSpeciesAndGrade]]</sub>|<sub>Wood species</sub>|
<sub> [[Wood commercial grade|Wood.WoodCommercialGrade]]</sub>|<sub>Wood commercial grade</sub>|
<sub> [[ReferenceValues|Wood.ReferenceValues]]</sub>|<sub>ReferenceValues</sub>|
# Adjustment factors
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Column stability factor|Wood.ColumnStabilityFactor]]</sub>|<sub>Column stability factor</sub>|
<sub> [[Flat use factor|Wood.FlatUseFactor]]</sub>|<sub>Flat use factor</sub>|
<sub> [[Incising factor|Wood.IncisingFactor]]</sub>|<sub>Incising factor</sub>|
<sub> [[Repetitive member factor|Wood.RepetitiveMemberFactor]]</sub>|<sub>Repetitive member factor</sub>|
<sub> [[Size factor|Wood.SizeFactor]]</sub>|<sub>Size factor</sub>|
<sub> [[Temperature factor|Wood.TemperatureFactor]]</sub>|<sub>Temperature factor</sub>|
<sub> [[Time effect factor|Wood.TimeEffectFactor]]</sub>|<sub>Time effect factor</sub>|
<sub> [[Beam stability factor|Wood.BeamStabilityFactor]]</sub>|<sub>Beam stability factor</sub>|
<sub> [[Bearing  area factor|Wood.BearingAreaFactor]]</sub>|<sub>Bearing  area factor</sub>|
<sub> [[Wet service factor|Wood.WetServiceFactor]]</sub>|<sub>Wet service factor</sub>|
# Design values
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Adjusted bending design value|Wood.AdjustedBendingDesignValue]]</sub>|<sub>Column stability factor</sub>|
<sub> [[Adjusted compression design value|Wood.AdjustedCompressionDesignValue]]</sub>|<sub>Flat use factor</sub>|
<sub> [[Adjusted shear design value|Wood.AdjustedShearDesignValue]]</sub>|<sub>Incising factor</sub>|
<sub> [[Adjusted tension design value|Wood.AdjustedTensionDesignValue]]</sub>|<sub>Repetitive member factor</sub>|
<sub> [[Adjusted modulus of elasticity|Wood.AdjustedModulusOfElasticity]]</sub>|<sub>Size factor</sub>|
<sub> [[Adjusted minimum modulus of elasticity|Wood.AdjustedMinimumModulusOfElasticity]]</sub>|<sub>Temperature factor</sub>|
# Connections
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Dowel bearing strength|Wood.BeamStabilityFactor]]</sub>|<sub>Beam stability factor</sub>|
<sub> [[Bearing  area factor|Wood.BearingAreaFactor]]</sub>|<sub>Bearing  area factor</sub>|
<sub> [[Wet service factor|Wood.WetServiceFactor]]</sub>|<sub>Wet service factor</sub>|
