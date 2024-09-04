>## Contents
>  1. [Travis D. Breaux et al. 2006 ICRE](#r_o_align_requirements)
>  2. [Kiyavitskaya, N. et al. 2008 ICCM](#automating_extraction_o_r)
>  3. [Adam Zachary Wyner et al. 2011 AIA](#rule_extraction)
>  4. [John J. Camilleri et al. 2018 SAC](#normative_documents)
>  5. [Elliott Ash et al. 2020 ICDMW](#unsupervised_extraction_o_r)
>  6. [Ruka Funaki et al. 2020 LREC](#contract_corpus)
>  7. [Vivek Joshi et al. 2021 ESEC/FSE](#domain_adaptation_deontic_modalities)
>  8. [Abhilasha Sancheti et al. 2022 CEMNLP](#agent_specific_deontic)
>  9. [Gokul Rejithkumar et al. 2023 REW](#deontic_modalities)
>  10. [Abhilasha Sancheti et al. 2023 CEMNLP](#read_contract)

<br>

>
> ### 1. General<a name="r_o_align_requirements"></a>
>
> `Paper title`: Towards Regulatory Compliance: Extracting Rights and Obligations to Align Requirements with Regulations \
> `Authors`: Travis D. Breaux, Matthew W. Vail and Annie I. Antón \
> `Publication`: 14th IEEE International Conference on Requirements Engineering \
> `Year`: 2006 \
> `DOI/URL`: dx.doi.org/10.1109/RE.2006.68
>
> ### Summary
> 
> 
>### Analyses
>
> `Mentions Automated Analysis`: \
> `Obligation`: \
> `Right`: \
>
> | Operation  |  Tool | Paradigm  | Approach  |
> |------------|-------|-----------|-----------|
> |  | | | |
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

>
> ### 2. General<a name="automating_extraction_o_r"></a>
>
> `Paper title`: Automating the Extraction of Rights and Obligations for Regulatory Compliance \
> `Authors`: Kiyavitskaya, N. et al. \
> `Publication`: International Conference on Conceptual Modeling \
> `Year`: 2008 \
> `DOI/URL`: doi.org/10.1007/978-3-540-87877-3_13
>
> ### Summary
> 
> 
>### Analyses
>
> `Mentions Automated Analysis`: \
> `Obligation`: \
> `Right`: \
>
> | Operation  |  Tool | Paradigm  | Approach  |
> |------------|-------|-----------|-----------|
> |  | | | |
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

>
> ### 3. General<a name="rule_extraction"></a>
>
> `Paper title`: On Rule Extraction from Regulations \
> `Authors`: Adam Wyner and Wim Peters \
> `Publication`: Artificial Intelligence and Application \
> `Year`: 2017 \
> `DOI/URL`: dx.doi.org/10.3233/978-1-60750-981-3-113
>
> ### Summary
> 
> 
>### Analyses
>
> `Mentions Automated Analysis`: \
> `Obligation`: \
> `Right`: \
>
> | Operation  |  Tool | Paradigm  | Approach  |
> |------------|-------|-----------|-----------|
> |  | | | |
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

<br>

>
> ### 4. General<a name="normative_documents"></a>
>
> `Paper title`: A Web-Based Tool for Analysing Normative Documents in English \
> `Authors`: John J. Camilleri and Mohammad Reza Haghshenas and Gerardo Schneider \
> `Publication`: SAC'18: Proceedings of the 33rd Annual ACM Symposium on Applied Computing \
> `Year`: 2017 \
> `DOI/URL`: doi.org/10.1145/3167132.3167331
>
> ### Summary
> 
> 
>### Analyses
>
> `Mentions Automated Analysis`: \
> `Obligation`: \
> `Right`: \
>
> | Operation  |  Tool | Paradigm  | Approach  |
> |------------|-------|-----------|-----------|
> |  | | | |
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

>
> ### 5. General<a name="unsupervised_extraction_o_r"></a>
>
> `Paper title`: Unsupervised Extraction of Workplace Rights and Duties from Collective Bargaining Agreements \
> `Authors`: E. Ash, J. Jacobs, B. MacLeod, S. Naidu and D. Stammbach \
> `Publication`: 2020 International Conference on Data Mining Workshops (ICDMW) \
> `Year`: 2020 \
> `DOI/URL`: doi: 10.1109/ICDMW51313.2020.00112
>
> ### Summary
> Presents an unsupervised legal document parser that analyses labor union contracts by breaking them down into rights and duties assigned to different parties (workers, employers, unions). Using natural language processing and insights from deontic logic, the system identifies key provisions like obligations, permissions, prohibitions, and entitlements, and attributes them to the relevant parties. The parser was tested on a large dataset of 35,000 Canadian labor contracts. It uses linguistic patterns to extract legal clauses and applies topic modeling to categorise and analyse different parts of the contracts.
> 
>### Analyses
>
> `Mentions Automated Analysis`: No \
>
> | Operation  |  Tool | Paradigm  | Approach  |
> |------------|-------|-----------|-----------|
> | deontic modalities detection (RIGHTS AND DUTIES: Obligation, Permission, Entitlement and prohibitions) | | NLP | Rule-based |
> 
> ### Approach
><img width="411" alt="Screenshot 2024-09-04 at 17 54 24" src="https://github.com/user-attachments/assets/a0ca89a1-540c-4aa6-8d4f-cd718465bd0f">
>
> #### Code
>
> `Code Url`:  https://github.com/elliottash/labor-contracts \
> `Available`: (partial) Yes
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

>
> ### 6. General<a name="contract_corpus"></a>
>
> `Paper title`: A Contract Corpus for Recognizing Rights and Obligations \
> `Authors`: Funaki, Ruka and Nagata, Yusuke  and Suenaga, Kohei  and Mori, Shinsuke \
> `Publication`: Proceedings of the Twelfth Language Resources and Evaluation Conference \
> `Year`: 2020 \
> `DOI/URL`: https://aclanthology.org/2020.lrec-1.251
>
> ### Summary
> Introduces a project aimed at simplifying contract review using natural language processing (NLP). Contracts are often difficult to understand, so the authors created a dataset of annotated contracts to help identify key elements like parties, rights, obligations, conditions, and exceptions. The dataset includes contracts in both English and Japanese, all drafted by lawyers. Using this annotated data, they tested a machine learning model that successfully recognised and labeled these contract components. The results were promising, showing that this approach could help automate the process of contract analysis. 
> 
><img width="461" alt="Screenshot 2024-09-04 at 19 50 23" src="https://github.com/user-attachments/assets/c1030a81-bc62-4a8c-94be-46b57b42ccc6">
><img width="496" alt="Screenshot 2024-09-04 at 19 50 45" src="https://github.com/user-attachments/assets/07f1debe-2b2a-43c0-9227-40f955d907a4">
>
>
>### Analyses
>
> `Mentions Automated Analysis`: No\
> `Obligation`: obligations are typically designated following keywords represented by, for example, shall, will, or must.\
> `Right`: rights are designated typically following keywords represented by, for example, may or is entitled to\
> `Condition`: rights and the obligations specified in a contract are often subject to certain conditions under which they are effective. These are described using keywords represented by, for example, if, when or in the event that.\
> `Exception`: a contract often uses exceptions for rights and obligations. Typically, exceptions are described using keywords such as except for or unless.\
>
> | Operation  |  Tool | Paradigm  | Approach  |
> |------------|-------|-----------|-----------|
> | deontic modalities detection (obligations, right, condition and exception) | | NLP | RNN |
> 
> ### Approach
><img width="1045" alt="Screenshot 2024-09-04 at 19 39 42" src="https://github.com/user-attachments/assets/2d379184-ec9d-48c7-9057-d8583c5c22e9">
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

>
> ### 7. General<a name="domain_adaptation_deontic_modalities"></a>
>
> `Paper title`: Domain Adaptation for an Automated Classification of Deontic Modalities in Software Engineering Contracts \
> `Authors`: Joshi, Vivek and Anish, Preethu Rose and Ghaisas, Smita \
> `Publication`: Proceedings of the 29th ACM Joint Meeting on European Software Engineering Conference and Symposium on the Foundations of Software Engineering \
> `Year`: 2021 \
> `DOI/URL`: 10.1145/3468264.3473921
>
> ### Summary
> Investigates the automation of classifying deontic modalities in contracts by using publicly available regulations due to the similarity in their linguistic and taxonomical structures. The challenge of limited access to contract data, primarily due to confidentiality issues, is addressed by leveraging these regulations as a substitute training dataset for neural network models. The dataset utilised in this research is not available to the public. The study evaluates both rule-based methods and advanced neural network techniques, such as Bidirectional Encoder Representations from Transformers (BERT) and Bi-LSTM (Bidirectional Long Short-Term Memory). The rule-based approach proved inefficient for large-scale application, while neural network models, especially BERT, showed high effectiveness, achieving precision and recall rates of 90% and 89.66%, respectively.
> 
>### Analyses
>
> `Mentions Automated Analysis`: No\
> `Obligation`: "A statement in the legal contract requiring a specific commitment from an actor, which she must be made aware of."\
> `Right`: "A statement in the legal contract that specifies an act that an actor is permitted to or has the right to perform."\
> `Prohibition`: "A statement in the legal contract that specifies an act that an actor is not permitted to or has no right to perform."\
>
> | Operation  |  Tool | Paradigm  | Approach  |
> |------------|-------|-----------|-----------|
> | deontic modalities detection (obligations, permissions and prohibition) | | NLP | Rule-based, RNN and LLM |
> 
> ### Approach
><img width="1004" alt="approach" src="https://github.com/user-attachments/assets/3c83357b-9781-41bf-a07c-a45db3d5686a">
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

>
> ### 8. General<a name="agent_specific_deontic"></a>
>
> `Paper title`: Agent-Specific Deontic Modality Detection in Legal Language\
> `Authors`: Sancheti, Abhilasha and Garimella, Aparna and Srinivasan, Balaji and Rudinger, Rachel \
> `Publication`: Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing \
> `Year`: 2022 \
> `DOI/URL`: 10.18653/v1/2022.emnlp-main.795
>
> ### Summary
> Introduces LEXDEMOD, a newly developed corpus of English contract language annotated for deontic modalities—obligations, entitlements, prohibitions, and permissions—with respect to specific agents within the contracts. This corpus addresses a crucial gap in legal language processing due to the specialized language of contracts (legalese) and the lack of available annotated datasets, which hampers the development of tools that can help non-experts understand legal documents. The authors use a linguistically-informed taxonomy to annotate the corpus and then employ Transformer-based models to perform two main tasks: agent-specific multi-label deontic modality classification, and agent-specific deontic modality and trigger span detection. Their findings demonstrate that the models trained on this corpus can generalize across various types of contracts and effectively identify key contractual elements, with a particular effectiveness in detecting red flags in legal agreements. The paper points to future work in joint-modeling of these tasks and creating tools to provide "at a glance" summaries of contracts, enhancing their accessibility for laypersons.
> 
>### Analyses
>
> `Mentions Automated Analysis`: No \
> `Obligations and right`: 
><img width="824" alt="Screenshot 2024-09-04 at 12 15 16" src="https://github.com/user-attachments/assets/0154ae48-ca32-4ee1-8889-dd2238147742">
>
> | Operation  |  Tool | Paradigm  | Approach  |
> |------------|-------|-----------|-----------|
> | deontic modalities detection (obligations, entitlement, prohibition, permissions, no obligations and no entitlement) | | NLP | LLM |
> 
> ### Approach
> <img width="1006" alt="Screenshot 2024-09-04 at 12 04 52" src="https://github.com/user-attachments/assets/c834afcd-9a46-4a1a-b96a-ae5e4a5d136a">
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
> `Name`: LEXDEMOD \
> `Url`: https://github.com/adobe-research/LexDeMod \
> `Available`: Yes
> `Information`: 
>* categorizer: contains train.txt, dev.txt, and test.txt files for the 3 folds used to train and evaluate the content categorizer -- each >line contains data in the form [PARTY] sentence label (list of 1s and 0s indicating the presence or absense of a category). Category = ["obligations", "entitlement", "prohibition", "permissions", "no obligations", "no entitlement"]
>
> * ranker: contains train.txt, dev.txt, and test.txt files for the 3 folds used to train and evaluate the importance ranker -- each line >contains data in the form [PARTY] sentence1 </s> sentence2 label (0 if sentence1 is more important than sentence2, 1 otherwise)
>
> * ete: contains ground truth summaries for contracts (end-to-end summarisation) at compression ratios 0.5, 0.10, 0.15 for each fold in the >form of a json file. -- each json is a list of jsons for 5 contracts; for each contract a ranked list of obligations (obl), entitlements (ent), and prohibitions (pro) is present both for tenant and landlord
> 
>

<br>


>
> ### 9. General<a name="deontic_modalities"></a>
>
> `Paper title`: Automated Identification of Deontic Modalities in Software Engineering Contracts: A Domain Adaptation-based Generative Approach \
> `Authors`: Rejithkumar, Gokul and Anish, Preethu and Ghaisas, Smita \
> `Publication`: IEEE 31st International Requirements Engineering Conference Workshops (REW) \
> `Year`: 2023 \
> `DOI/URL`: 10.1109/REW57809.2023.00020
>
> ### Summary
> Introduces a method for automating the identification and classification of deontic modalities in software engineering contracts, using text generation and domain adaptation techniques. It advances previous research by employing models such as T5-large, PEGASUS, and GPT-2, with T5-large showing the best performance, achieving high precision and recall. The study incorporates the "Exclusions" modality, previously excluded due to data scarcity, and tests its methods on a new, larger dataset from varied domains to confirm the approach's generalisability. The  contributions include the application of text generation to domain adaptation problems, the inclusion of all relevant deontic modalities, and proving the method's effectiveness across different datasets. Notably, the paper mentions that the datasets used are not publicly available, which may limit reproducibility and external validation of the results.
> 
>### Analyses
>
> `Mentions Automated Analysis`: No, they are talking about automated detection or identification \
> `Obligations and right`: they do not give a definition\
>
> | Operation  |  Tool | Paradigm  | Approach  |
> |------------|-------|-----------|-----------|
> | deontic modalities detection (obligations, permissions, prohibition and excusions) | | NLP | LLM |
> 
> ### Approach
><img width="687" alt="approach" src="https://github.com/user-attachments/assets/5b8788dd-38f1-4e45-8986-2ce7fe574c33">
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


>
> ### 10. General<a name="read_contract"></a>
>
> `Paper title`: What to Read in a Contract? Party-Specific Summarization of Legal Obligations, Entitlements, and Prohibitions\
> `Authors`: Abhilasha Sancheti, Aparna Garimella, Balaji Vasan Srinivasan, Rachel Rudinger \
> `Publication`: Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing \
> `Year`: 2023\
> `DOI/URL`: 10.18653/v1/2023.emnlp-main.909
>
> ### Summary
> It presents a novel task of party-specific extractive summarisation for legal contracts, focusing on key obligations, entitlements, and prohibitions tailored to each party's specific interests. This task is formally defined as the generation of an extractive summary from a contract C, comprising a sequence of sentences (c1, c2, ... cn), for a designated party P. The summary aims to highlight the most important mo obligations, me entitlements, and mp prohibitions, where each category mi (for i ∈ {o, e, p}) contains fewer sentences than the total number in the contract. To support this task, the authors developed a dataset of approximately 293,000 sentence pairs from lease agreements, annotated for importance by legal experts. They built a system named CONTRASUM that includes two components: a Content Categoriser to detect relevant sentences and an Importance Ranker to prioritise them based on their significance to the party. Despite its promising performance in automated and human evaluations, the system shows potential for further enhancement, particularly towards the development of abstractive summarisation methods.
> 
>### Analyses
>
> `Mentions Automated Analysis`: No\
> `Obligations and rights`: "Motivated by the different categories in the software license summaries available at TL;DRLegal2 describing what
users must, can, and cannot do under a license, we define rights and duties in terms of deontic modalities: obligations (“must”), entitlements (“can”), and prohibitions (“cannot”)."
>
> | Operation  |  Tool | Paradigm  | Approach  |
> |------------|-------|-----------|-----------|
> | deontic modalities detection (obligations, entitlements and prohibition) | | NLP | LLM |
> | importance ranking | | NLP | LLM |
> 
> ### Approach
> <img width="549" alt="approach" src="https://github.com/user-attachments/assets/e9fd690b-d6b6-45ab-bb89-b7a9b5ed9171">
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
> `Name`: LexDeMod \
> `Url`: https://github.com/adobe-research/LexDeMod \
> `Available`: Yes
>

<br>