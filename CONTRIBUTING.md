# Contributing

Contributions are welcome! Please open a pull request or an issue.

## What belongs here

Material-mediated sensing is an **HCI concept**. A paper fits this list when **a material substrate itself takes part in sensing** (its deformation, porosity, conductivity, resonance, optical behavior, or electrochemistry shapes the signal) **and** the work treats that material as part of an interactive system: an interaction technique, an interactive artifact, a design framework, a fabrication method for designers, or a study of use.

Prefer papers from HCI venues (CHI, UIST, TEI, DIS, IMWUT/UbiComp, CSCW, ISS, MobileHCI). A paper does not fit when:

- it is a materials-science or sensor-engineering contribution without an interaction perspective;
- the material is only an enclosure around a conventional sensor.

Before adding a paper, ask the three AMES questions:

1. **Material Transduction:** which material property converts the phenomenon into a signal?
2. **Embodied Coupling:** how do people's actions shape the material, and how does it guide them?
3. **Ambient Inference:** how is the material signal interpreted in context?

If you are unsure, open an issue and we can discuss it.

## Boundary entries

Work at the edge of the scope can still be added, but it must say why it is at the edge. Use the four criteria in [Scope and Boundaries](README.md#scope-and-boundaries) (temporal bandwidth, controllability, separability from ambient confounds, legibility to users). Add a `boundary` tag and a one-line note:

```markdown
1. **"Title"**. *Surname et al.* VENUE YEAR. [[Paper](https://doi.org/...)] `boundary`
    - *Boundary:* one sentence on what places it at the edge.
```

Foundational work from outside HCI venues gets a `non-HCI venue` tag.

## Entry format

Add the paper to the section of its **primary transduction family**. Keep entries in chronological order (oldest first) and renumber the list.

```markdown
1. **"Full Paper Title: With Subtitle"**. *FirstAuthorSurname et al.* VENUE YEAR. [[Paper](https://doi.org/...)]
```

- Use the full title, including the subtitle.
- Use *Surname.* for a single author and *Surname et al.* for two or more.
- Link the DOI (`https://dl.acm.org/doi/...` for ACM papers, `https://doi.org/...` otherwise). Add `[[Code](...)]`, `[[Project](...)]`, or `[[Video](...)]` links when available.
- Check that the DOI resolves to the right paper.

## New sections

New subsections (for example, a new material family or transduction mechanism) are welcome when at least two papers fit them. Update the Table of Contents too.
