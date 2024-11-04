Epub is [[Publication Type]] in Thoth.

Epub is an ebook file format published by the International Digital Publishing Forum. It is supported by a variety of e-readers. The most recent release is [Epub 3.2](https://www.w3.org/publishing/epub3/epub-spec.html).

## Accessibility

[EPUB Accessibility 1.1](https://www.w3.org/TR/epub-a11y/) addresses two key needs in the EPUB ecosystem:

evaluation and certification of accessible EPUB Publications;
discovery of the accessible qualities of EPUB Publications.
This specification sets formal requirements to meet to certify content as accessible, and provides Authors a clear set of guidelines to evaluate their content against, and allow certification of quality. It is designed to be applicable to EPUB Publications that conform to any version or profile, including future versions of the standard.

An EPUB Publication must meet the following criteria to be accessible per this specification:

It must meet the requirements for[ Discoverable EPUB Publications](https://idpf.org/epub/a11y/#sec-conf-discovery), including providing metadata on accessibility.
It must meet the requirements for [WCAG 2.0] conformance defined in [WCAG Conformance Requirements](https://idpf.org/epub/a11y/#sec-wcag-conf). This specifies WCAG 2.0 A as mandatory, and AA as recommended.
It must meet the requirements for EPUB Publications defined in [EPUB Requirements](https://idpf.org/epub/a11y/#sec-epub-req). This section covers providing navigation to static page break locations and synchronised text and audio playback.
It must include accessibility conformance metadata as defined in [Conformance Reporting](https://idpf.org/epub/a11y/#sec-conf-reporting). This includes stating which WCAG level (A, AA, AAA) it conforms to, and who provided this certification.
EPUB publications MUST include the following accessibility metadata:

[accessMode](https://schema.org/accessMode) — a human sensory perceptual system or cognitive faculty necessary to process or perceive the content (e.g., textual, visual, auditory, tactile).

[accessibilityFeature](https://schema.org/accessibilityFeature) — features and adaptations that contribute to the overall accessibility of the content (e.g., alternative text, extended descriptions, captions).

[accessibilityHazard](https://schema.org/accessibilityHazard) — any potential hazards that the content presents (e.g., flashing, motion simulation, sound).

EPUB publications SHOULD include the following [[schema-org](https://www.w3.org/TR/epub-a11y/#bib-schema-org)] accessibility metadata:

[accessibilitySummary](https://schema.org/accessibilitySummary) — a human-readable summary of the accessibility that complements, but does not duplicate, the other discoverability metadata. The summary also describes any known deficiencies (e.g., lack of extended descriptions, specific hazards).

[accessModeSufficient](https://schema.org/accessModeSufficient) — a set of one or more access modes sufficient to consume the content without significant loss of information. An EPUB publication can have more than one set of sufficient access modes for its consumption depending on the types of content it includes (i.e., unlike [access modes](https://www.w3.org/TR/epub-a11y/#confreq-schema-accessMode), this property takes into account any alternatives for content that is not broadly accessible, such as the inclusion of transcripts for audio content).

[EPUB creators](https://www.w3.org/TR/epub/#dfn-epub-creator) MAY include additional [[schema-org](https://www.w3.org/TR/epub-a11y/#bib-schema-org)] accessibility metadata not specified in this section.

There is some companion guidance on [Fixed Layout EPUBs](https://www.w3.org/TR/epub-fxl-a11y/).