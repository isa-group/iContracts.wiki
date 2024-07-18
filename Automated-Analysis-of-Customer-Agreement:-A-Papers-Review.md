>## Contents
>  1. [P.W.H. Chung et al. 2008 KBS](#dynamic-compliance)
>  2. [Lomuscio et al. 2011 Fundam. Inform.](#sla-runtime-monitoring)
>  3. [Yousri Kouki et al. 2012](#sla-driven-capacity)
>  4. [Panesar-Walawege et al. 2013  Inform Software Tech](#compliance-standards)
>  5. [Muller et al. 2014 TSC](#salmonada)
>  6. [Zeni et al. 2015 REQUIR ENG](#GaiusT)
>  7. [Pande Joshi et al. 2015 IC2E](#a-sla)
>  8. [De Marco et al. 2016 CLOSER](#slo-extractor)
>  9. [Harkous et al. 2018 USENIX](#polisis)
>  10. [Guido Governatori et al. 2018 ICAIL](#smart-contracts)
>  11. [Lippi et al. 2019 ICAIL](#claudette)
>  12. [Torre et al. 2020 RE](#AI-assisted)
>  13. [Garcia et al. 2021 IEEE Access](#billing_life_cycle)
>  14. [Amaral et al. 2021 IEEE TSE](#gdpr-privacy) 
>  15. [F. Ruggeri et al. 2022 ICAIL](#rationale)
>  16. [Bo Li et al. 2022 POMS](#pricing-operation)
>  17. [Ganapathy et al. 2023 TSC](#rich_framework)
>  18. [Fresno et al. 2023 GECON](#semi-automated-capacity)
>  19. [Molino et al. 2024 ICSOC](#ican)
>  20. [A. García-Fernández et al. ICWE](#pricing4SaaS)
>  21. [Fresno et al. 2024 Comput. Stand. Inter. ](#pricing4APIs)

<br>

>
> [Summary of results obtained](#results)
>

<br>

> ## Summary of papers analysed
>
> ### General<a name="dynamic-compliance"></a>
>
> `Paper title`: Compliance Flow – Managing the compliance of dynamic and complex processes \
> `Authors`: Paul W.H. Chung, Larry Y.C. Cheung, Colin H.C. Machin \
> `Publication`: Knowledge-Based Systems \
> `Year`: 2008 \
> `DOI/URL`: https://doi.org/10.1016/j.knosys.2007.11.002
>
> ### Summary
> This article discusses Compliance Flow, which is designed to manage compliance during the development of dynamic and complex processes. This is especially important in fields such as safety and quality assurance, where compliance with standards such as IEC61508 and ISO9001 is crucial. The system uses a model that incorporates the structure of these standards into a workflow management system, **enabling automated compliance checks during the specification and execution phases** of a project. Key features of the system include process-based reasoning to identify compliance errors, the use of ontologies to define a consistent vocabulary and **automatic compliance checking mechanisms during runtime**. Several compliance checks are introduced, such as correctness, completeness, capability and recommendation checks, which help to identify non-compliance issues and prevent the execution of non-compliant tasks. The paper illustrates these concepts through a case study on the development of a light protection system, which shows how Compliance Flow can highlight deviations from IEC61508 and help maintain compliance throughout the project lifecycle.
> 
>
>### Analyses
>
> `Mentions Automated Analysis`: Not exactly, they are talking about automated compliance checks \
> `Analysis Type`: Dynamic  \
> `Challenge`: (3) Monitoring and enforcement of CA.
>
> | Operation  | Atl. name | Artifact| Activities | Role |  Tool | Paradigm  | Approach  |
> |------------|-----------|---------|-----------|--------|-------|----------|-----------|
> | regulation-compliance | compliance checks | - | all | provider | Compliance Flow | Semantic Web | ontologies |
> | runtime-regulation-compliance | compliance checks | - | all | provider | Compliance Flow | Semantic Web | ontologies |
> 
> ### Approach
> * Regulatory modelling
><img width="631" alt="Screenshot 2024-07-11 at 22 17 51" src="https://github.com/user-attachments/assets/755c7c4e-a40f-49a2-8bcf-9b29b110df83">
>
> * Checking compliance during execution
> <img width="806" alt="Screenshot 2024-07-11 at 22 18 37" src="https://github.com/user-attachments/assets/c31ecd31-c00f-4669-bbf0-b17c60cfa7ba">
>
> #### Code
>
> `Code Url`:  \
> `Available`: algorithms on paper
> 
> #### Tools
> 
> `Name`:  \
> `Url`: \
> `Available`: No
>
> #### Datasets
> 
> `Name`:  \
> `Url`: \
> `Available`: No
>

<br>

>>### General<a name="sla-runtime-monitoring"></a>
>
> `Paper title`: Runtime monitoring of contract regulated web services \
> `Authors`: Alessio Lomuscio, Wojciech Penczek, Monika Solanki and Maciej Szreter \
> `Publication`: Fundamenta Informaticae \
> `Year`: 2011 \
> `DOI/URL`: http://dx.doi.org/10.3233/FI-2011-566
>
> ### Summary
> 
> This paper explores a methodology for monitoring web services regulated by contracts using extended timed automata to encode contractual clauses. The authors develop a non-intrusive local monitoring framework that uses an API to verify in real-time whether the behaviors of the services comply with contractual obligations. The effectiveness of the approach is demonstrated through a case study in the vehicle repair domain, showing how contract violations and compliance can be detected through symbolic representation, without the need to store the entire state space in memory.
>
>### Analyses
>
> `Mentions Automated Analysis`: No \
> `Analysis Type`: Dynamic  \
> `Challenge`: (3) Monitoring and enforcement of CA.
>
> | Operation  | Atl. name | Artifact| Activities | Role |  Tool | Paradigm  | Approach  |
> |------------|-----------|---------|-----------|--------|-------|----------|-----------|
> | contracts-compliance | fulfilment (or violation) of contractual obligations | CA | execution | both | no tool | Constraint programming (timed automata) | timed automata |
> 
> ### Approach
> * It uses symbolic model checking, specifically by using Verics, a symbolic model checker for timed automata.
>
> #### Code
>
> `Code Url`:  \
> `Available`: No
> 
> #### Tools
> 
> `Name`:  \
> `Url`: \
> `Available`: No
>
> #### Datasets
> 
> `Name`:  \
> `Url`: \
> `Available`: No
>

<br>

>### General<a name="sla-driven-capacity"></a>
>
> `Paper title`: SLA-driven capacity planning for Cloud applications \
> `Authors`: Yousri Kouki and Thomas Ledoux  \
> `Publication`: 4th IEEE International Conference on Cloud Computing Technology and Science Proceedings \
> `Year`: 2012 \
> `DOI/URL`: 10.1109/CloudCom.2012.6427519
>
> ### Summary
> 
>
>### Analyses
>
> `Mentions Automated Analysis`:  \
> `Analysis Type`:  \
> `Challenge`: 
>
> | Operation  | Atl. name | Artefact| Activities | Role |  Tool | Paradigm  | Approach  |
> |------------|-----------|---------|-----------|--------|-------|----------|-----------|
> | |   |  | | |  | | |
> 
> ### Approach
>
>
> #### Code
>
> `Code Url`:  \
> `Available`:
> 
> #### Tools
> 
> `Name`:  \
> `Url`: \
> `Available`: 
>
> #### Datasets
> 
> `Name`:  \
> `Url`: \
> `Available`:
>

<br>

>>### General<a name="compliance-standards"></a>
>
> `Paper title`: Supporting the verification of compliance to safety standards via model-driven engineering: Approach, tool-support and empirical validation \
> `Authors`: Rajwinder Kaur Panesar-Walawege, Mehrdad Sabetzadeh, Lionel Briand \
> `Publication`: Information and Software Technology \
> `Year`: 2012 \
> `DOI/URL`: https://doi.org/10.1016/j.infsof.2012.11.009
>
> ### Summary
> 
> In the paper, the authors present a model-driven engineering approach designed to support the verification of compliance with safety standards, essential for certifying safety-critical systems. The approach utilises a detailed conceptual model derived from the safety standard to systematically organize and guide the creation of necessary certification evidence. By transforming the conceptual model into a UML profile, the method provides a structured means to map and align system development artefacts with standard requirements, ensuring thorough documentation and traceability. This UML profile is enhanced with constraints that actively guide developers, helping them to generate, collect, and manage all required evidence effectively.
>
>### Analyses
>
> `Mentions Automated Analysis`: Not exactly, they talk about automatically checking the constraints \
> `Analysis Type`: Dynamic  \
> `Challenge`: (3) Monitoring and enforcement of CA.
>
> | Operation  | Atl. name | Artefact| Activities | Role |  Tool | Paradigm  | Approach  |
> |------------|-----------|---------|-----------|--------|-------|----------|-----------|
> | runtime-regulation-compliance |  support the verification of compliance with safety standards | - | execution | provider |  | Model Driven Engineering (MDE) | |
> 
> ### Approach
> * Conceptual Modeling of Standards
> * Transformation into a UML Profile
> * Guided Compliance with Constraints
><img width="806" alt="Screenshot 2024-07-11 at 22 30 38" src="https://github.com/user-attachments/assets/2aeff303-eec1-438b-9373-68a9a7c0e65b">
>
> #### Code
>
> `Code Url`:  \
> `Available`: No
> 
> #### Tools
> 
> `Name`:  \
> `Url`: \
> `Available`: No
>
> #### Datasets
> 
> `Name`:  \
> `Url`: \
> `Available`: No
>

<br>


>### General<a name="salmonada"></a>
>
> `Paper title`: Comprehensive Explanation of
SLA Violations at Runtime  \
> `Authors`: Carlos Müller, Marc Oriol, Xavier Franch, Jordi Marco, Manuel Resinas, Antonio Ruiz-Cortés and Marc Rodríguez \
> `Publication`: IEEE TSC \
> `Year`: 2014 \
> `DOI/URL`: https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6606792
>
> ### Summary
> This paper introduces SALMonADA, a platform that aims to improve upon existing approaches (SALMon and ADA) by offering a more expressive SLA framework, automated monitoring configuration, and accurate explanations for SLA violations. The platform uses a constraint satisfaction problem technique to detect violations of SLA and provide explanations, ensuring timely and comprehensive reports. Evaluations demonstrate SALMonADA's low intrusiveness and its effectiveness in maintaining QoS, making it a practical tool for real-world SLA supervision.
>
>### Analyses
>
> `Mentions Automated Analysis`: Yes, they talk about automated monitoring, but refer to another of their documents in which they mention automated analysis \
> `Analysis Type`: Dynamic \
> `Challenge`: (3) Monitoring and Enforcement of CA
>
> |Operation | Atl. name  | Artifact| Activities | Role | Tool | Paradigm             | Approach                |
> |---------|----------|---------|----------|----------|----------------------------- |-----------------------|-------------------------|
> | sla-compliance | SLA Violation, violation detection, detection and explanation of violations | SLA | Execution | Consumer | SALMonADA | Constraint programming (CSP) | CSP based techniques|
>
> ### Approach
>
> * Leverages SALMon and ADA (to previously developed tools) to create a robust, flexible platform for SLA supervision.
> * Utilizes the WS-Agreement structure to represent the SLA.
> * Employs a constraint satisfaction problem (CSP)-based technique to find SLA violations and provide explanations.
> * Automates the monitoring configuration by extracting necessary information from SLAs.
> * Uses Monitoring Management Document (MMD) to centralize monitoring-related information without coupling to a specific API or query language.
> * Introduces the Service Level Fulfillment (SLF) document to explain violations accurately by identifying violated terms and corresponding monitored results.
> * Supports both push and pull strategies for timely and comprehensive violation notifications.
> * Adopts a service-oriented architecture to maintain low coupling and high cohesion, allowing independent evolution and substitution of core components.
> * Evaluates the platform's performance over real services, ensuring low intrusiveness and demonstrating its practical benefits in QoS monitoring and SLA supervision.
>
> #### Code
>
> `Code Url`: n/a \
> `Available`: No
>
> #### Tools
>
> `Name`: SALMonADA \
> `Url`: n/a \
> `Available`: No
>
> #### Datasets
>
> `Name`: n/a \
> `Url`: n/a \
> `Available`: No

<br>

>### General<a name="GaiusT"></a>
>
> `Paper title`: GaiusT: supporting the extraction of rights and obligations for regulatory compliance \
> `Authors`: Nicola Zeni, Nadzeya Kiyavitskaya, Luisa Mich, James R. Cordy and John Mylopoulos \
> `Publication`: Requirements Engineering \
> `Year`: 2015 \
> `DOI/URL`: https://doi.org/10.1007/s00766-013-0181-8
>
> ### Summary
> 
> This paper introduces GaiusT, a tool designed for the semantic annotation of legal documents to ensure compliance with relevant regulations. The tool leverages a modified version of the Cerno framework to address the complex structure and semantics of legal texts, integrating deontic logic concepts such as rights and obligations into its operational framework. GaiusT automates the extraction of these legal concepts through a detailed process that includes structural analysis, semantic tagging, and the handling of cross-references within documents.
>
>### Analyses
>
> `Mentions Automated Analysis`: Yes, they talk about automatic analysis in legal documents \
> `Analysis Type`:  static  \
> `Challenge`: (1) In-depth Analysis of CA
>
> | Operation| Atl. name| Artifact| Activities | Role |Tool| Paradigm| Approach|
> |----------|----------|---------|------------|------|----|---------|---------|
> | legal-requirements-identification  |  | CA | creation/assessment | both | GaiusT | web semantic |  |
>
> ### Approach
> * Hierarchical Structure Parsing (Structural Decomposition Analysis): To identify and categorize the physical and logical structure of legal documents.
> * Semantic Content Annotation (Deontic Semantic Tagging): To identify and label specific legal concepts such as rights, obligations, exceptions, and conditions within the text.
> * Legal Concept Linking (Conceptual Relational Mapping): To create relational links between annotated concepts and to map these onto a structured database. Right, obligat., anti-right, anti-obligat., actor, action, resource, constraint and policy.
> * Semantic Rule Application (Rule-Based Semantic Application): To automate the application of semantic rules to the text, enhancing consistency and reducing manual effort.
> 
><img width="997" alt="GaiusT" src="https://github.com/isa-group/iContracts/assets/44238816/5f704658-9730-4395-a500-567744511e27">
>
> #### Code
>
> `Code Url`:  https://www.codeproject.com/Articles/14170/Extract-Text-from-PDF-in-C-100-NET \
> `Available`: Some part
> 
> #### Tools
> 
> `Name`: GaiusT \
> `Url`: https://docs.google.com/file/d/0B7VFCr6GDi-sZE10MWJfRTRkYWc/edit?usp=sharing \
> `Available`: Not now
>
> #### Datasets
> 
> `Name`:  \
> `Url`: \
> `Available`: No

<br>

>### General<a name="a-sla"></a>
>
> `Paper title`: Automating Cloud Service Level Agreements using Semantic Technologies  \
> `Authors`: Karuna Pande Joshi and Claudia Pearce   \
> `Publication`: IEEE International Conference on Cloud Engineering \
> `Year`: 2015 \
> `DOI/URL`: 10.1109/IC2E.2015.63
>
> ### Summary
>
>The article addresses the automation of SLA management in the cloud using semantic technologies such as OWL, RDF and SPARQL. Traditionally, these agreements are managed manually using text documents, which requires considerable effort to monitor the performance of cloud services against agreed metrics. The authors present an ontology for cloud service SLAs and a prototype that demonstrates how SLA metrics can be automatically extracted from the terms of service available on cloud service providers' websites, with the aim of reducing the manual workload and increasing the accuracy and efficiency of these processes.
>
>### Analyses
>
> `Mentions Automated Analysis`: No \
> `Analysis Type`: static \
> `Challenge`: (1) In-depth Analysis of CA
>
> | Operation| Atl. name| Artifact| Activities | Role |Tool| Paradigm| Approach|
> |----------|----------|---------|------------|------|----|---------|---------|
> | sli-detection | extract SLA measures | SLA | creation/assessment | both | unnamed | Semantic Web | OWL, RDF y SPARQL |
>
> ### Approach
> * Document Downloading: The system begins by downloading publicly available SLA or customer agreement documents from cloud providers' websites.
> * Automatic Term Extraction: The system automatically extracts terms from the document, such as uptime, availability, payment, etc. These terms are identified using keyword searches and pattern recognition techniques.
> * Mapping to Ontology: The extracted terms are then mapped to a pre-defined cloud SLA ontology. 
>
><img width="429" alt="sla" src="https://github.com/isa-group/iContracts/assets/44238816/403ee8a5-1b91-45fb-bb93-b4d0196d87af">
>
> #### Code
>
> `Code Url`: https://ebiquity.umbc.edu/resource/html/id/344/Ontology-for-Cloud-Services-SLA-Service-Level-Agreement- \
> `Available`: Ontology code
> 
> #### Tools
> 
> `Name`:  \
> `Url`: \
> `Available`: No
>
> #### Datasets
> 
> `Name`:  \
> `Url`: \
> `Available`: No

<br>

> ### General <a name="slo-extractor"></a>
>
> `Paper title`:  Towards Automatic Service Level Agreements Information Extraction \
> `Authors`: Lucia De Marco, Filomena Ferrucci, M-Tahar Kechadi, Gennaro Napoli1and Pasquale Salza \
> `Publication`: International Conference on Cloud Computing and Services Science (CLOSER) \
> `Year`: 2016 \
> `DOI/URL`:  https://www.scitepress.org/Link.aspx?doi=10.5220/0005873100590066
>
> ### Summary
> 
> The paper investigates automating the extraction of information from Service Level Agreements (SLAs), vital for quality service management in cloud computing. Given the complexity and legal jargon in SLAs, the paper introduces a method using natural language processing and machine learning to parse and identify essential elements like service definitions, metrics, and penalties. The effectiveness of this method was tested on 36 SLA documents from companies such as Amazon and Microsoft, using five different classification algorithms. The research also delves into the lifecycle of an SLA, including its negotiation, co-signing, and execution phases, and examines the structure and content of these agreements. **Highlighting the potential of this technology -extraction of crucial information- to enhance automatic monitoring and management of cloud services**, the study suggests it could also assist in legal and forensic analyses. Initial findings show promise in accurately extracting vital information, with recommendations for future improvements to increase the method's robustness and accuracy.
>
>### Analyses
>
> `Mentions Automated Analysis`: Talk about automated extraction of information  \
> `Analysis Type`:  Static \
> `Challenge`: (1) In-depth Analysis of CA
>
> | Operation              | Atl. name  | Artifact| Activities | Role | Tool        | Paradigm             | Approach                |
> |-------------------------|----------|---------|----------|---------|------------- |-----------------------|-------------------------|
> | slo-detection |  Sentences Classiﬁcation, Formulas Identiﬁcation | SLA | creation/assessment | both | unnamed | NLP | GATE, SVM|
>
> ### Approach
> * Preprocessing the Agreement
> * Sentences Classiﬁcation. Taxonomy of SLOs: 1. Deﬁnition, 2. Value and 3. Not deﬁnition
> * Formulas Identiﬁcation. If Definition: Mathematical formula and Textual formula
>
> #### Code
>
> `Code Url`: n/a \
> `Available`: No
> 
> #### Tools
> 
> `Name`: n/a \
> `Url`: n/a \
> `Available`: No
>
> #### Datasets
> 
> `Name`: n/a \
> `Url`: n/a \
> `Available`: No

<br>

>### General<a name="polisis"></a>
>
> `Paper title`: Polisis: Automated Analysis and Presentation of Privacy Policies Using Deep Learning \
> `Authors`: Hamza Harkous, Kassem Fawaz, Remi Lebret, Florian Schaub, Kang G. Shin, and Karl Aberer \
> `Publication`: USENIX \
> `Year`: 2018 \
> `DOI/URL`: https://arxiv.org/abs/1802.02561
>
> ### Summary
>
> This work introduces Polisis, a novel automated framework for the comprehensive analysis of privacy policies, enhancing both user comprehension and regulatory oversight. Leveraging a privacy-centric language model trained on 130,000 policies and a sophisticated hierarchy of neural network classifiers, Polisis annotates policy segments with high-level and fine-grained labels. This enables dynamic, multi-dimensional queries, surpassing the capabilities of prior methods. Demonstrated through two applications: (1) automated privacy icon assignment with 88.4% accuracy and  (2) PriBot, a question-answering system that provides correct answers in its top three results 82% of the time.
>
>### Analyses
>
> `Mentions Automated Analysis`: Yes (used in the titles) \
> `Analysis Type`: Static \
> `Challenge`: (1) In-depth Analysis of CA and (2) Ensuring Compliance of the CA with Regulations
>
> | Operation       | Atl. name      | Artifact | Activities | Role |  Tool          | Paradigm      | Approach       |
> |-----------------|----------------|----------|------------|------|----------------|----------------|----------------|
> | gdpr-compliance |Privacy Icon Prediction| ToS  | creation/assessment | both |Polisis | NLP   | Sentence Embedding, MLP |
> | privacy-question-anwsering | Free-form Question-Answering  | ToS | creation/assessment | both | PriBot  | NLP   | Sentence Embedding      |
>
> ### Approach
>
> * Custom language model trained with 130K privacy policy documents to produce high quality text embeddings.
> * MLP trained to predict Privacy Icons given the text segment embedding.
> * Document segments ranking algorithm, using embeddings, used to retrieve relevant information for QA (PriBot), Information Retrieval.
> 
> #### Code
>
> `Code Url`: https://github.com/quanmou/polisis?tab=readme-ov-file \
> `Available`: Yes
> 
> #### Tools
> 
> `Name`: Polisis \
> `Url`: n/a \
> `Available`: No (was available in the past)
>
> `Name`: PriBot \
> `Url`: n/a \
> `Available`: No (was available in the past)
> 
> #### Datasets
> 
> `Name`: OPP-115 \
> `Url`: https://www.usableprivacy.org/data \
> `Available`: Yes

<br>


>### General<a name="smart-contracts"></a>
>
> `Paper title`: On legal contracts, imperative and declarative smart contracts, and blockchain systems\
> `Authors`: Guido Governatori, Florian Idelberger, Zoran Milosevic, Regis Riveret, Giovanni Sartor and Xiwei Xu \
> `Publication`: Artificial Intelligence and Law \
> `Year`: 2018 \
> `DOI/URL`: https://doi.org/10.1007/s10506-018-9223-3
>
> ### Summary
> This paper addresses the conceptual connection between legal contracts and smart contracts. It investigates the legal and technical issues relative to the use of smart contracts expected to have legal effects, and thus it contributes to the implementation and use of smart contracts as legally binding agreements.
>
>### Analyses
>
> `Mentions Automated Analysis`:  \
> `Analysis Type`:  \
> `Challenge`: 
>
> | Operation  | Atl. name | Artefact| Activities | Role |  Tool | Paradigm  | Approach  |
> |------------|-----------|---------|-----------|--------|-------|----------|-----------|
> | |   |  | | |  | | |
> 
> ### Approach
>
>
> #### Code
>
> `Code Url`:  \
> `Available`:
> 
> #### Tools
> 
> `Name`:  \
> `Url`: \
> `Available`: 
>
> #### Datasets
> 
> `Name`:  \
> `Url`: \
> `Available`:
>

<br>

>### General<a name="claudette"></a>
>
> `Paper title`: CLAUDETTE: an automated detector of potentially unfair clauses in online terms of service \
> `Authors`: Marco Lippi, Przemysław Pałka, Giuseppe Contissa, Francesca Lagioia, Hans-Wolfgang Micklitz, Giovanni Sartor & Paolo Torroni \
> `Publication`: International Conference on Artificial
Intelligence and Law \
> `Year`: 2019 \
> `DOI/URL`: https://link.springer.com/article/10.1007/s10506-019-09243-2
>
>### Summary
>
> This study introduces CLAUDETTE, a machine learning-based tool designed to detect potentially unfair clauses in online Terms of Service (ToS). By employing a of 50 contracts with over 12,000 sentences, the study evaluates several machine learning approaches, including Support Vector Machines and deep learning architectures, to identify unfair terms. CLAUDETTE. This tool, accessible via a web server, offers significant improvements in monitoring and evaluating online contracts, providing valuable support for consumers and legal professionals.
>
>### Analyses
>
> `Mentions Automated Analysis`: Yes (references Polisis, a tool to automatically anylise privacy polices) \
> `Analysis Type`: Static \
> `Challenge`: (2) Ensuring Compliance of the CA with Regulations
>
> | Operation       | Atl. name      | Artifact | Activities | Role |  Tool          | Paradigm       | Approach       |
> |-----------------|----------------|----------|------------|------|----------------|----------------|----------------|
> | unfair-terms-detection | Potentially Unfair Terms Detection | ToS | creation/assessment |  both  | CLAUDETTE | NLP | SVM |
>
>### Approach
>
> * 
>
>#### Code
>
> `Code Url`: n/a \
> `Available`: No
>
>#### Tools
>
> `Name`: CLAUDETTE \
> `Url`: http://claudette.eui.eu/demo/ \
> `Available`: Yes
>
>#### Datasets
>
> `Name`:      50 Terms of Service in English \
> `Url`:       http://claudette.eui.eu/corpora/index.html \
> `Size`:      2.2 Mb \
> `Available`: Yes

<br>


>### General<a name="AI-assisted"></a>
>
> `Paper title`: An AI-assisted Approach for Checking the
Completeness of Privacy Policies Against GDPR  \
> `Authors`: Damiano Torre, Sallam Abualhaija, Mehrdad Sabetzadehb, and Lionel Briand. Katrien Baetens, Peter Goes, and Sylvie Forastier \
> `Publication`: IEEE International Conference on Requirements Engineering \
> `Year`: 2020 \
> `DOI/URL`: https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9218152
>
> ### Summary
> The paper tackles the problem of ensuring privacy policies meet the General Data Protection Regulation (GDPR) requirements by introducing an AI-assisted method to automatically check if these policies are complete. This method, developed with help from legal experts, includes:
> * Conceptual Model: A framework to identify the necessary information that should be in privacy policies according to GDPR.
> * AI-Assisted Classification: Using NLP and ML to sort and check the content of privacy policies for completeness.
> * Evaluation: Testing the method on 24 privacy policies showed it effectively found 45 out of 47 missing elements, achieving 85% accuracy and 96% success in identifying issues.
>
> This method improves the process of checking GDPR compliance by making it faster and reducing mistakes compared to manual checks.
>
> ### Analyses
>
> `Mentions Automated Analysis`: Yes \
> `Analysis Type`: Static \
> `Challenge`:  (2) Ensuring Compliance of the CA with Regulations
>
> | Operation | Alt. name | Artifact | Activities | Role | Tool | Paradigm | Approach |
> |-----------|-----------|----------|------------|------|------|---------|--------|
> | gdpr-compliance | Completeness against GDPR, Check privacy policy completeness | ToS         | Creation, Assessment           | Consumer, Provider     | unnamed     | NLP                  | Word embedding, SVM, Keyword base search         |
>
> ### Approach
>
> * Firstly, they build a conceptual model to check the compliance against GDPR. They identify the metadata types needed to complete this task.
> * Secondly, employing SOTA NLP techniques, they build multiple ML models to extract the metadata from text segments.
> * Lastly, the use the metadata to check Privacy Policy completeness against GDPR.
>
> ### Code
>
> `Code Url`: n/a \
> `Available`: No
>
> ### Tools
>
> `Name`: n/a \
> `Url`: n/a \
> `Available`: No
>
> ### Datasets
>
> `Name`: 234 privacy policies from the fund domain \
> `Url`: n/a \
> `Available`: No

<br>

>### General<a name="billing_life_cycle"></a>
>
> `Paper title`: A Flexible Billing Life Cycle for Cloud Services
Using Augmented Customer Agreements  \
> `Authors`: José María García, Octavio Martín-Díaz, Pablo Fernandez, Carlos Müller, and Antonio Ruiz-Cortés \
> `Publication`: IEEE Access \
> `Year`: 2021 \
> `DOI/URL`: 10.1109/ACCESS.2021.3066443
>
> ### Summary
> The paper outlines a new approach to billing in cloud computing, enhancing current methods by integrating customizable pricing and billing terms into Customer Agreements (CAs). These terms include potential discounts or overcharges based on specific service conditions. An automated monitoring tool is developed to dynamically adjust billing according to real-time service usage, effectively linking service performance with billing adjustments. This rule-based system is evaluated in a real-world scenario, demonstrating its ability to provide dynamic and flexible billing solutions. The advantages of this approach are highlighted through a comparative analysis of over 50 existing tools, underscoring the benefits of a rule-based system in offering more adaptable and responsive billing practices in cloud services.
>
>### Analyses
>
> `Mentions Automated Analysis`: Yes \
> `Analysis Type`: Dynamic \
> `Challenge`: (3) Monitoring and enforcement of CA. 
In particular, they use the metrics and SLO definitions of the SLA and monitor whether the provider breaches the SLA, applying compensation or discounts during the billing process.
>
> |  Operation         | Atl. name| Artifact| Activities | Role |   Tool     | Paradigm             | Approach                |
> |--------------------|----------|---------|------------|------|------------|----------------------|-------------------------|
> |  sla-compliance |  | pricing | execution | provider/consumer |  Governify - poetisa |  logical operators |  |
> | sla-driven-billing |  | pricing | execution | provider/consumer | Governify - poetisa  |  rules-based | |
>
> ### Approach
> * Evaluate compliance with SLA indicators
> * Automatically update billing if necessary 
><img width="929" alt="Screenshot 2024-07-05 at 20 04 02" src="https://github.com/isa-group/iContracts/assets/44238816/45a7b05c-d629-4e3c-bc02-8913bfd06911">
> 
> #### Code
>
> `Code Url`: https://github.com/isa-group/billing-performance \
> `Available`: Yes
> 
> #### Tools
> 
> `Name`: Governify - poetisa \
> `Url`: https://github.com/isa-group/governify-project-poetisa-render/tree/master \
> `Available`: Yes
>
> #### Datasets
> 
> `Name`:  \
> `Url`: https://github.com/isa-group/billing-performance/tree/master/exp5_2020-2-19/Datasets \
> `Available`: Yes

<br>

>### General<a name="gdpr-privacy"></a>
>
> `Paper title`: AI-enabled Automation for Completeness Checking of Privacy Policies \
> `Authors`: Orlando Amaral, Sallam Abualhaija, Damiano Torre, Mehrdad Sabetzadeh, and Lionel C. Briand, Fellow \
> `Publication`:  TSE \
> `Year`: 2021 \
> `DOI/URL`: 10.1109/TSE.2021.3124332
>
> ### Summary
> This paper presents a comprehensive approach to GDPR compliance by developing a **conceptual model** that defines essential metadata types for privacy policies and establishing a set of **criteria** for assessing their **completeness**. It introduces an **AI-based** tool, utilising NLP and ML, to automate the evaluation process, which is **empirically validated** using a dataset of 234 privacy policies, demonstrating high accuracy. Additionally, a **context-specific questionnaire** enhances the relevance and accuracy of the compliance checks, ensuring that assessments are tailored to the unique operational contexts of organisations. 
>
> 
>### Analyses
>
> `Mentions Automated Analysis`: they talk about automated solution, and also, privacy policy analysis  \
> `Analysis Type`: Static \
> `Challenge`: (2) Ensuring Compliance of the CA with Regulations
>
> | Operation  | Atl. name | Artifact| Activities | Role |       Tool         | Task type             | Approach                |
> |------------|----------|---------|----------|---------|--------------------|-----------------------|-------------------------|
> | gdpr-compliance | completeness against GDPR | ToS | creation/assessment | provider/customer | CompAI | NLP | classical NLP preprocessing, word embedding (GloVe),  ML (SVM)|
>
> ### Approach
> * Phase A: Metadata Identification. Takes as an input a privacy
policy, and returns the metadata types that are present
in this policy as an intermediary output. More precisely,
Phase A results in a binary decision for each metadata
type regarding whether or not it is present in the input
privacy policy.
> * Phase B: Completeness Checking. Takes as an input the identified metadata types from Phase A and the user input based on the questionnaire. Then returns a detailed report about whether the input privacy policy is complete according to GDPR.
>
> <img width="1195" alt="CompAI" src="https://github.com/isa-group/iContracts/assets/44238816/f011dd0c-c85e-49ae-9017-721f42b430f2">
>
> #### Code
>
> `Code Url`: https://figshare.com/articles/online_resource/CompAI/23676069?file=41711001 \
> `Available`: Yes
> 
> #### Tools
> 
> `Name`: CompAI \
> `Url`: https://compai.uni.lu \
> `Available`: Partially (controlled access)
>
> #### Datasets
> 
> `Name`: EvaluationSet \
> `Url`: https://figshare.com/articles/online_resource/CompAI/23676069?file=41684754 \
> `Available`: Partially

<br>

>### General<a name="rationale"></a>
>
> `Paper title`: Detecting and explaining unfairness in consumer contracts through memory networks  \
> `Authors`: Federico Ruggeri, Francesca Lagioia, Marco Lippi y Paolo Torroni \
> `Publication`: Artifcial Intelligence and Law \
> `Year`: 2022 \
> `DOI/URL`: https://link.springer.com/article/10.1007/s10506-021-09288-2
>
> ### Summary
> In this study, Ruggeri et. all tackle the issue of identifying unfairness in consumer contracts using memory-augmented neural networks (MANNs). They emphasize the shortcomings of current data-driven AI methods, particularly their lack of explainability, and propose utilizing legal rationales to improve both the accuracy of classifications and the comprehensibility of AI results. The research shows that incorporating rationales into MANNs offers meaningful, natural language explanations for potentially unfair clauses in terms of service (ToS) documents. By training their model on a substantial dataset of annotated ToS, the authors achieved notable enhancements over conventional methods. This strategy not only helps legal experts and consumers grasp AI decisions but also indicates a wider potential for automated legal text analysis.
>
> ### Analyses
>
> `Mentions Automated Analysis`: Yes \
> `Analysis Type`: Static \
> `Challenge`: (1) In Depth Analysis of CA
>
> | Operation | Alt. name | Artifact | Activities | Role | Tool | Paradigm | Approach |
> |-----------|-----------|----------|------------|------|------|---------|--------|
> | unfair-terms-detection | Unfair clause detection | ToS         | Creation, Assessment           | Consumer     | CLAUDETTE     | NLP                  | MANN         |
> | legal-rationale | Legal rationale | ToS         | Creation, Assessment           | Consumer     | CLAUDETTE     | NLP                  | MANN         |
>
> ### Approach
>
> * This work is from the same authors of CLAUDETTE. It uses a similar framework. The dataset (ToS 100) is an extension of CLAUDETTE's origianl ToS 50 dataset.
> * Builds a list of legal rationales with the aid of field experts.
> * Use a MANN neural network that has the rationales encoded (memmory). It allows the model to get better results in terms of accuracy and recall, as well as to find the legal rationale that best suits the given sentence to be classified.
>
> ### Code
>
> `Code Url`: https://github.com/federicoruggeri/Memnet_ToS \
> `Available`: Yes
>
> ### Tools
>
> `Name`: CLAUDETTE \
> `Url`: http://claudette.eui.eu/demo/ \
> `Available`: Yes
>
> ### Datasets
>
> `Name`: ToS 100 \
> `Url`: https://github.com/federicoruggeri/Memnet_ToS \
> `Available`: Yes

<br>


>>### General<a name="pricing-operation"></a>
>
> `Paper title`: Managing Software-as-a-Service: Pricing and operations \
> `Authors`: Bo Li ans Subodha Kumar \
> `Publication`: Production and Operations Management \
> `Year`: 2022 \
> `DOI/URL`: https://doi.org/10.1111/poms.13729
>
> ### Summary
> 
> This paper explores the significant growth and emerging challenges in the Software-as-a-Service (SaaS) sector, emphasising the need to align academic research with industry practices. It examines the expansion of SaaS applications and the new issues arising from evolving cloud business models. The authors review literature from 2011 to 2021 to propose a research framework that addresses key SaaS themes, including business models, operations, and pricing strategies. They also highlight the unique aspects of SaaS, such as internet delivery and multi-tenancy, which introduce specific business opportunities and security concerns. Various research methods like queuing theory, econometrics, and mixed methods are discussed, aiming to guide and enrich future SaaS research.
>
>### Analyses
>
> `Mentions Automated Analysis`: No \
> `Analysis Type`: Dynamic \
> `Challenge`: (3) Monitoring and enforcement of CA.
>
> | Operation  | Atl. name | Artifact| Activities | Role |  Tool | Paradigm  | Approach  |
> |------------|-----------|---------|-----------|--------|-------|----------|-----------|
> | dynamic-pricing |  | pricing| execution | both | - | - | - |
> | capacity-analysis |  | pricing| execution | both | - | - | - |
> | sla-compliance | QoS | ca| execution | both | - | - | - |
> | terms-compliance | Competition and privacy for apps | ca| execution | both | - | - | - |
> 
> ### Approach
>
><img width="402" alt="Screenshot 2024-07-12 at 08 25 58" src="https://github.com/user-attachments/assets/0af0c34c-283b-4d64-93e9-fa8522275e4b">
>
> #### Code
>
> `Code Url`:  \
> `Available`: 
> 
> #### Tools
> 
> `Name`:  \
> `Url`: \
> `Available`:
>
> #### Datasets
> 
> `Name`:  \
> `Url`: \
> `Available`:
>

<br>


>### General<a name="rich_framework"></a>
>
> `Paper title`:  A Semantically Rich Framework to Automate Cloud Service Level Agreements \
> `Authors`: Ganapathy, Divya Natolana and Joshi, Karuna Pande \
> `Publication`: IEEE Transactions on Services Computing \
> `Year`: 2023 \
> `DOI/URL`:  https://doi.org/10.1109/TSC.2022.3140585
>
> ### Summary
> 
> The article introduces a semantic framework to automate the management of SLAs in cloud services, using NLP and semantic web to extract key terms and metrics from SLAs. The goal is to facilitate the comparison and evaluation of SLAs across different providers, addressing the issue of lack of standardization and the labor-intensive nature of manual analysis. However, the techniques employed are limited as they are primarily based on linguistic patterns, which may not capture all nuances of legal language in SLAs. Additionally, the effectiveness of their approach depends heavily on the structure of the agreements, which can vary significantly. The framework allows for the extracted information to be represented in a knowledge graph, enhancing users' ability to make informed decisions.
>
>### Analyses
>
> `Mentions Automated Analysis`: Talk about automated extraction of information \
> `Analysis Type`:  Static \
> `Challenge`: (1) In-depth Analysis of CA

> | Operation  | Atl. name | Artifact| Activities | Role |       Tool         | Paradigm           | Approach                |
> |------------|----------|---------|----------|---------|--------------------|-----------------------|-------------------------|
> | slo-detection | table extraction | SLA | Assessment |  Customer  |    | NLP | web-scrapping, pattern-based|
> | definitions-detection    | Information extraction | SLA | Assessment |  Customer  |  |  NLP | pattern-based |
> | *similar-terms-detection* | *skip-gram deep network model*  | SLA | Assessment |  Customer  | | NLP | Word2vec, skip-gram model |
> | obligations-rights-actor-detection  | deontic logic extractor | SLA | Assessment |  Customer  | NLP | pattern-based, nlp (POS tagging) |
>
> ### Approach
> * Text preprocesing - web scrapping or pdf reader 
> * Information extractor - based-pattern and some NLP
> * Ontology model (graph with the extracted information) 
> * Sparql queries
><img width="940" alt="framework_natolana" src="https://github.com/isa-group/iContracts/assets/44238816/faf00973-5834-47ac-bcfa-bf257e6b8e78">
> 
> #### Code
>
> `Code Url`: https://www.proquest.com/openview/b8367eaa55597c7c14cff0f2e237a54e/1.pdf?pq-origsite=gscholar&cbl=18750&diss=y \
> `Available`: Partial
> 
> #### Tools
> 
> `Name`: n/a \
> `Url`: n/a \
> `Available`: No
>
> #### Datasets
> 
> `Name`: n/a \
> `Url`: n/a \
> `Available`: No

<br>

>### General<a name="semi-automated-capacity"></a>
>
> `Paper title`: Semi-automated Capacity Analysis of Limitation-Aware Microservices Architectures  \
> `Authors`: Rafael Fresno-Aranda, Pablo Fernandez, Amador Duran, Antonio Ruiz-Cortes \
> `Publication`: Economics of Grids, Clouds, Systems, and Services \
> `Year`: 2023 \
> `DOI/URL`: https://doi.org/10.1007/978-3-031-29315-3_7
>
> ### Summary
>This paper introduces the concept of Constraint-Aware Microservice Architectures (LAMAs), which are designed to operate efficiently within the constraints of external API pricing schemes and system capacity limits. The challenges associated with manual analysis of such complex systems are discussed and an automated approach using Constraint Satisfaction and Optimisation Problem (CSOP) techniques is proposed. Through detailed analysis, including the use of metrics, timing and cost dimensions, the paper demonstrates how software architects and DevOps can use this approach to optimise the performance and operational costs of LAMAs. The approach is exemplified by operations that calculate maximum request capacities, minimise costs and determine minimum operational time, ultimately aiding strategic decision-making and improving system scalability and reliability.
>
> ### Analyses
>
> `Mentions Automated Analysis`: Yes \
> `Analysis Type`: Static \
> `Challenge`: (1) In-depth Analysis of CA
>
> | Operation| Atl. name| Artifact| Activities | Role |Tool| Paradigm| Approach|
> |----------|----------|---------|------------|------|----|---------|---------|
> | capacity-analysis |   | pricing | assessment | customer | Smart LAMA | Constraint programming (CSOP) |  |
>
> ### Approach
> * Description of the LAMA to be analysed, JSON based format, LAMA-DL
> * Define three auxiliary operations to set up the CSOP frame
> * Answer the questions using the above analysis operation. Optimisation of key operational parameters such as request capacity, operational cost and time.
>
> #### Code
>
> `Code Url`: https://deepnote.com/workspace/rafael-fresno-ab85b312-0a6a-4a0d-8975-786d40a9e336/project/Smart-LAMA-API-GECON-8434c9b6-8af5-4c17-9f8e-4ba950d39fce/%2Fnotebook.ipynb \
> `Available`: Yes
> 
> #### Tools
> 
> `Name`:  \
> `Url`: \
> `Available`: Not now
>
> #### Datasets
> 
> `Name`: Supplementary Material \
> `Url`: https://zenodo.org/records/7025642 \
> `Available`: It is not a dataset, other information

<br>

>### General<a name="ican"></a>
>
> `Paper title`:  Towards a Systematic Comparison Framework for Cloud Services Customer Agreements \
> `Authors`: Elena Molino-Peña and José María García  \
> `Publication`: Service-Oriented Computing – ICSOC 2023 Workshops \
> `Year`: 2024 \
> `DOI/URL`: https://doi.org/10.1007/978-981-97-0989-2_19
>
> ### Summary
>This paper introduces an automated system for analysing and comparing contracts, consisting of an information extractor and an analysis engine. A prototype was developed that uses LLMs to automatically identify obligations, rights and actors involved in contracts. This prototype also runs a preliminary analysis to assess how a contract benefits the customer versus the supplier. To validate the system, two objectives were set: first, to evaluate the performance of the system in a real scenario by analysing the SLA of different cloud service providers; second, to compare the results of the prototype with other methods, including the Chat GPT model and a framework developed by Natalona et al. using manual analysis as a reference.
>
>### Analyses
>
> `Mentions Automated Analysis`:  Yes\
> `Analysis Type`:  Static\
> `Challenge`: (1) In-depth Analysis of CA
>
> | Operation| Atl. name| Artifact| Activities | Role |Tool| Paradigm| Approach|
> |----------|----------|---------|------------|------|----|---------|---------|
> | obligations-rights-actor-detector  |  | SLA | Assessment |  Customer  |  iCan  | NLP  | Sentence Embedding, LLM |
>
> ### Approach
>
> ![system_workflow](https://github.com/isa-group/iContracts/assets/44238816/eba02a66-1a40-49ce-b863-50782b6d8562)
> 
> #### Code
>
> `Code Url`:  https://github.com/isa-group/iContracts \
> `Available`: Yes
> 
> #### Tools
> 
> `Name`: iCan \
> `Url`: n/a \
> `Available`: No
>
> #### Datasets
> 
> `Name`: slas-obligations-rights-sentences \
> `Url`: https://huggingface.co/datasets/marmolpen3/slas-obligations-rights-sentences \
> `Available`: Yes

<br>

>### General<a name="pricing4SaaS"></a>
>
> `Paper title`: Towards Pricing4SaaS: A Framework for Pricing-Driven Feature Toggling in SaaS \
> `Authors`: Alejandro García-Fernández, José Antonio Parejo, Pablo Trinidad and Antonio Ruiz-Cortés \
> `Publication`: Web Engineering \
> `Year`: 2024 \
> `DOI/URL`: https://doi.org/10.1007/978-3-031-62362-2_30
>
> ### Summary
> This article presents an innovative approach to feature toggling, a vital technique that allows developers to enable or disable features at runtime. However, managing these toggles becomes complex when influenced by changing market dynamics, consumer preferences or pricing policies, especially when linked to user subscriptions. Traditional manual and coded methods fall short in dynamic environments, leading to technical debt and performance issues. To address these challenges, the paper introduces Pricing4SaaS, a centralised pricing configuration system that autonomously adjusts feature toggles based on pricing strategies and market conditions.
> 
>### Analyses
>
> `Mentions Automated Analysis`: No \
> `Analysis Type`: dynamic  \
> `Challenge`: (3) Monitoring and enforcement of CA.
>
> | Operation| Atl. name| Artifact| Activities | Role |Tool| Paradigm| Approach|
> |----------|----------|---------|------------|------|----|---------|---------|
> |  price-consumption-analysis | Pricing-driven feature toggles | pricing | execution | both | Pricing4SaaS | rule-based | - |
>
> ### Approach
> * The Feature Checker component intercepts the request and uses the Pricing Service to evaluate the user's permissions based on a Yaml4SaaS specification. This YAML-based syntax models the rules and conditions of pricing, providing the necessary information to determine which features are available under specific circumstances.
>
> #### Code
>
> `Code Url`: https://github.com/isa-group/Pricing4React/tree/ICWE2024-Demo_Version \
> `Code Url`: https://github.com/isa-group/Pricing4Java/tree/ICWE2024-Demo_Version \
> `Available`: Yes
> 
> #### Tools
> 
> `Name`: petclinic-react (example of use) \
> `Url`: https://github.com/isa-group/petclinic-react/tree/ICWE2024-Demo_Version \
> `Available`: Partial
>
> #### Datasets
> 
> `Name`: Pricing4SaaS - Supplementary Material \
> `Url`: https://zenodo.org/records/10292553 \
> `Available`: Yes

<br>

>### General<a name="pricing4APIs"></a>
>
> `Paper title`: Pricing4APIs: A rigorous model for RESTful API pricings  \
> `Authors`: Rafael Fresno-Aranda, Pablo Fernandez, Antonio Gamez-Diaz, Amador Duran, Antonio Ruiz-Cortes \
> `Publication`: Computer Standards & Interfaces \
> `Year`: 2024 \
> `DOI/URL`: https://doi.org/10.1016/j.csi.2024.103878
>
> ### Summary
> 
>
>
>
>### Analyses
>
> `Mentions Automated Analysis`: Yes \
> `Analysis Type`:  static  \
> `Challenge`: (1) In-depth Analysis of CA
>
> | Operation| Atl. name | Artifact | Activities | Role |Tool| Paradigm| Approach|
> |----------|-----------|----------|------------|------|----|---------|---------|
> | pricing-consistency |  pricing validity | pricing | creation/assessment | both | sla4oai-analyzer | rules-based, validity criteria (?) | |
>
> ### Approach
> * Development of the Pricing4APIs Model 
> * SLA4OAI Serialisation
> * Validation Tool (sla4oai-analyzer)
> * Validation of the Model through analysis of real APIs
> #### Code
>
> `Code Url`: https://github.com/isa-group/sla4oai-analyzer \
> `Available`: Yes
> 
> #### Tools
> 
> `Name`: sla4oai-analyzer \
> `Url`: https://zenodo.org/records/8427768 \
> `Available`: A command-line tool prototype
>
> #### Datasets
> 
> `Name`: Pricing4APIs dataset \
> `Url`: https://zenodo.org/records/8428052 \
> `Available`: Yes

<br>

> ## Summary of results obtained<a name="results"></a>
>### General
>
>| Paper                                          | Operation                           | Paradigm               | Analysis | Artefact| 
>|------------------------------------------------|-------------------------------------|------------------------|----------|---------|
>| [Lomuscio et al.](#sla-runtime-monitoring)  | agreement-compliance                | Constraint programming | Dynamic  |Terms and SLA|
>| [Muller et al.](#salmonada)                 | sla-compliance                      | Constraint programming | Dynamic  | SLA     |
>| [Zeni et al.](#GaiusT)                      | obligations-rigths-detection        | Semantic Web           | Static   | Terms   |
>| [Pande Joshi et](#a-sla)                    | sli-detection                       | Semantic Web           | Static   | SLA     |
>| [De Marco et al. ](#slo-extractor)          | sli-detection, slo-detection        | Classic NLP            | Static   | SLA     |
>| [Harkous et al.](#polisis)                  | gdpr-compliance and legal-question-answering | NLP     | Static   | Terms   |
>| [Lippi et al.](#claudette)                  | uctd-compliance                     | Classic NLP            | Static   | Terms   |
>| [Torre et al.](#AI-assisted)               | gdpr-compliance               | Classic NLP            | Static   | Terms   |
>| [Garcia et al.](#billing_life_cycle)       | sla-compliance and dynamic-pricing | logical operators and rules-based | Dynamic | SLA and Pricing |
>| [Amaral et al.](#gdpr-privacy)             | gdpr-compliance               | Classic NLP            | Static   | Terms   |
>| [F. Ruggeri et al.](#rationale)            | uctd-compliance and uctd-compliance-rationale | Classic NLP     | Static   | Terms   |
>| [Ganapathy et al.](#rich_framework)        | sli-detection, service-credit-detection, definitions-detection, obligations-rigths-detection | Classic NLP and Semantic Web | Static | SLA |
>| [Bo Li et al.](#pricing-operation)         | dynamic-pricing, capacity-analysis, agreement-compliance, runtime-regulation-compliance | | Dynamic | Term, Pricing and SLA |
>| [Fresno et al.](#semi-automated-capacity)  | capacity-analysis                   | Constraint programming | Static   | Pricing  |  
>| [Molino et al.](#ican)                     | obligations-rights-detection             | NLP                    | Static   | SLA     |
>| [A. García-Fernández et al.](#pricing4SaaS)| consumption-analysis                | Rule-based             | Dynamic  | Pricing |
>| [Fresno et al.](#pricing4APIs)             | consistency-analysis                | Rule-based             | Static   | Pricing |
>
>

<table>
  <thead>
    <tr>
      <th>Analysis</th>
      <th>Type</th>
      <th>Operation</th>
      <th>Paper</th>
      <th>Artefact</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="11">Static</td>
      <td rowspan="6">Text Analysis</td>
      <td rowspan="1">sli-detection</td>
      <td><a href="#a-sla">Pande Joshi et</a>, <a href="#slo-extractor">De Marco et al.</a>, <a href="#rich_framework">Ganapathy et al.</a>, <a href="#slo-extractor">De Marco et al.</a></td>
      <td>SLA</td>
    </tr>
    <tr>
      <td rowspan="1">slo-detection</td>
      <td><a href="#slo-extractor">De Marco et al.</a></td>
      <td>SLA</td>
    </tr>
    <tr>
      <td>service-credit-detection</td>
      <td><a href="#rich_framework">Ganapathy et al.</a></td>
      <td>SLA</td>
    </tr>
    <tr>
      <td>definitions-detection</td>
      <td><a href="#rich_framework">Ganapathy et al.</a></td>
      <td>SLA</td>
    </tr>
    <tr>
      <td rowspan="2">obligations-rights-detection</td>
      <td><a href="#GaiusT">Zeni et al.</a></td>
      <td>Terms</td>
    </tr>
    <tr>
      <td><a href="#rich_framework">Ganapathy et al.</a>, <a href="#ican">Molino et al.</a></td>
      <td>SLA</td>
    </tr>
    <tr>
      <td rowspan="2">Regulation Compliance</td>
      <td rowspan="1">gdpr-compliance</td>
      <td><a href="#polisis">Harkous et al.</a>, <a href="#AI-assisted">Torre et al.</a>, <a href="#gdpr-privacy">Amaral et al.</a></td>
      <td>Terms</td>
    </tr>
    <tr>
      <td rowspan="1">uctd-compliance</td>
      <td><a href="#claudette">Lippi et al.</a>, <a href="#rationale">F. Ruggeri et al.</a></td>
      <td>Terms</td>
    </tr>
    <tr>
      <td rowspan="3">Others operations</td>
      <td>privacy-question-answering</td>
      <td><a href="#polisis">Harkous et al.</a></td>
      <td>Terms</td>
    </tr>
    <tr>
      <td>pricing-validity</td>
      <td><a href="#pricing4APIs">Fresno et al.</a></td>
      <td>Pricing</td>
    </tr>
    <tr>
      <td>lama-capacity-analysis</td>
      <td><a href="#semi-automated-capacity">Fresno et al.</a></td>
      <td>Pricing</td>
    </tr>
    <tr>
      <td rowspan="5">Dynamic</td>
      <td rowspan="2">Agreement Compliance</td>
      <td rowspan="1">terms-compliance</td>
      <td><a href="#sla-runtime-monitoring">Lomuscio et al.</a>, <a href="#smart-contracts">Guido Governatori et al.</a>, <a href="#pricing-operation">Bo Li et al.</a></td>
      <td>Terms</td>
    </tr>
    <tr>
      <td rowspan="1">sla-compliance</td>
      <td><a href="#sla-runtime-monitoring">Lomuscio et al.</a>, <a href="#salmonada">Muller et al.</a>, <a href="#billing_life_cycle">Garcia et al.</a>, <a href="#pricing-operation">Bo Li et al.</a></td>
      <td>SLA</td>
    </tr>
    <tr>
      <td rowspan="3">CA driven SaaS</td>
      <td>sla-driven-billing</td>
      <td><a href="#billing_life_cycle">Garcia et al.</a></td>
      <td>Pricing</td>
    </tr>
    <tr>
      <td rowspan="1">sla-driven-capacity-planning</td>
      <td><a href="#pricing-operation">Bo Li et al.</a>, <a href="#sla-driven-capacity">Yousri Kouki</a></td>
      <td>SLA</td>
    </tr>
    <tr>
      <td>pricing-driven-feature-toggling</td>
      <td><a href="#pricing4SaaS">A. García-Fernández et al.</a></td>
      <td>Pricing</td>
    </tr>
  </tbody>
</table>


<table>
  <thead>
    <tr>
      <th>Analysis</th>
      <th>Type</th>
      <th>Operation</th>
      <th>Paper</th>
      <th>Paradigm</th>
      <th>Artefact</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="11">Dynamic</td>
      <td rowspan="7">agreement-compliance</td>
      <td rowspan="3">terms-compliance</td>
      <td><a href="#sla-runtime-monitoring">Lomuscio et al.</a></td>
      <td>Constraint programming</td>
      <td>Terms</td>
    </tr>
    <tr>
      <td><a href="#smart-contracts">Guido Governatori et al.</a></td>
      <td>Smart Contracts</td>
      <td>Terms</td>
    </tr>
    <tr>
      <td><a href="#pricing-operation">Bo Li et al.</a></td>
      <td>No Proposal</td>
      <td>Terms</td>
    </tr>
    <tr>
      <td rowspan="4">sla-compliance</td>
      <td><a href="#sla-runtime-monitoring">Lomuscio et al.</a></td>
      <td>Constraint programming</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td><a href="#salmonada">Muller et al.</a></td>
      <td>Constraint programming</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td><a href="#billing_life_cycle">Garcia et al.</a></td>
      <td>logical operators and rules-based</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td><a href="#pricing-operation">Bo Li et al.</a></td>
      <td>No Proposal</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td rowspan="4">CA driven SaaS</td>
      <td>sla-driven-billing</td>
      <td><a href="#billing_life_cycle">Garcia et al.</a></td>
      <td>logical operators and rules-based</td>
      <td>Pricing</td>
    </tr>
    <tr>
      <td rowspan="2">sla-driven-capacity-planning</td>
      <td><a href="#pricing-operation">Bo Li et al.</a></td>
      <td>No Proposal</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td><a href="#sla-driven-capacity">Yousri Kouki</a></td>
      <td>Queueing theory</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td>pricing-driven-feature-toggling</td>
      <td><a href="#pricing4SaaS">A. García-Fernández et al.</a></td>
      <td>Rule-based</td>
      <td>Pricing</td>
    </tr>
    <tr>
      <td rowspan="17">Static</td>
      <td rowspan="5">regulation-compliance</td>
      <td rowspan="3">gdpr-compliance</td>
      <td><a href="#polisis">Harkous et al.</a></td>
      <td>NLP</td>
      <td>Terms</td>
    </tr>
    <tr>
      <td><a href="#AI-assisted">Torre et al.</a></td>
      <td>Classic NLP</td>
      <td>Terms</td>
    </tr>
    <tr>
      <td><a href="#gdpr-privacy">Amaral et al.</a></td>
      <td>Classic NLP</td>
      <td>Terms</td>
    </tr>
    <tr>
      <td rowspan="2">uctd-compliance</td>
      <td><a href="#claudette">Lippi et al.</a></td>
      <td>Classic NLP</td>
      <td>Terms</td>
    </tr>
    <tr>
      <td><a href="#rationale">F. Ruggeri et al.</a></td>
      <td>Classic NLP</td>
      <td>Terms</td>
    </tr>
    <tr>
      <td rowspan="9">text-analysis</td>
      <td rowspan="3">sli-detection</td>
      <td><a href="#a-sla">Pande Joshi et</a></td>
      <td>Semantic Web</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td><a href="#slo-extractor">De Marco et al.</a></td>
      <td>Classic NLP</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td><a href="#rich_framework">Ganapathy et al.</a></td>
      <td>Classic NLP and Semantic Web</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td>slo-detection</td>
      <td><a href="#slo-extractor">De Marco et al.</a></td>
      <td>Classic NLP</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td>service-credit-detection</td>
      <td><a href="#rich_framework">Ganapathy et al.</a></td>
      <td>Classic NLP and Semantic Web</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td>definitions-detection</td>
      <td><a href="#rich_framework">Ganapathy et al.</a></td>
      <td>Classic NLP and Semantic Web</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td rowspan="3" >obligations-rights-detection</td>
      <td><a href="#GaiusT">Zeni et al.</a></td>
      <td>Semantic Web</td>
      <td>Terms</td>
    </tr>
    <tr>
      <td><a href="#rich_framework">Ganapathy et al.</a></td>
      <td>Classic NLP and Semantic Web</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td><a href="#ican">Molino et al.</a></td>
      <td>NLP</td>
      <td>SLA</td>
    </tr>
    <tr>
      <td rowspan="3">Others operations</td>
      <td>privacy-question-answering</td>
      <td><a href="#polisis">Harkous et al.</a></td>
      <td>NLP</td>
      <td>Terms</td>
    </tr>
    <tr>
      <td>pricing-validity</td>
      <td><a href="#pricing4APIs">Fresno et al.</a></td>
      <td>Rule-based</td>
      <td>Pricing</td>
    </tr>
    <tr>
      <td>lama-capacity-analysis</td>
      <td><a href="#semi-automated-capacity">Fresno et al.</a></td>
      <td>Constraint programming</td>
      <td>Pricing</td>
    </tr>
  </tbody>
</table>


