List of variables used in steel calculation nodes:

| <sub>Variable </sub>       | <sub>Description</sub>           | <sub>Data type</sub>  |
| ------------- |:-------------| :-----|
<sub>BeamCopeCase</sub>|<sub>Identifies beam cope condition for stability calculations: single cope vs double cope</sub>|<sub>string</sub>
<sub>BasePlateShape</sub>|<sub>Base plate shape object , created from inut parameters</sub>|<sub>string</sub>
<sub>BasePlateShapeId</sub>|<sub>Distinguishes between steel member shapes for base plate (I-shape, rectangular, circular etc)</sub>|<sub>string</sub>
<sub>BendingAxis</sub>|<sub>Distinguishes between bending with respect to section x-axis vs x-axis</sub>|<sub>string</sub>
<sub>BoltFayingSurfaceClass</sub>|<sub>Identifies the type of faying surface for a slip critical bolt</sub>|<sub>string</sub>
<sub>BoltFillerCase</sub>|<sub>Distinguishes between filler cases for slip-critical bolt capacity calculations</sub>|<sub>string</sub>
<sub>BoltHoleDeformationType</sub>|<sub>Identifies of bolt deformation is a design consideration</sub>|<sub>string</sub>
<sub>BoltHoleType</sub>|<sub>Type of bolt hole</sub>|<sub>string</sub>
<sub>BoltMaterialId</sub>|<sub>Bolt material specification</sub>|<sub>string</sub>
<sub>BoltThreadCase</sub>|<sub>Identifies whether threads are included or excluded from shear planes</sub>|<sub>string</sub>
<sub>BoltType</sub>|<sub>Distinguishes between bearing and slip-critical bolts</sub>|<sub>string</sub>
<sub>CombinationCaseId</sub>|<sub>Defines a type of interaction equation to be used</sub>|<sub>string</sub>
<sub>CompressionFlangeRestrained</sub>|<sub>Identifies whether comression flange is restrained</sub>|<sub>bool</sub>
<sub>ConnectionElementFlexureGroup</sub>|<sub>Defines the type of element for flexural checks of connected element</sub>|<sub>string</sub>
<sub>DeckAtBeamCondition</sub>|<sub>Identifies whether deck runs parallel or perpendicular to beam or there is no deck</sub>|<sub>string</sub>
<sub>FlexuralBracingCase</sub>|<sub>Identifies the type of lateral bracing for a flexural member</sub>|<sub>string</sub>
<sub>FlexuralCompressionLocation</sub>|<sub>Identifies whether top or bottom fiber of the section are subject to flexural compression (depending on the sign of moment)</sub>|<sub>string</sub>
<sub>GussetPlateConfigurationCompactness</sub>|<sub>Distinguishes between compact and noncompact configuration for gusset effective length factor</sub>|<sub>string</sub>
<sub>GussetPlateConfigurationId</sub>|<sub>Type of gusset plate configuration for calculation of effective length</sub>|<sub>string</sub>
<sub>HasHolesInTensionFlange</sub>|<sub>Identifies if member has holes in tension flange, for checking tension rupture of flange per F13</sub>|<sub>bool</sub>
<sub>HeadedAnchorWeldCase</sub>|<sub>Identifies the type of welding between the anchor and shape (through deck or not)</sub>|<sub>string</sub>
<sub>IgnoreBaseMetalChecks</sub>|<sub>Indicates whether weld strength calculation should include base metal checks</sub>|<sub>bool</sub>
<sub>IncludeDistortionalMomentForces</sub>|<sub>Identifies whether distortional moment is accounted for in calculation of braced connection forces</sub>|<sub>bool</sub>
<sub>Is_SAW_member</sub>|<sub>Indicates whether HSS is a ERW or SAW</sub>|<sub>bool</sub>
<sub>IsApplicable</sub>|<sub>Identifies whether the selected limit state is applicable</sub>|<sub>bool</sub>
<sub>IsApplicableLimitState</sub>|<sub>Identifies whether the selected limit state is applicable</sub>|<sub>bool</sub>
<sub>IsBoltedSplice</sub>|<sub>Identifies whether member is spliced using bolted plates</sub>|<sub>bool</sub>
<sub>IsBoltedSplice</sub>|<sub>Identifies whether member is spliced using bolted plates</sub>|<sub>bool</sub>
<sub>IsCompactDoublySymmetricForFlexure</sub>|<sub>Indicates whether shape is compact for flexure and doubly symmetric</sub>|<sub>bool</sub>
<sub>IsEndLoadedConnectionWithLengthEfect</sub>|<sub>Indicates if connection is end loaded  with a fastener pattern length greater than 38 in</sub>|<sub>bool</sub>
<sub>IsGussetCompactConfiguration</sub>|<sub>Indicates whether gusset plate configuration is compact (per Design Guide 29 Appendix C)</sub>|<sub>bool</sub>
<sub>IShape</sub>|<sub>Shape object </sub>|<sub>CustomProfile</sub>
<sub>IsLoadOutOfPlane</sub>|<sub>Indicates whether the load on bolt group is not in the plane of welds. In such case eccentricity is measured normal to the plane of welds.</sub>|<sub>bool</sub>
<sub>IsOpenOpenTensionSection</sub>|<sub>Distinguishes an open cross section (such as W, M, S, C or HP shapes, WTs, STs, and single and double angles) from closed sections (such as HSS sections, plates).</sub>|<sub>bool</sub>
<sub>IsPartiallyWeldedWithTransverseWelds</sub>|<sub>PartiallyWeldedWithTransverseWelds">Identifies whether this is a tension members where the tension load is transmitted only by transverse welds to some but not all of the cross-sectional elements</sub>|<sub>bool</sub>
<sub>IsRolledMember</sub>|<sub>Identifies if member is rolled or built up from individual plates or shapes</sub>|<sub>bool</sub>
<sub>IsSingleSideReinforcement</sub>|<sub>Identifies whether web reinforcing plate is placed on one side of web</sub>|<sub>bool</sub>
<sub>IsTensionOrShear</sub>|<sub>Identifies whether limit state involves tension or shear (for bolt dimension calculations)</sub>|<sub>bool</sub>
<sub>IsUnstiffenedHollowSection</sub>|<sub>Distinguishes between connections made using bolts that pass completely through an unstiffened box member or HSS and all other cases</sub>|<sub>bool</sub>
<sub>LocalBucklingCaseID</sub>|<sub>Defines element case for local buckling checks</sub>|<sub>string</sub>
<sub>LocalBucklingClassification</sub>|<sub>Defines shapes compactness for local buckling</sub>|<sub>string</sub>
<sub>LocalBucklingClassificationCompression</sub>|<sub>Defines shapes compactness for local buckling, for axial compression</sub>|<sub>string</sub>
<sub>LocalBucklingClassificationFlexure</sub>|<sub>Defines shapes compactness for local buckling, for flexure</sub>|<sub>string</sub>
<sub>NonCircularShearCase</sub>|<sub>Shape type for shear</sub>|<sub>string</sub>
<sub>PanelDeformationConsideredInAnalysis</sub>|<sub>Identifies whether the effect of panel-zone deformation on frame stability is  considered in the analysis</sub>|<sub>bool</sub>
<sub>Shape</sub>|<sub>Shape object </sub>|<sub>CustomProfile</sub>
<sub>ShearAreaCaseId</sub>|<sub>Case selection for shear area calculations in affected elements in connections (block shear, shear yielding, shear rupture).Values are: StraightLine,TBlock,UBlock,Lblock</sub>|<sub>string</sub>
<sub>ShearLagCaseId</sub>|<sub>Defines the type of tension element for shear lag calculation</sub>|<sub>string</sub>
<sub>SteelMaterialId</sub>|<sub>Steel material</sub>|<sub>string</sub>
<sub>SteelSection</sub>|<sub>Steel section group</sub>|<sub>string</sub>
<sub>SteelShapeGroupFlexure</sub>|<sub>Type of steel shape for flexural calculations</sub>|<sub>string</sub>
<sub>SteelShapeId</sub>|<sub>Section name from steel shape database</sub>|<sub>string</sub>
<sub>StressDistibutionType</sub>|<sub>Type of stress distribution in connected element</sub>|<sub>string</sub>
<sub>WeldGroupPattern</sub>|<sub>Weld group pattern type</sub>|<sub>string</sub>
<sub>WeldLoadTypeId</sub>|<sub>Type of load on weld  under consideration</sub>|<sub>string</sub>
<sub>WeldType</sub>|<sub>Weld type</sub>|<sub>string</sub>
<sub>A</sub>|<sub>Cross-sectional area</sub>|<sub>double</sub>
<sub>A_1</sub>|<sub>Loaded area of concrete</sub>|<sub>double</sub>
<sub>A_1</sub>|<sub>Area of steel concentrically bearing on a concrete support </sub>|<sub>double</sub>
<sub>A_2</sub>|<sub>Maximum area of the portion of the supporting surface that is geometrically similar to and concentric with the loaded area </sub>|<sub>double</sub>
<sub>A_b</sub>|<sub>Nominal unthreaded body area of bolt or threaded part </sub>|<sub>double</sub>
<sub>A_base</sub>|<sub>Area of base metal in a welded connection</sub>|<sub>double</sub>
<sub>A_bi</sub>|<sub>Cross-sectional area of the overlapping branch </sub>|<sub>double</sub>
<sub>A_bj</sub>|<sub>Cross-sectional area of the overlapped branch</sub>|<sub>double</sub>
<sub>A_BM</sub>|<sub>Cross-sectional area of the base metal </sub>|<sub>double</sub>
<sub>A_c</sub>|<sub>Area of concrete</sub>|<sub>double</sub>
<sub>A_connected</sub>|<sub>Area of directly connected elements (to be used for Case 3 from AISC Table D3.1)</sub>|<sub>double</sub>
<sub>A_e</sub>|<sub>Effective net area</sub>|<sub>double</sub>
<sub>A_fc</sub>|<sub>Area of compression flange </sub>|<sub>double</sub>
<sub>A_fg</sub>|<sub>Gross area of tension flange </sub>|<sub>double</sub>
<sub>A_fn</sub>|<sub>Net area of tension flange </sub>|<sub>double</sub>
<sub>A_ft</sub>|<sub>Area of tension flange </sub>|<sub>double</sub>
<sub>A_g</sub>|<sub>Gross cross-sectional area of member</sub>|<sub>double</sub>
<sub>A_gv</sub>|<sub>Gross area subject to shear</sub>|<sub>double</sub>
<sub>A_n</sub>|<sub>Net area of member  </sub>|<sub>double</sub>
<sub>A_nBase</sub>|<sub>Area of base metal in a welded connection</sub>|<sub>double</sub>
<sub>A_nt</sub>|<sub>Net area subject to tension</sub>|<sub>double</sub>
<sub>A_nTransverse</sub>|<sub>Area of elements  connected only by transverse welds (applicable only if no longitudinal welds are used)</sub>|<sub>double</sub>
<sub>A_nv</sub>|<sub>Net area subject to shear</sub>|<sub>double</sub>
<sub>A_pb</sub>|<sub>Projected area in bearing</sub>|<sub>double</sub>
<sub>A_s</sub>|<sub>Cross-sectional area of steel section </sub>|<sub>double</sub>
<sub>A_sa</sub>|<sub>Cross-sectional area of steel headed stud anchor </sub>|<sub>double</sub>
<sub>A_sf</sub>|<sub>Area on the shear failure path </sub>|<sub>double</sub>
<sub>A_sr</sub>|<sub>Area of continuous reinforcing bars</sub>|<sub>double</sub>
<sub>A_t</sub>|<sub>Net area in tension</sub>|<sub>double</sub>
<sub>A_ub</sub>|<sub>External force at braced connection</sub>|<sub>double</sub>
<sub>A_w</sub>|<sub>Area of web the overall depth times the web thickness dtw </sub>|<sub>double</sub>
<sub>A_wei</sub>|<sub>Effective area of weld throat of any i-th weld element</sub>|<sub>double</sub>
<sub>A_weld</sub>|<sub>Effective area of the weld</sub>|<sub>double</sub>
<sub>B</sub>|<sub>Overall width of rectangular steel section along face transferring load or overall width of rectangular HSS member </sub>|<sub>double</sub>
<sub>B_1</sub>|<sub>Multiplier to account for P-delta effects</sub>|<sub>double</sub>
<sub>B_2</sub>|<sub>Multiplier to account for P-Delta effects</sub>|<sub>double</sub>
<sub>B_b</sub>|<sub>Overall width of rectangular HSS branch member measured 90degrees to the plane of the connection </sub>|<sub>double</sub>
<sub>B_bi</sub>|<sub>Overall width of the overlapping branch  </sub>|<sub>double</sub>
<sub>B_bj</sub>|<sub>Overall width of the overlapped branch </sub>|<sub>double</sub>
<sub>B_bolt</sub>|<sub>Design bolt tension using nominal tensile strength of bolt or modified to include effects of shear stress</sub>|<sub>double</sub>
<sub>B_bp</sub>|<sub>Base plate width (for I-shaped column measured parallel to the weak-axis of the shape)</sub>|<sub>double</sub>
<sub>B_c</sub>|<sub>Bolt tensile strength for prying action</sub>|<sub>double</sub>
<sub>B_g</sub>|<sub>Girder effective panel width</sub>|<sub>double</sub>
<sub>B_j</sub>|<sub>Joist effective panel width</sub>|<sub>double</sub>
<sub>B_p</sub>|<sub>Width of plate measured 90degrees to the plane of the connection </sub>|<sub>double</sub>
<sub>Bolts</sub>|<sub>Collection of bolt objects </sub>|<sub>double</sub>
<sub>C</sub>|<sub>HSS torsional constant</sub>|<sub>double</sub>
<sub>C_2</sub>|<sub>Edge distance increment </sub>|<sub>double</sub>
<sub>C_b</sub>|<sub>Lateral-torsional buckling modification factor for nonuniform moment diagrams </sub>|<sub>double</sub>
<sub>C_BoltGroup</sub>|<sub>Coefficient for eccentrically loaded bolt group</sub>|<sub>double</sub>
<sub>C_d</sub>|<sub>Coefficient accounting for increased required bracing stiffness at inflection point  </sub>|<sub>double</sub>
<sub>C_f</sub>|<sub>Constant for the fatigue category</sub>|<sub>double</sub>
<sub>C_m</sub>|<sub>Coefficient accounting for nonuniform moment  </sub>|<sub>double</sub>
<sub>C_p</sub>|<sub>Ponding flexibility coefficient for primary member in a flat roof  </sub>|<sub>double</sub>
<sub>C_prime</sub>|<sub>Coefficient for bolt group subjected to pure moment</sub>|<sub>double</sub>
<sub>C_r</sub>|<sub>Coefficient for web sidesway buckling </sub>|<sub>double</sub>
<sub>C_s</sub>|<sub>Ponding flexibility coefficient for secondary member in a flat roof  </sub>|<sub>double</sub>
<sub>C_v</sub>|<sub>Web shear coefficient </sub>|<sub>double</sub>
<sub>C_w</sub>|<sub>Warping constant</sub>|<sub>double</sub>
<sub>C_WeldGroup</sub>|<sub>Coefficient for eccentrically loaded weld group</sub>|<sub>double</sub>
<sub>D</sub>|<sub>Outside diameter of round HSS </sub>|<sub>double</sub>
<sub>D_b</sub>|<sub>Outside diameter of round HSS branch member  </sub>|<sub>double</sub>
<sub>D_u</sub>|<sub>In slip-critical connections a multiplier that reflects the ratio of the mean installed bolt pretension to the specified minimum bolt pretension  </sub>|<sub>double</sub>
<sub>DeltaV_b</sub>|<sub>Reduction in beam shear force component of brace force (per Uniform Force Method special case 2)</sub>|<sub>double</sub>
<sub>E</sub>|<sub>Modulus of elasticity of steel</sub>|<sub>double</sub>
<sub>E_c</sub>|<sub>Modulus of elasticity of concrete</sub>|<sub>double</sub>
<sub>E_c_T</sub>|<sub>Modulus of elasticity of concrete at elevated temperature </sub>|<sub>double</sub>
<sub>E_s</sub>|<sub>Modulus of elasticity of steel</sub>|<sub>double</sub>
<sub>E_T</sub>|<sub>Elastic modulus of elasticity of steel at elevated temperature</sub>|<sub>double</sub>
<sub>EI_eff</sub>|<sub>Effective stiffness of composite section</sub>|<sub>double</sub>
<sub>F_c</sub>|<sub>Available stress</sub>|<sub>double</sub>
<sub>F_ca</sub>|<sub>Available axial stress at the point of consideration </sub>|<sub>double</sub>
<sub>F_cbw</sub>|<sub>Available flexural stress at the point of consideration</sub>|<sub>double</sub>
<sub>F_cbz</sub>|<sub>Available flexural stress at the point of consideration</sub>|<sub>double</sub>
<sub>F_cr</sub>|<sub>Critical stress</sub>|<sub>double</sub>
<sub>F_cry</sub>|<sub>Critical stress about the y-axis of symmetry </sub>|<sub>double</sub>
<sub>F_crz</sub>|<sub>Critical torsional buckling stress </sub>|<sub>double</sub>
<sub>F_e</sub>|<sub>Elastic buckling stress</sub>|<sub>double</sub>
<sub>F_e_T</sub>|<sub>Critical elastic buckling stress with the elastic modulus E_T at elevated temperature</sub>|<sub>double</sub>
<sub>F_ex</sub>|<sub>Flexural elastic buckling stress about the major principal axis </sub>|<sub>double</sub>
<sub>F_EXX</sub>|<sub>Filler metal classification strength</sub>|<sub>double</sub>
<sub>F_ey</sub>|<sub>Flexural elastic buckling stress about the major principal axis </sub>|<sub>double</sub>
<sub>F_ez</sub>|<sub>Torsional elastic buckling stress</sub>|<sub>double</sub>
<sub>F_in</sub>|<sub>Nominal bond stress</sub>|<sub>double</sub>
<sub>F_L</sub>|<sub>Magnitude of flexural stress in compression flange at which flange local buckling or lateral-torsional buckling is influenced by yielding</sub>|<sub>double</sub>
<sub>F_n</sub>|<sub>Nominal stress</sub>|<sub>double</sub>
<sub>F_n</sub>|<sub>Nominal tensile stress Fnt or shear stress Fnv</sub>|<sub>double</sub>
<sub>F_nBM</sub>|<sub>Nominal stress of the base metal</sub>|<sub>double</sub>
<sub>F_nt</sub>|<sub>Nominal tensile stress</sub>|<sub>double</sub>
<sub>F_nt_prime</sub>|<sub>Nominal tensile stress modified to include the effects of shear stress </sub>|<sub>double</sub>
<sub>F_nv</sub>|<sub>Nominal shear stress</sub>|<sub>double</sub>
<sub>F_nw</sub>|<sub>Nominal stress of the weld metal </sub>|<sub>double</sub>
<sub>F_nw</sub>|<sub>Nominal stress of the weld metalwith no increase in strength due to directionality of load </sub>|<sub>double</sub>
<sub>F_nwi</sub>|<sub>Nominal stress in ith weld element  </sub>|<sub>double</sub>
<sub>F_nwix</sub>|<sub>x component of nominal stress Fnwi  </sub>|<sub>double</sub>
<sub>F_nwiy</sub>|<sub>y component of nominal stress Fnwi  </sub>|<sub>double</sub>
<sub>F_p_T</sub>|<sub>Proportional limit at elevated temperatures  </sub>|<sub>double</sub>
<sub>F_SR</sub>|<sub>Allowable stress range </sub>|<sub>double</sub>
<sub>F_TH</sub>|<sub>Threshold allowable stress range maximum stress range for indefinite design life </sub>|<sub>double</sub>
<sub>F_u</sub>|<sub>Specified minimum tensile strength  </sub>|<sub>double</sub>
<sub>F_u_T</sub>|<sub>Minimum tensile strength at elevated temperature </sub>|<sub>double</sub>
<sub>F_y</sub>|<sub>Specified minimum yield stress</sub>|<sub>double</sub>
<sub>F_y_T</sub>|<sub>Yield stress at elevated temperature  </sub>|<sub>double</sub>
<sub>F_yb</sub>|<sub>Specified minimum yield stress of HSS branch member material </sub>|<sub>double</sub>
<sub>F_ybi</sub>|<sub>Specified minimum yield stress of the overlapping branch material </sub>|<sub>double</sub>
<sub>F_ybj</sub>|<sub>Specified minimum yield stress of the overlapped branch material </sub>|<sub>double</sub>
<sub>F_ybm</sub>|<sub>Specified minimum yield stress of beam   </sub>|<sub>double</sub>
<sub>F_yf</sub>|<sub>Specified minimum yield stress of flange  </sub>|<sub>double</sub>
<sub>F_yHss</sub>|<sub>Specified minimum yield stress of Hss member  </sub>|<sub>double</sub>
<sub>F_yp</sub>|<sub>Specified minimum yield stress of plate   </sub>|<sub>double</sub>
<sub>F_ysr</sub>|<sub>Specified minimum yield stress of reinforcing bars   </sub>|<sub>double</sub>
<sub>F_yst</sub>|<sub>Specified minimum yield stress of the stiffener material </sub>|<sub>double</sub>
<sub>F_yw</sub>|<sub>Specified minimum yield stress of the web material </sub>|<sub>double</sub>
<sub>G</sub>|<sub>Shear modulus of elasticity of steel</sub>|<sub>double</sub>
<sub>G_T</sub>|<sub>Shear modulus of elasticity of steel at elevated temperature </sub>|<sub>double</sub>
<sub>H</sub>|<sub>Overall height of rectangular HSS member (for HSS connections H is measured in the plane of the connection)</sub>|<sub>double</sub>
<sub>H_b</sub>|<sub>Overall height of rectangular HSS branch member measured in the plane of the connection </sub>|<sub>double</sub>
<sub>H_bi</sub>|<sub>Overall depth of the overlapping branch  </sub>|<sub>double</sub>
<sub>H_t</sub>|<sub>Overall depth of square or rectangular HSS</sub>|<sub>double</sub>
<sub>H_ub</sub>|<sub>Required shear force on the gusset-to-beam connection</sub>|<sub>double</sub>
<sub>H_ubc</sub>|<sub>Required axia force on the beam-column connection</sub>|<sub>double</sub>
<sub>H_uc</sub>|<sub>Required axial force on the gusset-to-column connection</sub>|<sub>double</sub>
<sub>I</sub>|<sub>Moment of inertia in the plane of bending</sub>|<sub>double</sub>
<sub>I_c</sub>|<sub>Moment of inertia of the concrete section about the elastic neutral axis of the composite section </sub>|<sub>double</sub>
<sub>I_d</sub>|<sub>Moment of inertia of the steel deck supported on secondary members</sub>|<sub>double</sub>
<sub>I_g</sub>|<sub>Moment of inertia of girder or primary beam</sub>|<sub>double</sub>
<sub>I_j</sub>|<sub>Moment of inertia of joist or secondary beam</sub>|<sub>double</sub>
<sub>I_LB</sub>|<sub>Lower-bound moment of inertia for composite beam</sub>|<sub>double</sub>
<sub>I_p</sub>|<sub>Moment of inertia of primary members  </sub>|<sub>double</sub>
<sub>I_s</sub>|<sub>Moment of inertia of steel shape about the elastic neutral axis of the composite section </sub>|<sub>double</sub>
<sub>I_sec</sub>|<sub>Moment of inertia of secondary members  </sub>|<sub>double</sub>
<sub>I_sr</sub>|<sub>Moment of inertia of reinforcing bars about the elastic neutral axis of the composite section </sub>|<sub>double</sub>
<sub>I_st</sub>|<sub>Moment of inertia of transverse stiffeners about an axis in the web center for stiffener pairs or about the face in contact with the web plate for single stiffeners </sub>|<sub>double</sub>
<sub>I_st1</sub>|<sub>Minimum moment of inertia of transverse stiffeners required for development of the web shear buckling resistance in Section G2.2 </sub>|<sub>double</sub>
<sub>I_st2</sub>|<sub>Minimum moment of inertia of transverse stiffeners required for development of the full web shear buckling plus the web tension field resistance  </sub>|<sub>double</sub>
<sub>I_x</sub>|<sub>Moment of inertia about the principal x-axis</sub>|<sub>double</sub>
<sub>I_y</sub>|<sub>Moment of inertia about the principal y-axis </sub>|<sub>double</sub>
<sub>I_yc</sub>|<sub>Moment of inertia of the compression flange about the y-axis </sub>|<sub>double</sub>
<sub>I_yo</sub>|<sub>Out-of-plane moment of inertia </sub>|<sub>double</sub>
<sub>I_z</sub>|<sub>Minor principal axis moment of inertia </sub>|<sub>double</sub>
<sub>InteractionRatio</sub>|<sub>Interaction ratio</sub>|<sub>double</sub>
<sub>J</sub>|<sub>Torsional constant  (Torsional moment of inertia)</sub>|<sub>double</sub>
<sub>K</sub>|<sub>Effective length factor</sub>|<sub>double</sub>
<sub>K_1</sub>|<sub>Effective length factor in the plane of bending calculated based on the assumption of no lateral translation at the member ends set equal to 1.0 unless analysis justifies a smaller value </sub>|<sub>double</sub>
<sub>K_x</sub>|<sub>Effective length factor for flexural buckling about x-axis</sub>|<sub>double</sub>
<sub>K_y</sub>|<sub>Effective length factor for flexural buckling about y-axis</sub>|<sub>double</sub>
<sub>K_z</sub>|<sub>Effective length factor for torsional buckling</sub>|<sub>double</sub>
<sub>KL</sub>|<sub>Effective length of element in compression</sub>|<sub>double</sub>
<sub>KL_gusset</sub>|<sub>Effective length of gusset plate</sub>|<sub>double</sub>
<sub>KL_r_max</sub>|<sub>Maximum slenderness ratio</sub>|<sub>double</sub>
<sub>L</sub>|<sub>Length of member length of span or unbraced length of member   </sub>|<sub>double</sub>
<sub>L_angle</sub>|<sub>Length of clip angle</sub>|<sub>double</sub>
<sub>L_b</sub>|<sub>Length between points that are either braced against lateral displacement of compression flange or braced against twist of the cross section  </sub>|<sub>double</sub>
<sub>L_b_flange</sub>|<sub>Largest laterally unbraced lengthalong either flange at the point of load</sub>|<sub>double</sub>
<sub>L_bm</sub>|<sub>Span length of beam</sub>|<sub>double</sub>
<sub>L_center</sub>|<sub>Beam spacing  measured normal to beam span</sub>|<sub>double</sub>
<sub>L_centerLeft</sub>|<sub>Beam spacing  measured normal to beam span (left side of beam)</sub>|<sub>double</sub>
<sub>L_centerRight</sub>|<sub>Beam spacing  measured normal to beam span (right side of beam)</sub>|<sub>double</sub>
<sub>L_edge</sub>|<sub>Distance between slab edges measured normal to beam span</sub>|<sub>double</sub>
<sub>L_edgeLeft</sub>|<sub>Distance between slab edges measured normal to beam span (left side of beam)</sub>|<sub>double</sub>
<sub>L_edgeRight</sub>|<sub>Distance between slab edges measured normal to beam span (right side of beam)</sub>|<sub>double</sub>
<sub>L_eh</sub>|<sub>Horizontal edge distance for bolts</sub>|<sub>double</sub>
<sub>L_ehBm</sub>|<sub>Horizontal edge distance for bolts in connected beam</sub>|<sub>double</sub>
<sub>L_ehPl</sub>|<sub>Horizontal edge distance for bolts in connected plate</sub>|<sub>double</sub>
<sub>L_ex</sub>|<sub>Effective unbraced length (KL) for major-axis compression buckling</sub>|<sub>double</sub>
<sub>L_ey</sub>|<sub>Effective unbraced length (KL) for minor-axis compression buckling</sub>|<sub>double</sub>
<sub>L_ez</sub>|<sub>Effective unbraced length (KL) for torsional compression buckling</sub>|<sub>double</sub>
<sub>L_floor</sub>|<sub>Full uninterrupted length of floor</sub>|<sub>double</sub>
<sub>L_g</sub>|<sub>Girder or primary beam  span</sub>|<sub>double</sub>
<sub>L_j</sub>|<sub>Joist or secondary beam  span</sub>|<sub>double</sub>
<sub>L_jAverage</sub>|<sub>Average joist or secondary beam  span</sub>|<sub>double</sub>
<sub>L_m</sub>|<sub>Limiting laterally unbraced length for eligibility for moment redistribution in beams </sub>|<sub>double</sub>
<sub>L_p</sub>|<sub>Limiting laterally unbraced length for the limit state of yielding </sub>|<sub>double</sub>
<sub>L_p</sub>|<sub>Length of primary members </sub>|<sub>double</sub>
<sub>L_pd</sub>|<sub>Limiting laterally unbraced length for plastic analysis</sub>|<sub>double</sub>
<sub>L_r</sub>|<sub>Limiting laterally unbraced length for the limit state of inelastic lateral-torsional buckling  </sub>|<sub>double</sub>
<sub>L_s</sub>|<sub>Length of secondary members </sub>|<sub>double</sub>
<sub>L_v</sub>|<sub>Distance from maximum to zero shear force  </sub>|<sub>double</sub>
<sub>M_1</sub>|<sub>Effective moment at the end of the unbraced length opposite from M2</sub>|<sub>double</sub>
<sub>M_1unbr</sub>|<sub>Smaller moment at end of unbraced length</sub>|<sub>double</sub>
<sub>M_2unbr</sub>|<sub>Larger moment at end of unbraced length</sub>|<sub>double</sub>
<sub>M_A</sub>|<sub>Absolute value of moment at quarter point of the unbraced segment</sub>|<sub>double</sub>
<sub>M_B</sub>|<sub>Absolute value of moment at centerline of the unbraced segment </sub>|<sub>double</sub>
<sub>M_b</sub>|<sub>required moment on the gusset-to-beam connection</sub>|<sub>double</sub>
<sub>M_C</sub>|<sub>Absolute value of moment at three-quarter point of the unbraced segment</sub>|<sub>double</sub>
<sub>M_c</sub>|<sub>required moment on the gusset-to-column connection</sub>|<sub>double</sub>
<sub>M_cx</sub>|<sub>Available flexural strength with respect to axis x</sub>|<sub>double</sub>
<sub>M_cx</sub>|<sub>Available lateral-torsional strength for strong axis flexure</sub>|<sub>double</sub>
<sub>M_cxf</sub>|<sub>Available flexural strength about the x-axis for the limit state of tensile rupture of the flange</sub>|<sub>double</sub>
<sub>M_cy</sub>|<sub>Available flexural strength with respect to axis y</sub>|<sub>double</sub>
<sub>M_d</sub>|<sub>Distortional moment at gusset connection</sub>|<sub>double</sub>
<sub>M_e</sub>|<sub>Elastic lateral-torsional buckling moment </sub>|<sub>double</sub>
<sub>M_lt</sub>|<sub>First-order moment due to lateral translation of the structure only </sub>|<sub>double</sub>
<sub>M_max</sub>|<sub>Absolute value of maximum moment in the unbraced segment </sub>|<sub>double</sub>
<sub>M_mid</sub>|<sub>Moment at the middle of the unbraced length </sub>|<sub>double</sub>
<sub>M_n</sub>|<sub>Nominal flexural strength </sub>|<sub>double</sub>
<sub>M_nt</sub>|<sub>First-order moment with the structure restrained against lateral translation </sub>|<sub>double</sub>
<sub>M_p</sub>|<sub>Plastic bending moment</sub>|<sub>double</sub>
<sub>M_p</sub>|<sub>Moment corresponding to plastic stress distribution over the composite cross section</sub>|<sub>double</sub>
<sub>M_r</sub>|<sub>Required second-order flexural strength</sub>|<sub>double</sub>
<sub>M_r</sub>|<sub>Required flexural strength</sub>|<sub>double</sub>
<sub>M_rb</sub>|<sub>Required bracing moment</sub>|<sub>double</sub>
<sub>M_rx</sub>|<sub>Required flexural strength </sub>|<sub>double</sub>
<sub>M_rx</sub>|<sub>Required flexural strength at the location of the bolt holes; positive for tension in the flange under consideration negative for compression</sub>|<sub>double</sub>
<sub>M_ry</sub>|<sub>Required flexural strength </sub>|<sub>double</sub>
<sub>M_tu</sub>|<sub>Stabilized extended shear tab design moment</sub>|<sub>double</sub>
<sub>M_u</sub>|<sub>Required flexural strength</sub>|<sub>double</sub>
<sub>M_ub</sub>|<sub>Moment at gusset-to-beam interface</sub>|<sub>double</sub>
<sub>M_ubc</sub>|<sub>Moment at beam-column interface</sub>|<sub>double</sub>
<sub>M_uc</sub>|<sub>Moment at gusset-to-column interface</sub>|<sub>double</sub>
<sub>M_uHss</sub>|<sub>Required flexural strength of HSS member</sub>|<sub>double</sub>
<sub>M_ux</sub>|<sub>Required flexural strength with respect to x-axis</sub>|<sub>double</sub>
<sub>M_uy</sub>|<sub>Required flexural strength with respect to x-axis</sub>|<sub>double</sub>
<sub>M_y</sub>|<sub>Moment at yielding of the extreme fiber </sub>|<sub>double</sub>
<sub>M_y</sub>|<sub>Yield moment about the axis of bending</sub>|<sub>double</sub>
<sub>M_yc</sub>|<sub>Moment at yielding of the extreme fiber in the compression flange </sub>|<sub>double</sub>
<sub>M_yt</sub>|<sub>Moment at yielding of the extreme fiber in the tension flange </sub>|<sub>double</sub>
<sub>Mr_ip</sub>|<sub>Required in-plane flexural strength in branch </sub>|<sub>double</sub>
<sub>Mr_op</sub>|<sub>Required out-of-plane flexural strength in branch</sub>|<sub>double</sub>
<sub>N_anchors</sub>|<sub>Number of shear anchors along full length of element</sub>|<sub>double</sub>
<sub>N_BoltRowParallel</sub>|<sub>Number of bolt rows parallel  to direction of load</sub>|<sub>double</sub>
<sub>N_BoltRowPerpendicular</sub>|<sub>Number of bolt columns perpendicular to direction of load</sub>|<sub>double</sub>
<sub>N_bp</sub>|<sub>Base plate width (for I-shaped column measured parallel to the strong-axis of the shape)</sub>|<sub>double</sub>
<sub>N_cols</sub>|<sub>Number of bolt columns in bolt groups</sub>|<sub>double</sub>
<sub>N_i</sub>|<sub>Notional load applied at level i </sub>|<sub>double</sub>
<sub>N_o</sub>|<sub>Number of anchors over opening</sub>|<sub>double</sub>
<sub>N_rows</sub>|<sub>Number of bolt rows in bolt groups</sub>|<sub>double</sub>
<sub>N_saRib</sub>|<sub>Number of steel headed stud anchors occupying the same decking rib</sub>|<sub>double</sub>
<sub>N_u</sub>|<sub>Required axial strength</sub>|<sub>double</sub>
<sub>NumberShearPlanes</sub>|<sub>Number of shear planes</sub>|<sub>double</sub>
<sub>O_v</sub>|<sub>Overlap connection coefficient (ranges from 0.25 and 1)</sub>|<sub>double</sub>
<sub>OD</sub>|<sub>Outside diameter of round HSS or pipe</sub>|<sub>double</sub>
<sub>P_c</sub>|<sub>Available axial strength </sub>|<sub>double</sub>
<sub>P_cy</sub>|<sub>Available compressive strength out of the plane of bending</sub>|<sub>double</sub>
<sub>P_e</sub>|<sub>Elastic critical buckling load </sub>|<sub>double</sub>
<sub>P_e1</sub>|<sub>Elastic critical buckling strength of the member in the plane of bending  </sub>|<sub>double</sub>
<sub>P_ey</sub>|<sub>Elastic critical buckling load for buckling about the weak axis </sub>|<sub>double</sub>
<sub>P_lt</sub>|<sub>First-order axial force due to lateral translation of the structure only </sub>|<sub>double</sub>
<sub>P_mf</sub>|<sub>Total vertical load in columns in the story that are part of moment frames if any in the direction of translation being considered </sub>|<sub>double</sub>
<sub>P_n</sub>|<sub>Nominal axial strength  </sub>|<sub>double</sub>
<sub>P_no</sub>|<sub>Nominal compressive strength of zero length doubly symmetric axially loaded composite member  </sub>|<sub>double</sub>
<sub>P_nt</sub>|<sub>First-order axial force using  load combinations with the structure restrained against lateral translation  </sub>|<sub>double</sub>
<sub>P_p</sub>|<sub>Nominal bearing strength  </sub>|<sub>double</sub>
<sub>P_r</sub>|<sub>Required axial strength</sub>|<sub>double</sub>
<sub>P_r</sub>|<sub>Required axial strength of the member at the location of the bolt holes; positive in tension negative in compression  </sub>|<sub>double</sub>
<sub>P_r</sub>|<sub>Required external force applied to the composite member </sub>|<sub>double</sub>
<sub>P_rb</sub>|<sub>Required brace strength using load combinations </sub>|<sub>double</sub>
<sub>P_ro</sub>|<sub>Required axial strength in chord at a joint on the side of joint with lower compression stress  </sub>|<sub>double</sub>
<sub>P_story</sub>|<sub>Total vertical load supported by the story using  load combinations as applicable including loads in columns that are not part of the lateral force resisting system  </sub>|<sub>double</sub>
<sub>P_u</sub>|<sub>Required axial strength</sub>|<sub>double</sub>
<sub>P_uBrace</sub>|<sub>Required axial strength of brace. Note: brace force sign is significant for certain brace configurations. Positive sign indicates tension in the brace.</sub>|<sub>double</sub>
<sub>P_uHss</sub>|<sub>Required axial strength of HSS member</sub>|<sub>double</sub>
<sub>P_uSeat</sub>|<sub>Ultimate force on seated connection</sub>|<sub>double</sub>
<sub>P_y</sub>|<sub>Axial yield strength  </sub>|<sub>double</sub>
<sub>Pe_story</sub>|<sub>Elastic critical buckling strength for the story in the direction of translation being considered  </sub>|<sub>double</sub>
<sub>phiP_p</sub>|<sub>Bearing strength  </sub>|<sub>double</sub>
<sub>Q</sub>|<sub>Net reduction factor accounting for all slender compression elements</sub>|<sub>double</sub>
<sub>Q_a</sub>|<sub>Reduction factor for slender stiffened elements</sub>|<sub>double</sub>
<sub>Q_ct</sub>|<sub>Available tensile strength </sub>|<sub>double</sub>
<sub>Q_cv</sub>|<sub>Available shear strength </sub>|<sub>double</sub>
<sub>Q_f</sub>|<sub>Chord-stress interaction parameter </sub>|<sub>double</sub>
<sub>Q_fl</sub>|<sub>Statical moment for a point in the flange directly above the vertical edge of the web</sub>|<sub>double</sub>
<sub>Q_n</sub>|<sub>Nominal strength of one steel headed stud or steel channel anchor </sub>|<sub>double</sub>
<sub>Q_nt</sub>|<sub>Nominal tensile strength of steel headed stud anchor </sub>|<sub>double</sub>
<sub>Q_nv</sub>|<sub>Nominal shear strength of steel headed stud anchor </sub>|<sub>double</sub>
<sub>Q_rt</sub>|<sub>Required tensile strength  </sub>|<sub>double</sub>
<sub>Q_rv</sub>|<sub>Required shear strength  </sub>|<sub>double</sub>
<sub>Q_s</sub>|<sub>Reduction factor for slender unstiffened elements</sub>|<sub>double</sub>
<sub>Q_w</sub>|<sub>Statical moment for a point at mid-depth of the cross section</sub>|<sub>double</sub>
<sub>R</sub>|<sub>Radius of joint surface  </sub>|<sub>double</sub>
<sub>R_beam</sub>|<sub>Beam reaction (from gravity and other loads on beam outside of bracing connection). Positive down.</sub>|<sub>double</sub>
<sub>R_FIL</sub>|<sub>Reduction factor for joints using a pair of transverse fillet welds only</sub>|<sub>double</sub>
<sub>R_g</sub>|<sub>Coefficient to account for group effect  </sub>|<sub>double</sub>
<sub>R_M</sub>|<sub>Coefficient to account for influence of P-delta on P-Delta </sub>|<sub>double</sub>
<sub>R_n</sub>|<sub>Nominal strength </sub>|<sub>double</sub>
<sub>R_n_slip</sub>|<sub>Nominal slip resistance </sub>|<sub>double</sub>
<sub>R_nt</sub>|<sub>Bolt tensile resistance</sub>|<sub>double</sub>
<sub>R_nv</sub>|<sub>Bolt shear resistance</sub>|<sub>double</sub>
<sub>R_nwl</sub>|<sub>Total nominal strength of longitudinally loaded fillet welds</sub>|<sub>double</sub>
<sub>R_nwt</sub>|<sub>Total nominal strength of transversely loaded fillet welds</sub>|<sub>double</sub>
<sub>R_nx</sub>|<sub>Horizontal component of the nominal strength of a weld group </sub>|<sub>double</sub>
<sub>R_ny</sub>|<sub>Vertical component of the nominal strength of a weld group </sub>|<sub>double</sub>
<sub>R_p</sub>|<sub>Position effect factor for shear anchors  </sub>|<sub>double</sub>
<sub>R_pc</sub>|<sub>Web plastification factor</sub>|<sub>double</sub>
<sub>R_pg</sub>|<sub>Bending strength reduction factor</sub>|<sub>double</sub>
<sub>R_PJP</sub>|<sub>Reduction factor for reinforced or nonreinforced transverse partial-joint-penetration (PJP) groove welds </sub>|<sub>double</sub>
<sub>R_pt</sub>|<sub>Web plastification factor corresponding to the tension flange yielding limit state </sub>|<sub>double</sub>
<sub>R_u</sub>|<sub>Required strength</sub>|<sub>double</sub>
<sub>S</sub>|<sub>Elastic section modulus </sub>|<sub>double</sub>
<sub>S_c</sub>|<sub>Elastic section modulus to the toe in compression relative to the axis of bending . </sub>|<sub>double</sub>
<sub>S_e</sub>|<sub>Effective section modulus about major axis </sub>|<sub>double</sub>
<sub>S_g</sub>|<sub>Elastic section modulus of gross section </sub>|<sub>double</sub>
<sub>S_ip</sub>|<sub>Effective elastic section modulus of welds for in-plane bending </sub>|<sub>double</sub>
<sub>S_j</sub>|<sub>Spacing of joists or secondary beams</sub>|<sub>double</sub>
<sub>S_min</sub>|<sub>Lowest elastic section modulus relative to the axis of bending </sub>|<sub>double</sub>
<sub>S_net</sub>|<sub>Net-section elastic section modulus</sub>|<sub>double</sub>
<sub>S_op</sub>|<sub>Effective elastic section modulus of welds for out-of-plane bending </sub>|<sub>double</sub>
<sub>S_w1</sub>|<sub>Warping statical moment at point 1 on cross section</sub>|<sub>double</sub>
<sub>S_w2</sub>|<sub>Warping statical moment at point 2 on cross section</sub>|<sub>double</sub>
<sub>S_w3</sub>|<sub>Warping statical moment at point 3 on cross section</sub>|<sub>double</sub>
<sub>S_x</sub>|<sub>Elastic section modulus taken about the x-axis </sub>|<sub>double</sub>
<sub>S_xc</sub>|<sub>Elastic section modulus referred to compression flange</sub>|<sub>double</sub>
<sub>S_xt</sub>|<sub>Elastic section modulus referred to tension flange</sub>|<sub>double</sub>
<sub>S_y</sub>|<sub>Elastic section modulus taken about the y-axis. For a channel the minimum section modulus </sub>|<sub>double</sub>
<sub>SumQ_n</sub>|<sub>Sum of the nominal strengths of steel anchors between the point of maximum positive moment and the point of zero moment to either side</sub>|<sub>double</sub>
<sub>T_b</sub>|<sub>Minimum fastener tension</sub>|<sub>double</sub>
<sub>T_bolt</sub>|<sub>Bolt tension</sub>|<sub>double</sub>
<sub>T_c</sub>|<sub>Available torsional strength</sub>|<sub>double</sub>
<sub>T_n</sub>|<sub>Nominal torsional strength</sub>|<sub>double</sub>
<sub>T_r</sub>|<sub>Required torsional strength</sub>|<sub>double</sub>
<sub>T_u</sub>|<sub>Required tension strength</sub>|<sub>double</sub>
<sub>T_uAnchor</sub>|<sub>Required tension strength in single anchor</sub>|<sub>double</sub>
<sub>T_uTorsion</sub>|<sub>Required torsional strength</sub>|<sub>double</sub>
<sub>U</sub>|<sub>Shear lag factor </sub>|<sub>double</sub>
<sub>U_bs</sub>|<sub>Reduction coefficient used in calculating block shear rupture strength </sub>|<sub>double</sub>
<sub>U_Hss</sub>|<sub>Utilization ratio</sub>|<sub>double</sub>
<sub>U_p</sub>|<sub>Stress index for primary members</sub>|<sub>double</sub>
<sub>U_s</sub>|<sub>Stress index for secondary members</sub>|<sub>double</sub>
<sub>V_c</sub>|<sub>Available shear strength </sub>|<sub>double</sub>
<sub>V_c1</sub>|<sub>Smaller of the available shear strengths in the adjacent web panels with Vn as defined in Section G2.1 </sub>|<sub>double</sub>
<sub>V_c2</sub>|<sub>Smaller of the available shear strengths in the adjacent web panels with Vn as defined in Section G3.2  </sub>|<sub>double</sub>
<sub>V_n</sub>|<sub>Nominal shear strength </sub>|<sub>double</sub>
<sub>V_prime</sub>|<sub>Nominal shear force between the steel beam and the concrete slab transferred by steel anchors </sub>|<sub>double</sub>
<sub>V_r_prime</sub>|<sub>Required longitudinal shear force to be transferred to the steel or concrete </sub>|<sub>double</sub>
<sub>V_u</sub>|<sub>Required shear strength</sub>|<sub>double</sub>
<sub>V_ub</sub>|<sub>Required axial force on the gusset-to-beam connection</sub>|<sub>double</sub>
<sub>V_ubc</sub>|<sub>Required shear force on the beam-column connection</sub>|<sub>double</sub>
<sub>V_uc</sub>|<sub>Required shear force on the gusset-to-column connection</sub>|<sub>double</sub>
<sub>V_ur</sub>|<sub>Required shear strength (vectorial addition of weak and strong axis shear)</sub>|<sub>double</sub>
<sub>V_ux</sub>|<sub>Required shear strength with respect to x-axis</sub>|<sub>double</sub>
<sub>V_uy</sub>|<sub>Required shear strength with respect to x-axis</sub>|<sub>double</sub>
<sub>W_c</sub>|<sub>Equivalent combined mode panel weight</sub>|<sub>double</sub>
<sub>W_g</sub>|<sub>Girder mode effective panel weight</sub>|<sub>double</sub>
<sub>W_j</sub>|<sub>Beam mode effective panel weight</sub>|<sub>double</sub>
<sub>W_no</sub>|<sub>Normalized warping function</sub>|<sub>double</sub>
<sub>Welds</sub>|<sub>Group of welds</sub>|<sub>double</sub>
<sub>Y_i</sub>|<sub>Factored gravity load applied at level i</sub>|<sub>double</sub>
<sub>Z</sub>|<sub>Plastic section modulus about the axis of bending </sub>|<sub>double</sub>
<sub>Z_b</sub>|<sub>Plastic section modulus of branch about the axis of bending </sub>|<sub>double</sub>
<sub>Z_beam</sub>|<sub>Plastic section modulus of beam</sub>|<sub>double</sub>
<sub>Z_column</sub>|<sub>Plastic section modulus of column</sub>|<sub>double</sub>
<sub>Z_net</sub>|<sub>Plastic section modulus for net section</sub>|<sub>double</sub>
<sub>Z_x</sub>|<sub>Plastic section modulus about the x-axis </sub>|<sub>double</sub>
<sub>Z_y</sub>|<sub>Plastic section modulus about the y-axis </sub>|<sub>double</sub>
<sub>a</sub>|<sub>Half the length of the nonwelded root face in the direction of the thickness of the tension-loaded plate  </sub>|<sub>double</sub>
<sub>a_</sub>|<sub>Shortest distance from edge of pin hole to edge of member measured parallel to the direction of force </sub>|<sub>double</sub>
<sub>a_bolts</sub>|<sub>Distance from support to first line of bolts</sub>|<sub>double</sub>
<sub>a_c</sub>|<sub>Distance between connectors </sub>|<sub>double</sub>
<sub>a_edge</sub>|<sub>Distance from edge of flange or leg of tensile element to bolt centerline, for prying action calculation</sub>|<sub>double</sub>
<sub>a_g_Ratio</sub>|<sub>Ratio of predicted acceleration due to walking human tolerance criteria and acceleration of gravity</sub>|<sub>double</sub>
<sub>a_g_RatioMax</sub>|<sub>Walking human tolerance criteria. Ratio of maximum acceleration  and acceleration of gravity</sub>|<sub>double</sub>
<sub>a_o</sub>|<sub>Length of opening</sub>|<sub>double</sub>
<sub>a_prime</sub>|<sub>Weld length along both edges of the cover plate termination to the beam or girder </sub>|<sub>double</sub>
<sub>a_s</sub>|<sub>Clear distance between transverse stiffeners  </sub>|<sub>double</sub>
<sub>a_seat</sub>|<sub>Vertical dimension (height) of stiffened seat</sub>|<sub>double</sub>
<sub>a_w</sub>|<sub>Ratio of two times the web area in compression due to application of major axis bending moment alone to the area of the compression flange components </sub>|<sub>double</sub>
<sub>b</sub>|<sub>Width of stiffened or unstiffened compression element</sub>|<sub>double</sub>
<sub>b_cf</sub>|<sub>Width of column flange </sub>|<sub>double</sub>
<sub>b_con</sub>|<sub>Connection width</sub>|<sub>double</sub>
<sub>b_e</sub>|<sub>Reduced effective width </sub>|<sub>double</sub>
<sub>b_e</sub>|<sub>Effective edge distance for calculation of tensile rupture strength of pin-connected member  </sub>|<sub>double</sub>
<sub>b_eff</sub>|<sub>Effective width of concrete slab in composite beam design</sub>|<sub>double</sub>
<sub>b_effPlate</sub>|<sub>Effective width of base plate (per anchor) resiting flexure from anchor tension.</sub>|<sub>double</sub>
<sub>b_eoi</sub>|<sub>Effective width of the branch face welded to the chord  </sub>|<sub>double</sub>
<sub>b_eov</sub>|<sub>Effective width of the branch face welded to the overlapped brace</sub>|<sub>double</sub>
<sub>b_f</sub>|<sub>Width of flange </sub>|<sub>double</sub>
<sub>b_fc</sub>|<sub>Width of compression flange  </sub>|<sub>double</sub>
<sub>b_ft</sub>|<sub>Width of tension flange  </sub>|<sub>double</sub>
<sub>b_hole</sub>|<sub>Bolt hole width (long dimension)</sub>|<sub>double</sub>
<sub>b_l</sub>|<sub>Length of longer leg of angle </sub>|<sub>double</sub>
<sub>b_plate</sub>|<sub>Plate width</sub>|<sub>double</sub>
<sub>b_r</sub>|<sub>Length of a projection of reinforcing plate from web</sub>|<sub>double</sub>
<sub>b_s</sub>|<sub>Length of shorter leg of angle  </sub>|<sub>double</sub>
<sub>b_s</sub>|<sub>Stiffener width for one-sided stiffeners  </sub>|<sub>double</sub>
<sub>b_seat</sub>|<sub>Horizontal dimension of stiffened seat</sub>|<sub>double</sub>
<sub>b_stem</sub>|<sub>Distance from tensile element to bolt centerline, for prying action calculation taken as distance to face of stem for tee and to centerline of leg for angle</sub>|<sub>double</sub>
<sub>b_Whitmore</sub>|<sub>Whitmore section width</sub>|<sub>double</sub>
<sub>c</sub>|<sub>Beam cope length</sub>|<sub>double</sub>
<sub>c_Gusset</sub>|<sub>Shortest distance between closest bolt and beam flange</sub>|<sub>double</sub>
<sub>d</sub>|<sub>Full nominal depth of the section   </sub>|<sub>double</sub>
<sub>d_b</sub>|<sub>Nominal fastener diameter</sub>|<sub>double</sub>
<sub>d_beam</sub>|<sub>Depth of the beam</sub>|<sub>double</sub>
<sub>d_c</sub>|<sub>Depth of column </sub>|<sub>double</sub>
<sub>d_cope</sub>|<sub>Depth of coping</sub>|<sub>double</sub>
<sub>d_hole</sub>|<sub>Bolt hole diameter</sub>|<sub>double</sub>
<sub>d_pl</sub>|<sub>Depth of plate</sub>|<sub>double</sub>
<sub>d_sa</sub>|<sub>Headed anchor diameter</sub>|<sub>double</sub>
<sub>e</sub>|<sub>Eccentricity in a truss connection positive being away from the branches </sub>|<sub>double</sub>
<sub>e_1</sub>|<sub>Eccentricity of seated connection, defined as distance from load to face of support</sub>|<sub>double</sub>
<sub>e_angle</sub>|<sub>Weld eccentricity defined as width of leg, welded to support</sub>|<sub>double</sub>
<sub>e_conn</sub>|<sub>Eccentricity from support to bolt group centroid</sub>|<sub>double</sub>
<sub>e_group</sub>|<sub>Connection bolt or weld group eccentricity</sub>|<sub>double</sub>
<sub>e_mid_ht</sub>|<sub>Distance from the edge of steel headed stud anchor shank to the steel deck web </sub>|<sub>double</sub>
<sub>e_o</sub>|<sub>Horizontal distance from designated member edge to member shear center</sub>|<sub>double</sub>
<sub>e_op</sub>|<sub>Eccentriciy of opening with repect to neutral axis</sub>|<sub>double</sub>
<sub>f_anchor</sub>|<sub>Distance from column centerline to the plane of tension anchors</sub>|<sub>double</sub>
<sub>f_n</sub>|<sub>Beam or beam-girder system fundamental frequency</sub>|<sub>double</sub>
<sub>f_o</sub>|<sub>Stress due to dead  and rainwater load</sub>|<sub>double</sub>
<sub>f_ra</sub>|<sub>Required axial stress at the point of consideration using  load combinations  </sub>|<sub>double</sub>
<sub>f_rbx</sub>|<sub>Required flexural stress at the point of consideration using  load combinations x-axis </sub>|<sub>double</sub>
<sub>f_rby</sub>|<sub>Required flexural stress at the point of consideration using  load combinations y-axis </sub>|<sub>double</sub>
<sub>f_rbz</sub>|<sub>Required flexural stress at the point of consideration using  load combinations </sub>|<sub>double</sub>
<sub>f_rv</sub>|<sub>Required shear stress using  load combinations </sub>|<sub>double</sub>
<sub>fc_prime</sub>|<sub>Specified compressive strength of concrete  </sub>|<sub>double</sub>
<sub>fc_prime_T</sub>|<sub>Compressive strength of concrete at elevated temperature</sub>|<sub>double</sub>
<sub>g</sub>|<sub>Transverse center-to-center spacing (gage) between fastener gage lines  </sub>|<sub>double</sub>
<sub>h</sub>|<sub>Width of stiffened  element </sub>|<sub>double</sub>
<sub>h_c</sub>|<sub>Twice the distance from the center of gravity to the following: the inside face of the compression flange less the fillet or corner radius (for rolled shapes); the nearest line of fasteners at the compression flange or the inside faces of the compression flange when welds are used (for built-up sections) </sub>|<sub>double</sub>
<sub>h_o</sub>|<sub>Distance between the flange centroids </sub>|<sub>double</sub>
<sub>h_op</sub>|<sub>Height of opening</sub>|<sub>double</sub>
<sub>h_p</sub>|<sub>Twice the distance from the plastic neutral axis to the nearest line of fasteners at the compression flange or the inside face of the compression flange when welds are used  </sub>|<sub>double</sub>
<sub>h_r</sub>|<sub>Nominal height of rib  </sub>|<sub>double</sub>
<sub>h_rib</sub>|<sub>Depth of ribs for corrugated metal deck</sub>|<sub>double</sub>
<sub>h_solid</sub>|<sub>Depth of solid portion of concrete slab on metal deck (fill above deck)</sub>|<sub>double</sub>
<sub>h_web</sub>|<sub>Clear distance between flanges less the fillet or corner radius for rolled shapes</sub>|<sub>double</sub>
<sub>k</sub>|<sub>Distance from outer face of flange to the web toe of fillet </sub>|<sub>double</sub>
<sub>k_c</sub>|<sub>Coefficient for slender unstiffened elements</sub>|<sub>double</sub>
<sub>k_sc</sub>|<sub>Slip-critical combined tension and shear coefficient </sub>|<sub>double</sub>
<sub>k_v</sub>|<sub>Web plate shear buckling coefficient  </sub>|<sub>double</sub>
<sub>l</sub>|<sub>Length of connection or weld  </sub>|<sub>double</sub>
<sub>l_1</sub>|<sub>Gusset plate distance from beam to nearest row of bolts</sub>|<sub>double</sub>
<sub>l_2</sub>|<sub>Gusset plate distance from column to nearest row of bolts</sub>|<sub>double</sub>
<sub>l_b</sub>|<sub>Length of bearing  </sub>|<sub>double</sub>
<sub>l_BoltCenter</sub>|<sub>Bolt centerline spacing</sub>|<sub>double</sub>
<sub>l_BoltEdge</sub>|<sub>Distance from bolt centerline to connected material edge</sub>|<sub>double</sub>
<sub>l_c</sub>|<sub>Clear distance in the direction of the force between the edge of the hole and the edge of the adjacent hole or edge of the material </sub>|<sub>double</sub>
<sub>l_ca</sub>|<sub>Length of channel anchor  </sub>|<sub>double</sub>
<sub>l_cCenter</sub>|<sub>Bolt clear centerline spacing</sub>|<sub>double</sub>
<sub>l_cEdge</sub>|<sub>Clear distance from bolt centerline to connected material edge</sub>|<sub>double</sub>
<sub>l_e</sub>|<sub>Total effective weld length of groove and fillet welds to rectangular HSS for weld strength calculations  </sub>|<sub>double</sub>
<sub>l_edge</sub>|<sub>Edge distance</sub>|<sub>double</sub>
<sub>l_edgeBottom</sub>|<sub>Edge distance from bolt centerline to plate bottom</sub>|<sub>double</sub>
<sub>l_edgeParallel</sub>|<sub>Edge distance measured parallel to direction of load</sub>|<sub>double</sub>
<sub>l_edgePerpendicular</sub>|<sub>Edge distance measured perpendicular to direction of load</sub>|<sub>double</sub>
<sub>l_edgeTop</sub>|<sub>Edge distance from bolt centerline to plate top</sub>|<sub>double</sub>
<sub>l_eff</sub>|<sub>Effective weld length</sub>|<sub>double</sub>
<sub>l_longit</sub>|<sub>Length of longitudinally loaded welds</sub>|<sub>double</sub>
<sub>l_ov</sub>|<sub>Overlap length measured along the connecting face of the chord beneath the two branches  </sub>|<sub>double</sub>
<sub>l_p</sub>|<sub>Projected length of the overlapping branch on the chord  </sub>|<sub>double</sub>
<sub>l_transv</sub>|<sub>Length of transversely loaded welds</sub>|<sub>double</sub>
<sub>l_weld</sub>|<sub>Weld length</sub>|<sub>double</sub>
<sub>l_Weld_horizontal</sub>|<sub>Weld group horizontal dimension </sub>|<sub>double</sub>
<sub>l_Weld_vertical</sub>|<sub>Weld group vertical dimension </sub>|<sub>double</sub>
<sub>n_</sub>|<sub>Number of nodal braced points within the span</sub>|<sub>double</sub>
<sub>n_b</sub>|<sub>Number of bolts carrying the applied tension</sub>|<sub>double</sub>
<sub>n_s</sub>|<sub>Number of slip planes required to permit the connection to slip </sub>|<sub>double</sub>
<sub>n_SR</sub>|<sub>Number of stress range fluctuations in design life </sub>|<sub>double</sub>
<sub>p</sub>|<sub>Pitch</sub>|<sub>double</sub>
<sub>p_h</sub>|<sub>Horizontal bolt spacing</sub>|<sub>double</sub>
<sub>p_i</sub>|<sub>Ratio of element i deformation to its deformation at maximum stress </sub>|<sub>double</sub>
<sub>p_parallel</sub>|<sub>Bolt spacing in the direction of load</sub>|<sub>double</sub>
<sub>p_perpendicular</sub>|<sub>Bolt spacing perpendicular to the direction of load</sub>|<sub>double</sub>
<sub>p_v</sub>|<sub>Vertical bolt spacing</sub>|<sub>double</sub>
<sub>phiM_n</sub>|<sub>Moment strength</sub>|<sub>double</sub>
<sub>phiM_nx</sub>|<sub>Moment strength with respect to section x-axis</sub>|<sub>double</sub>
<sub>phiM_ny</sub>|<sub>Moment strength with respect to section y-axis</sub>|<sub>double</sub>
<sub>phiN_n</sub>|<sub>Element axial strength</sub>|<sub>double</sub>
<sub>phiP_n</sub>|<sub>Compressive strength</sub>|<sub>double</sub>
<sub>phiP_p</sub>|<sub>Design bearing strength</sub>|<sub>double</sub>
<sub>phiR_n</sub>|<sub>Strength of member or connection</sub>|<sub>double</sub>
<sub>phiR_nFirstRow</sub>|<sub>Bolt bearing strength for first row of bolts</sub>|<sub>double</sub>
<sub>phiR_nInnerRow</sub>|<sub>Bolt bearing strength for inner row of bolts</sub>|<sub>double</sub>
<sub>phiR_nModified</sub>|<sub>Modified shear strength of bolt subjected to tension</sub>|<sub>double</sub>
<sub>phiR_nt</sub>|<sub>Connection tensile strength</sub>|<sub>double</sub>
<sub>phiR_nt_modified</sub>|<sub>Nominal tensile stress modified to include the effects of shear stress </sub>|<sub>double</sub>
<sub>phiR_nv</sub>|<sub>Connection shear strength</sub>|<sub>double</sub>
<sub>phiR_nWeld</sub>|<sub>Fill weld strength for one leg of weld</sub>|<sub>double</sub>
<sub>phiT_n</sub>|<sub>Tensile strength</sub>|<sub>double</sub>
<sub>phiT_nTorsion</sub>|<sub>Torsional strength</sub>|<sub>double</sub>
<sub>phiV_n</sub>|<sub>Shear strength</sub>|<sub>double</sub>
<sub>phiV_nx</sub>|<sub>Shear strength with respect to section y-axis</sub>|<sub>double</sub>
<sub>phiV_ny</sub>|<sub>Shear strength with respect to section x-axis</sub>|<sub>double</sub>
<sub>phiV_rn</sub>|<sub>Shear strength resultant</sub>|<sub>double</sub>
<sub>r</sub>|<sub>Radius of gyration  </sub>|<sub>double</sub>
<sub>r_cr</sub>|<sub>Distance from instantaneous center of rotation to weld element with minimum Delta u/ri ratio </sub>|<sub>double</sub>
<sub>r_i</sub>|<sub>Minimum radius of gyration of individual component  </sub>|<sub>double</sub>
<sub>r_i</sub>|<sub>Distance from instantaneous center of rotation to ith weld element</sub>|<sub>double</sub>
<sub>r_o</sub>|<sub>Polar radius of gyration about the shear center  </sub>|<sub>double</sub>
<sub>r_t</sub>|<sub>Radius of gyration of the flange components in flexural compression plus one-third of the web area in compression due to application of major axis bending moment alone </sub>|<sub>double</sub>
<sub>r_ts</sub>|<sub>Effective radius of gyration </sub>|<sub>double</sub>
<sub>r_x</sub>|<sub>Radius of gyration about the x-axis </sub>|<sub>double</sub>
<sub>r_x</sub>|<sub>Radius of gyration about the geometric axis parallel to the connected leg  </sub>|<sub>double</sub>
<sub>r_y</sub>|<sub>Radius of gyration about y-axis </sub>|<sub>double</sub>
<sub>r_z</sub>|<sub>Radius of gyration about the minor principal axis </sub>|<sub>double</sub>
<sub>s</sub>|<sub>Longitudinal center-to-center spacing (pitch) of any two consecutive holes </sub>|<sub>double</sub>
<sub>s_r</sub>|<sub>Metal deck rib spacing (center to center)</sub>|<sub>double</sub>
<sub>t</sub>|<sub>Thickness of element plate or element wall </sub>|<sub>double</sub>
<sub>t_b</sub>|<sub>Design wall thickness of HSS branch member </sub>|<sub>double</sub>
<sub>t_bi</sub>|<sub>Thickness of overlapping branch </sub>|<sub>double</sub>
<sub>t_bj</sub>|<sub>Thickness of overlapped branch  </sub>|<sub>double</sub>
<sub>t_cf</sub>|<sub>Thickness of column flange  </sub>|<sub>double</sub>
<sub>t_des</sub>|<sub>HSS and pipe design wall thickness</sub>|<sub>double</sub>
<sub>t_f</sub>|<sub>Thickness of flange  </sub>|<sub>double</sub>
<sub>t_fc</sub>|<sub>Thickness of compression flange </sub>|<sub>double</sub>
<sub>t_g</sub>|<sub>Gusset plate thickness</sub>|<sub>double</sub>
<sub>t_max</sub>|<sub>Maximum plate thickness</sub>|<sub>double</sub>
<sub>t_min</sub>|<sub>Minimum thickness of connection material</sub>|<sub>double</sub>
<sub>t_nom</sub>|<sub>HSS and pipe nominal wall thickness</sub>|<sub>double</sub>
<sub>t_p</sub>|<sub>Thickness of plate  </sub>|<sub>double</sub>
<sub>t_pCap</sub>|<sub>Thickness of cap plate  </sub>|<sub>double</sub>
<sub>t_r</sub>|<sub>Thickness of reinforcing plate</sub>|<sub>double</sub>
<sub>t_st</sub>|<sub>Thickness of web stiffener  </sub>|<sub>double</sub>
<sub>t_w</sub>|<sub>Thickness of web </sub>|<sub>double</sub>
<sub>t_weld</sub>|<sub>Weld throat thickness</sub>|<sub>double</sub>
<sub>theta</sub>|<sub>Angle of loading for eccentric bolt or weld group or skewed connection</sub>|<sub>double</sub>
<sub>w</sub>|<sub>Width of plate</sub>|<sub>double</sub>
<sub>w_c</sub>|<sub>Weight of concrete per unit volume (pcf)</sub>|<sub>double</sub>
<sub>w_g</sub>|<sub>Girder uniformly distributed (line) service load </sub>|<sub>double</sub>
<sub>w_j</sub>|<sub>Joist uniformly distributed (line) service load </sub>|<sub>double</sub>
<sub>w_r</sub>|<sub>Average width of concrete rib or haunch </sub>|<sub>double</sub>
<sub>w_rMin</sub>|<sub>Minimum width of concrete rib</sub>|<sub>double</sub>
<sub>w_weld</sub>|<sub>Size of weld leg</sub>|<sub>double</sub>
<sub>x</sub>|<sub>Eccentricity of connection  </sub>|<sub>double</sub>
<sub>x_anchor</sub>|<sub>Distance from anchor centerline to plate face, flange face or web face</sub>|<sub>double</sub>
<sub>x_bar</sub>|<sub>Element eccentricity</sub>|<sub>double</sub>
<sub>x_brace</sub>|<sub>Eccentricity along x-axis for specified work point, measured from column flange-to-gusset interface (positive for offset towards column centerline)</sub>|<sub>double</sub>
<sub>x_e</sub>|<sub>Horizontal distance from designated member edge to member elastic centroidal axis</sub>|<sub>double</sub>
<sub>x_i</sub>|<sub>x component of ri</sub>|<sub>double</sub>
<sub>x_o</sub>|<sub>Coordinate of the shear center with respect to the centroid </sub>|<sub>double</sub>
<sub>x_p</sub>|<sub>Horizontal distance from designated member edge  to member plastic neutral axis</sub>|<sub>double</sub>
<sub>y_brace</sub>|<sub>Eccentricity along y-axis for specified work point, measured from top of beam flange (positive for vertical offset down)</sub>|<sub>double</sub>
<sub>y_e</sub>|<sub>Vertical distance from designated member edge to member elastic centroidal axis</sub>|<sub>double</sub>
<sub>y_o</sub>|<sub>Coordinate of the shear center with respect to the centroid </sub>|<sub>double</sub>
<sub>y_p</sub>|<sub>Vertical distance from designated member edge to member plastic neutral axis</sub>|<sub>double</sub>
<sub>yi</sub>|<sub>y component of ri</sub>|<sub>double</sub>
<sub>alpha</sub>|<sub>Distance from the face of the column flange or web to the ideal centroid of the gusset-to-beam connection</sub>|<sub>double</sub>
<sub>beta</sub>|<sub>Distance from the face of the beam flange to the ideal centroid of the gusset-to-column connection</sub>|<sub>double</sub>
<sub>alpha_bar</sub>|<sub>Distance from the face of the column flange or web to the actual centroid of the gusset-to-beam connection</sub>|<sub>double</sub>
<sub>beta_bar</sub>|<sub>Distance from the face of the beam flange to the actual centroid of the gusset-to-column connection</sub>|<sub>double</sub>
<sub>beta_br</sub>|<sub>Required brace stiffness</sub>|<sub>double</sub>
<sub>beta_eff</sub>|<sub>Effective width ratio; the sum of the perimeters of the two branch members in a K-connection divided by eight times the chord width </sub>|<sub>double</sub>
<sub>beta_eop</sub>|<sub>Effective outside punching parameter </sub>|<sub>double</sub>
<sub>beta_floor</sub>|<sub>Floor modal damping ratio</sub>|<sub>double</sub>
<sub>beta_Hss</sub>|<sub>Width ratio; the ratio of branch diameter to chord diameter for round HSS; the ratio of overall branch width to chord width for rectangular HSS </sub>|<sub>double</sub>
<sub>beta_sec</sub>|<sub>Web distortional stiffness including the effect of web transverse stiffeners if any</sub>|<sub>double</sub>
<sub>beta_T</sub>|<sub>Overall brace system stiffness </sub>|<sub>double</sub>
<sub>beta_Tb</sub>|<sub>Required torsional stiffness for nodal bracing  </sub>|<sub>double</sub>
<sub>beta_w</sub>|<sub>Section property for unequal leg angles positive for short legs in compression and negative for long legs in compression </sub>|<sub>double</sub>
<sub>Delta</sub>|<sub>Beam (joist or girder) deflection</sub>|<sub>double</sub>
<sub>Delta_j</sub>|<sub>Joist deflection</sub>|<sub>double</sub>
<sub>Delta_g</sub>|<sub>Girder deflection</sub>|<sub>double</sub>
<sub>Delta_H</sub>|<sub>First-order interstory drift due to lateral forces </sub>|<sub>double</sub>
<sub>Delta_i</sub>|<sub>Deformation of weld elements at intermediate stress levels linearly proportioned to the critical deformation based on distance from the instantaneous center of rotation ri  </sub>|<sub>double</sub>
<sub>Delta_mi</sub>|<sub>Deformation of weld element at maximum stress </sub>|<sub>double</sub>
<sub>Delta_ui</sub>|<sub>Deformation of weld element at ultimate stress (rupture) usually in element furthest from instantaneous center of rotation  </sub>|<sub>double</sub>
<sub>epsilon_cu_T</sub>|<sub>Maximum concrete strain at elevated temperature</sub>|<sub>double</sub>
<sub>eta</sub>|<sub>Load length parameter applicable only to rectangular HSS; the ratio of the length of contact of the branch with the chord in the plane of the connection to the chord width  </sub>|<sub>double</sub>
<sub>gamma</sub>|<sub>Chord slenderness ratio; the ratio of one-half the diameter to the wall thickness for round HSS; the ratio of one-half the width to wall thickness for rectangular HSS  </sub>|<sub>double</sub>
<sub>lambda</sub>|<sub>Slenderness parameter</sub>|<sub>double</sub>
<sub>lambda_p</sub>|<sub>Limiting slenderness parameter for compact element</sub>|<sub>double</sub>
<sub>lambda_pd</sub>|<sub>Limiting slenderness parameter for plastic design</sub>|<sub>double</sub>
<sub>lambda_pf</sub>|<sub>Limiting slenderness parameter for compact flange</sub>|<sub>double</sub>
<sub>lambda_pw</sub>|<sub>Limiting slenderness parameter for compact web </sub>|<sub>double</sub>
<sub>lambda_r</sub>|<sub>Limiting slenderness parameter for noncompact element </sub>|<sub>double</sub>
<sub>lambda_rf</sub>|<sub>Limiting slenderness parameter for noncompact flange </sub>|<sub>double</sub>
<sub>lambda_rw</sub>|<sub>Limiting slenderness parameter for noncompact web</sub>|<sub>double</sub>
<sub>mu</sub>|<sub>Mean slip coefficient for Class A or B surfaces as applicable or as established by tests </sub>|<sub>double</sub>
<sub>phi</sub>|<sub>Resistance factor</sub>|<sub>double</sub>
<sub>phi_B</sub>|<sub>Resistance factor for bearing on concrete </sub>|<sub>double</sub>
<sub>phi_b</sub>|<sub>Resistance factor for flexure </sub>|<sub>double</sub>
<sub>phi_c</sub>|<sub>Resistance factor for compression </sub>|<sub>double</sub>
<sub>phi_c</sub>|<sub>Resistance factor for axially loaded composite columns</sub>|<sub>double</sub>
<sub>phi_sf</sub>|<sub>Resistance factor for shear on the failure path  </sub>|<sub>double</sub>
<sub>phi_T</sub>|<sub>Resistance factor for torsion </sub>|<sub>double</sub>
<sub>phi_t</sub>|<sub>Resistance factor for tension </sub>|<sub>double</sub>
<sub>phi_t</sub>|<sub>Resistance factor for steel headed stud anchor in tension </sub>|<sub>double</sub>
<sub>phi_v</sub>|<sub>Resistance factor for shear </sub>|<sub>double</sub>
<sub>phi_v</sub>|<sub>Resistance factor for steel headed stud anchor in shear </sub>|<sub>double</sub>
<sub>phiQ_n</sub>|<sub>Strength of one steel headed stud or steel channel anchor </sub>|<sub>double</sub>
<sub>rho_sr</sub>|<sub>Minimum reinforcement ratio for longitudinal reinforcing </sub>|<sub>double</sub>
<sub>rho_st</sub>|<sub>The larger of Fyw/Fyst and 1.0 </sub>|<sub>double</sub>
<sub>tau_b</sub>|<sub>Stiffness reduction parameter </sub>|<sub>double</sub>
<sub>theta</sub>|<sub>Angle of loading measured from the weld longitudinal axis or acute angle between the branch and chord</sub>|<sub>double</sub>
<sub>theta_i</sub>|<sub>Αngle of loading measured from the longitudinal axis of ith weld element </sub>|<sub>double</sub>
<sub>theta_pl</sub>|<sub>Angle between HSS member and plate</sub>|<sub>double</sub>
<sub>theta_brace</sub>|<sub>Angle between the brace axis and vertical</sub>|<sub>double</sub>
<sub>zeta</sub>|<sub>Gap ratio; the ratio of the gap between the branches of a gapped K-connection to the width of the chord for rectangular HSS</sub>|<sub>double</sub>
<sub>HssTrussConnectionMemberType</sub>|<sub>Specifies if the connection members are circular HSS (CHS) or rectangular HSS</sub>|<sub>string</sub>
<sub>HssTrussConnectionClassification</sub>|<sub>Distinguishes between T, Y, X, gapped K or overlapped K connection</sub>|<sub>string</sub>
<sub>MainBranchSection</sub>|<sub>Section object (Tube or Pipe)</sub>|<sub>string</sub>
<sub>SecondaryBranchSection</sub>|<sub>Section object (Tube or Pipe). Specify same section as main branch for T and Y connections</sub>|<sub>string</sub>
<sub>ChordSection</sub>|<sub>Section object (Tube or Pipe)</sub>|<sub>string</sub>
<sub>theta_main</sub>|<sub>Angle between chord and main branch or overlapped branch </sub>|<sub>double</sub>
<sub>theta_sec</sub>|<sub>Angle between chord and secondary branch or overlapping branch. Specify same angle as main branch for T and Y connections</sub>|<sub>double</sub>
<sub>F_yc</sub>|<sub>Specified minimum yield stress of HSS chord member material </sub>|<sub>double</sub>
<sub>IsTensionChord</sub>|<sub>Indicates if chord face is in tension </sub>|<sub>bool</sub>
<sub>P_uChord</sub>|<sub>Required axial strength in chord member</sub>|<sub>double</sub>
<sub>M_uChord</sub>|<sub>Required flexural strength in chord member</sub>|<sub>double</sub>
<sub>phiP_nMain</sub>|<sub>Main branch strength at connection</sub>|<sub>double</sub>
<sub>phiP_nSec</sub>|<sub>Secondary branch strength at connection</sub>|<sub>double</sub>
<sub>ForceTypeMain</sub>|<sub>Distinguishes between tension, compression or reversible force in main branch member</sub>|<sub>string</sub>
<sub>ForceTypeSecondary</sub>|<sub>Distinguishes between tension, compression or reversible force in main branch member</sub>|<sub>string</sub>
<sub>ForceType</sub>|<sub>Distinguishes between tension, compression or reversible force in main branch member</sub>|<sub>string</sub>
<sub>IsApplicableMain</sub>|<sub>Indicates if limit state is applicable for main branch</sub>|<sub>bool</sub>
<sub>IsApplicableSecn</sub>|<sub>Indicates if limit state is applicable for secondary branch</sub>|<sub>bool</sub>
<sub>BeamLocation</sub>|<sub>Distinguishes between beams located at the floor free edge versus all other  beams</sub>|<sub>string</sub>
<sub>JoistToGirderConnectionType</sub>|<sub>Differentiates between beams having connection to girder flange versus connection to girder web</sub>|<sub>string</sub>
<sub>FloorSeviceOccupancyId</sub>|<sub>Indicates type of floor occupancy used for vibration checks</sub>|<sub>string</sub>
<sub>DampingComponents</sub>|<sub>List of components contributing to damping</sub>|<sub>List<string></sub>
<sub>FloorDampingComponent</sub>|<sub>Component contributing to damping</sub>|<sub>string</sub>
<sub>AdjacentSpanWeightIncreaseType</sub>|<sub>Identifies whether the effective joist weight can be incretased due to continuous over the column and adjacent span is greater than 0.7 times the span considered, or for joists whether bottom chord is extended.</sub>|<sub>string</sub>
<sub>HssSection</sub>|<sub>Section object (Tube or Pipe)</sub>|<sub>CustomProfile</sub>
<sub>PlateSection</sub>|<sub>Section object (Rectangle)</sub>|<sub>CustomProfile</sub>
<sub>IsTensionHss</sub>|<sub>Indicates if HSS member is in tension </sub>|<sub>bool</sub>
<sub>HssTransversePlateType</sub>|<sub>Type of transverse plate to HSS connection (T-connection or X-connection)</sub>|<sub>string</sub>
<sub>IsThroughPlate</sub>|<sub>Indicates if longitudinal HSS plate is a through plate welded on both faces of member</sub>|<sub>bool</sub>
