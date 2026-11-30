# SCAMPER

This repository uses SCAMPER to generate and evaluate business concepts. SCAMPER is a structured way to create variations on an existing product, service, process, or business model. It is a divergent-thinking tool, not evidence that an idea has demand.

## SCAMPER methodology

| Letter | Prompt | Questions to ask |
| --- | --- | --- |
| **S** | Substitute | What component, material, channel, person, or step could be replaced? What changes in cost or outcome? |
| **C** | Combine | What products, steps, capabilities, or needs could be combined to create a more useful offer? |
| **A** | Adapt | What solution or behavior from another industry or context could be adapted? |
| **M** | Modify, magnify, or minify | What could change in form, frequency, scale, speed, or emphasis? What if it were much smaller, simpler, or more prominent? |
| **P** | Put to another use | Who else could use this? Could an asset, capability, or byproduct solve another problem? |
| **E** | Eliminate | What feature, step, friction, or assumption could be removed? What is the smallest useful version? |
| **R** | Reverse or rearrange | What if the order, direction, ownership, or roles were reversed or rearranged? |

Some versions treat “magnify/minify” as part of Modify and use either Reverse or Rearrange for R. These are useful variations, not additional required steps.

### Repeatable workflow for future agents

1. **Frame the challenge:** state a specific customer, problem, and desired outcome. Prefer “How might [customer] achieve [outcome] despite [constraint]?”
2. **Pick a concrete starting point:** an existing product, service, workflow, customer behavior, or business model. Record what it does today and for whom.
3. **Generate alternatives:** work through S, C, A, M, P, E, and R separately. Ask several questions per prompt and capture ideas without judging them prematurely.
4. **Make concepts concrete:** for each promising direction, describe the customer, problem, offer, SCAMPER move, and expected value. Combine prompts only when the combination improves the concept.
5. **Screen, do not overclaim:** compare customer value, feasibility, differentiation, and potential business model. Mark assumptions and distinguish known facts from hypotheses.
6. **Test the riskiest assumption:** propose interviews, a small manual pilot, or another low-cost experiment. Include execution steps, a plausible monetization path, and a measurable signal that would change the decision.
7. **Document consistently:** add each selected concept as a short one-pager under an industry-specific directory in `ideas/` (for example, `ideas/housing/`). Keep the root README focused on this methodology; treat generated ideas as unvalidated until evidence supports them.

## Illustrative case studies

The examples below are retrospective lenses, not claims that Airbnb or Uber used SCAMPER as their formal ideation process. They show how an observer can use SCAMPER to describe changes to an existing category. Their success does not validate unrelated ideas generated with the same prompts.

### Airbnb: adapting short-term lodging

**Starting point:** travelers generally used hotels or conventional lodging, while residents had underused homes or rooms.

- **Adapt:** apply a marketplace model to short-term stays in private homes.
- **Combine:** pair a place to stay with host-provided local context and a two-sided booking experience.
- **Modify:** expand the accommodation inventory beyond standardized hotel rooms to varied homes and stays.

**Lesson for ideation:** identify a supply source or customer experience that an established category overlooks. Then test trust, safety, supply consistency, and regulation; a clever marketplace framing alone does not solve them.

### Uber: changing how rides are requested and supplied

**Starting point:** urban passengers used street hails, phone dispatch, or traditional taxi services, while drivers supplied rides through existing vehicle capacity.

- **Substitute:** replace much of the phone-dispatch and street-hail request process with app-based matching and payment.
- **Combine:** bring ride request, driver discovery, route visibility, and payment into one mobile workflow.
- **Modify:** make ride supply and demand more responsive through location-aware, on-demand matching.

**Lesson for ideation:** rethink the access and coordination layer around an existing service. Also evaluate labor conditions, safety, licensing, accessibility, and local rules as core design constraints, not afterthoughts.

### Using the case studies responsibly

These analyses are simplified and use SCAMPER as a teaching lens after the fact. They are not comprehensive company histories, proof of causation, or endorsements. When generating new ideas, cite evidence for factual claims, avoid assuming that a famous company's outcome is reproducible, and validate the new concept with its own customers and operating constraints.

## Background and further reading

Robert (Bob) Eberle is credited with organizing the SCAMPER mnemonic; his 1972 article identifies Alex F. Osborn’s earlier idea-spurring questions as a source. Eberle’s *SCAMPER: Games for Imagination Development* is dated 1971 by IMD. SCAMPER builds on earlier questioning techniques organized into a memorable framework.

- [Eberle, “Developing Imagination Through Scamper” (ERIC record)](https://eric.ed.gov/?id=EJ067371)
- [Interaction Design Foundation, SCAMPER ideation method](https://ixdf.org/literature/article/learn-how-to-use-the-best-ideation-methods-scamper)
- [IMD, SCAMPER method and design thinking](https://www.imd.org/blog/innovation/scamper-method-design-thinking/)
- [Designorate, guide to the SCAMPER technique](https://www.designorate.com/a-guide-to-the-scamper-technique-for-creative-thinking/)
