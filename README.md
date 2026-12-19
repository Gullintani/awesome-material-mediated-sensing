# Awesome Material-Mediated Sensing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of **Human-Computer Interaction (HCI)** research on **material-mediated sensing**: interactive systems in which materials themselves (foams, textiles, silicone, paper, fluids, soil, living organisms, architected structures) act as the sensing medium through which bodily action and everyday context become legible to computation.

> The organization of this repository follows our paper **[Ambient Material-Embodied Sensing: A Theoretical Framework for Interaction Design](https://doi.org/10.1145/3800645.3813002)** (DIS 2026, [PDF](https://welkin.dev/assets/pdf/DIS2026.pdf)). Papers are grouped by their primary **material transduction** family. If you find this repository useful, please [cite our paper](#citation). Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

## What Is Material-Mediated Sensing?

**Material-mediated sensing is an HCI and interaction design concept, not a materials-science category.** It does not ask how to synthesize a better sensing material or how to improve a transducer's sensitivity. It asks how **material behavior takes part in interaction**: how the properties of a substrate shape what can be sensed, how people act with and through that substrate, and how systems interpret the resulting signals in everyday contexts.

| | Materials science / sensor engineering | Material-mediated sensing (HCI) |
| --- | --- | --- |
| **Unit of analysis** | A sensing material or device | An interactive arrangement of body, material, environment, and computation |
| **Central question** | How sensitive, stable, and accurate is the transducer? | How does material behavior make interaction sensible, and how does it shape what people do? |
| **Material variability** (drift, hysteresis, wear) | Noise to minimize | A design resource and a design challenge |
| **Typical contribution** | New material, fabrication process, figures of merit | Interaction technique, interactive system, design framework, fabrication method for designers, user study |
| **Typical venues** | *Nature Electronics*, *Advanced Materials*, *ACS Nano*, IEEE Sensors | CHI, UIST, TEI, DIS, IMWUT/UbiComp, CSCW, ISS |

In **sensor-centric** systems, physical phenomena map directly onto a sensor's modality (a camera sees, an accelerometer feels motion). In **material-centric** systems, interaction and environmental change first produce *macroscopic changes in a material substrate* (it deforms, scatters light, charges, resonates, or changes chemically). A comparatively simple sensor then reads out the material's state. The material performs part of the sensing work and reshapes the *sensing field*.

The **AMES** (Ambient Material-Embodied Sensing) framework describes this with three mechanisms:

```mermaid
flowchart LR
    B["Body and practice<br/>(press, stretch, blow, walk)"] -- Embodied Coupling --> M["Material substrate<br/>(deforms, scatters, charges)"]
    E["Environment<br/>(light, humidity, airflow)"] -. context .-> M
    M -- Material Transduction --> S["Signal readout<br/>(electrodes, photodiodes, mics)"]
    S -- Ambient Inference --> I["Interpreted interaction<br/>(context-aware, adaptive)"]
    M -- affordances and constraints guide action --> B
```

| Mechanism | Question it asks |
| --- | --- |
| **Material Transduction** | How does the substrate convert mechanical, optical, electrical, thermal, or chemical energy into a legible state change? |
| **Embodied Coupling** | How do people's actions shape the material, and how do the material's affordances choreograph those actions? |
| **Ambient Inference** | How does computation resolve noisy, drifting, context-dependent material signals into meaning? |

## Scope and Boundaries

**Core entries** are HCI works in which sensing is *intrinsic* to a material substrate and its continuous properties (conductivity, compliance, porosity, transmittance, resonance, electrochemistry), and in which that material is designed or appropriated as part of an interactive system.

**Out of scope:**
- materials-science papers whose contribution is a material or device without an interaction perspective;
- materials used only as a cosmetic cover or ergonomic enclosure around a conventional, encapsulated sensor;
- camera tracking of a deformable surface that serves only as a visual target;
- RF, mmWave, or Wi-Fi sensing that treats the body and environment as scatterers in an instrumented field.

**Boundary entries** are kept because they help draw the line. They are marked `boundary`, with a one-line note on what places them at the edge. The [AMES paper](https://doi.org/10.1145/3800645.3813002) (§6.4) gives four criteria for reasoning about these edges:

1. **Temporal bandwidth:** does the material respond fast enough for interaction? Thermal and chemical processes are often slow and hysteretic.
2. **Controllability:** can designers shape the material's response through morphology, constraints, or placement?
3. **Separability from ambient confounds:** can the relevant signal be separated from uncontrolled environmental variation?
4. **Legibility to users:** can people feel, see, or anticipate the material change that the system senses?

A few foundational works from outside HCI venues (for example, *Nature* or CVPR) are included where HCI research builds directly on them. Their venue is marked `non-HCI venue`.

## Table of Contents

- [What Is Material-Mediated Sensing?](#what-is-material-mediated-sensing)
- [Scope and Boundaries](#scope-and-boundaries)
- [AMES Exemplars at a Glance](#ames-exemplars-at-a-glance)
- [Theory and Frameworks](#theory-and-frameworks)
    - [Material-Mediated Sensing](#material-mediated-sensing)
    - [Sensing in Interaction Design](#sensing-in-interaction-design)
    - [Materiality and Interactive Materials](#materiality-and-interactive-materials)
    - [Embodied and Tangible Interaction](#embodied-and-tangible-interaction)
    - [Ubiquitous and Context-Aware Computing](#ubiquitous-and-context-aware-computing)
- [Surveys and Perspectives](#surveys-and-perspectives)
- [Mechanical and Kinetic Transduction](#mechanical-and-kinetic-transduction)
    - [Structural Logic and Geometry](#structural-logic-and-geometry)
    - [Pneumatic and Fluidic Structures](#pneumatic-and-fluidic-structures)
    - [Acoustic and Vibro-Acoustic Media](#acoustic-and-vibro-acoustic-media)
    - [The Body as a Sensing Medium](#the-body-as-a-sensing-medium)
- [Optical and Light-Mediated Transduction](#optical-and-light-mediated-transduction)
    - [Scattering and Porosity](#scattering-and-porosity)
    - [Fluids and Aerosols](#fluids-and-aerosols)
    - [Photoelasticity, Speckle, and Elastomer Optics](#photoelasticity-speckle-and-elastomer-optics)
    - [Embedded Optics and Light Guides](#embedded-optics-and-light-guides)
    - [Photovoltaic Transduction](#photovoltaic-transduction)
- [Electrical and Electromagnetic Transduction](#electrical-and-electromagnetic-transduction)
    - [Resistive and Piezoresistive Materials](#resistive-and-piezoresistive-materials)
    - [Capacitive, Inductive, and Impedance Sensing](#capacitive-inductive-and-impedance-sensing)
    - [Architected and Metamaterial Structures](#architected-and-metamaterial-structures)
    - [Textiles and Fibers](#textiles-and-fibers)
    - [Triboelectric, Piezoelectric, and Self-Powered Materials](#triboelectric-piezoelectric-and-self-powered-materials)
    - [Magnetic Materials](#magnetic-materials)
    - [Room-Scale Surfaces](#room-scale-surfaces)
- [Living, Ecological, and Edible Materials](#living-ecological-and-edible-materials)
- [Fabrication and Prototyping](#fabrication-and-prototyping)
- [Boundary Cases](#boundary-cases)
- [Design Challenges: Context, Lifecycle, and Privacy](#design-challenges-context-lifecycle-and-privacy)
- [Citation](#citation)

## AMES Exemplars at a Glance

The 12 analytical exemplars from the AMES paper (Table 1), organized by transduction family.

| Family | System | Input → Sensing Modality | Material | Mechanism |
| --- | --- | --- | --- | --- |
| Mechanical | [Slyper et al.](https://dl.acm.org/doi/10.1145/1935701.1935744) | Bend → Contact | Silicone | **Structural occlusion:** V-grooves modulate circuit connectivity |
| Mechanical | [Acoustruments](https://dl.acm.org/doi/10.1145/2702123.2702414) | Slide → Frequency | 3D-printed plastic | **Acoustic waveguide:** cavity geometry modulates resonant frequencies |
| Mechanical | [SoundOff](https://dl.acm.org/doi/10.1145/3770666) | Movement → Resonance | Metal reeds | **Vibro-acoustic ID:** mechanical agitation triggers ultrasonic resonance |
| Optical | [FuwaFuwa](https://dl.acm.org/doi/10.1145/2047196.2047263) | Squeeze → Reflectivity | Fiberfill (cotton) | **Internal scattering:** fiber density shift modulates the light path |
| Optical | [Sugiura et al.](https://dl.acm.org/doi/10.1145/2380116.2380182) | Stretch → Transmittance | Elastic fabric | **Porosity shift:** fabric gaps modulate light transmission |
| Optical | [Seeing the Wind](https://dl.acm.org/doi/10.1145/3626480) | Airflow → Transmittance | Aqueous mist | **Mie scattering:** fluid density changes modulate laser reflection |
| Optical | [OptoSense](https://dl.acm.org/doi/10.1145/3411826) | Hover → Photovoltaic | OPV thin film | **Photoelectric effect:** ambient light harvesting as the signal source |
| Electrical | [iSkin](https://dl.acm.org/doi/10.1145/2702123.2702391) | Touch → Capacitance | Carbon-PDMS | **Layered capacitance:** distance and area shift in multilayer electrodes |
| Electrical | [foamin](https://dl.acm.org/doi/10.1145/3411763.3451547) | Press → Resistance | Conductive foam | **Piezoresistivity:** porous structure modulates conductive paths |
| Electrical | [MetaSense](https://dl.acm.org/doi/10.1145/3472749.3474806) | Shear → Capacitance | Conductive TPU | **Geometric capacitance:** grid deformation modulates capacitance |
| Electrical | [Liu et al.](https://dl.acm.org/doi/10.1145/3706598.3714194) | Various → Pulse | PTFE / Cu foil | **Triboelectrification:** contact-separation generates transient pulses |
| Electrical | [SoilSense](https://dl.acm.org/doi/10.1145/3746059.3747675) | Press → Voltage | Soil | **Bioelectrochemical modulation:** pressure shifts ion transport in soil microbial fuel cells |

## Theory and Frameworks

### Material-Mediated Sensing

1. **"Ambient Material-Embodied Sensing: A Theoretical Framework for Interaction Design"**. *Min et al.* DIS 2026. [[Paper](https://dl.acm.org/doi/10.1145/3800645.3813002)] [[PDF](https://welkin.dev/assets/pdf/DIS2026.pdf)]

### Sensing in Interaction Design

1. **"Making Sense of Sensing Systems: Five Questions for Designers and Researchers"**. *Bellotti et al.* CHI 2002. [[Paper](https://dl.acm.org/doi/10.1145/503376.503450)]
2. **"Expected, Sensed, and Desired: A Framework for Designing Sensing-Based Interaction"**. *Benford et al.* TOCHI 2005. [[Paper](https://dl.acm.org/doi/10.1145/1057237.1057239)]
3. **"Synthetic Sensors: Towards General-Purpose Sensing"**. *Laput et al.* CHI 2017. [[Paper](https://dl.acm.org/doi/10.1145/3025453.3025773)]

### Materiality and Interactive Materials

1. **"Computational Composites"**. *Vallgårda et al.* CHI 2007. [[Paper](https://dl.acm.org/doi/10.1145/1240624.1240706)]
2. **"Texturing the 'Material Turn' in Interaction Design"**. *Robles et al.* TEI 2010. [[Paper](https://dl.acm.org/doi/10.1145/1709886.1709911)]
3. **"Becoming Materials: Material Forms and Forms of Practice"**. *Bergström et al.* Digital Creativity 2010. [[Paper](https://doi.org/10.1080/14626268.2010.502235)]
4. **"Form and Materiality in Interaction Design: A New Approach to HCI"**. *Jung et al.* CHI EA 2011. [[Paper](https://dl.acm.org/doi/10.1145/1979742.1979619)]
5. **"The Material Move: How Materials Matter in Interaction Design Research"**. *Fernaeus et al.* DIS 2012. [[Paper](https://dl.acm.org/doi/10.1145/2317956.2318029)]
6. **"Understanding Agency in Interaction Design Materials"**. *Tholander et al.* CHI 2012. [[Paper](https://dl.acm.org/doi/10.1145/2207676.2208417)]
7. **"Methodology for Materiality: Interaction Design Research through a Material Lens"**. *Wiberg.* Personal and Ubiquitous Computing 2014. [[Paper](https://doi.org/10.1007/s00779-013-0686-7)]
8. **"Foundations of Materials Experience: An Approach for HCI"**. *Giaccardi et al.* CHI 2015. [[Paper](https://dl.acm.org/doi/10.1145/2702123.2702337)]
9. **"The Interaction Material Profile: Understanding and Inspiring How Physical Materials Shape Interaction"**. *Döring.* CHI EA 2016. [[Paper](https://dl.acm.org/doi/10.1145/2851581.2892516)]
10. **"Rethinking the Fabrication of Interactive Devices Through Biomaterials: Towards New Paradigms of Making and Materiality in HCI"**. *Nicolae.* UIST Adjunct 2025. [[Paper](https://dl.acm.org/doi/10.1145/3746058.3758465)]

### Embodied and Tangible Interaction

1. **"Tangible Bits: Towards Seamless Interfaces between People, Bits and Atoms"**. *Ishii et al.* CHI 1997. [[Paper](https://dl.acm.org/doi/10.1145/258549.258715)]
2. **"Where the Action Is: The Foundations of Embodied Interaction"**. *Dourish.* MIT Press 2001. [[Book](https://doi.org/10.7551/mitpress/7221.001.0001)]
3. **"Getting a Grip on Tangible Interaction: A Framework on Physical Space and Social Interaction"**. *Hornecker et al.* CHI 2006. [[Paper](https://dl.acm.org/doi/10.1145/1124772.1124838)]

### Ubiquitous and Context-Aware Computing

1. **"The Computer for the 21st Century"**. *Weiser.* SIGMOBILE MC2R 1999 (reprint of the 1991 article). [[Paper](https://dl.acm.org/doi/10.1145/329124.329126)]
2. **"Charting Past, Present, and Future Research in Ubiquitous Computing"**. *Abowd et al.* TOCHI 2000. [[Paper](https://dl.acm.org/doi/10.1145/344949.344988)]

## Surveys and Perspectives

1. **"Shape-Changing Interfaces: A Review of the Design Space and Open Research Questions"**. *Rasmussen et al.* CHI 2012. [[Paper](https://dl.acm.org/doi/10.1145/2207676.2207781)]
2. **"Skin—The Next User Interface"**. *Steimle.* IEEE Computer 2016. [[Paper](https://doi.org/10.1109/MC.2016.93)]
3. **"HCI meets Material Science: A Literature Review of Morphing Materials for the Design of Shape-Changing Interfaces"**. *Qamar et al.* CHI 2018. [[Paper](https://dl.acm.org/doi/10.1145/3173574.3173948)]
4. **"Grand Challenges in Shape-Changing Interface Research"**. *Alexander et al.* CHI 2018. [[Paper](https://dl.acm.org/doi/10.1145/3173574.3173873)]
5. **"Biological HCI: Towards Integrative Interfaces Between People, Computer, and Biological Materials"**. *Pataranutaporn et al.* CHI EA 2018. [[Paper](https://dl.acm.org/doi/10.1145/3170427.3188662)]
6. **"Non-Rigid HCI: A Review of Deformable Interfaces and Input"**. *Boem et al.* DIS 2019. [[Paper](https://dl.acm.org/doi/10.1145/3322276.3322347)]
7. **"Next Steps in Epidermal Computing: Opportunities and Challenges for Soft On-Skin Devices"**. *Nittala et al.* CHI 2022. [[Paper](https://dl.acm.org/doi/10.1145/3491102.3517668)]

## Mechanical and Kinetic Transduction

Material form and structure route, filter, and express mechanical energy. Geometry, stiffness, and waveguiding act as *physical pre-computation* before any electronics.

### Structural Logic and Geometry

1. **"Sensing through Structure: Designing Soft Silicone Sensors"**. *Slyper et al.* TEI 2011. [[Paper](https://dl.acm.org/doi/10.1145/1935701.1935744)]
2. **"Flexibles: Deformation-Aware 3D-Printed Tangibles for Capacitive Touchscreens"**. *Schmitz et al.* CHI 2017. [[Paper](https://dl.acm.org/doi/10.1145/3025453.3025663)]
3. **"Off-Line Sensing: Memorizing Interactions in Passive 3D-Printed Objects"**. *Schmitz et al.* CHI 2018. [[Paper](https://dl.acm.org/doi/10.1145/3173574.3173756)]
4. **"Sensing Kirigami"**. *Zheng et al.* DIS 2019. [[Paper](https://dl.acm.org/doi/10.1145/3322276.3323689)]

### Pneumatic and Fluidic Structures

1. **"PneUI: Pneumatically Actuated Soft Composite Materials for Shape Changing Interfaces"**. *Yao et al.* UIST 2013. [[Paper](https://dl.acm.org/doi/10.1145/2501988.2502037)] `boundary`
    - *Boundary:* primarily a shape-changing (output) material; sensing is a secondary capability of the composite.
2. **"Liquido: Embedding Liquids into 3D Printed Objects to Sense Tilting and Motion"**. *Schmitz et al.* CHI EA 2016. [[Paper](https://dl.acm.org/doi/10.1145/2851581.2892275)]
3. **"SqueezaPulse: Adding Interactive Input to Fabricated Objects Using Corrugated Tubes and Air Pulses"**. *He et al.* TEI 2017. [[Paper](https://dl.acm.org/doi/10.1145/3024969.3024976)]
4. **"AirLogic: Embedding Pneumatic Computation and I/O in 3D Models to Fabricate Electronics-Free Interactive Objects"**. *Savage et al.* UIST 2022. [[Paper](https://dl.acm.org/doi/10.1145/3526113.3545642)]

### Acoustic and Vibro-Acoustic Media

1. **"Scratch Input: Creating Large, Inexpensive, Unpowered and Mobile Finger Input Surfaces"**. *Harrison et al.* UIST 2008. [[Paper](https://dl.acm.org/doi/10.1145/1449715.1449747)]
2. **"Acoustic Barcodes: Passive, Durable and Inexpensive Notched Identification Tags"**. *Harrison et al.* UIST 2012. [[Paper](https://dl.acm.org/doi/10.1145/2380116.2380187)]
3. **"Toffee: Enabling Ad Hoc, Around-Device Interaction with Acoustic Time-of-Arrival Correlation"**. *Xiao et al.* MobileHCI 2014. [[Paper](https://dl.acm.org/doi/10.1145/2628363.2628383)]
4. **"Acoustruments: Passive, Acoustically-Driven, Interactive Controls for Handheld Devices"**. *Laput et al.* CHI 2015. [[Paper](https://dl.acm.org/doi/10.1145/2702123.2702414)]
5. **"Lamello: Passive Acoustic Sensing for Tangible Input Components"**. *Savage et al.* CHI 2015. [[Paper](https://dl.acm.org/doi/10.1145/2702123.2702207)]
6. **"iWood: Makeable Vibration Sensor for Interactive Plywood"**. *Wu et al.* UIST 2022. [[Paper](https://dl.acm.org/doi/10.1145/3526113.3545640)]
7. **"SoundOff: Low-cost Passive Ultrasound Tags for Non-invasive and Non-Intrusive Smart Home Sensing"**. *Fu et al.* IMWUT 2025. [[Paper](https://dl.acm.org/doi/10.1145/3770666)]

### The Body as a Sensing Medium

These systems use the human body itself (bone, skin, tissue) as the propagating or deforming medium. They are listed here because the body plays the role of the material, but the body is appropriated rather than designed.

1. **"The Sound of One Hand: A Wrist-mounted Bio-acoustic Fingertip Gesture Interface"**. *Amento et al.* CHI EA 2002. [[Paper](https://dl.acm.org/doi/10.1145/506443.506566)]
2. **"Skinput: Appropriating the Body as an Input Surface"**. *Harrison et al.* CHI 2010. [[Paper](https://dl.acm.org/doi/10.1145/1753326.1753394)]
3. **"SenSkin: Adapting Skin as a Soft Interface"**. *Ogata et al.* UIST 2013. [[Paper](https://dl.acm.org/doi/10.1145/2501988.2502039)]
4. **"SkinTrack: Using the Body as an Electrical Waveguide for Continuous Finger Tracking on the Skin"**. *Zhang et al.* CHI 2016. [[Paper](https://dl.acm.org/doi/10.1145/2858036.2858082)]
5. **"ViBand: High-Fidelity Bio-Acoustic Sensing Using Commodity Smartwatch Accelerometers"**. *Laput et al.* UIST 2016. [[Paper](https://dl.acm.org/doi/10.1145/2984511.2984582)]

## Optical and Light-Mediated Transduction

Light is the carrier; materials modulate, scatter, transmit, or convert it. The emphasis is on *material-mediated optics* rather than camera-centric vision.

### Scattering and Porosity

1. **"Detecting Shape Deformation of Soft Objects Using Directional Photoreflectivity Measurement"** (FuwaFuwa). *Sugiura et al.* UIST 2011. [[Paper](https://dl.acm.org/doi/10.1145/2047196.2047263)]
2. **"A Thin Stretchable Interface for Tangential Force Measurement"**. *Sugiura et al.* UIST 2012. [[Paper](https://dl.acm.org/doi/10.1145/2380116.2380182)]

### Fluids and Aerosols

1. **"Seeing the Wind: An Interactive Mist Interface for Airflow Input"**. *Min et al.* ISS 2023 (PACM HCI). [[Paper](https://dl.acm.org/doi/10.1145/3626480)]

### Photoelasticity, Speckle, and Elastomer Optics

1. **"Retrographic Sensing for the Measurement of Surface Texture and Shape"** (GelSight). *Johnson et al.* CVPR 2009. [[Paper](https://doi.org/10.1109/CVPR.2009.5206534)] `boundary` `non-HCI venue`
    - *Boundary:* the elastomer is the transducer, but readout is camera-centric; foundational for vision-based tactile sensing in HCI and robotics.
2. **"PhotoelasticTouch: Transparent Rubbery Tangible Interface Using an LCD and Photoelasticity"**. *Sato et al.* UIST 2009. [[Paper](https://dl.acm.org/doi/10.1145/1622176.1622185)]
3. **"ForceSight: Non-Contact Force Sensing with Laser Speckle Imaging"**. *Pei et al.* UIST 2022. [[Paper](https://dl.acm.org/doi/10.1145/3526113.3545622)]

### Embedded Optics and Light Guides

1. **"Printed Optics: 3D Printing of Embedded Optical Elements for Interactive Devices"**. *Willis et al.* UIST 2012. [[Paper](https://dl.acm.org/doi/10.1145/2380116.2380190)]
2. **"InfraStructs: Fabricating Information Inside Physical Objects for Imaging in the Terahertz Region"**. *Willis et al.* SIGGRAPH 2013 (TOG). [[Paper](https://dl.acm.org/doi/10.1145/2461912.2461936)] `boundary`
    - *Boundary:* internal material structure encodes information, but it is read by an external imaging instrument rather than through interaction.
3. **"Sauron: Embedded Single-Camera Sensing of Printed Physical User Interfaces"**. *Savage et al.* UIST 2013. [[Paper](https://dl.acm.org/doi/10.1145/2501988.2501992)] `boundary`
    - *Boundary:* the printed mechanisms structure what is seen, but sensing is performed by an embedded camera.

### Photovoltaic Transduction

1. **"OptoSense: Towards Ubiquitous Self-Powered Ambient Light Sensing Surfaces"**. *Zhang et al.* IMWUT 2020. [[Paper](https://dl.acm.org/doi/10.1145/3411826)]
2. **"UbiquiTouch: Self Sustaining Ubiquitous Touch Interfaces"**. *Waghmare et al.* IMWUT 2020. [[Paper](https://dl.acm.org/doi/10.1145/3380989)]

## Electrical and Electromagnetic Transduction

Material composition, geometry, and electrode layout turn touch, deformation, proximity, and environmental change into impedance, capacitance, charge, or electrochemical potential.

### Resistive and Piezoresistive Materials

1. **"DefSense: Computational Design of Customized Deformable Input Devices"**. *Bächer et al.* CHI 2016. [[Paper](https://dl.acm.org/doi/10.1145/2858036.2858354)]
2. **"FoamSense: Design of Three Dimensional Soft Sensors with Porous Materials"**. *Nakamaru et al.* UIST 2017. [[Paper](https://dl.acm.org/doi/10.1145/3126594.3126666)]
3. **"MultiSoft: Soft Sensor Enabling Real-Time Multimodal Sensing with Contact Localization and Deformation Classification"**. *Yoon et al.* IMWUT 2018. [[Paper](https://dl.acm.org/doi/10.1145/3264955)]
4. **"foamin: A Deformable Sensor for Multimodal Inputs Based on Conductive Foam with a Single Wire"**. *Watanabe et al.* CHI EA 2021. [[Paper](https://dl.acm.org/doi/10.1145/3411763.3451547)]

### Capacitive, Inductive, and Impedance Sensing

1. **"Touché: Enhancing Touch Interaction on Humans, Screens, Liquids, and Everyday Objects"**. *Sato et al.* CHI 2012. [[Paper](https://dl.acm.org/doi/10.1145/2207676.2207743)]
2. **"A Cuttable Multi-Touch Sensor"**. *Olberding et al.* UIST 2013. [[Paper](https://dl.acm.org/doi/10.1145/2501988.2502048)]
3. **"PrintSense: A Versatile Sensing Technique to Support Multimodal Flexible Surface Interaction"**. *Gong et al.* CHI 2014. [[Paper](https://dl.acm.org/doi/10.1145/2556288.2557173)]
4. **"iSkin: Flexible, Stretchable and Visually Customizable On-Body Touch Sensors for Mobile Computing"**. *Weigel et al.* CHI 2015. [[Paper](https://dl.acm.org/doi/10.1145/2702123.2702391)]
5. **"Tomo: Wearable, Low-Cost Electrical Impedance Tomography for Hand Gesture Recognition"**. *Zhang et al.* UIST 2015. [[Paper](https://dl.acm.org/doi/10.1145/2807442.2807480)]
6. **"Electrick: Low-Cost Touch Sensing Using Electric Field Tomography"**. *Zhang et al.* CHI 2017. [[Paper](https://dl.acm.org/doi/10.1145/3025453.3025842)]
7. **"SkinMarks: Enabling Interactions on Body Landmarks Using Conformal Skin Electronics"**. *Weigel et al.* CHI 2017. [[Paper](https://dl.acm.org/doi/10.1145/3025453.3025704)]
8. **"Zensei: Embedded, Multi-electrode Bioimpedance Sensing for Implicit, Ubiquitous User Recognition"**. *Sato et al.* CHI 2017. [[Paper](https://dl.acm.org/doi/10.1145/3025453.3025536)]
9. **"Multi-Touch Skin: A Thin and Flexible Multi-Touch Sensor for On-Skin Input"**. *Nittala et al.* CHI 2018. [[Paper](https://dl.acm.org/doi/10.1145/3173574.3173607)]
10. **"Pulp Nonfiction: Low-Cost Touch Tracking for Paper"**. *Zhang et al.* CHI 2018. [[Paper](https://dl.acm.org/doi/10.1145/3173574.3173691)]
11. **"Indutivo: Contact-Based, Object-Driven Interactions with Inductive Sensing"**. *Gong et al.* UIST 2018. [[Paper](https://dl.acm.org/doi/10.1145/3242587.3242662)]
12. **"FlexTouch: Enabling Large-Scale Interaction Sensing Beyond Touchscreens Using Flexible and Conductive Materials"**. *Wang et al.* IMWUT 2019. [[Paper](https://dl.acm.org/doi/10.1145/3351267)]

### Architected and Metamaterial Structures

1. **"MetaSense: Integrating Sensing Capabilities into Mechanical Metamaterial"**. *Gong et al.* UIST 2021. [[Paper](https://dl.acm.org/doi/10.1145/3472749.3474806)]

### Textiles and Fibers

1. **"Pinstripe: Eyes-free Continuous Input on Interactive Clothing"**. *Karrer et al.* CHI 2011. [[Paper](https://dl.acm.org/doi/10.1145/1978942.1979137)]
2. **"Project Jacquard: Interactive Digital Textiles at Scale"**. *Poupyrev et al.* CHI 2016. [[Paper](https://dl.acm.org/doi/10.1145/2858036.2858176)]
3. **"SmartSleeve: Real-time Sensing of Surface and Deformation Gestures on Flexible, Interactive Textiles, using a Hybrid Gesture Detection Pipeline"**. *Parzer et al.* UIST 2017. [[Paper](https://dl.acm.org/doi/10.1145/3126594.3126652)]
4. **"RESi: A Highly Flexible, Pressure-Sensitive, Imperceptible Textile Interface Based on Resistive Yarns"**. *Parzer et al.* UIST 2018. [[Paper](https://dl.acm.org/doi/10.1145/3242587.3242664)]
5. **"I/O Braid: Scalable Touch-Sensitive Lighted Cords Using Spiraling, Repeating Sensing Textiles and Fiber Optics"**. *Olwal et al.* UIST 2018. [[Paper](https://dl.acm.org/doi/10.1145/3242587.3242638)]
6. **"Learning the Signatures of the Human Grasp Using a Scalable Tactile Glove"**. *Sundaram et al.* Nature 2019. [[Paper](https://doi.org/10.1038/s41586-019-1234-z)] `non-HCI venue`
7. **"Tessutivo: Contextual Interactions on Interactive Fabrics with Inductive Sensing"**. *Gong et al.* UIST 2019. [[Paper](https://dl.acm.org/doi/10.1145/3332165.3347897)]
8. **"PolySense: Augmenting Textiles with Electrical Functionality using In-Situ Polymerization"**. *Honnet et al.* CHI 2020. [[Paper](https://dl.acm.org/doi/10.1145/3313831.3376841)]
9. **"Fabriccio: Touchless Gestural Input on Interactive Fabrics"**. *Wu et al.* CHI 2020. [[Paper](https://dl.acm.org/doi/10.1145/3313831.3376681)]
10. **"Capacitivo: Contact-Based Object Recognition on Interactive Fabrics using Capacitive Sensing"**. *Wu et al.* UIST 2020. [[Paper](https://dl.acm.org/doi/10.1145/3379337.3415829)]
11. **"Learning Human–Environment Interactions Using Conformal Tactile Textiles"**. *Luo et al.* Nature Electronics 2021. [[Paper](https://doi.org/10.1038/s41928-021-00558-0)] `non-HCI venue`
12. **"KnitUI: Fabricating Interactive and Sensing Textiles with Machine Knitting"**. *Luo et al.* CHI 2021. [[Paper](https://dl.acm.org/doi/10.1145/3411764.3445780)]
13. **"OmniFiber: Integrated Fluidic Fiber Actuators for Weaving Movement based Interactions into the 'Fabric of Everyday Life'"**. *Kilic Afsar et al.* UIST 2021. [[Paper](https://dl.acm.org/doi/10.1145/3472749.3474802)]

### Triboelectric, Piezoelectric, and Self-Powered Materials

Here, interaction supplies the energy: the same physical exchange that generates charge also produces the signal.

1. **"PyzoFlex: Printed Piezoelectric Pressure Sensing Foil"**. *Rendl et al.* UIST 2012. [[Paper](https://dl.acm.org/doi/10.1145/2380116.2380180)]
2. **"Paper Generators: Harvesting Energy from Touching, Rubbing and Sliding"**. *Karagozler et al.* UIST 2013. [[Paper](https://dl.acm.org/doi/10.1145/2501988.2502054)]
3. **"FlexSense: A Transparent Self-Sensing Deformation Sensor"**. *Rendl et al.* UIST 2014. [[Paper](https://dl.acm.org/doi/10.1145/2642918.2647405)]
4. **"SATURN: A Thin and Flexible Self-powered Microphone Leveraging Triboelectric Nanogenerator"**. *Arora et al.* IMWUT 2018. [[Paper](https://dl.acm.org/doi/10.1145/3214263)]
5. **"Serpentine: A Self-Powered Reversibly Deformable Cord Sensor for Human Input"**. *Shahmiri et al.* CHI 2019. [[Paper](https://dl.acm.org/doi/10.1145/3290605.3300775)]
6. **"Sozu: Self-Powered Radio Tags for Building-Scale Activity Sensing"**. *Zhang et al.* UIST 2019. [[Paper](https://dl.acm.org/doi/10.1145/3332165.3347952)]
7. **"Designing Physical Interactions with Triboelectric Material Sensing"**. *Liu et al.* CHI 2025. [[Paper](https://dl.acm.org/doi/10.1145/3706598.3714194)]

### Magnetic Materials

1. **"GaussBits: Magnetic Tangible Bits for Portable and Occlusion-Free Near-Surface Interactions"**. *Liang et al.* CHI EA 2013. [[Paper](https://dl.acm.org/doi/10.1145/2468356.2479537)] `boundary`
    - *Boundary:* the embedded magnet works mainly as a marker for an external Hall-sensor array; the material does little transduction of its own.
2. **"Mechamagnets: Designing and Fabricating Haptic and Functional Physical Inputs with Embedded Magnets"**. *Zheng et al.* TEI 2019. [[Paper](https://dl.acm.org/doi/10.1145/3294109.3295622)]

### Room-Scale Surfaces

1. **"Wall++: Room-Scale Interactive and Context-Aware Sensing"**. *Zhang et al.* CHI 2018. [[Paper](https://dl.acm.org/doi/10.1145/3173574.3173847)]
2. **"Sprayable User Interfaces: Prototyping Large-Scale Interactive Surfaces with Sensors and Displays"**. *Wessely et al.* CHI 2020. [[Paper](https://dl.acm.org/doi/10.1145/3313831.3376249)]
3. **"Flexel: A Modular Floor Interface for Room-Scale Tactile Sensing"**. *Yoshida et al.* UIST 2022. [[Paper](https://dl.acm.org/doi/10.1145/3526113.3545699)]

## Living, Ecological, and Edible Materials

Sensing media that are alive, ecological, or consumable. Signals evolve slowly, depend on the environment, and need ongoing care.

1. **"Botanicus Interacticus: Interactive Plants Technology"**. *Poupyrev et al.* SIGGRAPH Emerging Technologies 2012. [[Paper](https://dl.acm.org/doi/10.1145/2343456.2343460)]
2. **"From Plastic to Biomaterials: Prototyping DIY Electronics with Mycelium"**. *Vasquez et al.* UbiComp/ISWC Adjunct 2019. [[Paper](https://dl.acm.org/doi/10.1145/3341162.3343808)]
3. **"Flavorium: An Exploration of Flavobacteria's Living Aesthetics for Living Color Interfaces"**. *Groutars et al.* CHI 2022. [[Paper](https://dl.acm.org/doi/10.1145/3491102.3517713)] `boundary`
    - *Boundary:* the living color change is slow and chemically driven (low temporal bandwidth), which makes it closer to a living display than to real-time input.
4. **"FloraWear: Wearable Living Interface"**. *Nam et al.* TEI 2023. [[Paper](https://dl.acm.org/doi/10.1145/3569009.3572801)]
5. **"SoilSense: Appropriating Soil-based Microbial Fuel Cells to Create Tangible Interfaces"**. *Min et al.* UIST 2025. [[Paper](https://dl.acm.org/doi/10.1145/3746059.3747675)]
6. **"SoilTile: Soil-based Ground Sensing"**. *Tsukakoshi et al.* UIST Adjunct 2025. [[Paper](https://dl.acm.org/doi/10.1145/3746058.3758371)]
7. **"An Exploratory Study on Edible Conductive Materials Using Water and Oil-based Gels for Human-Food Interaction"**. *Miyatake et al.* UIST Adjunct 2025. [[Paper](https://dl.acm.org/doi/10.1145/3746058.3758423)]

## Fabrication and Prototyping

Methods and toolkits that let designers make sensing materials.

1. **"Midas: Fabricating Custom Capacitive Touch Sensors to Prototype Interactive Objects"**. *Savage et al.* UIST 2012. [[Paper](https://dl.acm.org/doi/10.1145/2380116.2380189)]
2. **"Instant Inkjet Circuits: Lab-based Inkjet Printing to Support Rapid Prototyping of UbiComp Devices"**. *Kawahara et al.* UbiComp 2013. [[Paper](https://dl.acm.org/doi/10.1145/2493432.2493486)]
3. **"Capricate: A Fabrication Pipeline to Design and 3D Print Capacitive Touch Sensors for Interactive Objects"**. *Schmitz et al.* UIST 2015. [[Paper](https://dl.acm.org/doi/10.1145/2807442.2807503)]
4. **"Foldio: Digital Fabrication of Interactive and Shape-Changing Objects with Foldable Printed Electronics"**. *Olberding et al.* UIST 2015. [[Paper](https://dl.acm.org/doi/10.1145/2807442.2807494)]
5. **"Skintillates: Designing and Creating Epidermal Interactions"**. *Lo et al.* DIS 2016. [[Paper](https://dl.acm.org/doi/10.1145/2901790.2901885)]
6. **"DuoSkin: Rapidly Prototyping On-Skin User Interfaces Using Skin-Friendly Materials"**. *Kao et al.* ISWC 2016. [[Paper](https://dl.acm.org/doi/10.1145/2971763.2971777)]
7. **"Stretchis: Fabricating Highly Stretchable User Interfaces"**. *Wessely et al.* UIST 2016. [[Paper](https://dl.acm.org/doi/10.1145/2984511.2984521)]
8. **"Shape-Aware Material: Interactive Fabrication with ShapeMe"**. *Wessely et al.* UIST 2018. [[Paper](https://dl.acm.org/doi/10.1145/3242587.3242619)]
9. **"./trilaterate: A Fabrication Pipeline to Design and 3D Print Hover-, Touch-, and Force-Sensitive Objects"**. *Schmitz et al.* CHI 2019. [[Paper](https://dl.acm.org/doi/10.1145/3290605.3300684)]

## Boundary Cases

Works whose primary transduction family is unclear, or which sit just outside AMES. In most of them the sensing apparatus is still instrumented and the locus of transduction remains in the device. They become relevant when structures or media are designed to *shape* wave interactions (resonance, attenuation, scattering), so that part of the sensing function moves into the physical configuration.

1. **"IDSense: A Human Object Interaction Detection System Based on Passive UHF RFID"**. *Li et al.* CHI 2015. [[Paper](https://dl.acm.org/doi/10.1145/2702123.2702178)] `boundary`
    - *Boundary:* off-the-shelf tags; the interaction is inferred from how bodies and objects disturb the RF channel rather than from a designed material.
2. **"PaperID: A Technique for Drawing Functional Battery-Free Wireless Interfaces on Paper"**. *Li et al.* CHI 2016. [[Paper](https://dl.acm.org/doi/10.1145/2858036.2858249)] `boundary`
    - *Boundary:* closer to AMES: the drawn antenna geometry and paper substrate shape how touch and motion modulate the RF response.
3. **"ThermalSense: Determining Dynamic Thermal Comfort Preferences using Thermographic Imaging"**. *Ranjan et al.* UbiComp 2016. [[Paper](https://dl.acm.org/doi/10.1145/2971648.2971659)] `boundary`
    - *Boundary:* a thermal camera reads the body directly (sensor-centric), and thermal phenomena have low temporal bandwidth.
4. **"Vibrosight: Long-Range Vibrometry for Smart Environment Sensing"**. *Zhang et al.* UIST 2018. [[Paper](https://dl.acm.org/doi/10.1145/3242587.3242608)] `boundary`
    - *Boundary:* objects' own vibrations carry the signal, but a remote laser instrument does the sensing; the retroreflective tags are markers, not transducers.
5. **"Wi-Fi Sensing Techniques for Human Activity Recognition: Brief Survey, Potential Challenges, and Research Directions"**. *Miao et al.* ACM Computing Surveys 2025. [[Paper](https://dl.acm.org/doi/10.1145/3705893)] `boundary`
    - *Boundary:* a reference point for what AMES excludes: the body is a scatterer in an instrumented RF field, with no designed material substrate.
6. **"Demonstration of Meta-antenna: Mechanically Frequency Reconfigurable Metamaterial Antennas"**. *AlAlawi et al.* UIST Adjunct 2025. [[Paper](https://dl.acm.org/doi/10.1145/3746058.3758991)] `boundary`
    - *Boundary:* closer to AMES: mechanical deformation of a metamaterial structure materializes the RF response, delegating part of sensing to the physical configuration.

## Design Challenges: Context, Lifecycle, and Privacy

Material-mediated sensing moves uncertainty into the material: drift, wear, fabrication variance, and environmental dependence become part of how sensing works. It also changes how people notice and negotiate being sensed. The works below do not sense through materials themselves, but they inform how material sensing is made legible and negotiable.

1. **"Tangible Privacy: Towards User-Centric Sensor Designs for Bystander Privacy"**. *Ahmad et al.* CSCW 2020. [[Paper](https://dl.acm.org/doi/10.1145/3415187)]
2. **"Privacy Care: A Tangible Interaction Framework for Privacy Management"**. *Mehta et al.* TOIT 2021. [[Paper](https://dl.acm.org/doi/10.1145/3430506)]

## Citation

If you find this repository useful, please cite:

```bibtex
@inproceedings{min2026ames,
  title     = {Ambient Material-Embodied Sensing: A Theoretical Framework for Interaction Design},
  author    = {Min, Tian and Yong, Ken-Tye and Sugiura, Yuta},
  booktitle = {Proceedings of the 2026 ACM Designing Interactive Systems Conference},
  series    = {DIS '26},
  year      = {2026},
  publisher = {ACM},
  address   = {New York, NY, USA},
  doi       = {10.1145/3800645.3813002}
}
```

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this list.
