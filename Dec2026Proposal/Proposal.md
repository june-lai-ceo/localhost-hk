# LocalHost: Present Worlds, Possible Worlds

## Page 1 — The project

### Project summary

*Present Worlds, Possible Worlds* is an artist-led digital artwork that uses the LocalHost dataset to map Hong Kong across present-day scenes and speculative futures. It will combine a browser-based, explorable world with a short video sequence. Visitors will move between paired scenes and see how a place changes when its buildings, technologies, routines or social arrangements change.

The project asks: **What does a dataset make visible about a place, and what relationships does an image leave out?** A generated scene may show a market awning, a street, vegetables and a customer. It may not show who holds an item for someone who is late, who is welcome to pause, or whose work makes the scene possible. We will use these gaps as questions for research and artistic interpretation, not as proof of what the dataset contains.

The team will use at least one LocalHost LoRA, subject to access and usage conditions, to make initial studies of present-day scenes. We will develop a research-based workflow for enriching those scenes with context, defining what belongs in the present and future worlds, and keeping scenes internally consistent. Depending on what initial tests show, the LoRA’s weights may be adapted toward a speculative environment, or the future may be developed through production prompts and artist direction. The project does not assume in advance which approach will work best.

The work will not present a single forecast of Hong Kong. It will stage alternative futures as visual propositions. Each scenario will make a change legible while keeping the human activity at its centre.

### Cultural aspect, central idea and questions

The project will explore everyday neighbourhood food culture: the exchanges, routines and small acts of care around buying, preparing and sharing food. A market or street-side food scene can hold more than its visible stalls and objects. It can show how work schedules, trust, informal agreements, weather and shared space shape a daily encounter. The first selected scenes will depend on what the LocalHost dataset actually covers; if its material does not support a market scene, the team will choose a culturally specific scene that is present in the dataset.

The central idea is that a visual dataset can preserve recognisable features of Hong Kong while leaving the relationships that give them meaning unclear. The project will use a custom ontology to research and specify those contextual elements: who is present, what they are doing, what depends on what, and what social or environmental conditions make the scene possible. The ontology helps us ask what context is missing from our current account of a scene. A difference in a generated image alone will not be treated as proof that something was absent from the training data.

The project asks:

- Which aspects of everyday Hong Kong culture are legible in the LocalHost materials, and which require further contextual research?
- What relationships, routines or forms of care are difficult to represent as isolated objects or visual styles?
- How can those relations continue, change or come under pressure in different future worlds?
- When a future scene adds new technology, who gains convenience, who takes on work, and what forms of cultural life persist?

**Our interpretation is the artwork’s answer:** a future Hong Kong should be imagined through the relationships and everyday practices people carry forward, not only through new infrastructure. By holding familiar scenes steady while changing their conditions, the artwork makes visible what technology preserves, redistributes or erases. It does not offer one correct future; it offers an authored interpretation that visitors can question and compare with their own.

### Proposed format and audience experience

The browser experience will organise a small number of carefully developed scenes as a visual atlas. Visitors can explore each scene, switch between temporal versions and encounter short text that identifies the artistic question behind the change.

A companion video sequence will use framing, gesture, duration and movement to carry relationships that still images may flatten. June Lai is developing the research-to-scene workflow and custom ontology; Nancy Lokos will lead artistic direction, interpreting the ontology’s populated and missing elements as visual questions and decisions. Lok Wong will lead creative technology and the browser experience. The team will apply the workflow to LocalHost materials to guide still and moving images.

The proposed scope and budget cover a polished, accessible browser experience and a companion video sequence. An AR version may be explored during the research phase, building on Lok Wong’s existing experimental work. Whether AR is included in the final production will depend on what the research establishes, the technical and artistic fit, and the remaining budget. This keeps the core artwork achievable within HK$80,000 while allowing the team to assess whether an AR extension would add value.

The following concept images explore how a familiar Hong Kong food setting might be transformed while keeping communal eating, service and intergenerational use in view. They are illustrative direction studies, not LocalHost LoRA outputs or finished artwork.

![Concept study 1: a highly automated future tea restaurant with shared dining, service robots and food delivery systems](images/future-tea-restaurant-concept-01.jpeg)

*Concept study 1 — Future tea restaurant. The image tests how automated service and new spatial systems might coexist with shared dining and familiar food culture.*

![Concept study 2: a neighborhood tea restaurant combining familiar Hong Kong dining with future-facing food systems and robotic assistance](images/future-tea-restaurant-concept-02.jpeg)

*Concept study 2 — Neighborhood tea restaurant. The image considers how everyday and intergenerational dining might persist as food preparation and service change.*

## Page 2 — Research and future scenarios

### From research to possible worlds

The project will draw on research about future living, sustainable lifestyles and speculative design. These sources offer ways to ask how technology and social arrangements could shape daily life. They do not provide evidence about what Hong Kong residents will do or what Hong Kong will become.

### The present/future data gap

The project constructs a visual ontology for Hong Kong in two temporal states: present and speculative future. For the present, LocalHost materials and, subject to access and relevance, public geospatial and open image sources can populate scene elements and relationships. The future state begins with no Hong Kong-specific training set or established visual schema. Its nodes are initially empty. The difference between the populated present and unpopulated future is the generative constraint: it makes visible which future details require research, inference or artistic invention.

| Layer | Present Hong Kong | Speculative future Hong Kong |
|---|---|---|
| Data availability | LocalHost materials and selected public references, subject to verification | No existing Hong Kong-specific future dataset; references and evidence must be developed through research and artistic decisions |
| Model starting point | Existing LocalHost LoRAs can be tested as present-world anchors | No ready-made future Hong Kong LoRA or reference set is assumed |
| Ontology state | Relevant nodes can be populated from available material and contextual research | Nodes begin unpopulated; choices about how to fill, transform or leave them open are part of the artwork |

The ontology is a diagnostic instrument, not the artwork. Its missing nodes identify where current data cannot describe the proposed future. Nancy Lokos will lead the artistic direction that turns those absences into visual propositions: which elements to invent, which relationships to change, and which gaps to leave visible. The artwork is the interpretation of what the schema cannot hold.

The Monash *Scenarios for Future Living* work links emerging technologies to practices of everyday life, while also raising questions about whose expectations and experiences inform technology scenarios. The project will use that tension to ask: **whose routine does a proposed future assume, and whose does it overlook?** ([Monash University](https://www.monash.edu/scenarios-for-future-living/releases/scenarios-for-future-living-emerging-technology-innovation-and-development))

The SPREAD *Scenarios for Sustainable Lifestyles 2050* report offers a way to build different worlds around shared goals while varying how technology is organised and what kinds of human contribution society values. We will adapt this as a prompt for making alternatives, not as a ready-made map of Hong Kong’s future. ([SPREAD report](https://www.cscp.org/wp-content/uploads/2016/05/Scenarios-for-Sustainanle-Lifestyles_2050.pdf))

A published analysis of a synthetic smart-city citizen dataset describes 1,000 fictional profiles with fields such as mobility, time use and household energy, and notes missing income and policy context. These categories may prompt questions about daily routines, but fictional profiles cannot stand in for Hong Kong residents or local evidence. ([Dataset analysis](https://medium.com/@Khairattheanalyst/futuristic-smart-city-citizen-dataset-analysis-b1560a35adb3))

### A scene example: keeping a promise

The following is an **original hypothetical storyboard**, not a documented LocalHost image or a tested model result.

At closing time, a market trader ties a red band around a bunch of choy sum and sets it aside for a regular customer who works late. The video holds on the bundle as a hand reaches toward it.

In one possible future, refrigerated collection compartments keep the vegetables fresh after the trader has gone home. A collection code makes late pickup possible, but the code expires at midnight.

In another, a shared cooling canopy stretches across several stalls. A neighbouring trader stays late and holds the bundle. The customer can ask for more time, but someone must remain at the market.

The camera position stays the same. The red band gives the viewer a point of return. The future difference is carried through gestures, timing and the relationship between trader and customer, as well as through new infrastructure.

This paired scenario helps the team ask what a technological change enables, what it costs and which existing social practices it might preserve or disrupt. It also gives the video workflow a clear production question: what can the audience understand from the image, and what needs to be carried through movement, duration or sequence?

### Design process

The research-to-art process will distinguish four kinds of material:

1. **Observed or documented material:** what the LocalHost dataset and selected local references show.
2. **Assumptions:** familiar ideas about Hong Kong that may enter our readings of a scene.
3. **Signals of change:** developments or pressures that could alter the conditions of daily life.
4. **Artistic invention:** the deliberate leap that creates a possible world.

This distinction helps the work stay clear about what is evidenced and what is imagined. Design-fiction methods support combining evidence, assumptions and imaginative leaps; a recent review of speculative-design processes treats the work as a sequence of selecting, exploring, transforming and provoking questions. Those methods will guide the process, while the project’s Hong Kong scenes and LocalHost model trials remain to be researched and tested. ([Vistisen, “The Design Fiction Matrix”](https://archive.nordes.org/index.php/n13/article/download/575/543); [Cardenas Cordova, Kelly and Rezayan, “A systematic literature review of the speculative design process”](https://www.cambridge.org/core/journals/design-science/article/systematic-literature-review-of-the-speculative-design-process-and-a-proposed-framework-for-speculative-design/DEEE583F28D2A32AA5965BF85608C17A))

## Page 3 — Enriching and keeping the worlds consistent

### Research-enriched scene development

June Lai is developing a workflow to turn research into scenes enriched with custom ontology. In this project, the workflow will help fill contextual gaps between the available LocalHost material and the scenes needed to make a coherent present and future world.

The workflow will:

- Review the LocalHost dataset descriptions and available LoRAs to understand their stated categories, coverage and conditions of use.
- Select a limited set of scenes that can be researched and produced within the commission.
- Identify visible elements such as places, structures, objects, materials, people, activities and environmental conditions.
- Research relationships and actions: who uses or maintains something, where an activity takes place, what blocks or enables movement, and what changes over time.
- Separate source-supported detail from assumptions, model output and artistic invention.
- Define which scene elements carry across time and which change in each future scenario.
- Use those definitions to guide generation, editing, video production and the browser experience.
- Revise the scene definitions when model tests or production reveal contradictions or missing context.

The ontology is a working structure within the production process. It will help artists decide what to show and how elements connect; it is not a separate public deliverable or a claim that a model contains a complete schema. For each selected scene, present-world nodes will be populated from reviewed material, then compared with future-state nodes. The unpopulated or changed nodes will be examined with research and artistic direction. The resulting scene definitions will guide visual generation and production while recording where the team has made an authored leap.

### A scene schema

Each scene will be described through a set of connected dimensions:

| Dimension | What we map |
|---|---|
| **Place and scale** | The wider street, a shopfront, an awning edge or another chosen focus |
| **Geometry and position** | Relative height, distance, orientation, thresholds and routes |
| **Objects and materials** | Structures, street furniture, surfaces, plants, tools and material qualities |
| **People and practices** | Activities, roles, gestures, routines and forms of care or exchange |
| **Relationships** | What is attached to, used by, maintained by or dependent on something else |
| **Time and state** | Time of day, season, duration, current condition and alternative future states |
| **Evidence and authorship** | Whether detail comes from a reference, model output, observation or artistic invention |

The same scene can be considered at more than one level of detail: a street seen from across the road, a stall at human scale, and a close view of a hand, surface or object. The team can then decide what needs to remain visually stable across present and future versions, and what should change to make each scenario legible.

### Model tests and future production

Early tests will compare selected present-scene descriptions and outputs made with and without a LocalHost LoRA, where access and conditions permit. The team will keep key elements of each comparison as consistent as practical, then document which visual features recur, which shift and which intended relationships remain difficult to communicate.

The future-world training question is also part of the artistic method: a future Hong Kong dataset does not already exist, so a future-specific LoRA cannot be trained on authentic future photographs. If weight adaptation is useful, the team will need to create a small synthetic reference set through model generation, ontology-constrained prompts, selection and artistic editing. The ontology provides the combinatorial constraint; the synthetic images become material for further testing, not evidence about a real future. The team will compare this route with prompt-led production using the present-world LoRA and artist direction. The choice will depend on visual coherence, contextual specificity, time, compute and model access.

The results will inform artistic decisions, not claims about the model’s training data. If a gesture does not appear in our trials, that tells us only what we could not elicit under those conditions. It does not establish that the gesture, object or relationship was absent from the underlying dataset.

Possible historical scenes may be included if the available material and rights support them. Historical material will not be presented as a complete record, and speculative futures will be clearly distinguished from historical interpretation and present-day references.

### Brief Demo Built for this Proposal 

This brief demo uses a multi-view concept sheet to test how a future tea restaurant might read as a coherent space from different viewpoints. It gives the browser and video exploration a spatial reference for scene continuity; it is an illustrative proposal study, not a finished interactive demo or a LocalHost LoRA output.

![Brief demo concept sheet showing front, back, left, right, ceiling and floor views of a future tea restaurant](images/future-tea-restaurant-demo-views.jpeg)

*Brief demo study — multiple viewpoints of one speculative tea-restaurant scene, for considering spatial continuity across a browser-based experience and video sequence.*

<video controls playsinline preload="metadata" width="100%">
  <source src="media/brief-demo-recording.mov" type="video/quicktime">
  <a href="media/brief-demo-recording.mov">Open or download the brief demo recording</a>.
</video>

*Brief demo recording — screen capture of the proposal demo. [Open or download the video](media/brief-demo-recording.mov) if inline playback is unavailable.*

At a preview, the team will ask viewers what changed between versions, who seems able to act in each scene, and what relationships they could or could not read. The artists will use those responses to refine the sequence and its explanations. The goal is not consensus about the best future. It is an artwork that makes its choices legible and gives the audience room to question them.

Lok Wong has built an experimental AR version for Hong Kong transformation: [hongkong-transformation](https://hongkong-transformation.vercel.app/) and [hongkong-restaurant] (https://hongkong-restaurant-chi.vercel.app/). This existing work offers a point of reference for exploring how a future scene might extend into a viewer’s surroundings. It is a precedent for the team’s discussion, not a promised deliverable. The funded core remains the browser experience and video; AR will be considered after the research phase and included only if it fits the artistic direction and available production resources.

### Example from another repo of a more comprehensive transformation

A relevant precedent is [*Kōenji Station, Tokyo* by Norio Shimizu](https://norio.github.io/tokyo-platform/). Shimizu’s public repository describes it as a first-person browser experience in which visitors walk through Kōenji Station in 2026 and 2126. We cite it as **Shimizu’s existing work**, not as part of this project or work by our team. It demonstrates one way a browser-based artwork can let an audience encounter the same place across different times. ([Project repository](https://github.com/norio/tokyo-platform))

Our work would take a different approach: Hong Kong scenes developed from LocalHost research, context enrichment through custom ontology, and a browser and video experience that lets visitors compare the present with more than one possible future.


## Page 4 — Team, delivery and budget

### Team

**Lok Wong — Project lead and creative technologist**
Lok Wong is a Hong Kong-based creative technologist whose public work includes creative coding, WebGL and interactive 3D. His work includes EffectNode and related tools for browser-based visual production. He will lead the project and guide the browser experience, including how visitors move between present and future scenes. ([Profile and work](https://dev.to/wonglok); [EffectNode](https://github.com/wonglok))

**Nancy Lokos — Artist and artistic direction**
Nancy Lokos is a Hong Kong-based artist, design leader and UX accessibility specialist with experience in art direction, visual identity, illustration and digital product design. She will lead the artistic direction: interpreting the populated and missing ontology nodes, deciding how the data gap becomes a visual proposition, and shaping the image selection, treatment and relationship between present and future scenes. Her accessibility practice will inform how visitors encounter the work. ([LinkedIn profile](https://www.linkedin.com/in/nancy-lokos/); [GitHub](https://github.com/nlokos); [public interview](https://beingneighbourly.com/articles/art-for-arts-sake/); [design leaders panel](https://friends.figma.com/events/details/figma-hong-kong-presents-a-conversation-with-design-leaders-grow-your-design-career/))

**June Lai — Research, scene ontology and video workflow**
June Lai works at the intersection of board oversight, AI governance and systems research. Her research focuses on how complex technical and governance questions can be structured so decision-makers can understand responsibilities, capabilities and controls. For this project, she will bring that research and systems-thinking background to the workflow for developing context-enriched scenes and a custom ontology. She will connect research with scene production, and apply her developing video workflow to the translation of scene relationships into moving images. ([GitHub repository](https://github.com/june-lai-ceo))

### Work plan

The estimated schedule is **16 weeks (four project months)** from award and access to the LocalHost materials and LoRAs. Calendar dates will be set with the commissioning team once the start date and access arrangements are confirmed. Stages 2–5 overlap where useful; each milestone is an internal production checkpoint, not a separate public deliverable.

| Stage | Indicative timeframe | Duration | Work and milestone |
|---|---|---:|---|
| **1. Research and scoping** | Month 1, weeks 1–2 | 2 weeks | Review dataset and LoRA access, rights, categories and scene candidates. **Milestone:** confirm a small scene selection and the references and conditions available for production. |
| **2. Workflow and scene development** | Month 1, weeks 2–4 | 3 weeks | June defines the research-to-scene process and how contextual gaps, assumptions and invention will be recorded; Nancy interprets populated and missing nodes into artistic direction and visual decisions. **Milestone:** agree the scene questions, research boundaries and working process. |
| **3. Scene schema and consistency** | Month 1–2, weeks 3–6 | 4 weeks | Identify present and future elements, relationships and temporal changes needed for coherent scenes. **Milestone:** establish which scene relationships persist, change or remain open in each selected future. |
| **4. Model and visual tests** | Month 2, weeks 5–8 | 4 weeks | Create present-scene studies using a LocalHost LoRA; compare prompt-led future production with a small ontology-constrained synthetic reference set for possible weight adaptation. Review whether the research supports an AR extension, using Lok Wong’s experimental Hong Kong transformation work as a reference point. **Milestone:** choose the production route based on visual tests, access, time and compute. |
| **5. Art and video production** | Month 3–4, weeks 7–14 | 8 weeks | Nancy leads visual direction and scene treatment; June applies the developing video workflow; the team curates and edits material for the companion sequence. **Milestone:** approve the scene set and complete the edited video sequence for integration. |
| **6. Browser experience and launch** | Month 3–4, weeks 9–16 | 8 weeks | Lok Wong builds the interactive presentation; the team refines accessibility and interpretive text, tests the scene transitions and prepares publication. **Milestone:** complete the browser artwork, review it with viewers and publish the artwork and video. |

### Budget

| Item | HK$ |
|---|---:|
| Project leadership and creative technology | 17,000 |
| Artistic research, visual direction and production | 18,000 |
| Research, scene ontology, LoRA adaptation/testing and video workflow development | 17,000 |
| Browser experience development, hosting and launch | 16,000 |
| Software, compute and digital production costs | 6,000 |
| Documentation and accessibility preparation | 3,000 |
| Production contingency | 3,000 |
| **Total** | **80,000** |

The budget funds research and production time alongside the software and compute required for the browser experience and video. Actual software, compute and hosting needs will be confirmed during initial testing. AR is not assumed in the budgeted core; if the research phase indicates a strong artistic and technical case, the team will assess whether a limited AR extension can fit the available resources without compromising the browser and video outcomes.

### Intended outcomes

The commission will produce:

- A browser-based artwork mapping selected present-day Hong Kong scenes and contrasting possible futures.
- A companion video sequence developed through the project’s research and scene-production workflow.
- A concise interpretive layer that helps visitors understand what is grounded in source material and what is speculative.
- A documented account of the artistic process and its questions about how Hong Kong is represented through data and AI.

**Items to confirm before submission:** the call’s exact deliverable and page-count requirements, eligibility, dataset and LoRA access, usage and attribution terms, and hosting expectations. The Tokyo platform is an attributed precedent only; it is not part of the proposed production or work by this team.
