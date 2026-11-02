# Material stats

How hardness and toughness are measured, where each material's values come from, and how tool speed and durability are computed from them. Design rules behind it are in [game-design.md](game-design.md) (Base and derived properties); the values themselves are in [prototype-content.md](prototype-content.md) (Materials).

## Intuition

A tool edge fails in one of two ways. A stone edge cracks: a chip flies off from a tiny flaw. A soft metal edge dents and rolls over. Whichever needs less force happens first, and that force is the edge's strength. A stronger edge can be made thinner, so it cuts faster, and it takes longer to wear down, so it lasts longer.

- Stone is very hard, but cracks at a low stress, so its toughness sets its edge strength.
- Metal is far softer, but never cracks before it dents, so its hardness sets its edge strength.

That one rule gives metal beating stone, bronze beating copper, and tough ground stone beating brittle knapped flint. Handles and bindings fail differently (a handle snaps under shock, a binding pulls apart), so each slot uses the measurement that matches how it fails.

Example: flint is 23× harder than as-cast copper, but a flint edge cracks at about 104 MPa while a copper edge dents at about 163 MPa. Copper cuts about 1.6× faster and lasts about 2.4× longer.

## Units

**Hardness** is mean contact pressure under an indenter, in MPa:

- Metals and minerals: Vickers hardness (HV, kgf/mm²) × 9.807.
- Wood: Janka side hardness (N) ÷ 100. The Janka ball (11.28 mm) is pressed to half its diameter, which gives a 1 cm² projected area, so the Janka force over that area is the mean pressure. Brinell values for wood are not used: published values for the same species differ by about 2× between sources, and their test conditions are rarely stated.

The methods differ, so cross-family comparisons hold to within a factor of about 1.5. That is enough, since the values span 3 to 13,000 MPa.

**Toughness** is measured the way each category fails. An item slot accepts only one category, so formulas never compare toughness across categories:

| Category | Measure | Unit | Why this measure |
| --- | --- | --- | --- |
| Stone, ceramic, metal | Fracture toughness K_IC | MPa·√m | Resistance to a crack running from a flaw, which is how a stone edge chips |
| Wood | Work to maximum load in static bending (small clear specimens, 12% moisture) | kJ/m³ | Energy absorbed before breaking: shock resistance, the property handle makers select for |
| Fibre, bark | Tensile strength | MPa | A binding holds in tension |

A single toughness measure for every category does not work. Ranked by fracture toughness, pine (0.44–0.50 MPa·√m along the grain) beats oak (0.41), and no ash value exists. Ranked by hardness, oak (60 MPa) beats ash (59).

## Values

"Derived" means computed here from measured values. "Unconfirmed" means read from a secondary or garbled source.

| Material | Hardness (MPa) | Source | Toughness | Source |
| --- | --- | --- | --- | --- |
| Pine | 25 (red pine, Janka 2,500 N) | Wood Handbook T5-3a | 68 kJ/m³ (red pine) | Wood Handbook T5-3a |
| Oak | 60 (white oak, Janka 6,000 N) | Wood Handbook T5-3a | 102 kJ/m³ (white oak) | Wood Handbook T5-3a |
| Ash wood | 59 (white ash, Janka 5,900 N) | Wood Handbook T5-3a | 115 kJ/m³ (white ash) | Wood Handbook T5-3a |
| Deadwood | 23, derived: pine −7% | Wood Handbook ch. 5, ch. 14; Wilcox 1978 | 17 kJ/m³, derived: pine −75% | Wood Handbook ch. 14; Wilcox 1978 |
| Bark | – | – | 80 MPa (Dirca bark strip, 52–82; upper end, from a notably strong-barked shrub) | Hudson & Graves 2021 |
| Plant fibre | – | – | 700 MPa (nettle single fibre 711 ± 427; flax 345–2,000) | Bodros & Baley 2008; flax review table, unconfirmed |
| Charcoal | 3 (dynamic hardness, 450 °C char) | UNESP study, non-standard method | – | – |
| Flint | 11,200 (1,136–1,155 HV, calculated from mineral content) | Aliyu et al. 2015 | 1.85 (1.63–2.08 chevron notch; 1.71–1.85 indentation) | Domanski & Webb 1992 T1; Nickel & Schmidt 2022 |
| Dolerite | not found | – | 3.0 (Whin Sill 2.96 short rod, 3.28 double torsion) | Atkinson et al. 1981 |
| Fired clay | not found | – | not found | – |
| Copper ore (malachite) | not found (Mohs 3.5–4 only) | Handbook of Mineralogy | – | – |
| Tin ore (cassiterite) | 13,200 (1,239–1,467 HV) | Handbook of Mineralogy | – | – |
| Copper, as cast | 490 (50 HV) | Lechtman 1996 | ≥ 88, annealed; lower bound, too ductile for a valid test | Hohenwarter & Pippan 2012 |
| Tin | about 50 (about 5 HB), unconfirmed | Wikipedia | – | – |
| Bronze (10% Sn), as cast | 950 (97 HV) | Lechtman 1996 | not found; 13–25% elongation as cast, so its edge dents rather than cracks | CuSn10-C and C90500 datasheets |

- Dolerite density is 2,890 kg/m³ (dry bulk, average of 224 samples; Britannica, Rock: physical properties).
- Deadwood is pine at 4% mass loss from brown rot, the level where both losses were measured. Decay costs toughness first and fastest (6% to over 50% lost at 1% mass loss) and hardness least (Wood Handbook ch. 5 p. 5-44, ch. 14 p. 14-6). The losses come from a reconstruction of Wilcox 1978's table: toughness −57% at 1% mass loss and −75% at 4%; hardness −7% at 4% and −21% at 8%.
- Copper and bronze are as cast, since parts come out of a mold. Cold hammering raises copper to 85–144 HV and Cu-10Sn to 230–286 HV (Lechtman 1996). Real Bronze Age axe edges were hammered to about 170–230 HV.
- Wood impact bending (drop height to failure, 12% moisture) ranks the woods the same way as work to maximum load: ash 1,090 mm, oak 940, red pine 660 (Wood Handbook T5-3a).
- The American species (red pine, white oak, white ash) stand in for Scots pine and European oak and ash, which are not in the Wood Handbook.

### Why dolerite, not granite

Fieldstone is dolerite (diabase). Granite looks like the obvious fieldstone, but it would make a useless axe head:

- Its fracture toughness, 1.53–1.74 MPa·√m (Atkinson et al. 1981), is level with flint's.
- It is softer than flint: 850 HV against about 1,150.
- Its coarse grain and mica make it worse still in practice. Its abrasion loss is 27–49%, against 10–17% for basalt (Pavement Interactive, table 2).
- No experiment uses granite as an axe stone.

Neolithic ground axes and adzes were made from fine-grained tough rocks. Baltic diabase erratics were among them (Elburg et al. 2015).

## Formulas

### Head

Edge strength σ_edge = min(H / 3, K_IC / √(π·a)):

- H / 3 is the denting stress (Tabor's relation between indentation hardness and yield strength).
- K_IC / √(π·a) is the cracking stress from a flaw of size *a* (linear fracture mechanics).
- a = 0.1 mm for every material.

Head speed ∝ σ_edge, and head life ∝ σ_edge². Relative to flint:

| Head | H / 3 (MPa) | K_IC / √(πa) (MPa) | σ_edge (MPa) | Limited by | Speed | Life |
| --- | --- | --- | --- | --- | --- | --- |
| Flint | 3,733 | 104 | 104 | cracking | 1 | 1 |
| Copper, as cast | 163 | ≥ 4,965 | 163 | denting | 1.56 | 2.4 |
| Dolerite | not found | 169 | 169 | cracking | 1.62 | 2.6 |
| Bronze, as cast | 317 | not found | 317 | denting | 3.03 | 9.2 |

- Every stone is crack-limited, so its hardness doesn't enter the formula, and the missing dolerite hardness doesn't matter.
- Every metal is dent-limited, so its exact toughness doesn't matter either. As-cast bronze stays dent-limited for any K_IC above 5.6 MPa·√m. A metal that stretches 13–25% before breaking has far more than that, so the missing bronze K_IC doesn't matter.
- Speed exponent 1 puts bronze at 3× flint. That is consistent with felling experiments:
  - Bronze axes cut level with steel (Mathieu & Meyer 1997).
  - Steel cuts 2–5× faster than stone (Elburg et al. 2015; Saraydar & Shimada 1971; New Guinea field data).
- Life exponent 2 makes bronze last 9× flint. Bronze axes chop for hours with barely any edge loss:
  - Roberts & Ottaway 2003: 4 hours on hazel.
  - A replica: first dent after 2 hours, and 0.7 g lost over 19.5 hours.
  - Flaked flint axes snapped.
  - Bronze needs resharpening less often than copper (Kienlin & Ottaway 1998, secondhand).
- Pure copper is probably tougher than bronze. This is inferred from its ductility; no measured bronze K_IC exists. It doesn't change the ranking, because both metals dent long before they crack.
- As-cast copper about equals ground dolerite. Early copper is a recyclable equal of good stone rather than a big jump, as it was historically.

### Handle, binding and whole tool

- Handle life ∝ work to maximum load: ash 1.69, oak 1.50, pine 1, deadwood 0.25. Ash leads oak by only 13%.
- Binding life ∝ tensile strength: plant fibre 700 MPa, bark 80 MPa.
  - This is not a like-for-like comparison: a single fibre against a whole bark strip.
  - Raw outer bark, which is what logs give, is poor cordage.
  - Inner bark (lime bast) is a different material: it was a top Neolithic cordage fibre that rivals flax (DITF; Harris et al. 2017).
- Tool life in cycles = 1 / (1/L_head + 1/L_handle + 1/L_binding). Each part wears separately and the wear adds up. Each slot's base life is a constant of the item type, set so that the head counts most; the values are set in the balance pass (roadmap M1.9).

### Worked material

Task time on a worked material ∝ (H / H_ref)^(1/3), where H_ref is the softest material the task accepts. Felling oak takes about 1.34× as long as pine.

The direction is a design choice, not a measured result:

- No source shows felling time scaling with Janka hardness. The raw hardness ratio would make oak 2.4× slower.
- Measured species effects are about 30%, in both directions. New Guinea field data has softwood about 30% slower; Mathieu & Meyer report hardwood slower with stone axes, without figures.

The cube root keeps oak slower, at the size of the effects reported.

## Gaps

- No measured values yet:
  - Bronze K_IC.
  - Fired clay at 800–900 °C, for both hardness and toughness.
  - Malachite Vickers hardness.
  - Dolerite Vickers hardness.
  - Bark hardness: Martin & Crist 1968 has values for 19 barks, behind a login.
- Harris et al. 2017 is the like-for-like cordage comparison: it measured flax, lime bast and willow bast strips for strength and toughness. Its numbers were not retrievable.
- Edge angles of stone vs metal axes: not found in any accessible source.

## Sources

- Aliyu, M. et al. 2015. Classification of flints for drill wear potential. EUROCK 2015. https://eprints.whiterose.ac.uk/91594/3/EUROCK%202015%20Full%20Paper%20Classification%20of%20flints%20for%20drill%20wear%20potential.pdf
- Atkinson, B.K., Price, R.H., Dennis, S.M., Meredith, P.G. et al. 1981. Mechanisms of fracture and friction of crustal rock in simulated geologic environments. USGS Open-File Report 81-277, p. 26. https://pubs.usgs.gov/of/1981/0277/report.pdf
- Bodros, E., Baley, C. 2008. Materials Letters 62:2143 (nettle fibre tensile tests). https://hal.archives-ouvertes.fr/hal-00399279
- Britannica. Rock: physical properties (dry bulk density table). https://www.britannica.com/science/rock-geology/Physical-properties
- DITF. Technical textiles in the Neolithic (press release). https://www.ditf.de/en/index/current/press-releases/detail/technical-textiles-in-the-neolithic/
- Domanski, M., Webb, J.A. 1992. Effect of heat treatment on siliceous rocks used in prehistoric lithic technology. Journal of Archaeological Science 19:601–614, table 1.
- Elburg, R., Hein, W., Probst, A., Walter, P. 2015. Field trials in Neolithic woodworking: (re)learning to use Early Neolithic stone adzes. EXARC Journal 2015/2. https://exarc.net/ark:/88735/10196
- Forest Products Laboratory 2010. Wood Handbook, FPL-GTR-190: ch. 5 tables 5-3a and 5-10, p. 5-44; ch. 14 p. 14-6.
- Handbook of Mineralogy: cassiterite, malachite. https://www.handbookofmineralogy.org/
- Harris, S., Haigh, M., Handley, S., Sampson, J. 2017. Material choices for fibre in the Neolithic. Archaeometry 59(3):574–591. https://doi.org/10.1111/arcm.12267
- Hohenwarter, A., Pippan, R. 2012. Materials Science and Engineering A (fracture tests on annealed and deformed copper). https://pmc.ncbi.nlm.nih.gov/articles/PMC3587345
- Hudson, M., Graves, W. 2021. Tensile strength of the bark of Dirca and other species. Journal of the Torrey Botanical Society 149(1). https://doi.org/10.3159/TORREY-D-21-00004.1
- Kienlin, T.L., Ottaway, B.S. 1998. Use-wear experiments on copper and bronze axes. Read secondhand via https://batwep.wordpress.com/
- Lechtman, H. 1996. Arsenic bronze: dirty copper or chosen alloy? Journal of Field Archaeology 23(4):477–514.
- Mathieu, J.R., Meyer, D.A. 1997. Comparing axe heads of stone, bronze, and steel. Journal of Field Archaeology 24:333–351. Conclusions read secondhand.
- Nickel, K.G., Schmidt, P. 2022. Flint indentation fracture toughness, table 1. https://pmc.ncbi.nlm.nih.gov/articles/PMC9718382
- Pavement Interactive. Los Angeles abrasion, table 2. https://pavementinteractive.org/?p=10465
- Roberts, B., Ottaway, B.S. 2003. Socketed axe use experiment. European Journal of Archaeology 6(2). https://arheo.ffzg.unizg.hr/ska/tekstovi/socketed_axes.pdf
- Saraydar, S., Shimada, I. 1971. A quantitative comparison of efficiency between a stone axe and a steel axe. American Antiquity 36. Read secondhand.
- Wilcox, W.W. 1978. Early decay and wood strength (review). Wood and Fiber; table reproduced in USDA FPL-RN-433, https://research.fs.usda.gov/download/treesearch/80992.pdf. https://wfs.swst.org/index.php/wfs/article/view/248
