Load nodes allow you to calculate loads on the structure. The code-based provisions are based on the ASCE7-10 standard.
The following rules general rules apply to all steel nodes:
* Calculations are performed in different units. Generally **lb, ft, units** are used. Please pay attention to the consistency of units.

# General
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Building occupancy selection|NodeLoadBuildingOccupancyIdSelection]]</sub>|<sub>Selection of occupancy for determination of Risk Category</sub>|
<sub> [[Building risk category|NodeLoadBuildingRiskCategory]]</sub>|<sub>Selection of Building risk category</sub>|
# Combinations
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Load combination list|NodeLoadLoadCombinationList]]</sub>|<sub>Selection of Building risk category</sub>|
<sub> [[Combined value|NodeLoadCombinedValue]]</sub>|<sub>Selection of Building risk category</sub>|
# Gravity
## Live
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Live Load Occupancy Selection|NodeLoadLiveLoadOccupancySelection]]</sub>|<sub>Occupancy or use  for selection of uniformly distributed loads </sub>|
<sub> [[Uniform live load |NodeLoadUniformLiveLoad]]</sub>|<sub>Minimum uniformly distributed live load (psf)</sub>|
## Dead
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Component Id selection|NodeLoadComponentIdSelection]]</sub>|<sub>Building component Id used for calculation of dead weight</sub>|
<sub> [[Component weight|NodeLoadComponentWeight]]</sub>|<sub>Building component weight per surface area of the component (psf)</sub>|
# Lateral
## Wind
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Wind speed|NodeLoadWindSpeed]]</sub>|<sub>Basic wind speed  as a function of building location. (mph) </sub>|
<sub> [[Wind velocity location|NodeLoadWindVelocityLocationSelection]]</sub>|<sub>Selection between wall (vertical surface) and roof (horizontal surface)  type for wind load calculation </sub>|
<sub> [[Wind exposure category|NodeLoadWindExposureCategorySelection]]</sub>|<sub>Wind exposure category as a function of Surface Roughness Category </sub>|
<sub> [[Wind directionality case|NodeLoadWindDirectionalityCaseIdSelection]]</sub>|<sub>Structure type for directionality factor calculation</sub>|
<sub> [[Wind directionality factor|NodeLoadWindDirectionalityFactor]]</sub>|<sub>Wind directionality factor</sub>|
<sub> [[Wind topographic factor|NodeLoadWindTopographicFactor]]</sub>|<sub>Wind topographic factor  accounting for the effects of wind speed-up over hills, ridges, and escarpments . </sub>|
<sub> [[Wind structure dynamic response type|NodeLoadWindStructureDynamicResponseTypeSelection]]</sub>|<sub>Selection of the type of dynamic response of the structure (flexible or rigid) </sub>|
<sub> [[Wind system type by material|NodeLoadWindSystemTypeByMaterialSelection]]</sub>|<sub>Selection of main material for the building MWFRS, influencing the amount of  inherent structural damping  </sub>|
<sub> [[Damping ratio|NodeLoadDampingRatio]]</sub>|<sub>Wind gust effect factor accounting for the dynamic interaction between the building and the structure . </sub>|
<sub> [[Wind gust effect factor|NodeLoadWindGustEffectFactor]]</sub>|<sub>Wind gust effect factor accounting for the dynamic interaction between the building and the structure . </sub>|
<sub> [[Wind  exposure constants|NodeLoadWindExposureConstants]]</sub>|<sub>Terrain exposure constants, as a function of Exposure Category . </sub>|
<sub> [[Wind velocity pressure exposure coefficient|NodeLoadWindVelocityPressureExposureCoefficient]]</sub>|<sub>Velocity pressure exposure coefficient  accounting for the wind pressure variation as a function of  height . </sub>|
<sub> [[Wind velocity pressure|NodeLoadWindVelocityPressure]]</sub>|<sub>Velocity pressure, evaluated at height z accounting for the basic wind pressure prior to adjustment by the building–specific aerodynamic and dynamic factors . </sub>|
<sub> [[Enclosure type|NodeLoadWindEnclosureTypeSelection]]</sub>|<sub>Selection of the type of enclosure (open, partially-enclosed or enclosed)  </sub>|
<sub> [[Wind internal pressure coefficient|NodeLoadWindInternalPressureCoefficient]]</sub>|<sub>Wind internal pressure coefficient  accounting for the effects of the internal pressure on the component wind pressures </sub>|
<sub> [[Wind face|NodeLoadWindFaceSelection]]</sub>|<sub>Selection of the type of face relative to wind direction (windward, leeward or side)  </sub>|
<sub> [[Wind façade area type|NodeLoadWindFacadeAreaType]]</sub>|<sub>Selection of the zone of the façade depending on the proximity to edges and corners for component and cladding pressure calculation </sub>|
<sub> [[External pressure coefficient (MWFRS)|NodeLoadExternalPressureCoefficientMWFRS]]</sub>|<sub>External pressure coefficient  used in calculation of wind loads on Main Wind-Force Resisting System (MWFRS) elements . </sub>|
<sub> [[Wind wall cladding zone|NodeLoadWindWallCladdingZone]]</sub>|<sub>Selection of a zone of the façade for wind pressure calculation </sub>|
<sub> [[External pressure coefficient (Facade)|NodeLoadExternalPressureCoefficientFacade]]</sub>|<sub>External pressure coefficient (GC_p) used in calculation of wind loads on Components and Cladding  </sub>|
<sub> [[External pressure coefficient fresstanding wall or sign|NodeLoadExternalPressureCoefficientFacade]]</sub>|<sub>External pressure coefficient (GC_p) used in calculation of wind loads on Components and Cladding  </sub>|
<sub> [[Wind pressure (MWFRS)|NodeLoadWindPressureMWFRS]]</sub>|<sub>Wind pressure on Main Wind-Force Resisting System (MWFRS) elements (psf) . </sub>|
<sub> [[Wind net pressure MWFRS|NodeLoadWindNetPressureMWFRS]]</sub>|<sub>Wind net pressure on Main Wind-Force Resisting System (MWFRS) elements excluding effects of internal pressure</sub>|
<sub> [[Wind net pressure freestanding sign or wall|NodeLoadWindNetPressureMWFRS]]</sub>|<sub>Wind net pressure on Main Wind-Force Resisting System (MWFRS) elements excluding effects of internal pressure</sub>|
<sub> [[Wind pressure for Components and cladding|NodeLoadWindPressureForComponentsAndCladding]]</sub>|<sub>Wind pressure on Components and Cladding</sub>|
## Seismic
| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub> [[Seismic site mapped acceleration parameters|NodeLoadSeismicSiteMappedAccelerationParameters]]</sub>|<sub>Mapped spectral response acceleration parameters and long-period transition period for Maximum Considered Earthquake, 5 percent damped structure) </sub>|
<sub> [[Seismic site class|NodeLoadSeismicSiteClassSelection]]</sub>|<sub>Selection of site class depending on the underlying soil type </sub>|
<sub> [[Seismic site coefficients|NodeLoadSeismicSiteCoefficients]]</sub>|<sub>Seismic site coefficients  accounting for short-period  and long-period soil amplification of base accelerations </sub>|
<sub> [[Seismic design site acceleration parameters|NodeLoadSeismicDesignSiteAccelerationParameters]]</sub>|<sub>Adjusted spectral response acceleration parameters </sub>|
<sub> [[Seismic lateral system Id Selection|NodeLoadSeismicLateralSystemIdSelection]]</sub>|<sub>Selection of lateral system and Design Coefficients and Factors for Seismic Force-Resisting System </sub>|
<sub> [[Seismic lateral system design coefficients and factors|NodeLoadSeismicLateralSystemDesignCoefficientsAndFactors]]</sub>|<sub>Seismic design Coefficients and Factors</sub>|
<sub> [[Seismic Design Category|NodeLoadSeismicDesignCategorySelection]]</sub>|<sub>Seismic Design Category (SDC)  classification assigned to a structure based on its Risk Category  and the severity of the design earthquake ground motion at the site </sub>|
<sub> [[Seismic importance factor|NodeLoadSeismicImportanceFactor]]</sub>|<sub>Importance factor for seismic loads </sub>|
<sub> [[Seismic response coefficient|NodeLoadSeismicResponseCoefficient]]</sub>|<sub>Seismic response coefficient which multiplied by the building seismic weight, gives the building seismic base shear (lateral pseudo-acceleration, expressed in units of gravity) </sub>|
<sub> [[Seismic base shear|NodeLoadSeismicBaseShear]]</sub>|<sub>Seismic base shear</sub>|
<sub> [[Seismic fundamental period General method|NodeLoadSeismicFundamentalPeriodGeneralMethod]]</sub>|<sub>Approximate fundamental period of the building used to account for building dynamic response to base accelerations (s). Procedure applicable to any building structure . </sub>|
<sub> [[Seismic fundamental period MomentFrame|NodeLoadSeismicFundamentalPeriodMomentframe]]</sub>|<sub>Approximate fundamental period of the building used to account for building dynamic response to base accelerations (sec). Procedure applicable to low-rise moment frames </sub>|
<sub> [[Seismic fundamental period Shear walls|NodeLoadSeismicFundamentalPeriodShearWalls]]</sub>|<sub>Approximate fundamental period of the building used to account for building dynamic response to base accelerations (sec). Procedure applicable to  concrete and masonry shear wall buildings . </sub>|
<sub> [[Seismic fundamental period upper  limit coefficient|NodeLoadSeismicFundamentalPeriodUpperLimitCoefficient]]</sub>|<sub>Coefficient  for upper limit on  calculated period  </sub>|
<sub> [[Building fundamental period for seismic loads|NodeLoadBuildingFundamentalPeriodForSeismicLoads]]</sub>|<sub>Fundamental period of the building  used to account for building dynamic response to base accelerations</sub>|
<sub> [[Seismic system type general procedure selection|NodeLoadSeismicSystemTypeGeneralProcedureSelection]]</sub>|<sub>Selection of seismic lateral system for general fundamental period determination</sub>|
<sub> [[Seismic design category selection|NodeLoadSeismicDesignCategorySelection]]</sub>|<sub>Selection of seismic design category</sub>|
<sub> [[Seismic story forces|NodeLoadSeismicStoryForces]]</sub>|<sub>Seismic story forces</sub>|
