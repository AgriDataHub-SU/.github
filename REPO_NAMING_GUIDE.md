# Repository naming guide · AgriDataHub-SU

A shared naming pattern lets anyone tell **who** a repository belongs to, **what** it's about and **what kind** of work it holds, without opening it.

## The pattern

```
<unit>-<topic>-<type>
```

| Part | What it is | Example |
|---|---|---|
| `unit` | Short code for the department or group (table below) | `soilsci` |
| `topic` | 1–3 words naming the subject: the crop, system, method or question | `ph-mapping` |
| `type` | What the repository is (table below) | `analysis` |

→ `soilsci-ph-mapping-analysis`

## Rules

1. **Lowercase only**, with words separated by **hyphens**. No spaces, underscores or CamelCase.
2. **Keep it short.** Aim for under 40 characters.
3. **Name the subject, not the person.** Write `hort-apple-sunburn-analysis`, not `jsmith-msc-code`. People leave; subjects stay.
4. **Leave out version or status words** such as `final`, `new`, `v2`, `test` or `old`. Use releases and tags for versions.
5. **Add a year only when the work is tied to an event or course**, e.g. `hub-rworkshop-2027-training`.
6. **Spell out abbreviations in the repository description** when the topic uses one, e.g. `ndvi` or `gwas`.
7. **Check the description and topics before you create a repository.** The description is one sentence. Add the department code and subject words as GitHub *topics* too, so search and filters work.

## Unit codes

> ⚠️ **Draft:** confirm these against the Faculty's current list of departments before you publish this guide. Agree codes for institutes, centres and new units with the Hub when you need them.

| Code | Department or group |
|---|---|
| `agecon` | Agricultural Economics |
| `agron` | Agronomy |
| `anisci` | Animal Sciences |
| `conseco` | Conservation Ecology and Entomology |
| `foodsci` | Food Science |
| `forest` | Forest and Wood Science |
| `genetics` | Genetics |
| `hort` | Horticultural Science |
| `plantpath` | Plant Pathology |
| `soilsci` | Soil Science |
| `viti` | Viticulture and Oenology |
| `multi` | Work shared across two or more departments |
| `hub` | Agri-Data Hub resources: templates, training, organisation admin |

For work across departments, use `multi-` and list the departments involved as topics.

## Type suffixes

| Suffix | Use it for |
|---|---|
| `analysis` | Code behind a specific study, paper, thesis or report |
| `pipeline` | A reusable workflow that runs on new data |
| `pkg` | An installable R or Python package, or another software tool |
| `data` | Small, shareable datasets or data-access scripts (**no** sensitive data) |
| `template` | A starter project or boilerplate |
| `training` | Workshop, course or tutorial material |
| `docs` | Documentation-only repositories and guides |
| `app` | Dashboards and interactive apps (e.g. Shiny, Streamlit) |

## Examples

| ✅ Use | ❌ Instead of |
|---|---|
| `viti-canopy-ndvi-pipeline` | `Drone_NDVI_Final_v3` |
| `anisci-dairy-milkyield-analysis` | `thesis-code` |
| `agecon-farmgate-prices-app` | `PricesDashboardNEW` |
| `multi-soil-microbiome-pipeline` | `SoilMicrobiome_Project_2026` |
| `hub-python-intro-training` | `workshop` |
| `hub-research-project-template` | `template-repo-marike` |

## Special repositories

- **`.github`** holds the organisation profile, shared issue and pull-request templates, and community health files.
- **`hub-*`** repositories belong to the Agri-Data Hub and are maintained for everyone.

## Teams

Name GitHub teams after the unit codes so permissions follow the same logic, e.g. `soilsci`, `viti`, `hub-admins`.

## Every repository should have

- [ ] A `README.md` stating the purpose, how to run the code, the data source and its access conditions, and the contact person
- [ ] A `LICENSE` (agree it with your supervisor, PI or partner; MIT or Apache-2.0 for code are common choices)
- [ ] A `CITATION.cff` if the work should be cited
- [ ] A `.gitignore` that keeps raw data, credentials and large outputs out of the repository
- [ ] A one-line description and topics, including the unit code

## Renaming an existing repository

GitHub redirects old repository URLs after a rename, so bringing older repositories in line with this guide is low-risk. Collaborators should still update their local remotes with `git remote set-url`.
