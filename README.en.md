# Madres de Plaza de Mayo (Mothers of the Plaza de Mayo): The Argentine Human-Rights Movement of Silent Thursday Marches for the Disappeared

> **Date:** 2026-12-14 09:15 (Asia/Shanghai)
> **Field:** Peace
> **Status:** Open — formal statement, NOT proved.
> **Repository:** haibo18/doubao-nobel-madres-plaza-de-mayo-peace-skill

This repository is a Nobel-track research dossier for a candidate topic "likely to be discussed for a Nobel Prize this year." It records public historical facts and organizational activity; it reports no original research and makes no prize prediction.

---

## 1. Background

On 24 March 1976 the Argentine armed forces staged a coup that removed Isabel Peron's government; the military junta led by Jorge Rafael Videla began the period known as the Dirty War (Guerra Sucia, 1976–1983). Under the banner of "national security," the regime secretly arrested, tortured and killed thousands of leftist students, intellectuals, journalists and workers, who became known as the desaparecidos (the disappeared): the state denied the arrests and deaths, bodies were either thrown from aircraft in "death flights" or buried in mass graves, and families waited in uncertainty. Later official inquiries place the forcibly disappeared at roughly 30,000; the Navy Mechanical School (ESMA) was the best-known clandestine torture center.

In this climate of denial, on 30 April 1977 fourteen mothers whose children had been disappeared gathered for the first time in the Plaza de Mayo in front of the Casa Rosada in Buenos Aires and walked arm-in-arm in a slow circle around the central Piramide de Mayo, demanding that the junta account for their children. Ordered to disperse, they turned the initial sit-in into a silent weekly Thursday afternoon march around the square. To make the vanished children visible, the mothers wore white headscarves (panuelo blanco) cut from baby diapers, embroidered with the names and dates of disappearance of their children, and carried their photographs. This nonviolent, slogan-free sustained presence converted private maternal grief into a public demand for truth, memory and justice, and became a model for later mothers' human-rights movements across Latin America and the world.

## 2. Open Question

This repository provides no closed mathematical theorem (Peace track). The open question it records is:

> How did the Madres de Plaza de Mayo, through the ritualized nonviolent act of silently circling the Pyramid every Thursday beginning on 30 April 1977, organize individual parental grief into a public political demand (truth, memory, accountability) sustained over decades, and become a nonviolent model that later movements of relatives of the disappeared in other conflict zones could invoke?

The `candidateStatement` in `Topic.lean` is only a placeholder `True`; `sorry` marks an open goal and is NOT a completed proof.

## 3. Expected Contribution

- Systematically assembles the movement's origin timeline, symbolic repertoire (white headscarves, photographs, the Thursday circle), organizational split and award record for Peace Prize-track reference.
- Distinguishes this organization from the easily confused Grandmothers of the Plaza de Mayo (Abuelas de Plaza de Mayo, who seek abducted infants), avoiding attribution confusion.
- Records the nonviolent mothers' mobilization model from traceable, neutral sources for comparative human-rights-movement study.

## 4. Limitations and Risks

- "Nobel-worthy" here is a topic-selection judgment based on public visibility and influence; it is NOT a prize prediction and reports no original research. The Madres de Plaza de Mayo have never received the Nobel Peace Prize; the Norwegian Nobel Committee keeps nominations secret and publishes no nominee list, and this repository does not claim a verifiable formal nomination.
- The movement split in 1986 into the Association led by Hebe de Bonafini (refusing to acknowledge the children's deaths and carrying on the political agenda) and the Founding Line (Linea Fundadora, focused on recovering remains and legislative accountability). This repository records both positions objectively and endorses no political stance.
- The exact number of the disappeared and the scale of death flights vary by destroyed archives and methodology; this repository uses the commonly cited figure of about 30,000 from later official inquiry and makes no precise assertion.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed; `sorry` does not mean a proof has been completed.

## 5. References

- European Parliament Sakharov Prize for Freedom of Thought official page (1992 laureate; first march 30 April 1977; three founding mothers abducted, tortured and killed by death flight in December 1977; 1986 split; Bonafini accepting the prize): https://www.europarl.europa.eu/sakharovprize/en/las-madres-de-plaza-de-mayo-1992-argenti/products-details/20200330CAN54167
- European Parliament Sakharov Prize Spanish page (same source): https://www.europarl.europa.eu/sakharovprize/es/las-madres-de-plaza-de-mayo-a-majus-teri/products-details/20200330CAN54167
- Portuguese Wikipedia "Maes da Praca de Maio" (founders; 1992 Sakharov Prize; 1997 Gleitsman Award and Geuzenpenning; 1999 UNESCO Prize for Peace Education; distinction from the Abuelas): https://pt.wikipedia.org/wiki/M%C3%A3es_da_Pra%C3%A7a_de_Maio
- Nobel Foundation Peace Prize laureates list (to check awarded laureates and avoid duplication): https://www.nobelprize.org/prizes/peace/

## 6. Repository Structure

```
doubao-nobel-madres-plaza-de-mayo-peace-skill/
├── README.md          # Chinese summary (this repository's Chinese file)
├── README.en.md       # English summary, section-by-section aligned with the Chinese
├── Topic.lean        # Lean 4 open-problem placeholder stub (namespace NobelDaily, sorry, NOT proved)
├── lakefile.toml     # Lean project config (lean_lib NobelDaily)
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignores /.lake, *.olean, *.ilean, lake-manifest.json, /.lakebuild
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 7. License

The content of this repository is provided under the **Apache-2.0** license, for public-information compilation and Nobel-track research only.

---

### Honesty Note

"Nobel-worthy" is a topic-selection judgment based on public visibility and influence; it is not a prize prediction and reports no original research. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed, and `sorry` does not mean a proof has been completed.
