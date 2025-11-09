# ANNOTATED BIBLIOGRAPHY WRITING PLAN
## Intent-Based Health Interfaces Research

This plan breaks down the annotated bibliography into incremental writing segments, each with a specific LLM prompt. Each segment builds on previous work to ensure continuity and cohesion.

---

## SOURCE SELECTION CRITERIA

Before using any writing prompts, prioritize sources that are:

### Quality Indicators
- **High citation count** (check Google Scholar citations)
- **Published in top-tier venues** (ACM CHI, IEEE, JMIR, Nature Digital Medicine, etc.)
- **Highly cited recent work** (2023-2025 papers with strong early citations)
- **Trending on research platforms** (ResearchGate, Semantic Scholar, Twitter/X academic discussions)
- **Award-winning papers** (Best Paper awards at conferences)
- **Systematic reviews or meta-analyses** (for foundational overview)

### Recency Guidelines
- **Prioritize 2023-2025** for AI, intent-based UX, and interoperability topics
- **2020-2023 acceptable** for established frameworks and standards
- **2019 or earlier only if seminal/foundational** (e.g., Amershi et al. CHI 2019)

### Search Strategy for High-Impact Sources
1. **Google Scholar**: Sort by citations, filter by year (2020+)
2. **Use "Cited by" links**: Find who cited seminal papers
3. **Check conference rankings**: Look for ACM CHI, IEEE VIS, CSCW, DIS
4. **Follow research leaders**: Nielsen Norman Group, JMIR editors' picks, ACM Queue
5. **Use Semantic Scholar's "Highly Influential Citations"** metric
6. **Check Altmetric scores** for popular impact

### For Each Section
- **Section I (Foundational)**: At least 2-3 highly cited (100+ citations) foundational sources
- **Section II (Current Practices)**: Recent industry reports (2024-2025) + case studies
- **Section III (Social/Cultural)**: Mix of high-impact research + authentic patient voices
- **Section IV (Alternative)**: Cutting-edge research (2024-2025) from top venues

---

## PHASE 1: FOUNDATION & FRAMING

### Segment 1.1: Document Header & Legend
**Purpose**: Establish formal structure and source categorization system

**Prompt**:
```
Create a formal header for an annotated bibliography assignment with the following details:
- Student name: [Your Name]
- Date: [Current Date]
- Course: INCD 6003: Inclusive Research Methods
- Instructor: Dr. Gayle Nicoll
- Assignment: Annotated Bibliography

After the header, create a legend explaining source types:
- SPR = Scholarly Peer-Reviewed (book, dissertation, journal article)
- A = Advocacy / Community
- P = Popular Media
- T = Trades / Industry
- G = Government

Use professional academic formatting.
```

**Output**: Header block + Legend (50-100 words)

---

### Segment 1.2: Introduction - Problem Statement
**Purpose**: Establish the research problem and its significance

**Prompt**:
```
Write the opening paragraph (75-120 words) for an annotated bibliography introduction. Begin with this core problem: Despite advances in health data interoperability (EHR systems, imaging databases, bed management), patients and their advocates remain largely excluded from healthcare information flow, resulting in anxiety, information asymmetry, and reduced agency during care experiences. Traditional healthcare interfaces use command-based paradigms (forms, buttons, menus) that assume users know what to ask for and how to navigate institutional systems.

Use an academic but accessible tone. Make the stakes clear: why does this matter for patient care and outcomes?
```

**Output**: Opening paragraph establishing problem (150-200 words)

---

### Segment 1.3: Introduction - Research Question & Context
**Purpose**: Frame the research question and explain timeliness

**Prompt**:
```
Continue the introduction by presenting the research question and explaining why this research is timely. Build directly on the problem statement from the previous paragraph.

Frame the core research question as: "How might we design intent-based interfaces that translate patient goals into actionable insights from interoperable healthcare data systems while maintaining usability, trust, and transparency?"

Explain the significance of AI as the "third UI paradigm" (citing Nielsen) and why established usability heuristics (particularly Nielsen's 10 heuristics) may need adaptation for AI-driven healthcare contexts. Note the unique challenges: high-stakes decisions, stressed users, privacy/ethical constraints, and complex multi-stakeholder systems.

Write 50-100 words that flow naturally from the previous paragraph.
```

**Output**: Research question + context paragraph (150-200 words)

---

### Segment 1.4: Introduction - Scope & Structure
**Purpose**: Define research boundaries and preview organization

**Prompt**:
```
Write the concluding section of the introduction (150-200 words) that defines the research scope and previews the four-section structure. Build on the research question established in the previous paragraphs.

State the scope: This research focuses on patient-facing intent-based interfaces for information access and status awareness during care journeys, using emergency department patient communication as an exemplar case study.

Preview the four sections:
1. Foundational Literature - Establishes core concepts (intent-based UX, usability heuristics, health data interoperability)
2. Current Standard Practices - Reviews existing healthcare interfaces, AI health apps, current interoperability implementations
3. Social and Cultural Implications - Examines patient experiences, equity issues, neurodiversity, trust and ethics
4. Alternative Explorations - Explores experimental approaches, AI orchestration, participatory design

Acknowledge that understanding and terminology may evolve through the literature review process. End with a transition sentence leading into the first section.
```

**Output**: Scope + structure preview (150-200 words)

---

## PHASE 0: SOURCE RESEARCH (Do this before writing)

### Research Template for Each Source

Before writing any annotations, use this research approach for each source:

**Step 1: Initial Search**
```
Search for: [topic keywords from spec.md]
Database: [Google Scholar / PubMed / ACM Digital Library]
Filters: Published 2020+, Sort by citations

Identify top 3-5 candidates based on:
- Citation count (higher is better)
- Publication venue (tier 1 conferences/journals)
- Author credentials (established researchers in field)
- Recency (2023-2025 preferred)
```

**Step 2: Quality Assessment**
```
For each candidate, check:
- Google Scholar citation count: [number]
- Publication venue: [journal/conference name and ranking]
- Semantic Scholar "Highly Influential" score: [if available]
- Altmetric score: [if available]
- Awards: [Best Paper, etc.]

Select highest-quality source that fits section needs.
```

**Step 3: Document Selection Rationale**
```
Record why you chose this source:
- Citations: [count]
- Venue: [name + why it's authoritative]
- Relevance: [how it addresses your research question]
- Impact: [trending/influential/cited by recent work]
```

### Research Workflow
1. Complete source research for ALL sections before writing
2. Document 15-20 high-quality sources with rationales
3. Verify you have the right mix (60-70% SPR, recency, quality)
4. THEN begin writing with Phase 1

---

## PHASE 2: FOUNDATIONAL LITERATURE SECTION

### Segment 2.1: Section I Header & Purpose
**Purpose**: Introduce the Foundational Literature section

**Prompt**:
```
Write a section header and brief introductory statement (2-3 sentences) for "SECTION I: FOUNDATIONAL LITERATURE"

Explain that this section establishes the theoretical and technical foundations across three key domains: intent-based interface design paradigms, usability heuristics for AI systems, and health data interoperability standards. Note that these sources provide the conceptual grounding necessary to understand current practices and future directions.
```

**Output**: Section header + intro (50-75 words)

---

### Segment 2.2: Source Entry Template (Repeat for each source)
**Purpose**: Document individual sources with complete bibliographic information

For each of 4-6 sources in Section I, use this structure:

**Prompt**:
```
Format a complete source entry for the following source:

[Provide: Author(s), Year, Title, Publication, DOI/URL]

Create an APA-formatted citation, followed by:

Search Source & Keywords:
[Document how you found this source, e.g., "Google Scholar: 'intent-based interfaces' AND healthcare → Ding (2024)"]

Abstract: [If scholarly, paste the abstract]
OR
Summary: [If non-scholarly, write a 100-word objective summary of what the source covers]

Do not write the annotation yet - that comes in the next step.
```

**Output**: Citation + Search trail + Abstract/Summary (150-200 words per source)

---

### Segment 2.3: Annotation Writing (Repeat for each source)
**Purpose**: Provide critical analysis of each source

**Prompt**:
```
Write a critical annotation (150-250 words) for the following source:

[Paste: Citation, Abstract/Summary from previous segment]

Address these elements in your annotation:
1. Methodology: What research methods were used? Were users/patients involved? Assess appropriateness.
2. Key contributions: What are the main findings or frameworks? What evidence supports them?
3. Relevance: How does this source connect to intent-based health interfaces, usability heuristics, or healthcare interoperability? Be specific.
4. Limitations: What's missing? What assumptions are made? Who is excluded from the research?
5. Critical analysis: Evaluate the source beyond summary. What are its strengths and weaknesses?

First sentence should identify the source type (e.g., "This recent systematic review...") and main contribution.
Last sentence should note implications for future research or connections to the broader topic.

This is source [X] in the Foundational Literature section, so connect it to establishing core concepts that will be built upon in later sections.
```

**Output**: Critical annotation (150-250 words per source)

---

### Segment 2.4: Section I Synthesis
**Purpose**: Create connections across Foundational Literature sources

**Prompt**:
```
Review the [4-6] sources documented in Section I: Foundational Literature. These sources cover intent-based interface design, usability heuristics, and health data interoperability.

Write a brief synthesis paragraph (100-150 words) that:
1. Identifies 2-3 key themes or patterns across the foundational sources
2. Notes any contradictions or tensions between sources
3. Highlights gaps that remain after reviewing this foundational literature
4. Provides a transition to Section II by noting how understanding foundations is necessary to evaluate current practices

This paragraph should appear at the end of Section I, before Section II begins. Reference specific sources by author and year.
```

**Output**: Synthesis paragraph (100-150 words)

---

## PHASE 3: CURRENT STANDARD PRACTICES SECTION

### Segment 3.1: Section II Header & Purpose
**Purpose**: Introduce Current Standard Practices section with connection to previous section

**Prompt**:
```
Write a section header and introductory statement (2-3 sentences) for "SECTION II: CURRENT STANDARD PRACTICES"

Reference the foundational concepts established in Section I. Explain that this section documents the current state of healthcare interfaces, AI health applications, and interoperability implementations. Note that examining current practices reveals how foundational principles are (or are not) being applied and where gaps exist between theory and practice.
```

**Output**: Section header + intro with backward reference (50-75 words)

---

### Segment 3.2: Source Entries for Section II
**Purpose**: Document 5-7 sources on current practices

Use the same two-step process as Section I:

**Step 1 - Bibliographic Information** (Repeat for each source):
```
Format a complete source entry for the following current practice source:

[Provide: Author(s), Year, Title, Publication, DOI/URL]

Create an APA-formatted citation, followed by:

Search Source & Keywords:
[Document search trail]

Abstract/Summary:
[Paste abstract or write 100-word summary]
```

**Step 2 - Annotation** (Repeat for each source):
```
Write a critical annotation (150-250 words) for this current practice source:

[Paste: Citation, Abstract/Summary]

Address:
1. Methodology: What methods? Were users/patients involved?
2. Current capabilities: What does the source reveal about the state of current healthcare interfaces or AI health apps?
3. Gaps and limitations: Where do current practices fall short? Which usability heuristics are violated or ignored?
4. User experiences: What do we learn about patient or clinician satisfaction and pain points?
5. Relevance to research question: How does this inform our understanding of what intent-based interfaces need to address?

This is source [X] in Current Standard Practices. Connect findings to the foundational concepts from Section I where relevant (e.g., "While Nielsen's heuristics call for visibility of system status, this study found current patient portals...").

End by noting implications for what needs to change or improve.
```

**Output**: 5-7 complete source entries with annotations

---

### Segment 3.3: Section II Synthesis
**Purpose**: Synthesize findings about current state

**Prompt**:
```
Review the [5-7] sources in Section II: Current Standard Practices, which document existing healthcare interfaces, AI health apps, and interoperability implementations.

Write a synthesis paragraph (100-150 words) that:
1. Summarizes the current state: What are the main characteristics and limitations of current practice?
2. Identifies recurring themes in user experiences and system capabilities
3. Notes the gap between foundational principles (Section I) and current implementations (Section II)
4. Raises questions about human impact and equity issues that lead into Section III

Reference specific sources and create a bridge to the next section on social and cultural implications.
```

**Output**: Synthesis paragraph (100-150 words)

---

## PHASE 4: SOCIAL AND CULTURAL IMPLICATIONS SECTION

### Segment 4.1: Section III Header & Purpose
**Purpose**: Introduce Social and Cultural Implications with connections to Sections I & II

**Prompt**:
```
Write a section header and introductory statement (3-4 sentences) for "SECTION III: SOCIAL AND CULTURAL IMPLICATIONS"

Reference the gap identified between foundational principles (Section I) and current practices (Section II). Explain that this section examines who is affected by current healthcare technology limitations, exploring patient experiences, equity issues, trust concerns, and accessibility challenges. Note that understanding these human impacts is essential for designing intent-based interfaces that serve all users equitably.
```

**Output**: Section header + intro with backward references (75-100 words)

---

### Segment 4.2: Source Entries for Section III
**Purpose**: Document 4-6 sources on social/cultural implications

Use the two-step process:

**Step 1 - Bibliographic Information** (Repeat for each source):
```
Format a complete source entry for the following social/cultural implications source:

[Provide: Author(s), Year, Title, Publication, DOI/URL]

Create an APA-formatted citation, followed by:

Search Source & Keywords:
[Document search trail]

Abstract/Summary:
[Paste abstract or write 100-word summary]

Note the source type (SPR, A, P, etc.) - advocacy and patient perspective sources are particularly valuable in this section.
```

**Step 2 - Annotation** (Repeat for each source):
```
Write a critical annotation (150-175 words) for this social/cultural implications source:

[Paste: Citation, Abstract/Summary, Source Type]

Address:
1. Perspective: Whose voice/experience does this source represent? Were affected communities involved in the research?
2. Key insights: What does this reveal about patient experiences, equity issues, trust, accessibility, or ethical concerns?
3. Impact: What are the consequences of current technology limitations for specific populations?
4. Relevance: How does this inform requirements for intent-based health interfaces?
5. Critical analysis: What's missing? Are solutions proposed? Are they realistic?

Center patient/user experiences and voices in your analysis. If this is advocacy or popular media (A, P), note how lived experience perspectives complement scholarly research.

Connect to findings from Sections I and II where relevant (e.g., "The usability heuristics reviewed in Section I emphasize user control, yet this patient advocacy piece reveals...").

End by noting implications for equitable design of AI-driven health interfaces.
```

**Output**: 4-6 complete source entries with annotations

---

### Segment 4.3: Section III Synthesis
**Purpose**: Synthesize human impact findings

**Prompt**:
```
Review the [4-6] sources in Section III: Social and Cultural Implications, which examine patient experiences, equity, trust, accessibility, and ethics.

Write a synthesis paragraph (100-150 words) that:
1. Identifies the key human impacts and equity concerns revealed across sources
2. Notes which populations are most affected by current technology limitations
3. Summarizes requirements for intent-based interfaces to address these concerns (e.g., trust, transparency, accessibility)
4. Creates a bridge to Section IV by noting that addressing these challenges requires innovative approaches beyond current standards

Reference specific sources, particularly any patient/advocacy voices. Create urgency around the need for alternative explorations.
```

**Output**: Synthesis paragraph (100-150 words)

---

## PHASE 5: ALTERNATIVE EXPLORATIONS SECTION

### Segment 5.1: Section IV Header & Purpose
**Purpose**: Introduce Alternative Explorations with full context from previous sections

**Prompt**:
```
Write a section header and introductory statement (3-4 sentences) for "SECTION IV: ALTERNATIVE EXPLORATIONS"

Create a narrative thread: Section I established foundations, Section II revealed gaps in current practice, Section III highlighted human impacts and equity concerns. Now explain that this section surveys experimental approaches, emerging technologies, and boundary-pushing research that offer pathways beyond current limitations. Note that these sources explore AI orchestration, participatory design, and novel interaction paradigms.
```

**Output**: Section header + intro with full backward narrative (75-100 words)

---

### Segment 5.2: Source Entries for Section IV
**Purpose**: Document 4-6 sources on experimental/alternative approaches

Use the two-step process:

**Step 1 - Bibliographic Information** (Repeat for each source):
```
Format a complete source entry for the following alternative explorations source:

[Provide: Author(s), Year, Title, Publication, DOI/URL]

Create an APA-formatted citation, followed by:

Search Source & Keywords:
[Document search trail]

Abstract/Summary:
[Paste abstract or write 100-word summary]
```

**Step 2 - Annotation** (Repeat for each source):
```
Write a critical annotation (150-250 words) for this alternative explorations source:

[Paste: Citation, Abstract/Summary]

Address:
1. Innovation: What makes this approach "alternative"? How does it depart from current standards?
2. Methodology: What experimental methods are used? Is there participatory/co-design with patients?
3. Potential: How could this approach address the gaps and equity concerns identified in Sections II and III?
4. Feasibility: What are the implementation challenges? Is this scalable?
5. Alignment: Does this approach align with foundational principles from Section I (usability heuristics, interoperability)?

This is source [X] in Alternative Explorations. Explicitly connect to earlier sections (e.g., "Unlike the AI health apps reviewed in Section II, this experimental interface...", "This co-design approach directly addresses the trust concerns raised in Section III...").

End by noting how this contributes to envisioning future intent-based health interfaces.
```

**Output**: 4-6 complete source entries with annotations

---

### Segment 5.3: Section IV Synthesis
**Purpose**: Synthesize alternative approaches and their potential

**Prompt**:
```
Review the [4-6] sources in Section IV: Alternative Explorations, which examine experimental approaches, AI orchestration, participatory design, and novel paradigms.

Write a synthesis paragraph (100-150 words) that:
1. Identifies the most promising alternative approaches across sources
2. Notes common themes in experimental methods (e.g., participatory design, multi-modal interaction)
3. Assesses which approaches best address the gaps and equity concerns from earlier sections
4. Summarizes what these alternatives suggest about future directions for intent-based health interfaces

Reference specific sources and create forward momentum toward the conclusion. This synthesis should feel like it's building toward resolution of the research question.
```

**Output**: Synthesis paragraph (100-150 words)

---

## PHASE 6: CONCLUSION & INTEGRATION

### Segment 6.1: Cross-Section Synthesis
**Purpose**: Weave all four sections together into a coherent narrative

**Prompt**:
```
Write a concluding synthesis (200-250 words) that integrates findings across all four sections of the annotated bibliography.

Structure the synthesis as follows:

Paragraph 1: Summarize the journey through the literature. Start with how Section I established foundational concepts (intent-based design, usability heuristics, interoperability). Note how Section II revealed gaps between these principles and current healthcare interface practices. Reference how Section III exposed the human impact of these gaps, particularly for equity and accessibility. Conclude by noting how Section IV presented experimental approaches that offer paths forward.

Paragraph 2: Address the research question: "How might we design intent-based interfaces that translate patient goals into actionable insights from interoperable healthcare data systems while maintaining usability, trust, and transparency?" Synthesize what the literature suggests about requirements, challenges, and opportunities. Note key themes that cut across sections (e.g., need for participatory design, importance of transparency, challenges of interoperability).

Final sentence: Acknowledge how your understanding has evolved through the literature review process and note promising directions for future research.

Reference 4-6 specific sources from across all sections to demonstrate integration.
```

**Output**: Integrative conclusion (200-250 words)

---

### Segment 6.2: Final Review & Cohesion Check
**Purpose**: Ensure all elements work together seamlessly

**Prompt**:
```
Review the complete annotated bibliography draft, including:
- Introduction (3 segments)
- Section I: Foundational Literature (header + [4-6] sources + synthesis)
- Section II: Current Standard Practices (header + [5-7] sources + synthesis)
- Section III: Social and Cultural Implications (header + [4-6] sources + synthesis)
- Section IV: Alternative Explorations (header + [4-6] sources + synthesis)
- Conclusion (cross-section synthesis)

Check for:
1. Narrative continuity: Does each section build logically on the previous?
2. Consistent tone: Is the academic voice maintained throughout?
3. Thread integration: Are all narrative threads resolved in the conclusion?
4. Source connections: Are cross-references between sections present and meaningful?
5. Research question: Is it clear how the literature addresses the core question?

Identify any disconnects, abrupt transitions, or abandoned threads. Suggest 2-3 specific edits to strengthen cohesion, such as:
- Adding transition sentences between sections
- Strengthening cross-references to earlier sources
- Ensuring synthesis paragraphs build on each other
- Verifying the conclusion addresses all major themes
```

**Output**: Review notes with specific cohesion recommendations

---

## WRITING SEQUENCE SUMMARY

**Total Segments**: 22+ (depending on number of sources)

**Phase 1 (Foundation)**: 4 segments
- Header/Legend → Problem Statement → Research Question → Scope/Structure

**Phase 2 (Section I)**: 1 header + 2 steps × 4-6 sources + 1 synthesis = 11-15 segments

**Phase 3 (Section II)**: 1 header + 2 steps × 5-7 sources + 1 synthesis = 13-17 segments

**Phase 4 (Section III)**: 1 header + 2 steps × 4-6 sources + 1 synthesis = 11-15 segments

**Phase 5 (Section IV)**: 1 header + 2 steps × 4-6 sources + 1 synthesis = 11-15 segments

**Phase 6 (Conclusion)**: 2 segments
- Cross-section synthesis → Cohesion review

---

## EDITORIAL BEST PRACTICES

### Consistency Checkers
- Use the same annotation structure for all sources (methodology → findings → relevance → limitations → critical analysis)
- Maintain consistent citation format (APA 7th edition)
- Keep source type indicators (SPR, A, P, T, G) consistent
- Ensure all section syntheses follow similar structure (themes → gaps → bridge to next section)

### Continuity Markers
- Each section header should reference previous section(s)
- Each synthesis paragraph should bridge to the next section
- Annotations should cross-reference earlier sources where relevant
- Conclusion should reference all four sections explicitly

### Incremental Development
- Complete each segment before moving to the next
- After every 3-5 sources, review for connections and patterns
- After each section, read the synthesis to ensure it captures the section's contribution
- Before writing conclusion, reread all section syntheses

### Tone Management
- Maintain academic but accessible language throughout
- Keep critical analysis consistent (neither overly harsh nor uncritically accepting)
- Balance technical terminology with clear explanations
- Ensure patient/user-centered language in Section III

---

## ITERATION CHECKPOINTS

After completing each phase, verify:

**After Phase 1**: Does the introduction clearly establish problem, question, scope, and structure?

**After Phase 2**: Do foundational sources establish the necessary conceptual framework? Are key terms defined?

**After Phase 3**: Is the gap between theory and practice clearly documented? Do current practice sources show what needs improvement?

**After Phase 4**: Are human impacts and equity concerns foregrounded? Are patient voices included?

**After Phase 5**: Do alternative approaches address earlier gaps? Is there a sense of forward momentum?

**After Phase 6**: Does the conclusion tie everything together? Are all narrative threads resolved?

---

## FINAL ASSEMBLY CHECKLIST

- [ ] Header with all required information
- [ ] Legend defining source types
- [ ] Complete introduction (200-250 words)
- [ ] Section I: 4-6 sources with annotations + synthesis
- [ ] Section II: 5-7 sources with annotations + synthesis
- [ ] Section III: 4-6 sources with annotations + synthesis
- [ ] Section IV: 4-6 sources with annotations + synthesis
- [ ] Integrative conclusion (200-275 words)
- [ ] Total: 15-20 sources
- [ ] Source mix: ~60-70% SPR, ~20-30% T, ~10-20% A/P/G
- [ ] All citations in APA format
- [ ] All search trails documented
- [ ] All annotations 170-220 words
- [ ] Cross-references between sections present
- [ ] Narrative flows from introduction through conclusion
- [ ] Research question addressed in conclusion
- [ ] No disconnected or abandoned threads
