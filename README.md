# Awesome Material-Mediated Sensing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of **Human-Computer Interaction (HCI)** research on **material-mediated sensing**: interactive systems in which materials themselves (foams, textiles, silicone, paper, fluids, soil, living organisms, architected structures) act as the medium through which bodily action and everyday context become legible to computation.

## What Is Material-Mediated Sensing?

Material-mediated sensing is a concept from HCI and interaction design, not a materials-science category. In conventional interactive systems, a discrete sensor measures a person or the environment directly. In material-mediated sensing, interaction first changes a material: it deforms, scatters light, changes resistance or capacitance, resonates, or reacts chemically. A comparatively simple readout then captures that change, and the material's own properties (geometry, porosity, conductivity, elasticity) shape what can be sensed.

The focus of this list is therefore not on developing new sensing materials, but on how material behavior is designed, appropriated, and interpreted in interactive systems, and how it shapes the way people act.

## Scope

**Included:** HCI work (mainly CHI, UIST, TEI, DIS, IMWUT/UbiComp, CSCW, ISS, MobileHCI) in which sensing depends on the properties of a material substrate, and in which that material is part of an interaction technique, interactive artifact, fabrication method, or design study.

**Not included:**
- materials-science or sensor-engineering papers that contribute a material or device without an interaction perspective;
- materials used only as a cover or enclosure around a conventional sensor;
- camera tracking of a surface that serves only as a visual target;
- RF, mmWave, or Wi-Fi sensing that treats the body as a scatterer in an instrumented field.

Some entries sit at the edge of this scope and are kept for reference. They are marked `boundary`, with a one-line note on why. A few foundational works from outside HCI venues are marked `non-HCI venue`.

## Table of Contents

- [What Is Material-Mediated Sensing?](#what-is-material-mediated-sensing)
- [Scope](#scope)
- [Related Theory and Frameworks](#related-theory-and-frameworks)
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
- [Living, Ecological, and Edible Materials](#living-ecological-and-edible-materials)
- [Fabrication and Prototyping](#fabrication-and-prototyping)
- [Contributing](#contributing)
- [Reference](#reference)

## Related Theory and Frameworks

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
12. **"Wall++: Room-Scale Interactive and Context-Aware Sensing"**. *Zhang et al.* CHI 2018. [[Paper](https://dl.acm.org/doi/10.1145/3173574.3173847)]
13. **"FlexTouch: Enabling Large-Scale Interaction Sensing Beyond Touchscreens Using Flexible and Conductive Materials"**. *Wang et al.* IMWUT 2019. [[Paper](https://dl.acm.org/doi/10.1145/3351267)]
14. **"Flexel: A Modular Floor Interface for Room-Scale Tactile Sensing"**. *Yoshida et al.* UIST 2022. [[Paper](https://dl.acm.org/doi/10.1145/3526113.3545699)]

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
10. **"Sprayable User Interfaces: Prototyping Large-Scale Interactive Surfaces with Sensors and Displays"**. *Wessely et al.* CHI 2020. [[Paper](https://dl.acm.org/doi/10.1145/3313831.3376249)]

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for what fits the list and how to format entries.

## Reference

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
