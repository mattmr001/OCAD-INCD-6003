Matthew Marie-Rhodes
 October 30, 2025 
INCD 6003: Inclusive Research Methods
Assignment #3: Annotated Bibliography

Legend SPR = Scholarly Peer-Reviewed (book, dissertation, journal article) 
A = Advocacy / Community 
P = Popular Media 
T = Trades / Industry G = Government

INTRODUCTION
Healthcare is entering a new phase where intent-based design can fundamentally improve how patients and clinicians interact with complex information systems. Rather than simply presenting data, intent-focused interfaces interpret and anticipate user goals, providing actionable insights that support decision-making and streamline workflows. In environments where data is fragmented across devices, apps, and hospital systems, this approach can improve usability, trust, and transparency.
This research examines how intent-based design principles can be applied in healthcare, combining AI orchestration (LangChain / LLM agents) with interoperable standards (FHIR). The goal is to identify design patterns and usability heuristics that enable systems to proactively support user intent, enhancing patient engagement and clinical effectiveness.
The sources are organized into four sections that reflect the structure and diversity of knowledge on this topic. 
Interoperability & Data Systems establishes foundational standards for health data exchange and infrastructure. 
Intent-Based UX & AI Orchestration: examines design principles for AI-driven interfaces and human-AI collaboration. 
Health Tech / Case Studies: explores real-world implementations and strategic trends in AI healthcare applications. 
Neurodiversity & Cognitive Load: addresses inclusive design for diverse cognitive abilities and health literacy considerations.

Disclosure of AI assistance: 
I used Claude (Anthropic) to brainstorm ideas, refine structure, and edit for clarity and concision.

INTEROPERABILITY & DATA SYSTEMS
This section establishes foundational standards for health data exchange and infrastructure. These sources document FHIR implementation, interoperability challenges, and the technical foundation necessary for AI-driven healthcare interfaces to access patient data across fragmented systems.

[SPR] Tabari, P., Costagliola, G., De Rosa, M., & Boeker, M. (2024). State-of-the-art Fast Healthcare Interoperability Resources (FHIR)–based data model and structure implementations: Systematic scoping review. JMIR Medical Informatics, 12, e58445. https://doi.org/10.2196/58445
Search Source & Keywords: PubMed: "FHIR interoperability" AND "healthcare data" → JMIR Medical Informatics 2024
Abstract: FHIR serves as a highly promising interoperability standard for developing real-world health care apps. The implementation of FHIR modeling for electronic health record data facilitates the integration, transmission, and analysis of data while also advancing translational research and phenotyping. Generally, FHIR-based exports of local data repositories improve data interoperability for systems and data warehouses across different settings. However, ongoing efforts to address existing limitations and challenges are essential for the successful implementation and integration of FHIR data models.
Annotation:
Relevancy: Identifies which FHIR resources (Observation, Condition, Patient) intent-based AI systems must access to answer patient queries about their health data
Methods: PRISMA-ScR systematic scoping review across PubMed, Scopus, Web of Science; rigorous multi-database approach
Quality: Comprehensive evidence-based categorization of FHIR data models and usage patterns
Limitations: Technical implementation focus ignores patient-facing applications.


[SPR] Gazzarata, R., Cusano, D., Bolchini, D., Mascia, C., & Sacchi, L. (2024). HL7 Fast Healthcare Interoperability Resources (HL7 FHIR) in digital healthcare ecosystems for chronic disease management: Scoping review. International Journal of Medical Informatics, 189, 105507. https://doi.org/10.1016/j.ijmedinf.2024.105507
Summary: HL7 FHIR is becoming a cornerstone of digital healthcare ecosystems, enabling interoperable, standardized data flows critical for chronic disease management. This review highlights growing adoption in cancer, cardiovascular disease, and diabetes, and warns that references to implementation guides are limited. 
Search Source & Keywords: PubMed: "FHIR" AND "chronic disease" AND "data exchange" → International Journal of Medical Informatics 2024
Annotation:
Relevancy: Shows which chronic conditions have mature FHIR support, critical for AI systems accessing longitudinal patient data across cancer, CVD, and diabetes
Methods: Six-year scoping review (2017-2023) of scientific literature and quantifies FHIR adoption
Quality: Documents Implementation Guide availability by disease type; evidence of FHIR maturation
Limitations: Focuses on institutional digital ecosystems and clinician workflows; does not examine patient perspectives, data access barriers, or whether chronic disease patients can meaningfully access their own interoperable data.


[T] Yoo, J. (2025, January 21). It's time to build: Healthtech infrastructure. Andreessen Horowitz. https://a16z.com/its-time-to-build-healthtech-infrastructure/
Search Source & Keywords: Google: "healthtech infrastructure" AND "interoperability" → a16z website
Summary: Current healthtech systems are aging, fragile, and built on legacy technologies with limited integration capabilities. Opportunities exist to upgrade existing systems or build new infrastructure in emerging areas: clinical interoperability, value-based care, virtual care networks, and novel payment mechanisms. Infrastructure companies represent strongest business models in healthcare technology.
Annotation:
Relevancy: Frames interoperability as business opportunity; market demand exists for systems leveraging interoperable data
Methods: Industry analysis and investment thesis; trend forecasting based on venture capital observations
Quality: Strategic perspective on why interoperability infrastructure matters economically
Limitations: Investor perspective frames trends as market opportunities without examining patient needs.

[G] HL7 International. (2024). FHIR v5.0.0: Fast Healthcare Interoperability Resources. https://www.hl7.org/fhir/overview.html
Search Source & Keywords: Google: "HL7 FHIR documentation" → HL7 official website
Summary: FHIR Release 5 (R5) uses resource-based architecture where common building blocks (Patient, Observation, Condition) combine to satisfy healthcare data use cases. Standard includes modules for foundation, security/privacy, clinical data, medications, diagnostics, workflow, financial transactions, and clinical reasoning.
Annotation:
Relevancy: Establishes FHIR resource architecture that backend systems must query.
Quality: Authoritative technical specification with comprehensive domain coverage
Limitations: Backend focus, does not address patient-facing applications.

SECTION II: INTENT-BASED UX & AI ORCHESTRATION
This section examines design principles for AI-driven intent-based interfaces and human-AI collaboration. These sources extend beyond traditional usability heuristics to address the unique challenges of generative AI systems where users specify goals rather than commands.

[T] Nielsen, J. (2024, March 4). AI: First new UI paradigm in 60 years. Nielsen Norman Group. https://www.nngroup.com/articles/ai-paradigm/
Search Source & Keywords: Google Scholar: "intent-based user interfaces" AND AI → Nielsen Norman Group
Summary: AI represents the third major UI paradigm: "intent-based outcome specification," where users specify desired outcomes rather than step-by-step commands. Follows command-based interfaces (1945-1980s) and graphical user interfaces (1980s-present). Future systems will likely employ hybrid interfaces combining intent-based and command-based elements.
Annotation:
Relevancy: Defines "intent-based outcome specification" as distinct interaction model; establishes conceptual foundation for research question
Methods: Analytical expert analysis
Quality: Conceptual framing from established usability authority
Limitations: Lacks healthcare-specific analysis; does not address high-stakes medical decisions or privacy requirements.

[SPR] Amershi, S., Weld, D., Vorvoreanu, M., Fourney, A., Nushi, B., Collisson, P., Suh, J., Iqbal, S., Bennett, P. N., Inkpen, K., Teevan, J., Kikin-Gil, R., & Horvitz, E. (2019). Guidelines for human-AI interaction. Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems, 1-13. https://doi.org/10.1145/3290605.3300233
Search Source & Keywords: Google Scholar: "usability heuristics" AND "AI interfaces" → ACM Digital Library CHI 2019
Summary: Proposes 18 design guidelines for human-AI interaction, validated through multiple rounds including user study with 49 design practitioners testing against 20 popular AI products. Guidelines cover initial engagement, ongoing interaction, error handling, and long-term use. Results verify guideline relevance across interaction scenarios and reveal research gaps.
Annotation:
Relevancy: Provides evidence-based recommendations for managing user expectations, supporting ambiguity resolution, and system transparency in AI applications
Methods: Iterative guideline development validated through practitioner testing against real AI products
Quality: Rigorous empirical work
Limitations: Validation involved design practitioners, not end users; tested against consumer AI products, not healthcare-specific apps.


[SPR] Weisz, J. D., He, J., Muller, M., Hoefer, G., Miles, R., & Geyer, W. (2024). Design principles for generative AI applications. Proceedings of the 2024 CHI Conference on Human Factors in Computing Systems, Article 501, 1-22. https://doi.org/10.1145/3613904.3642466
Search Source & Keywords: ACM Digital Library: "generative AI" AND "design principles" → CHI 2024
Summary: Six design principles for generative AI applications address unique characteristics: non-deterministic outputs, need for iteration, potential for harmful content. Each principle coupled with strategies for implementation. Developed through literature review, practitioner feedback, validation against real applications, and incorporation into generative AI application designs.
Annotation:
Relevancy: Principles around output verification and iterative refinement relevant for intent-based interfaces.
Methods: Iterative process combining literature review, practitioner feedback, and real-world application validation
Limitations: Focuses on consumer apps, not healthcare-specific apps.


[SPR] Nadarzynski, T., Knights, N., Husbands, D., Graham, C. A., Llewellyn, C. D., Buchanan, T., Pollard, A., Witzel, T. C., Martin, J., Flores-Aranda, J., Anderson, J., Youssef, E., Bayley, J., Harbottle, L., Bailey, J. V., & McCabe, R. (2024). Achieving health equity through conversational AI: A roadmap for design and implementation of inclusive chatbots in healthcare. PLOS Digital Health, 3(5), e0000492. https://doi.org/10.1371/journal.pdig.0000492
Search Source & Keywords: Google Scholar: "conversational AI" AND "healthcare" AND "2024" → PLOS Digital Health
Summary: Developed 10-stage roadmap for reducing bias in conversational AI healthcare chatbots, covering conception/planning through maintenance/termination. Analyzed 17 AI guidelines and conducted consultations with 33 diverse stakeholders (community members, AI designers, health professionals). Emphasizes collaborative approaches and involving patient groups in AI development.
Annotation:
Relevancy: Directly addresses inclusive design in AI healthcare interfaces; emphasizes co-production with underrepresented communities and health equity
Methods: Qualitative approach combining guideline analysis with stakeholder consultations involving diverse community members
Quality: Actionable 10-stage roadmap with explicit attention to equity concerns often absent from sources
Limitations: Roadmap remains conceptual without empirical validation in real healthcare deployments


[SPR] Ding, Z. (2024). Towards intent-based user interfaces: Charting the design space of intent-AI interactions across task types. arXiv preprint, arXiv:2404.18196. https://arxiv.org/abs/2404.18196
Search Source & Keywords: arXiv: "intent-based user interfaces" → IUI 2024 Doctoral Consortium
Summary: Research proposal probing intent-AI interaction across diverse task types: fixed-scope content curation, atomic creative tasks, and complex interdependent tasks. Three-phase study structure: news headline generation, analogy generation, exploratory visual data analysis. Future work focuses on providing suggestions for experienced users expressing broad intents and detailed guidance for novice users iterating on intents.
Annotation:
Relevancy: Recognizes intent-AI interaction varies by task complexity, requiring different interface strategies relevant for healthcare (simple queries vs. complex information needs)
Methods: Doctoral proposal for empirical studies examining three task categories
Quality: Systematically charts design space across task types; acknowledges novice/expert user differences
Limitations: Research proposal without completed empirical validation; does not address high-stakes domains where intent misinterpretation has serious consequences; focus on content curation and creative tasks, not safety-critical healthcare applications


[SPR] Xu, W. (2024). A "User Experience 3.0 (UX 3.0)" paradigm framework: User experience design for human-centered AI systems. arXiv preprint, arXiv:2403.01609. https://arxiv.org/abs/2403.01609
Search Source & Keywords: arXiv: "User Experience 3.0" AND "human-centered AI" → March 2024
Summary: Proposes "UX 3.0" paradigm framework for intelligence era with four categories: ecosystem-based experience, innovation-enabled experience, AI-enabled experience, and human-AI interaction-based experience. Traces UX evolution across three decades to identify gaps in current practice for AI systems. Framework addresses design philosophy, scope, focus, and methodology for AI applications.
Annotation:
Relevancy: Human-AI interaction category directly applies to how patients collaborate with AI to understand health data
Methods: Framework development tracing UX evolution to identify AI-era gaps
Quality: Comprehensive paradigm shift recognizing AI systems require fundamentally different UX approaches
Limitations: Conceptual framework without empirical validation or specific implementation guidance; does not address vulnerable populations, inclusive design requirements, or diverse health literacy/disability/cultural contexts

[T] LangChain. (2025). LangChain: A framework for developing applications with large language models. LangChain Documentation. https://docs.langchain.com/oss/python/langchain/overview

Search Source & Keywords: Google / LangChain Documentation: “LangChain Python overview” AND “LLM orchestration”

Summary: LangChain is an open-source Python framework for building applications and agents powered by large language models (LLMs). It provides standardized interfaces for models, supports structured outputs, memory, streaming, and human-in-the-loop patterns. Advanced capabilities include multi-agent orchestration, long-term memory, and integration with external data sources, enabling the creation of intelligent, autonomous workflows.

Annotation:
	•	Relevancy: Establishes technical foundation for AI orchestration in healthcare interfaces; relevant for intent-based systems interacting with interoperable data.
	•	Methods: Technical documentation and framework overview; no empirical evaluation.
	•	Quality: Comprehensive, maintained by the LangChain open-source team; widely referenced in industry and AI development.
	•	Limitations: Focused on Python and LLM application development; does not provide empirical results, healthcare-specific validation, or usability evaluation.


SECTION III: HEALTH TECH / CASE STUDIES
This section explores real-world implementations and strategic trends in AI healthcare applications. These sources examine how AI health technologies are being deployed and what lessons can be learned from current market approaches.
[T] Agarwala, V., Conde, J., Pande, V., & Yoo, J. (2021, January 8). It's time to heal: 16 trends driving the future of bio and healthcare. Andreessen Horowitz. https://a16z.com/its-time-to-heal-16-trends-driving-the-future-of-bio-and-healthcare/
Search Source & Keywords: Google: "a16z healthcare trends" AND "virtual care" → a16z website January 2021
Summary: Identifies 16 healthcare transformation trends accelerated by COVID-19: patient data moving beyond EHRs (at-home diagnostics, virtual care, patient-reported outcomes more valuable than traditional EHR data), virtual-first care models (telehealth utilization jumped to 40%), digital health infrastructure needs (new tools for patient data integration, digital clinic platforms), unbundling health insurance, biotech R&D virtualization, national-scale virtual providers.
Annotation:
Relevancy: Validates research premise that patients generate valuable health data outside traditional systems, creating opportunity for AI interfaces to synthesize fragmented information
Methods: Trend forecasting based on investment observations and industry analysis
Quality: Identifies shift from EHR-centric to patient-generated data ecosystems
Limitations: Investor perspective frames trends as market opportunities without examining patient needs or inclusive design; does not address digital divide (who benefits from virtual-first care vs. who gets left behind); emphasis on "consumer fintech" and "e-commerce" suggests commercial models may prioritize paying customers


[SPR] Zhou, L., & Bates, D. W. (2025). Transforming healthcare delivery with conversational AI platforms. npj Digital Medicine, 8, Article 10. https://doi.org/10.1038/s41746-025-01968-6
Search Source & Keywords: Google Scholar: "conversational AI" AND "healthcare delivery" → Nature Digital Medicine 2025
Summary: Examines how conversational AI agents could address healthcare communication challenges. Physicians spend only 15-18 minutes per patient while facing increased administrative burdens. Conversational agents may collect information, answer questions, document encounters, and support clinical decision-making. References AMIE (Articulate Medical Intelligence Explorer) showing potential for diagnostic dialogue in simulated consultations. Emphasizes need for rigorous validation, careful implementation, commitment to safety, equity, and human-centered care.
Annotation:
Relevancy: Confirms clinical need for conversational AI but emphasizes caution; validates research direction while highlighting implementation challenges
Methods: Analysis of current healthcare communication challenges and AI potential solutions
Quality: Explicit focus on safety, equity, and human-centered care—rare in technical AI literature
Limitations: Prospective rather than empirical; AMIE's simulated performance may not translate to real patient care; missing patient perspective on conversational AI trust; equity emphasis lacks specifics about accommodating language barriers, health literacy differences, disabilities


[SPR] Giebel, G. D., Wangler, J., Jansky, M., Grandt, D., Herrmann, W. J., & Sönnichsen, A. (2025). Improving AI-based clinical decision support systems and their integration into care from the perspective of experts: Interview study among different stakeholders. JMIR Medical Informatics, 13, e69688. https://doi.org/10.2196/69688
Search Source & Keywords: PubMed: "clinical decision support" AND "AI implementation" AND "stakeholder" → JMIR Medical Informatics 2025
Summary: Semi-structured interviews with 15 experts (patients, physicians, developers, health insurance, researchers, regulatory) identified improvement approaches across technology, data, user, studies, law, and general categories. Stakeholders emphasize user-friendly design, transparent decision-making, comprehensive training, high-quality diverse databases, reduced workload, and involving future users in development. Study reveals gap between AI technical capabilities and real-world integration needs.
Annotation:
Relevancy: Multi-stakeholder perspective reveals that successful AI healthcare interfaces require more than technical capability—must reduce workload, ensure transparency, and involve users in design
Methods: Qualitative interview study with diverse expert representatives across healthcare ecosystem
Quality: Captures perspectives from patients, clinicians, developers, and payers—comprehensive stakeholder view
Limitations: Interview study with 15 experts may not represent broader population; lacks patient diversity analysis (socioeconomic status, disability, health literacy); does not quantify impact of recommendations


SECTION IV: NEURODIVERSITY & COGNITIVE LOAD
This section addresses inclusive design for diverse cognitive abilities and health literacy considerations. These sources examine how healthcare interfaces can better serve neurodiverse populations and users with varying information processing capabilities.
[SPR] Asgari, E., Kaur, J., Nuredini, G., Balloch, J., Taylor, A. M., Sebire, N., Robinson, R., Peters, C., Sridharan, S., & Pimenta, D. (2024). Impact of electronic health record use on cognitive load and burnout among clinicians: Narrative review. JMIR Medical Informatics, 12, e55499. https://doi.org/10.2196/55499
Search Source & Keywords: PubMed: "health literacy" AND "cognitive load" AND "EHR" → JMIR Medical Informatics 2024
Summary: Narrative review found inadequate efforts to present large clinical data volumes in ways allowing users to control cognitive burden, combined with complex user interfaces adding "work" to tasks, leads to cognitive overload and burnout. Factors contributing to excess cognitive load: information presentation in EHR, specialty, healthcare setting, time spent on documentation and navigation. Mitigation strategies: improving user interfaces, streamlining information, reducing documentation burden.
Annotation:
Relevancy: Establishes direct link between poor interface design and cognitive overload; reveals critical requirement for intent-based interfaces to reduce cognitive burden while presenting complex health information
Methods: Literature synthesis on EHR usability and clinician burnout
Quality: Recognizes information presentation choices have real consequences—burnout affects clinician health and patient care quality
Limitations: Focuses on clinician experiences rather than patient cognitive load; does not analyze patient cognitive load when navigating fragmented health information across multiple systems with minimal training; missing consideration of neurodiverse individuals' specific processing needs


[SPR] Giansanti, D., & Pirrera, A. (2025). Integrating AI and assistive technologies in healthcare: Insights from a narrative review of reviews. Healthcare, 13(1), 67. https://doi.org/10.3390/healthcare13010067
Search Source & Keywords: PubMed: "AI assistive technologies" AND "cognitive accessibility" → Healthcare 2025
Summary: Narrative review of 19 review studies found AI transforms assistive technologies across mobility, diagnostics, and cognitive rehabilitation. AI enables smart wheelchairs, brain-computer interfaces, personalized learning tools for autism, and dynamic adaptive systems responding to individual user needs. Bibliometric analysis shows growing research focus on personalized, adaptive assistive technologies.
Annotation:
Relevancy: AI-powered adaptive systems for cognitive challenges demonstrate technical feasibility of intent-based interfaces accommodating diverse processing abilities
Methods: Narrative review of reviews with bibliometric analysis and thematic synthesis
Quality: Comprehensive evidence that AI can personalize interfaces for neurodivergent users
Limitations: Focus on specialized assistive devices rather than mainstream health interfaces; does not address integrating accessibility features into general-purpose healthcare AI systems accessible to all patients


[SPR] Kaur, A., Ataliwala, F., Radhakrishnan, A., Akoury, E., Stergiopoulos, S., Mital, A., Goyal, P., Yin, C., Manoharan, S., Chung, A., Sanger, P. C., Li, R. C., Adler-Milstein, J., Longhurst, C. A., Hahn-Goldberg, S., & Jeffery, M. M. (2025). Automating responses to patient portal messages using generative AI. Applied Clinical Informatics, 16(3), 718-731. https://doi.org/10.1055/s-0044-1800847
Search Source & Keywords: PubMed: "patient portal" AND "generative AI" AND "health literacy" → Applied Clinical Informatics 2025
Summary: Cross-sectional study with 49 healthcare providers found GPT-generated patient portal responses scored significantly higher than physician responses in empathy (p < 0.05) and readability (p < 0.05), with no significant differences in relevance or medical accuracy. Participants correctly identified AI-generated messages 73% of the time. Study suggests AI could alleviate clinician burnout by automating routine message responses.
Annotation:
Relevancy: Demonstrates AI can improve health communication readability and empathy—critical for patients with varying health literacy
Methods: Controlled comparison using 5-point Likert scales across four dimensions with healthcare provider raters
Quality: Empirical evidence that AI-generated responses can match or exceed physician communication quality
Limitations: Evaluated by healthcare providers, not patients; does not test with diverse patient populations including those with limited health literacy, language barriers, or cognitive disabilities; lacks real-world deployment validation