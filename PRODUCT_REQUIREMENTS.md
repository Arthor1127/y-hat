# MicroTomo CMOS Microtomography System - Product Requirements Specification

## Executive Summary
This document outlines all technical specifications, components, dimensions, software, and operational requirements needed to build a high-resolution X-ray microtomography system based on the "Absorption and Phase-Contrast Microtomography Using Direct X-ray Detection With COTS CMOS Sensors" paper.

---

## 1. IMAGING SPECIFICATIONS

### 1.1 Resolution Performance
- **Voxel Size Range**: 3.9 µm to 5.2 µm (depending on geometric magnification)
- **Pixel Size**: 5.2 × 5.2 µm²
- **Active Sensor Area**: 6.66 × 5.32 mm²
- **Achievable Detail Resolution**: Better than 10 µm for absorption contrast (demonstrated with 18 µm diameter gold wires)
- **Field of View**: Several millimeters (suitable for laboratory-scale microtomography)

### 1.2 Imaging Modes
- **Absorption Contrast**: High-attenuation samples (metals, integrated circuits)
- **Phase-Contrast**: Low-attenuation, low-Z materials (biological samples, soft tissues)
- **Propagation-Based Phase Contrast**: Direct implementation without complex optics

### 1.3 Performance Characteristics
- **Contrast Improvement**: Phase-contrast provides enhanced edge visualization
- **Soft Tissue Detection**: Capable of detecting structures impossible with conventional radiography
- **Noise Reduction**: Dynamic flat-field correction to mitigate sensor degradation
- **Dose Efficiency**: Phase-contrast reduces irradiation dose and acquisition time for low-density samples

---

## 2. X-RAY SOURCE SPECIFICATIONS

### 2.1 Primary Components
- **Model**: Microbox Integrated X-ray Source (Micro X-ray Inc.)
- **Anode Material**: Tungsten
- **Focal Spot Size**: 5 µm (at power levels below 7.5 W)
- **Voltage Range**: 10 kV to 90 kV continuous operation
- **Maximum Power**: 15 W
- **Window Material**: Beryllium (0.254 mm thick)
- **Geometry**: Cone-beam configuration

### 2.2 Operational Specifications
- **Operating Voltage for Absorption**: 35 kV @ 250 µA (with 20 µm Al filter)
- **Operating Voltage for Phase Contrast**: 25 kV @ 100 µA
- **Cooling Requirement**: Continuous operation compatible with thermal management system

### 2.3 Beam Filtering
- **Optional Aluminum Filter**: 20 µm thick (to mitigate beam hardening effects)
- **Purpose**: Reduce low-energy photons and improve image quality

---

## 3. IMAGE SENSOR (DETECTOR) SPECIFICATIONS

### 3.1 Camera Module
- **Model**: Micron MT9M001 CMOS Image Sensor
- **Sensor Type**: COTS (Commercial Off-The-Shelf) CMOS
- **Array Size**: 1280 × 1024 pixels
- **Pixel Pitch**: 5.2 × 5.2 µm²
- **Total Active Area**: 6.66 × 5.32 mm²
- **Color Filter Array**: Not required for X-ray detection
- **Glass Cover**: Must be removed to eliminate attenuation, scattering, and fluorescence effects

### 3.2 Sensor Readout Platform
- **Base Board**: UC-425 (Arducam)
- **Adapter Board**: UC-547 (Arducam)
- **Function**: Enables sensor configuration and data readout
- **Interface**: Direct connection to acquisition system

### 3.3 Sensor Properties
- **Automatic Corrections**: Disabled (standard photography features turned off)
- **Analog Gain**: Set to maximum value
- **Exposure Time**: 1.00 second (maximum sensor capability)
- **Frame Averaging**: Multiple frames captured and averaged for shot noise reduction
- **Photon Detection**: Follows Poisson statistics

### 3.4 Radiation Hardness Considerations
- **Total Ionizing Dose (TID) Effects**: Sensor experiences dark current increase during prolonged irradiation
- **Dark Current Drift**: Linear increase with total irradiation time (requires compensation)
- **Flat-Field Response**: Linear drift with irradiation time
- **Degradation Mitigation**: Dynamic flat-field correction algorithm required

---

## 4. MECHANICAL COMPONENTS & POSITIONING

### 4.1 Rotation Stage
- **Model**: Standa 8MR184(E)-11-22
- **Angular Resolution**: 0.015°
- **Purpose**: Enables tomographic acquisition at multiple angular positions
- **Angular Step**: 0.6° (between acquisitions)
- **Precision Note**: Higher precision/stability desirable to minimize double-wall artifacts

### 4.2 Sample Mounting
- **Holder Type**: Aluminum SEM pin stub holder
- **Sample Attachment**: Carefully adhered to needle tip
- **Material**: Needle affixed to aluminum holder
- **Purpose**: Precise positioning with minimal mechanical support artifacts

### 4.3 Motion Control System
- **Translation System**: Motorized two-axis system on rails
- **Purpose**: Enable easy adjustment of object-to-sensor distance
- **Support Structure**: Aluminum optical table (secured to table)
- **Vibration Isolation**: Low-density foam mat under optical table
- **Object-to-Sensor Distance**: 25 mm (absorption contrast) to 19 cm (phase contrast)

### 4.4 Sensor Positioning
- **Detector Distance from X-ray Tube**: 75 cm (fixed for consistent geometry)
- **Mounting**: Secured to aluminum optical table
- **Alignment**: Precise mechanical alignment critical to minimize misalignment artifacts

---

## 5. ENCLOSURE & RADIATION PROTECTION

### 5.1 Cabinet Specifications
- **Type**: Closed, light-tight cabinet
- **Internal Lead Lining**: Minimum 1 mm thick lead layer (full internal coverage)
- **Light Protection**: Essential to keep sensor dark during operation

### 5.2 Internal Compartmentalization
- **Dividing Wall**: Lead wall with collimator window
- **Sections**: Two distinct sections
  - **Section 1**: X-ray tube location
  - **Section 2**: Image acquisition system and sensor electronics
- **Purpose**: Minimize secondary photons in detector section
- **Result**: Significantly improved signal-to-noise ratio

### 5.3 Collimator
- **Material**: Lead
- **Function**: Acts as window in lead wall
- **Position**: Between X-ray section and detector section

### 5.4 Electronics Shielding
- **Readout Electronics Shield**: Lead layer protection
- **Purpose**: Reduce Total Ionizing Dose (TID) effects on Arducam board
- **Shield Location**: Around readout platform (75 cm from tube)

---

## 6. THERMAL MANAGEMENT

### 6.1 Cooling System
- **Peltier Cell Model**: TEC1-12706
- **Type**: Thermoelectric cooler
- **Function**: Inject cold air into enclosure
- **Air Flow Path**:
  1. Cold air enters sensor section
  2. Passes through collimator
  3. Reaches X-ray tube section
  4. Exits through opening in X-ray tube section
- **Purpose**: Limit sensor temperature during extended acquisitions
- **Benefit**: Mitigate thermal effects on sensor performance

### 6.2 Temperature Control
- **Sensor Operation**: Constant temperature maintenance required
- **Thermal Stability**: Important for consistent dark current behavior

---

## 7. CONTROL & ACQUISITION SYSTEM

### 7.1 Main Control
- **Control Interface**: External personal computer
- **Functions Controlled**:
  - X-ray tube operation (voltage/current settings)
  - Rotation stage positioning and movement
  - Image acquisition and frame averaging
  - Real-time noise regulation

### 7.2 Image Acquisition Parameters
- **Exposure Time**: 1.00 second per frame
- **Frame Averaging**: Multiple frames averaged for shot noise reduction
- **SNR Improvement Factor**: Square root of number of averaged frames
- **Total Projections**: Depends on angular step (0.6° requires ~600 projections for 360°)

### 7.3 Data Acquisition Features
- **Real-time Correction**: Dynamic flat-field correction capability
- **Reference Image Acquisition**: At start and end of irradiation sequence
- **Interpolated Correction**: Compensates for TID-induced degradation during acquisition

---

## 8. IMAGE PROCESSING & RECONSTRUCTION SOFTWARE

### 8.1 Preprocessing Pipeline
- **Dynamic Flat-Field Correction**: Mitigates radiation-induced degradation
- **Correction Parameters**:
  - **KD Parameter**: Empirical slope of dark frame variation (DF) vs. frame index
  - **KF Parameter**: Empirical slope of flat-frame variation (FF) vs. frame index
- **Interpolation**: Linear interpolation between start and end reference images
- **Output**: Corrected projections ready for 3D reconstruction

### 8.2 3D Reconstruction Toolkit
- **Software**: Reconstruction Toolkit (RTK) (open-source)
- **Foundation**: Built on Insight Toolkit (ITK)
- **Reference**: DOI: 10.1088/1742-6596/489/1/012079

### 8.3 Reconstruction Algorithms
- **Primary Algorithm**: FDK (Feldkamp-Davis-Kress)
- **Advantages**: Excellent approximation of filtered backprojection for cone-beam geometries
- **Selection Criteria**: Favorable balance between result quality and computational efficiency
- **Alternative Methods**: RTK includes multiple reconstruction methods and options

### 8.4 Alignment Correction
- **Misalignment Detection**: Sinogram analysis
- **Correction Method**: Rotate projection set for proper alignment
- **Caveat**: Rotation operations induce quality loss through interpolation
- **Recommendation**: Precise initial mechanical alignment is desirable

### 8.5 3D Visualization & Analysis
- **Visualization Tools**:
  - Napari module (Python-based, multi-dimensional image viewer)
  - Tomopari plugin (accelerated tomographic reconstruction)
  - Dragonfly software (3D volume visualization and segmentation)
- **Output Format**: Cross-sections at various depths
- **Segmentation**: Software supports segmentation for quantitative analysis

---

## 9. OPERATIONAL PARAMETERS & PROCEDURES

### 9.1 Data Acquisition Protocol
- **Angular Resolution**: 0.6° per projection
- **Total Projections for 360° Coverage**: ~600 projections
- **Exposure Per Frame**: 1.00 second
- **Total Acquisition Time**: ~600 seconds (10 minutes) for 600 frames @ 1 frame/second

### 9.2 Phase-Contrast Requirements
- **Object Distance**: Minimum 19 cm for observable fringe patterns
- **Fringe Size**: Proportional to √(sample-to-detector distance)
- **Lateral Coherence**: Required (provided by microfocus source's small focal spot)
- **Sensor Resolution**: Must resolve small interference fringes

### 9.3 Absorption-Contrast Requirements
- **Object Distance**: 25 mm or less
- **Phase Effects**: Fringes fall within single pixel (not observed)
- **Suitable Materials**: High-attenuation samples (metals, semiconductors)
- **Beam Filtering**: Optional 20 µm Al filter to reduce beam hardening

### 9.4 Sample Size Constraints
- **Typical Sample Diameter**: Few millimeters
- **Maximum Sample Size**: Limited by field of view (6.66 × 5.32 mm sensor area)
- **Mounting**: On needle tip of SEM pin stub

---

## 10. SYSTEM PERFORMANCE SPECIFICATIONS

### 10.1 Signal-to-Noise Ratio (SNR) Optimization
- **Averaging Strategy**: Multiple 1-second exposures averaged
- **SNR Improvement**: Proportional to √N (N = number of frames)
- **Optimal Frame Count**: Trade-off between shot noise reduction and TID-induced noise accumulation
- **Dynamic Optimization**: Real-time noise regulation adjusts frame count based on TID effects

### 10.2 Image Quality Metrics
- **Spatial Resolution**: 3.9 - 5.2 µm voxels
- **Contrast Detectability**: 18 µm diameter gold wires clearly visible
- **Soft-Tissue Contrast**: Phase-contrast enables visualization of low-attenuation boundaries
- **Artifact Control**: Dynamic flat-field correction minimizes ghosting
- **Mechanical Stability Artifacts**: Double-wall artifacts minimal with stable rotation stage

### 10.3 System Limitations
- **Maximum Exposure Time**: 1.00 second per frame (sensor hardware limit)
- **TID Sensitivity**: CMOS sensor experiences progressive degradation
- **Field of View**: Limited to 6.66 × 5.32 mm active sensor area
- **Stage Precision**: Mechanical misalignment introduces artifacts
- **Cooling Capacity**: Must maintain stable operating temperature during long acquisitions

---

## 11. COST & ACCESSIBILITY

### 11.1 Component Cost
- **COTS CMOS Sensor**: Consumer-grade, low cost
- **Microfocus X-ray Source**: More accessible than synchrotron or nanofocus sources
- **Overall System Cost**: Significantly lower than synchrotron or nano-CT systems
- **Order of Magnitude**: Several orders of magnitude cheaper than commercial nano-CT systems

### 11.2 Accessibility
- **Microfocus Source Availability**: Commercial products available
- **CMOS Sensor Sourcing**: Standard electronics suppliers
- **Open-Source Software**: RTK, Napari, Tomopari freely available
- **No Special Facilities**: Laboratory environment sufficient (no synchrotron required)

---

## 12. COMPARISON TO ALTERNATIVE TECHNOLOGIES

### 12.1 Synchrotron-Based Systems
- **Synchrotron Resolution**: 0.9 - 0.65 µm voxels (achievable)
- **Advanced Phase-Contrast**: 15 nm voxels possible with Fresnel zone plates
- **Advantages over COTS**: Higher resolution
- **Disadvantages**: Requires synchrotron access, large facilities, high cost
- **COTS Advantage**: Provides practical trade-off (few µm resolution) without facility requirements

### 12.2 Nano-CT Systems
- **Nano-CT Resolution**: Tens of nanometers achievable
- **Specialized X-ray Sources**: Extremely complex and expensive emitters
- **Complex Optics**: Scintillators and light-focusing systems required
- **Cost**: Orders of magnitude higher than COTS system
- **COTS Advantage**: Simple, straightforward setup without complex optical projection

### 12.3 Grating-Based Interferometry Systems
- **Detector Types**: Medipix or flat-panel detectors
- **Pixel Pitch**: 55 µm (larger than COTS)
- **Scan Speed**: Very slow acquisitions
- **COTS Advantage**: No specialized modulators or gratings, faster acquisitions

---

## 13. ENVIRONMENTAL & SAFETY REQUIREMENTS

### 13.1 Radiation Safety
- **Lead Shielding**: 1 mm minimum inside enclosure
- **Collimator Design**: Minimizes scattered radiation
- **TID Monitoring**: Required for electronics protection
- **Regulatory Compliance**: Must meet local radiation protection standards

### 13.2 Electrical Safety
- **High Voltage Supply**: X-ray tube operates at 10-90 kV
- **Safety Interlocks**: Cabinet should have interlock to prevent exposure during opening
- **Grounding**: Proper electrical grounding required

### 13.3 Thermal Safety
- **Cooling System**: Maintains safe operating temperature
- **Heat Dissipation**: Air circulation through multi-section enclosure
- **Peltier Cell Management**: Temperature control to prevent thermal runaway

---

## 14. CALIBRATION & QUALITY ASSURANCE

### 14.1 Mechanical Calibration
- **Rotation Axis Alignment**: Critical for minimal artifacts
- **Distance Verification**: Source-to-sensor distance = 75 cm (nominal)
- **Angular Resolution Check**: Verify 0.015° precision of rotation stage
- **Optical Table Stability**: Monitor for vibration and drift

### 14.2 Sensor Calibration
- **Dark Frame Reference**: Acquire at start and end of acquisition sequence
- **Flat-Field Reference**: Acquire at start and end of acquisition sequence
- **Gain Verification**: Maximum analog gain setting confirmed
- **Pixel Response**: Verify uniform response across active area

### 14.3 X-ray Source Calibration
- **Focal Spot Size**: Verify 5 µm focal spot at operating power
- **Tube Voltage Verification**: Confirm voltage output matches setting
- **Current Output**: Verify current output at selected level
- **Beam Quality**: Monitor beam homogeneity

### 14.4 System Performance Testing
- **Resolution Test**: Acquire test object with known features
- **Noise Characterization**: Measure noise floor at various averaging levels
- **Phase Contrast Verification**: Confirm fringe visibility at various distances
- **Reconstruction Validation**: Compare reconstructed geometry with known dimensions

---

## 15. MAINTENANCE & LONGEVITY

### 15.1 CMOS Sensor Maintenance
- **TID Effects Monitoring**: Track dark current increase over time
- **Flat-Field Drift**: Monitor correction parameter stability
- **Expected Lifespan**: Dependent on total accumulated dose
- **Replacement Policy**: Establish threshold for sensor replacement

### 15.2 X-ray Tube Maintenance
- **Filament Life**: Monitor power usage and duty cycle
- **Anode Condition**: Check for pitting or damage
- **Replacement Schedule**: Follow manufacturer recommendations
- **Cooling System**: Regular inspection of beryllium window

### 15.3 Mechanical Systems
- **Rotation Stage**: Regular lubrication and alignment verification
- **Translation Rails**: Keep clean and aligned
- **Optical Table**: Monitor stability and level
- **Thermal System**: Clean cooling air pathways regularly

### 15.4 Software Updates
- **RTK Updates**: Monitor for bug fixes and improvements
- **Visualization Tools**: Keep Napari, Tomopari, Dragonfly current
- **Correction Algorithms**: Validate dynamic flat-field correction stability

---

## 16. DESIGN CONSIDERATIONS FOR OPTIMIZATION

### 16.1 Resolution Optimization
- **Geometric Magnification**: Adjust object distance to achieve desired voxel size
- **Pixel Size Match**: 5.2 µm pixels well-matched to microfocus source
- **Focal Spot Size**: 5 µm focal spot prevents over-sampling
- **Trade-off**: Larger object distance enables phase contrast but reduces field of view

### 16.2 Contrast Enhancement
- **Filter Selection**: 20 µm Al filter effective for beam hardening reduction
- **Voltage Optimization**: Balance between penetration and contrast
- **Distance Adjustment**: Increase distance for phase-contrast enhancement
- **Averaging**: Increased frame averaging improves SNR for contrast visibility

### 16.3 Noise Mitigation
- **Dynamic Correction**: Essential for acquisitions exceeding optimal frame count
- **Reference Frames**: Acquire at start and end of sequence
- **Linear Interpolation**: Sufficient for most applications
- **Temperature Control**: Critical for stable dark current

### 16.4 Artifact Reduction
- **Mechanical Alignment**: Paramount importance
- **Rotation Stage Precision**: Use highest precision available
- **Vibration Isolation**: Foam mat placement reduces environmental vibration
- **Sinogram Analysis**: Detect and correct misalignment before reconstruction

---

## 17. FUTURE EXPANSION POSSIBILITIES

### 17.1 Performance Enhancements
- **Higher Resolution Sensors**: Next-generation CMOS sensors with smaller pixel pitch
- **Faster Sensors**: Reduce exposure time through increased sensitivity
- **Multiple Energy Imaging**: Dual-voltage acquisitions for material composition analysis
- **Real-Time Reconstruction**: GPU-accelerated reconstruction for live preview

### 17.2 Capability Extensions
- **Spectral Analysis**: Energy-selective detection for material discrimination
- **Extended Field of View**: Stitching algorithms to combine multiple acquisitions
- **High-Speed Tomography**: Faster frame rates for dynamic imaging
- **Operando Imaging**: In-situ heating or mechanical loading during acquisition

### 17.3 Cost Reduction
- **Conventional X-ray Source**: Use standard X-ray tube (lower cost) if only absorption contrast needed
- **Simplified Enclosure**: Modular design for easier updates
- **Open-Source Tools**: Continue reliance on open-source software stack

---

## 18. BILL OF MATERIALS (BOM) SUMMARY

| Component | Model/Specification | Quantity | Purpose |
|-----------|-------------------|----------|---------|
| X-ray Source | Microbox (Micro X-ray Inc.) | 1 | X-ray generation (5 µm focal spot, 10-90 kV) |
| CMOS Sensor | Micron MT9M001 | 1 | X-ray detector (1280×1024, 5.2 µm pixels) |
| Readout Board | Arducam UC-425 + UC-547 | 1 | Sensor readout and control |
| Rotation Stage | Standa 8MR184(E)-11-22 | 1 | Tomographic rotation (0.015° resolution) |
| Translation Rails | Standard aluminum rail system | 1 set | Object distance adjustment (motorized 2-axis) |
| Sample Holder | Aluminum SEM pin stub + needle | 1 | Sample mounting |
| Optical Table | Aluminum optical table | 1 | Mechanical stability and alignment |
| Enclosure | Custom lead-lined cabinet | 1 | Radiation protection (1 mm lead minimum) |
| Collimator | Lead wall with window | 1 | Scatter reduction |
| Peltier Cooler | TEC1-12706 | 1 | Thermal management |
| Foam Mat | Low-density foam | 1 | Vibration isolation |
| Lead Shielding | Lead sheet/layer | As needed | Electronics and wall shielding |
| Computer | Standard PC | 1 | Control and reconstruction |
| Reconstruction Software | RTK (free, open-source) | 1 | 3D reconstruction |
| Visualization Software | Napari/Tomopari/Dragonfly | 1 | 3D visualization and analysis |

---

## 19. SYSTEM INTEGRATION CHECKLIST

- [ ] X-ray source installed in shielded enclosure section 1
- [ ] CMOS sensor mounted 75 cm from X-ray tube
- [ ] Glass cover removed from sensor package
- [ ] Arducam readout boards properly connected
- [ ] Rotation stage mounted on optical table
- [ ] Translation rails motorized and tested
- [ ] Sample holder affixed to rotation stage
- [ ] Lead lining (1 mm minimum) installed in enclosure
- [ ] Collimator positioned between sections
- [ ] Peltier cooler installed and thermal pathways verified
- [ ] Readout electronics shielded with lead
- [ ] Optical table vibration-isolated with foam mat
- [ ] Control PC connected to all motorized systems
- [ ] RTK software installed and tested
- [ ] Visualization tools (Napari/Dragonfly) configured
- [ ] Dark and flat-field reference images acquired
- [ ] Mechanical alignment verified with test object
- [ ] Radiation safety compliance verified
- [ ] Initial test reconstructions completed

---

## 20. VALIDATION & ACCEPTANCE CRITERIA

### 20.1 Resolution Validation
- [ ] Achieved voxel size: 3.9 - 5.2 µm (confirmed via test reconstruction)
- [ ] Feature detection: 18 µm details clearly resolvable
- [ ] Spatial accuracy: Reconstructed geometry matches physical dimensions

### 20.2 Imaging Mode Validation
- [ ] Absorption contrast: IC internal structures clearly visible
- [ ] Phase contrast: Soft tissue boundaries detected and enhanced
- [ ] Phase fringe visibility: Confirmed at 19 cm object distance

### 20.3 System Reliability
- [ ] Stable thermal operation: Temperature maintained within range
- [ ] Image quality consistency: Multiple acquisitions show uniform quality
- [ ] Noise stability: SNR improves predictably with averaging
- [ ] Long acquisition stability: 600+ frame sequences complete without degradation

### 20.4 Software Performance
- [ ] Reconstruction algorithms: Successful 3D reconstruction from projection data
- [ ] Alignment correction: Sinogram analysis detects and corrects misalignment
- [ ] Visualization: 3D volume renders from multiple orientations
- [ ] Processing speed: Acceptable performance for research use

---

## Document Version
- **Version**: 1.0
- **Date**: 2026-06-06
- **Based on**: "Absorption and Phase-Contrast Microtomography Using Direct X-ray Detection With COTS CMOS Sensors" paper
- **Authors of Original Work**: Damián L. Corzi, José Lipovetzky, Fabricio Alcalde Bessia, Germán Mato, Andrés Cicuttin, María L. Crespo, Martín Pérez, Mariano Gómez Berisso

