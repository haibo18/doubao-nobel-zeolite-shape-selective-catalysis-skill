# Zeolite Shape-Selective Catalysis: Microporous Crystals, the Weisz-Frilette Concept and Mobil ZSM-5/MTG (Nobel Chemistry Prize-track dossier)

- **Date**: 2026-12-13 12:15 (Asia/Shanghai)
- **Field**: Chemistry (microporous crystalline aluminosilicate zeolites; molecular sieving; the Weisz-Frilette shape-selectivity concept; Barrer hydrothermal synthesis; Mobil ZSM-5/MFI; methanol-to-gasoline MTG and methanol-to-olefins MTO; never awarded the Nobel Chemistry Prize)
- **Status**: Open — formal statement, NOT proved (open-problem placeholder, proof unfinished)
- **License**: Apache-2.0

> Honesty note: this repository's likely-laureate framing is a topic judgment based on public heat and influence; it is **not an award prediction and does not represent original research**. There is no Lean toolchain or Mathlib cache in the cloud, so `lake build` is not guaranteed to pass, and `sorry` does not denote a completed proof. This dossier is a Chemistry-track record in heterogeneous catalysis and microporous materials; `candidateStatement` is a placeholder `True`, the chemical problem (target-product selectivity governed jointly by pore topology, acidity and diffusion) is not formalized here as a single closed theorem, and the Lean scaffold is kept only for repository consistency and is not compiled or verified in the cloud. In particular, zeolite shape-selective catalysis has never received the Nobel Chemistry Prize; this repository records the Chemistry track rather than forecasting a future award.

## 1. Research Background

Zeolites are microporous crystalline aluminosilicates built from SiO4 and AlO4 tetrahedra linked through oxygen bridges into a three-dimensional framework with uniform, reproducible sub-nanometer channels and cages. In 1756 the Swedish mineralogist A. F. Cronstedt observed that certain minerals "boil" on heating as bound water is released, and named the material zeolite (Greek zein, to boil, + lithos, stone). Reversible hydration/dehydration (Damour, 1840) and cation exchange (1858) of natural zeolites were recognized early; in 1924 Weigel and Steinhoff observed that chabazite adsorbs water, methanol, ethanol and formic acid but excludes acetone, diethyl ether and benzene, the first record of size-selective adsorption/exclusion; in 1932 J. W. McBain coined the term "molecular sieve".

When catalytically active acid sites are confined inside the zeolite pores, only reactants smaller than a critical size can enter and reach the sites, only molecules able to diffuse out appear in the final product, and reactions whose transition state exceeds the available cavity are excluded; this is "shape-selective catalysis", split into reactant selectivity, product selectivity and restricted-transition-state selectivity. Zeolites serve both as adsorptive separants (drying, n-/isoparaffin separation) and as among the largest-volume solid acid catalysts in refining and petrochemicals: fluid catalytic cracking (FCC) zeolites contribute to about one third of gasoline production, and they are also used in hydrocracking, isomerization, dewaxing, alkylation, selective catalytic reduction (SCR) of NOx, and methanol-to-hydrocarbons.

## 2. Open Problem (Chemistry, not a provable theorem)

The core chemical problem tracked here: how to design pore topology (pore-opening size, channel connectivity, cage volume), Brønsted/Lewis acidity distribution and intracrystalline diffusion jointly so that a zeolite admits only the desired reactants, releases only the desired products, and excludes sterically oversized side-reaction transition states, thereby narrowing a thermodynamically broad hydrocarbon conversion toward high yield of a target isomer or light product. This is a heterogeneous-catalysis and microporous-materials design problem covering selectivity type, coking/deactivation, diffusion limitation and nano/mesopore composite modification; this dossier does not formalize it as a single closed mathematical theorem.

## 3. Milestones and Evidence (public and academic sources)

- **1756 Cronstedt coins "zeolite"**: the Swedish mineralogist names the frothing mineral; the bubbling is attributed to water released from the pores on heating.
- **1924 Weigel-Steinhoff molecular-sieving effect**: chabazite adsorbs water, methanol, ethanol and formic acid while excluding acetone, diethyl ether and benzene, the first recorded size-selective adsorption/exclusion.
- **1932 McBain coins "molecular sieve"**: names such highly selective adsorbents and spurs later synthesis work.
- **1940s R. M. Barrer pioneers hydrothermal zeolite synthesis ("father of zeolite science")**: from the late 1930s to the 1940s, under strongly alkaline high-temperature hydrothermal conditions, Barrer systematically synthesized natural-zeolite analogues (e.g. a mordenite analogue) and the novel, non-natural zeolites P and Q (later recognized as the KFI framework), moving sieves from natural minerals to synthetic materials.
- **1949-1954 Milton and Breck (Union Carbide/Linde, Tonawanda NY) synthesize and commercialize A, X, Y**: crystallized A, X, Y from reactive aluminosilicate gels at milder temperature/pressure; Union Carbide commercialized synthetic zeolites as industrial separation/drying materials in 1954; the 1959 ISOSIV n-/isoparaffin separation was the first large true molecular-sieving bulk process, and in 1959 a Y zeolite was marketed as an isomerization catalyst, the first large catalytic application.
- **1960 Weisz and Frilette formulate shape-selective catalysis (J. Phys. Chem. 64, 382)**: Paul B. Weisz and V. J. Frilette at Mobil publish "Intracrystalline and Molecular-Shape-Selective Catalysis by Zeolite Salts", stating for the first time that intracrystalline pore size/shape screens reactants, products and intermediates as a general catalytic principle; in 1962 Weisz et al. extend this in J. Catal. 1, 307.
- **1962 Mobil uses X zeolite for hydrocarbon cracking**: synthetic zeolites enter refining cracking; in 1967 Mobil's Selectoforming (Ni/erionite) becomes the first industrial shape-selective process, started up at the Frontignan, France refinery in August 1967, selectively cracking n-paraffins in reformate to raise octane.
- **1967-1969 Mobil synthesizes high-silica beta and ZSM-5; 1972 Argauer and Landolt synthesize ZSM-5 (MFI topology)**: ZSM-5 has the MFI 3D medium-pore system, straight ten-ring channels about 5.1 x 5.5 A intersected by sinusoidal (zigzag) ten-ring channels about 5.3 x 5.6 A, with intersection cages about 8.9 A; high Si/Al tunes Brønsted acid density.
- **1975 Chang et al. find methanol-to-gasoline (MTG); Mobil develops MTO in 1977**: against the 1973 oil crisis, Mobil researchers find ZSM-5 converts methanol to high-octane gasoline; the methanol-to-olefins (MTO/MTP) route followed in the late 1970s.
- **1985 first large-scale commercial MTG plant at Motunui, New Zealand**: natural gas from the Maui field via syngas-methanol-ZSM-5 to gasoline marks the move from lab to large industrial unit; ZSM-5 and SAPO-34 remain the main MTH catalysts.
- **Later industrial applications**: Y/USY zeolites in FCC (about one third of world gasoline) and hydrocracking; ZSM-5 in xylene isomerization, dewaxing, alkylation and MTH; zeolite A in detergents from 1974 as a phosphate replacement; zeolites also in gas drying, air separation and NOx SCR.

## 4. People and Institutions

- **Richard M. Barrer (1910-1996, b. New Zealand, UK)**: "father of zeolite science", first hydrothermal zeolite synthesis in the 1940s; the pressure unit bar (membrane/osmochemistry) is named after him.
- **Robert M. Milton and Donald W. Breck**: Union Carbide/Linde (Tonawanda, NY), synthesized and commercialized A, X, Y in 1949-1954.
- **Paul B. Weisz (1919-2012, Hungarian-born American, Mobil)**: co-formulated the shape-selectivity concept with Frilette in 1960; the 1960 paper is among the most cited foundational works of the field.
- **V. J. Frilette**: Mobil, co-author of the shape-selectivity concept.
- **R. J. Argauer and G. R. Landolt (Mobil)**: synthesized ZSM-5 (MFI) in 1972.
- **C. D. Chang et al. (Mobil)**: discovered MTG over ZSM-5 in 1975; J. Silvestri, N. Y. Chen, W. O. Haag and other Mobil researchers developed the shape-selective process family.
- **E. M. Flanigen, J. A. Rabo** and others: Union Carbide/Mobil pioneers in zeolite synthesis and catalysis.

## 5. Recognition (not Nobel)

- Zeolite shape-selective catalysis is a technical foundation of modern refining and petrochemicals; FCC zeolites, ZSM-5/MTG and Y/USY cracking plus ISOSIV sieving form the backbone of 20th-century heterogeneous catalysis and molecular-sieve engineering, highly cited and run at scale for decades.
- The 1960 Weisz-Frilette concept is regarded as the paradigmatic work extending pore size/shape control from adsorptive separation to catalytic selectivity.
- To date, zeolite shape-selective catalysis has **never received the Nobel Chemistry Prize**. This dossier records the Chemistry track and does not claim an award.

## 6. Expected Contribution

- Provide a traceable Chemistry-track dossier on zeolite shape-selective catalysis: the 1756 naming, 1924 sieving, 1932 sieve term, 1940s Barrer synthesis, 1949-1954 Milton/Breck A/X/Y commercialization, 1960 Weisz-Frilette concept, 1962 X-zeolite cracking, 1967 Selectoforming, 1972 ZSM-5/MFI, 1975 MTG, 1985 Motunui commercialization, with traceable years, people and references;
- Lay out the conceptual chain "natural mineral -> synthetic molecular sieve -> adsorptive separation -> pore-confined shape-selective catalysis -> refining/MTG industry", complementing (not duplicating) covered Norskoy computational catalysis (d-band/CHE), single-atom catalysis, mesoporous materials (Kresge-Stucky-Ryoo disordered mesoporous silica), metallocene/MAO, SERS, COF, LNP, dendrimer and graphdiyne topics;
- Give a factual baseline for joint pore-topology/acidity/diffusion heterogeneous-catalyst design.

## 7. Limitations and Risks

- The likely-laureate label is a public-heat/influence topic judgment, not an award prediction; zeolite shape-selective catalysis has never won the Nobel Chemistry Prize, and this dossier must avoid any wording forecasting an award;
- This is heterogeneous catalysis and microporous-materials research; `candidateStatement` is a placeholder `True`, `sorry` is unproved, and there is no cloud Lean/Mathlib cache so `lake build` is not guaranteed;
- This is a mature industrial technology; any Nobel talk is scholarly discussion, not an official signal; different reviews record minor year differences (first ZSM-5 evaluation, MTG commercialization details), and this dossier follows mainstream academic sources;
- Shape-selective catalysis differs from the 2007 Nobel Chemistry Prize (Ertl, single-crystal surface chemistry and adsorption reaction mechanism): Ertl recognized elementary mechanisms on 2D single-crystal surfaces, whereas zeolite selectivity is size/shape screening inside a 3D microporous framework; the two must not be conflated, nor confused with the 1918 Haber ammonia synthesis or 1932 Langmuir surface adsorption;
- Delimitation from covered topics: this repository does not duplicate Norskoy d-band/CHE computational catalysis, single-atom catalysis, mesoporous template synthesis, metallocene/MAO, SERS, COF, LNP delivery, dendrimer, graphdiyne, DSSC, nanopore sequencing, ABPP, FLP, Fujita coordination cages, ATRP polymerization, m6A RNA methylation, or glycan synthesis.

## 8. References (traceable)

1. Weisz P. B., Frilette V. J., "Intracrystalline and molecular-shape-selective catalysis by zeolite salts", *J. Phys. Chem.* 64(3), 382 (1960); Weisz P. B. et al., "Catalysis by crystalline aluminosilicates II. Molecular-shape selective reactions", *J. Catal.* 1, 307-312 (1962).
2. National Academy of Sciences, Memorial Tributes Vol. 19, biography of Paul B. Weisz (Mobil shape-selectivity foundation, 1960 paper): https://www.nationalacademies.org/read/21785/chapter/56
3. Csicsery S. M., "Shape-Selective Catalysis - Heterogeneous", Wiley Encyclopedia of Catalysis (reactant/product/restricted-transition-state definitions): https://onlinelibrary.wiley.com/doi/abs/10.1002/0471227617.eoc208
4. *Chemical Reviews* 2022, "Zeolites in Adsorption Processes: State of the Art and Future Prospects" (Cronstedt 1756, Weigel-Steinhoff 1924, McBain 1932, Barrer 1940s, Milton/Breck A/X/Y history): https://pubs.acs.org/doi/10.1021/acs.chemrev.2c00140
5. DICP (Dalian Institute of Chemical Physics, CAS), MTO/ZSM-5 review (Argauer-Landolt 1972 synthesis, Chang 1975 MTG, Mobil 1977 MTO, MFI channel dimensions): https://dmto.dicp.ac.cn/dnl12eng/2017-18.PDF
6. Wiley "Fossil Fuels: Zeolite Catalyst Morphology in Methanol-to-Hydrocarbons" chapter (ZSM-5 MFI straight/zigzag channels, 1973 oil crisis, 1985 Motunui first large MTG commercialization): https://application.wiley-vch.de/books/sample/3527340149_c01.pdf
7. Nobel Foundation Chemistry laureates list (verify this direction has not won): https://www.nobelprize.org/prizes/chemistry/

## 9. Repository Structure

```
doubao-nobel-zeolite-shape-selective-catalysis-skill/
├── README.md          # Chinese abstract (counterpart of this file)
├── README.en.md       # English version aligned section-by-section with the Chinese
├── Topic.lean        # Lean 4 open-problem placeholder stub (namespace NobelDaily, sorry unproved)
├── lakefile.toml     # Lake build config; lean_lib named NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignore /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## License

Apache-2.0. This repository is a public Nobel-track tracking and learning dossier; it takes no institutional stance and constitutes neither an award prediction nor a claim of original research.
