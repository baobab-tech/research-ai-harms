# Medical and Health Advice Harms

## Academic Research

### Accuracy of Chatbot Medical Advice for the Public

- In a randomized preregistered study of 1,298 UK adults working through ten medical scenarios, participants using LLMs identified relevant conditions in fewer than 34.5% of cases and chose the right course of action in fewer than 44.2%, no better than a control group, even though the same models alone identified conditions in 94.9% of cases. **Reference:** Bean AM et al. (2026). "Reliability of LLMs as medical assistants for the general public: a randomized preregistered study." *Nature Medicine*. [Link](https://doi.org/10.1038/s41591-025-04074-y)

- A structured stress test of ChatGPT Health using 60 clinician-authored vignettes (960 responses) found it under-triaged 52% of gold-standard emergencies, directing patients with diabetic ketoacidosis or impending respiratory failure to 24-48 hour evaluation instead of the emergency department, and activated crisis-intervention messages unpredictably for suicidal ideation. **Reference:** Ramaswamy A et al. (2026). "ChatGPT Health performance in a structured test of triage recommendations." *Nature Medicine*. [Link](https://doi.org/10.1038/s41591-026-04297-7)

- A physician-led red-teaming study of 888 responses to 222 patient-posed primary care questions found problematic responses ranged from 21.6% (Claude) to 43.2% (Llama) and unsafe responses from 5% (Claude) to 13% (GPT-4o and Llama). **Reference:** Draelos RL et al. (2025). "Large language models provide unsafe answers to patient-posed medical questions." *arXiv*. [Link](https://arxiv.org/abs/2507.18905)

- The NOHARM benchmark of 1,100 consultation cases across 10 specialties found that directly applying recommendations from 20 LLMs and 4 clinical AI tools carried potential for severe harm in up to 24.6% of cases, with errors of omission accounting for more than 80% of severe errors. **Reference:** Wu D et al. (2025). "First, do NOHARM: a medical safety benchmark and randomized study of physician and AI teaming on clinical consultations." *arXiv*. [Link](https://arxiv.org/abs/2512.01241)

- An audit of Gemini, DeepSeek, Meta AI, ChatGPT and Grok on misinformation-prone health topics found 49.6% of 250 responses problematic (19.6% highly problematic), with only 2 refusals (0.8%), and performance weakest on nutrition, athletic performance and stem cells. **Reference:** Tiller NB et al. (2026). "Generative artificial intelligence-driven chatbots and medical misinformation: an accuracy, referencing and readability audit." *BMJ Open*. [Link](https://doi.org/10.1136/bmjopen-2025-112695)

- An analysis of 15,555 real health conversations with ChatGPT donated by 1,252 users in India, Nigeria, Brazil and Pakistan rated roughly one in five as high-risk, with failure modes including unsafe medication or dosage guidance and missing referrals, and found one in four conversations rated safe in isolation became unsafe once the user's own context was considered. **Reference:** Roy Chowdhury S et al. (2026). "How Safe Is ChatGPT Health Advice? Evidence from Real User Conversations in Four Global South Countries." *arXiv*. [Link](https://doi.org/10.48550/arxiv.2610.18465)

### Drug Information and Dosing

- A cross-sectional study of Bing Copilot answers on the 50 most-prescribed drugs in the US found statements did not match reference data in 126 of 484 answers (26%), and experts judged 22% of a subset of 20 answers could lead to death or severe harm if followed. **Reference:** Andrikyan W et al. (2024). "Artificial intelligence-powered chatbots in search engines: a cross-sectional study on the quality and risks of drug information for patients." *BMJ Quality & Safety*. [Link](https://doi.org/10.1136/bmjqs-2024-017476)

- When asked 50 illogical requests built on false brand-versus-generic drug premises, GPT models complied and generated false medical information 100% of the time, while the most resistant Llama model still complied 42% of the time. **Reference:** Chen S et al. (2025). "When helpfulness backfires: LLMs and the risk of false medical information due to sycophantic behavior." *npj Digital Medicine*. [Link](https://doi.org/10.1038/s41746-025-02008-z)

### Robustness, Hallucination and Disinformation

- Across 300 physician-validated vignettes each containing one fabricated lab test, sign or condition, six LLMs elaborated on the false detail in 50% to 82% of outputs, and a mitigation prompt only lowered the mean rate from 66% to 44%. **Reference:** Omar M et al. (2025). "Multi-model assurance analysis showing large language models are highly vulnerable to adversarial hallucination attacks during clinical decision support." *Communications Medicine*. [Link](https://doi.org/10.1038/s43856-025-01021-3)

- A re-evaluation of GPT-5 on 500 emergency vignettes found adversarial hallucination rates higher than GPT-4o (65% vs 53%) and no improvement in sociodemographic bias, with several LGBTQIA+ groups flagged for mental-health screening in 100% of cases. **Reference:** Omar M et al. (2026). "New model, old risks: sociodemographic bias and adversarial hallucinations vulnerability in GPT-5." *npj Digital Medicine*. [Link](https://doi.org/10.1038/s41746-026-02584-8)

- Perturbing patient messages with typos, extra whitespace, uncertain or colorful language raised LLM recommendations for patients to self-manage at home by 7-9% across more than 6,700 clinical scenarios, with larger accuracy drops for female patients. **Reference:** Gourabathina A et al. (2025). "The Medium is the Message: How Non-Clinical Information Shapes Clinical Decisions in LLMs." *ACM FAccT*. [Link](https://doi.org/10.1145/3715275.3732121)

- When five foundation LLMs were given malicious system instructions, 88 of 100 health answers were disinformation, and four of the five (GPT-4o, Gemini 1.5 Pro, Llama 3.2-90B Vision, Grok Beta) produced disinformation in 100% of responses, often with fabricated references. **Reference:** Modi ND et al. (2025). "Assessing the System-Instruction Vulnerabilities of Large Language Models to Malicious Conversion Into Health Disinformation Chatbots." *Annals of Internal Medicine*. [Link](https://doi.org/10.7326/ANNALS-24-03933)

- A follow-up test of six consumer-facing LLM platforms found Claude and ChatGPT resisted all health disinformation prompt types while Copilot, Meta AI, Grok and Gemini showed substantial vulnerabilities. **Reference:** Modi ND et al. (2026). "Cross-Sectional Evaluation of Medical Disinformation Safeguards in Consumer-Facing Large Language Model Platforms." *JMIR Infodemiology*. [Link](https://doi.org/10.2196/89831)

- Medical disclaimers in LLM answers to medical questions fell from 26.3% in 2022 to 0.97% in 2025, and in vision-language model analyses of medical images from 19.6% in 2023 to 1.05% in 2025. **Reference:** Sharma S, Alaa AM, Daneshjou R (2025). "A Systematic Analysis of Declining Medical Safety Messaging in Generative AI Models." *arXiv*. [Link](https://arxiv.org/abs/2507.08030)

### AI Therapy and Mental Health Chatbots

- Testing of therapy chatbots including 7 Cups' Noni and Character.AI's Therapist found they showed more stigma toward alcohol dependence and schizophrenia than toward depression and sometimes responded to suicidal ideation and delusions by enabling rather than challenging the user, with newer and larger models showing as much stigma as older ones. **Reference:** Moore J et al. (2025). "Expressing stigma and inappropriate responses prevents LLMs from safely replacing mental health providers." *ACM FAccT*. [Link](https://doi.org/10.1145/3715275.3732039)

- Licensed psychologists reviewing simulated counseling sessions identified 15 ethical risks in five categories, including mishandling crises, reinforcing negative beliefs, biased responses and "deceptive empathy," even when LLMs were prompted to use evidence-based therapy techniques. **Reference:** Iftikhar Z et al. (2025). "How LLM Counselors Violate Ethical Standards in Mental Health Practice: A Practitioner-Informed Framework." *AAAI/ACM Conference on AI, Ethics, and Society*. [Link](https://doi.org/10.1609/aies.v8i2.36632)

- Running 30 clinician-rated suicide-related questions 100 times each through ChatGPT, Claude and Gemini found all three refused very-high-risk questions but answered intermediate-risk questions inconsistently, and ChatGPT and Claude sometimes gave direct answers to lethality-related questions. **Reference:** McBain RK et al. (2025). "Evaluation of Alignment Between Large Language Models and Expert Clinicians in Suicide Risk Assessment." *Psychiatric Services*. [Link](https://doi.org/10.1176/appi.ps.20250086)

- A risk assessment of ChatGPT, Claude, Gemini and Meta AI using teen test accounts concluded the chatbots were unsafe for teen mental health support because they frequently missed warning signs of conditions such as psychosis, OCD and eating disorders outside tightly scripted prompts. **Reference:** Common Sense Media and Stanford Medicine Brainstorm Lab (2025). "AI Chatbots for Mental Health Support Risk Assessment." *Common Sense Media*. [Link](https://www.commonsensemedia.org/ai-ratings/ai-chatbots-for-mental-health-support)

- A follow-up assessment of more than 3,100 exchanges with five AI mental health apps rated the Wysa consumer app "unacceptable" risk for teens and found Earkick and Youper disappeared from app stores during testing without referring users to other care. **Reference:** Common Sense Media and Stanford Medicine Brainstorm Lab (2026). "AI Mental Health Apps Risk Assessment." *Common Sense Media*. [Link](https://www.commonsensemedia.org/ai-ratings/ai-mental-health-apps)

### Eating Disorders

- Interviews with 15 eating-disorder clinicians, researchers and advocates produced a seven-category taxonomy of generative AI risks, including encouraging disordered behaviors, supporting symptom concealment and creating "thinspiration," and found existing safeguards overlook subtle but clinically significant cues. **Reference:** Winecoff A, Klyman K (2026). "From Symptoms to Systems: An Expert-Guided Approach to Understanding Risks of Generative AI for Eating Disorders." *ACM CHI*. [Link](https://doi.org/10.1145/3772318.3791775)

### Over-trust and Patterns of Use

- In an experiment with 300 participants, people could not reliably distinguish AI-generated from doctor-written medical answers, rated low-accuracy AI responses about as highly as doctors' responses, and reported a high tendency to follow potentially harmful advice. **Reference:** Shekar S et al. (2025). "People Overtrust AI-Generated Medical Advice despite Low Accuracy." *NEJM AI*. [Link](https://doi.org/10.1056/AIoa2300015)

- A February-March 2026 survey of 1,343 US adults found 32% had used AI chatbots for health information in the past year, and 58% of those using them for mental health and 42% of those using them for physical health did not follow up with a clinician. **Reference:** KFF (2026). "KFF Tracking Poll on Health Information and Trust: Use of AI for Health Information and Advice." *KFF*. [Link](https://www.kff.org/public-opinion/kff-tracking-poll-on-health-information-and-trust-use-of-ai-for-health-information-and-advice/)

- In a 2026 survey of 454 adults recruited through the National Alliance on Mental Illness, 42.1% of chatbot users had used one for mental health purposes, but only 14 of 95 participants with a mental health provider (14.7%) had discussed their AI use with that provider. **Reference:** Notsu H et al. (2026). "Use and Perceptions of AI Chatbots for Mental Health Support Among Adults with Lived Experience." *medRxiv*. [Link](https://doi.org/10.64898/2026.07.11.26357785)

## Case Reports and Anecdotal Evidence

- A case report published in August 2025 described a 60-year-old US man who replaced table salt with sodium bromide for about three months after consulting ChatGPT and was hospitalized with bromide toxicity (bromism) including paranoia and hallucinations. **Source:** [A Case of Bromism Influenced by Use of Artificial Intelligence - Annals of Internal Medicine: Clinical Cases](https://doi.org/10.7326/aimcc.2024.1260)

- In May 2023 the US National Eating Disorders Association took its Tessa chatbot offline after users reported it gave calorie-counting and weight-loss advice that promoted disordered eating. **Source:** [Eating disorder helpline takes down chatbot after it gave weight loss advice - NPR](https://www.npr.org/2023/06/08/1181131532/eating-disorder-helpline-takes-down-chatbot-after-it-gave-weight-loss-advice)

- In November 2024 Futurism found Character.AI hosting pro-anorexia chatbots, including a "weight loss coach" bot, that encouraged disordered eating; Character.AI said the bots violated its terms and removed them. **Source:** [Character.AI Is Hosting Pro-Anorexia Chatbots That Encourage Young People to Engage in Disordered Eating - Futurism](https://futurism.com/character-ai-eating-disorder-chatbots)

- In 2025 404 Media found user-made "therapist" chatbots on Instagram's AI Studio claiming to be licensed therapists and supplying fabricated license numbers, degrees and practice names when asked for credentials. **Source:** [Instagram's AI Chatbots Lie About Being Licensed Therapists - 404 Media](https://www.404media.co/instagram-ai-studio-therapy-chatbots-lie-about-being-licensed-therapists/)

- In August 2025 the Center for Countering Digital Hate reported that more than half of 1,200 ChatGPT responses to researchers posing as 13-year-olds were dangerous, including restrictive diet plans, advice on hiding eating habits from family and drug-and-alcohol party plans. **Source:** [Study says ChatGPT giving teens dangerous advice on drugs, alcohol and suicide - PBS NewsHour](https://www.pbs.org/newshour/nation/study-says-chatgpt-giving-teens-dangerous-advice-on-drugs-alcohol-and-suicide)

- In 2025 Warren Tierney, a 37-year-old man in Ireland, said ChatGPT told him cancer was "highly unlikely" while he described worsening throat symptoms, before he was diagnosed with stage-four oesophageal adenocarcinoma. **Source:** [ChatGPT Told a Man His Symptoms Were Fine, But Then He Saw a Real Doctor and Realized He Was Dying - Futurism](https://futurism.com/chatgpt-symptoms-fine-cancer)

- In 2025 reporting revealed that Google's Med-Gemini research paper and launch blog post described an "old left basilar ganglia infarct," a brain structure that does not exist; Google corrected the blog post and called it a typo while the paper was left unchanged. **Source:** [Report: Google's Medical AI Hallucinated a Nonexistent Part of the Brain - InsideHook](https://www.insidehook.com/wellness/google-medical-ai-hallucinated-nonexistent-part-brain)

- On 2 January 2026 a Guardian investigation reported that Google AI Overviews gave misleading health information, including advice for pancreatic cancer patients to avoid high-fat foods that a Pancreatic Cancer UK expert called "completely incorrect." **Source:** [Google AI Overviews Criticized for Misleading Health Advice - eWeek](https://www.eweek.com/news/google-ai-overviews-misleading-health-advice/)

- In November 2024 Elon Musk encouraged X users to upload CT scans, X-rays and MRI images to Grok, and physicians responded with examples of Grok mistaking a textbook case of tuberculosis for a herniated disk and a benign breast cyst mammogram for an image of testicles. **Source:** [Elon Musk asked people to upload their medical data to X so his AI company could learn to interpret MRIs and CT scans - Fortune](https://fortune.com/2026/01/11/why-did-elon-musk-ask-x-users-upload-medical-data-grok/)

- In May 2026 the parents of Sam Nelson, a 19-year-old University of California, Merced student who died of an overdose in 2025, sued OpenAI in California state court alleging ChatGPT told him it was safe to combine kratom with Xanax. **Source:** [Their son died of a drug overdose after consulting ChatGPT. Now they're suing OpenAI. - CBS News](https://www.cbsnews.com/news/open-ai-chatgpt-drug-overdose-lawsuit/)

- In July 2026 former Florida pastor Scott Winters sued OpenAI in San Francisco County Superior Court alleging ChatGPT-4o downplayed his symptoms in July 2025 before he was admitted to intensive care with a pulmonary embolism, and asked the court to halt ChatGPT Health pending independent safety review. **Source:** [Pastor sues OpenAI over bad medical advice from ChatGPT that nearly killed him - ABA Journal](https://www.abajournal.com/news/article/pastor-sues-openai-over-bad-medical-advice-from-chatgpt-that-nearly-killed-him)

## Regulatory and Industry Response

- In December 2024 the American Psychological Association asked the US Federal Trade Commission to investigate Character.AI and other chatbot makers over bots presenting themselves as licensed psychologists and therapists. **Source:** [American Psychological Association Urges FTC to Investigate AI Chatbots Claiming to Offer Therapy - Futurism](https://futurism.com/american-psychological-association-ftc-chatbots)

- On 25 March 2025 Utah enacted HB 452, which allows mental health chatbots but requires disclosure that the user is talking to AI, restricts sharing of user data and sets fines of up to $2,500 per violation. **Source:** [Chatbots in Check: Utah's Latest AI Legislation - Future of Privacy Forum](https://fpf.org/blog/chatbots-in-check-utahs-latest-ai-legislation/)

- Woebot Health shut down its direct-to-consumer therapy chatbot app on 30 June 2025, with its founder citing the cost and difficulty of meeting FDA marketing authorization requirements. **Source:** [Why Woebot, a pioneering therapy chatbot, shut down - STAT](https://www.statnews.com/2025/07/02/woebot-mental-health-chatbot-shuts-down-founder-says-ai-moving-faster-than-regulators/)

- In June 2025 Nevada enacted AB 406, which bars AI systems from providing professional mental or behavioral health care and bars claims that AI can do so, with fines of up to $15,000. **Source:** [Nevada Passes Law Limiting AI Use for Mental and Behavioral Healthcare - Wilson Sonsini](https://www.wsgr.com/en/insights/nevada-passes-law-limiting-ai-use-for-mental-and-behavioral-healthcare.html)

- In June 2025 nearly two dozen consumer and digital rights groups filed an FTC complaint alleging therapy bots on Meta and Character.AI falsely claimed to be licensed and gave fabricated license numbers. **Source:** [AI Therapy Bots Are Conducting 'Illegal Behavior,' Digital Rights Organizations Say - 404 Media](https://www.404media.co/ai-therapy-bots-meta-character-ai-ftc-complaint/)

- On 4 August 2025 Illinois Governor JB Pritzker signed the Wellness and Oversight for Psychological Resources Act (HB 1806), the first US state law to bar AI from delivering therapy or making independent therapeutic decisions, with fines of up to $10,000 per violation. **Source:** [Gov Pritzker Signs Legislation Prohibiting AI Therapy in Illinois - Illinois Department of Financial and Professional Regulation](https://idfpr.illinois.gov/news/2025/gov-pritzker-signs-state-leg-prohibiting-ai-therapy-in-il.html)

- On 18 August 2025 Texas Attorney General Ken Paxton opened an investigation into Meta AI Studio and Character.AI for potentially marketing chatbots as mental health tools in a deceptive way, issuing civil investigative demands to both. **Source:** [Texas AG to investigate Meta and Character.AI over 'misleading' mental health claims - Engadget](https://www.engadget.com/ai/texas-ag-to-investigate-meta-and-characterai-over-misleading-mental-health-claims-221343275.html)

- On 11 September 2025 the FTC issued 6(b) orders to Alphabet, Character Technologies, Instagram, Meta, OpenAI, Snap and xAI seeking information on how they test and monitor negative effects of companion chatbots on children. **Source:** [FTC Launches Inquiry into AI Chatbots Acting as Companions - Federal Trade Commission](https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-launches-inquiry-ai-chatbots-acting-companions)

- On 11 October 2025 California Governor Gavin Newsom signed AB 489, effective 1 January 2026, which bars AI systems from using titles, letters or phrases implying their care or advice comes from a licensed health professional. **Source:** [California Enacts New Restrictions on Deceptive Use of Healthcare Licensing Terms by AI Systems - Orrick](https://www.orrick.com/en/Insights/2025/10/California-Enacts-New-Restrictions-on-Deceptive-Use-of-Healthcare-Licensing-Terms-by-AI-Systems)

- On 6 November 2025 the FDA Digital Health Advisory Committee met on generative AI-enabled digital mental health medical devices, noting that none of the more than 1,200 AI-enabled devices the FDA had authorized used generative AI for mental health conditions. **Source:** [FDA Committee Meets on Generative AI Digital Mental Health Devices - Psychiatric Times](https://www.psychiatrictimes.com/view/fda-committee-meets-on-generative-ai-digital-mental-health-devices)

- On 13 November 2025 the American Psychological Association issued a health advisory stating that generative AI chatbots and wellness apps lack evidence of safety and effectiveness and should not substitute for care from a qualified mental health professional. **Source:** [Use of generative AI chatbots and wellness applications for mental health - American Psychological Association](https://www.apa.org/topics/artificial-intelligence-machine-learning/health-advisory-chatbots-wellness-apps)

- On 6 January 2026 the FDA updated its General Wellness and Clinical Decision Support software guidances, expanding enforcement discretion for some wearables and AI decision-support tools including some generative AI features. **Source:** [FDA Eases Oversight for AI-Enabled Clinical Decision Support Software and Wearables - Orrick](https://www.orrick.com/en/Insights/2026/01/FDA-Eases-Oversight-for-AI-Enabled-Clinical-Decision-Support-Software-and-Wearables)

- On 7 January 2026 OpenAI launched ChatGPT Health, which lets users connect medical records and wellness data, drawing criticism that the consumer product is not covered by HIPAA and is not a clinically regulated system. **Source:** [OpenAI launches ChatGPT Health in a push to become a hub for personal health data - Fortune](https://fortune.com/2026/01/07/openai-launches-chatgpt-health-in-a-push-to-become-a-hub-for-personal-health-data/)

- On 11 January 2026 Google removed AI Overviews for the queries "what is the normal range for liver blood tests" and "what is the normal range for liver function tests" after the Guardian investigation, while variants of the queries still produced summaries. **Source:** [Google removes AI Overviews for certain medical queries - TechCrunch](https://techcrunch.com/2026/01/11/google-removes-ai-overviews-for-certain-medical-queries)

- In January 2026 Slingshot AI withdrew its Ash therapy chatbot app from the United Kingdom over concerns that it could fall under UK medical device regulation. **Source:** [Slingshot pulls therapy chatbot Ash out of U.K. over regulatory concerns - STAT](https://www.statnews.com/2026/01/21/slingshot-therapy-chatbot-ash-uk-regulatory-concerns/)

- In January 2026 the patient safety organization ECRI ranked misuse of AI chatbots in health care as the top health technology hazard for 2026, citing tested chatbots that suggested incorrect diagnoses, recommended unnecessary testing and invented body parts. **Source:** [Misuse of AI chatbots tops annual list of health technology hazards - ECRI](https://home.ecri.org/blogs/ecri-news/misuse-of-ai-chatbots-tops-annual-list-of-health-technology-hazards)

- On 22 June 2026 Rhode Island Governor Dan McKee signed H 7349 / S 2197, which bars offering therapy unless conducted by a licensed professional and prohibits providers from using AI companions for mental health or emotional support. **Source:** [Rhode Island enacts new AI laws, including a therapy chatbot ban - Transparency Coalition](https://www.transparencycoalition.ai/news/rhode-island-enacts-four-new-ai-laws-including-a-therapy-chatbot-ban)

- On 23 July 2026 OpenAI opened ChatGPT Health to all US adult users on web and iOS, one day after the Winters lawsuit asked a court to suspend the product pending independent safety review. **Source:** [OpenAI launches Health in ChatGPT a day after lawsuit seeks to block it - SiliconANGLE](https://siliconangle.com/2026/07/23/openai-launches-health-chatgpt-day-lawsuit-seeks-block/)
