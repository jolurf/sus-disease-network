# SUS disease network · Mapa de doenças do SUS

**Site:** https://jolurf.github.io/sus-disease-network/ (English, with a PT button) ·
[em português](https://jolurf.github.io/sus-disease-network/?lang=pt)

A disease network built from the outpatient specialty-care records of SUS, Brazil's public health
system (SIA database), for residents of Brazil, 2014–2023. Each node is an ICD-10 category
(3 characters). Two diseases are linked when they appear in the same patient more often than chance
explains. On the site you can switch the population (all, sex, age at event, region, race/skin
colour), search for a disease by code or name in English or Portuguese, hide the links explained by
age and sex, and download each graph's tables of diseases and links as CSV. Each disease has its own
link, such as [hypertension among women](https://jolurf.github.io/sus-disease-network/#sexo_F/I10). The page
[How the map is made](https://jolurf.github.io/sus-disease-network/method.html) explains the method
in plain language.

> **Preliminary version.** Results have not been peer reviewed and sensitivity analyses are under
> way; numbers may change. Association in administrative records is not causation.

**In numbers (all patients):** 174.8 million patients went through the identity audit, and
67.4 million of them have at least one disease code. The graph has 1,435 diseases, 102,244 links,
25,164 links with a temporal direction, and 11 to 13 communities depending on the algorithm's seed
(see Communities).

## Methods

### Source
- **Database:** public microdata from the SUS Outpatient Information System (SIA/SUS), DATASUS.
- **Period:** care delivered from 2014 to 2023. The years 2012 and 2013 serve only to recognise
  diseases the patient already had before the period (washout).
- **Identity:** patients are recognised by an **encrypted unique identifier** present in the public
  microdata.
- **Diagnoses:** from the BPA-I (individual outpatient production form) and the **APAC**
  authorisations (high-cost medicines, chemotherapy, radiotherapy and other procedures), linked to
  the patient by the same identifier.
- **Not included:** the aggregated outpatient records (PA), which do not identify the patient.
- **Republished months:** from May 2023 to February 2024, DATASUS keeps, for MG, RJ and SP, both the
  old monthly file and its republication split into parts. Only the republication is used. The
  October 2026 version of this site counted those months twice (6% of records), which barely changed
  the links (15 entered and 13 left, out of 102 thousand).

### Patient inclusion criteria
1. **Consistent identifier:** it passes a quality audit. Identifiers that show signs of belonging to
   more than one person are removed, because mixing two people would create false links.
2. **Plausible demographic data**, after removing values that systems use as default filler.
3. **Residence inside the study area:** the municipality of residence is the most frequent one in
   the patient's records.
4. **At least one disease code in the period.**

Exclusion for inconsistency is more common among patients with many records: 0.8% of those with
1 record and 10.5% of those with 100 or more. Patients with heavy multimorbidity are somewhat
under-represented.

### What counts as a disease
- **Unit:** the 3-character ICD-10 category (e.g. `I10`, hypertension).
- **Excluded:** symptoms (R), external causes (V–Y), factors influencing contact with health
  services (Z) and special codes (U).
- **Also excluded:** `A00` (cholera) and `A01` (typhoid and paratyphoid fevers). They are the first
  codes in the table and appear as default filler, mainly in pathology exams, which started to
  require an ICD code in 2018 (Ordinance SAS 643/2018).
- **First occurrence:** the month of the first SIA record of the disease. It is the first record,
  not disease onset.

### Links between diseases
For each pair of diseases with at least 100 patients each:

| measure | what it says |
|---|---|
| **RR** | ratio between the patients observed with both diseases and the number expected if they were independent (Garwood CI) |
| **φ** | correlation between having one and having the other; the weight used to draw and group |
| **test** | Fisher's exact test, with Benjamini–Hochberg correction at 1% over **all** possible pairs |

With tens of millions of patients, almost every pair is significant. A link is therefore kept only if:
- the **lower limit of the RR confidence interval is above 1**;
- **at least 20 patients** have both diseases.

Each link is also compared with what is expected by age group (5 years) × sex (indirect
standardisation). A column flags the links explained only by both diseases being common at the same
age. In the all-patients graph they are 13,358 of the 102,244 links. The site can hide them; positions,
communities, bridge measures and directions are still calculated with all links.

**Service artefact.** A link is removed from the map when it is a coding pattern of a few facilities.
Both conditions must hold:
1. more than half of the pair's patients came from the 3 facilities (CNES) that record it most often;
2. outside those facilities, the upper limit of the RR confidence interval is below 1.25, that is,
   the association disappears.

Scarce data outside the 3 facilities is not enough to remove the link. This protects diseases treated
in referral centres. The rule removes 1,824 links (1.75%), and one documented manual exclusion
(C40 × G46) covers a pattern spread across several physiotherapy services.

### Temporal direction
- **Who counts:** patients who had both diseases first recorded **1 to 60 months** apart.
- **Test:** compares how many had each order (binomial test, Benjamini–Hochberg correction).
- **What gives no direction:** diseases recorded in the same month, and diseases already present in
  2012–2013 (prevalent).

### Communities and bridges
- **Communities:** Leiden algorithm with Newman modularity (resolution γ = 1), weighted by φ.
- **Community names:** in the all-patients graph, each name was given by hand after reading the diseases
  of the group. It is a summary, not a clinical classification. In the other graphs, a group takes the name
  only if it shares at least half of its diseases with the overall group (Jaccard index, over the diseases
  present in both graphs) and keeps a key disease from every area in the name. Otherwise it shows the codes
  of its 3 central diseases.
- **Stability:** the partition varies with the algorithm's seed. In the all-patients graph, two seeds
  agree on average with ARI 0.77 at γ = 1, and the number of communities lies between 11 and 13. Read
  the large communities as stable and the small ones as indicative; the exact number of communities
  is not a result.
- **Bridges:** betweenness with distance 1/φ, and Guimerà–Amaral participation (how evenly a disease's
  links are spread across communities).
- **Trigger ↔ outcome:** from −1 (only starts trajectories) to +1 (only ends them).

### Populations (strata)
- The patient's **sex**, **race/skin colour** and **region of residence** (from the most frequent state).
- **Age group by age at event** (0–17, 18–39, 40–59, 60–79, 80+). Each disease enters the group in
  which it was first recorded, so a patient can contribute to more than one group, with the diseases
  of each stage of life.
- Race/skin colour follows the Brazilian record categories: White (*Branca*), Black (*Preta*), Brown
  (*Parda*), Asian (*Amarela*) and Indigenous (*Indígena*).

### Limits
- SIA is **specialty care**. Primary care is not in it, so diabetes and hypertension tend to appear
  late, often already with the complication.
- A person with more than one identifier becomes two people, which weakens links.
- **ICD coverage varies by region:** about 23% of patients in the North have a disease code, against
  31% in the Southeast. A sparser regional network may reflect recording, not epidemiology.
- The race/skin colour category **"Asian" (*Amarela*)** is over-recorded in SIA (up to 17% of records
  in some months, against about 1% of the population) and should not be read at face value.
- Residual codes (I98, I97, N39, C80) appear as bridges because they are generic, not necessarily
  because of a clinical role.

## Published data
- **Aggregated counts only:** no row corresponds to a person.
- Diseases have at least 100 patients, and links at least 20 patients with both diseases.
- `tables/<graph>_diseases.csv`: ICD-10 code, name in English and Portuguese, chapter, community,
  community name (empty when the group has none), patients, prevalence per 1,000, degree, betweenness, participation and trigger/outcome index.
- `tables/<graph>_links.csv`: pair of codes, patients with both, RR with CI, φ, standardised RR,
  adjusted p and the "explained by age and sex" flag. Decimals are rounded to 5 significant digits.
- `<graph>` keeps the Portuguese identifiers used in links to the site: `geral` (all), `sexo_F`,
  `sexo_M`, `idade_*` (age), `regiao_*` (region) and `raca_*` (race/skin colour).

**Disease names.** English: *ICD-10 Version 2019*, © World Health Organization
(https://icd.who.int/browse10/2019/en), reproduced verbatim (A90, A91 and I84
from the 2010 version, B59 from 2016). Portuguese: CID-10, DATASUS.

## Running locally
The site loads its data with `fetch`, so it needs a server:

```bash
python -m http.server 8000   # then open http://localhost:8000
```

## How to cite
Freitas JLR. *SUS disease network* [dataset]. https://jolurf.github.io/sus-disease-network/
(preliminary version; please add the date you accessed it). The same reference is in
[`CITATION.cff`](CITATION.cff), which GitHub reads in "Cite this repository".

## References
- Hidalgo CA et al. A dynamic network approach for the study of human phenotypes.
  *PLoS Comput Biol* 2009;5:e1000353.
- Jensen AB et al. Temporal disease trajectories condensed from population-wide registry data
  covering 6.2 million patients. *Nat Commun* 2014;5:4022.
- Traag VA, Waltman L, van Eck NJ. From Louvain to Leiden: guaranteeing well-connected
  communities. *Sci Rep* 2019;9:5233.

---

*Português.* Rede de doenças construída a partir dos registros ambulatoriais especializados do SUS
(SIA), residentes no Brasil, 2014–2023, com categorias da CID-10 de 3 caracteres e recortes por sexo,
idade no evento, região e raça/cor. O site tem botão PT, e o método completo em português está em
[Como o mapa é feito](https://jolurf.github.io/sus-disease-network/metodo.html). Só contagens
agregadas. Versão preliminar, ainda não revisada por pares.
