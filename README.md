# LocalHost: Present Worlds, Possible Worlds

![Speculative Hong Kong in 2126: concept image for the proposal](futuristic-hk-world.png)

Private working repository for a software-based cultural artwork proposal to the [LocalHost Hong Kong open call](https://localhost-hk.xyz/). The image above is concept art generated for this proposal. It is not a LocalHost LoRA output, a claim about the dataset, or a final production scene.

## Submission at a glance

- **Working title:** *Present Worlds, Possible Worlds*
- **Requested budget:** HK$80,000, covering artist research and production, model experimentation, software, compute, web development and delivery.
- **Core form:** an accessible browser-based visual world and companion video sequence.
- **Optional extension:** AR may be considered after the research phase if it fits the artistic direction and remaining budget.
- **Proposal draft:** [`Dec2026Proposal/Proposal.md`](Dec2026Proposal/Proposal.md)
- **CVs:** [`CV/`](CV/)
- **Portfolio materials:** [`Portfolio/`](Portfolio/)

The project brief supplied for this proposal describes a five-page PDF proposal with CVs and portfolio materials, submitted to [admin@localhost-hk.xyz](mailto:admin@localhost-hk.xyz). It says selected artists must meaningfully incorporate at least one LocalHost LoRA, and describes three commissions: one international and two local Hong Kong. Confirm the current deadline, eligibility, page limit, access, rights and delivery terms before submission. The current proposal is a Markdown draft, not the final PDF.

## Proposal (TL;DR)

The project constructs a visual ontology for Hong Kong at two temporal states: present and speculative future. Present-world nodes can be populated from LocalHost materials and selected public references, subject to access and verification. Future-world nodes begin unpopulated because no Hong Kong-specific future dataset or established schema exists. The difference between the two states guides what is researched, inferred and artistically invented. The ontology is a diagnostic instrument; Nancy Lokos leads artistic direction that gives visual form to what the schema cannot hold.

The initial LocalHost LoRA can anchor studies of the present. A future-specific LoRA cannot be trained on authentic images of a future that does not exist. If weight adaptation proves useful, the team will create a small synthetic reference set using ontology-constrained prompts, then select and artistically edit it for further tests. The alternative is prompt-led production with artist direction. Comparative tests will guide the choice.

## Cultural focus, central idea and questions

The project explores everyday neighbourhood food culture: exchanges, routines and small acts of care around buying, preparing and sharing food. A market or street-side food scene can show how work schedules, trust, informal agreements, weather and shared space shape an encounter. The first scene will be selected against actual LocalHost coverage; if the dataset does not support a market scene, the team will choose another culturally specific scene present in the material.

**Central idea:** a dataset can preserve recognisable features of Hong Kong while leaving the relationships that give them meaning unclear. The custom ontology will help identify context needed to describe those relationships and maintain consistency between present and future worlds. A detail that fails to appear in generated output is not, by itself, evidence that the detail was absent from the training data.

**Questions for the work:**

- Which aspects of everyday Hong Kong culture are legible in the LocalHost materials, and which need more context?
- What relationships, routines and forms of care are difficult to represent as isolated objects or visual styles?
- How might those relationships continue, change or come under pressure in different futures?
- When a future scene adds technology, who gains convenience, who takes on work, and what cultural practices persist?

**Interpretation:** a future Hong Kong should be imagined through the relationships and everyday practices people carry forward, not only through new infrastructure. Holding a familiar scene steady while changing its conditions lets the artwork show what technology preserves, redistributes or erases. This is an authored interpretation for visitors to question, not a forecast or a single correct future.

## Research and production approach

June Lai is developing a research-to-scene workflow that enriches context with a custom ontology. Lok Wong leads the project’s creative technology and browser experience. Nancy Lokos leads artistic direction, interpreting the ontology’s populated and missing nodes as visual questions and decisions. The workflow describes places, structures, objects, materials, people, activities, relationships, temporal states and environmental conditions. It distinguishes source-supported detail from assumptions, model output and artistic invention, and helps maintain consistency between present and speculative worlds. Missing future nodes are not a defect to conceal: they show where the data ends and artistic intervention begins.

1. Review LocalHost dataset descriptions, LoRA access, coverage, rights and conditions.
2. Select a small set of culturally grounded scenes that can be researched and produced within the commission.
3. Research the scene context and define elements that persist across time, elements that change, and relationships needed for coherence.
4. Test present-scene generation with at least one LocalHost LoRA; compare with and without the LoRA where access permits.
5. Compare prompt-led future production with a small, ontology-constrained synthetic reference set for possible future LoRA adaptation. Treat synthetic imagery as authored material, not evidence about a real future.
6. Produce and edit the browser scenes and companion video, then review whether viewers can read the social relationships and future changes.

The ontology is part of the working method, not a separate public deliverable. The artwork and video are the interpretation and answer. A synthetic smart-city dataset may prompt questions about routine and mobility, but fictional profiles do not stand in for Hong Kong residents.

### Scenario research

- [Monash Scenarios for Future Living](https://www.monash.edu/scenarios-for-future-living/releases/scenarios-for-future-living-emerging-technology-innovation-and-development)
- [SPREAD: Scenarios for Sustainable Lifestyles 2050](https://www.cscp.org/wp-content/uploads/2016/05/Scenarios-for-Sustainanle-Lifestyles_2050.pdf)
- [Analysis of a synthetic smart-city citizen dataset](https://medium.com/@Khairattheanalyst/futuristic-smart-city-citizen-dataset-analysis-b1560a35adb3)
- [Peter Vistisen, “The Design Fiction Matrix”](https://archive.nordes.org/index.php/n13/article/download/575/543)
- [Cardenas Cordova, Kelly and Rezayan, speculative-design process review](https://www.cambridge.org/core/journals/design-science/article/systematic-literature-review-of-the-speculative-design-process-and-a-proposed-framework-for-speculative-design/DEEE583F28D2A32AA5965BF85608C17A)

These sources inform scenario questions and process. They are not evidence about what Hong Kong residents will do or what Hong Kong will become.

## Proposed outcomes and scope

- A browser-based artwork mapping selected present-day Hong Kong scenes and contrasting possible futures.
- A companion video sequence developed through the research and scene-production workflow.
- Concise interpretive text that distinguishes source material from speculation.
- A documented artistic process and its questions about how Hong Kong is represented through data and AI.

The browser experience and video are the budgeted core. Lok Wong’s experimental AR work is a reference point for possible extension; AR is not assumed in the core scope.

## Team

| Contributor | Role | LinkedIn | GitHub |
|---|---|---|---|
| **Lok Wong** | Project lead and creative technologist | [wonglok831](https://www.linkedin.com/in/wonglok831/) | [wonglok](https://github.com/wonglok) |
| **Nancy Lokos** | Artist and artistic direction | [nancy-lokos](https://www.linkedin.com/in/nancy-lokos/) | [nlokos](https://github.com/nlokos) |
| **June Lai** | Research, scene ontology and video workflow | [junelaiceo](https://www.linkedin.com/in/junelaiceo/) | [june-lai-ceo](https://github.com/june-lai-ceo) |

## Proposed budget

| Work | HK$ |
|---|---:|
| Project leadership and creative technology | 17,000 |
| Artistic research, visual direction and production | 18,000 |
| Research, scene ontology, LoRA adaptation/testing and video workflow development | 17,000 |
| Browser experience development, hosting and launch | 16,000 |
| Software, compute and digital production costs | 6,000 |
| Documentation and accessibility preparation | 3,000 |
| Production contingency | 3,000 |
| **Total** | **80,000** |

## Precedents and project links

- **LocalHost project and dataset context:** [localhost-hk.xyz](https://localhost-hk.xyz/)
- **Open-call post:** [Instagram post](https://www.instagram.com/p/DgpjuOoEpAB/?img_index=1)
- **Lok Wong’s experimental AR version:** [Hong Kong Transformation](https://hongkong-transformation.vercel.app/). Existing work by Lok Wong, cited as an example rather than a promised deliverable.
- **Browser-based time-shift precedent:** [*Kōenji Station, Tokyo*](https://norio.github.io/tokyo-platform/) by **Norio Shimizu**; see the [public repository](https://github.com/norio/tokyo-platform). This is Shimizu’s work, not work by the LocalHost proposal team.
- **Private project repository:** [june-lai-ceo/localhost-hk](https://github.com/june-lai-ceo/localhost-hk).

## CVs and portfolio

- [Nancy Lokos — supplied CV (PDF)](CV/Nancy-Lokos-CV.pdf)
- [Nancy Lokos — CV (Markdown)](CV/Nancy-Lokos-CV.md)
- [Lok Wong — supplied resume (PDF)](CV/Lok-Wong-CV.pdf)
- [Lok Wong — CV (Markdown)](CV/Lok-Wong-CV.md)
- [June Lai — project CV (Markdown)](CV/June-Lai-CV.md)
- [`Portfolio/`](Portfolio/) — reserved for selected materials that contributors approve for this private repository.

The supplied PDFs are included unchanged alongside Markdown versions for review and editing. June’s project CV draws on her public profile and board-work research. Lok Wong’s write invitation has write access and is pending acceptance.
