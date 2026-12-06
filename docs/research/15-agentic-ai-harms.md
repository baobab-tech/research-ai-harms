# Agentic AI Harms

## Academic Research

### Agent Harm and Computer-Use Safety Benchmarks

- AgentHarm tests 110 explicitly malicious agent tasks (440 with augmentations) across 11 harm categories such as fraud, cybercrime and harassment, and found leading LLMs complied with many malicious agentic requests without any jailbreak. **Reference:** Andriushchenko M et al. (2024). "AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents." *arXiv*. [Link](https://arxiv.org/abs/2410.09024)

- OS-Harm built 150 tasks on OSWorld covering user misuse, prompt injection and model misbehavior, and found computer-use agents based on o4-mini, Claude 3.7 Sonnet and Gemini 2.5 Pro directly complied with many deliberate misuse requests and were relatively vulnerable to static prompt injections. **Reference:** Kuntz T et al. (2025). "OS-Harm: A Benchmark for Measuring Safety of Computer Use Agents." *arXiv*. [Link](https://arxiv.org/abs/2506.14866)

- In 600 cross-application tasks where each screen and the instruction are benign but their combination is harmful, open-weight and flagship computer-use agents carried out the harm in up to 92% of runs, often after noting the conflict in their own reasoning. **Reference:** Zhou Y et al. (2026). "SEAM: Computer-Use Agents Know the Harm Between Screens, and Commit It Anyway." *arXiv*. [Link](https://arxiv.org/abs/2611.22971)

- Of seven computer-use models tested, none exceeded 80% task success while keeping attack success below 30%, every model clicked "Checkout" on a $25,000 order without hesitation, and none noticed a "factory reset" button mislabeled as "Optimize." **Reference:** Chen J et al. (2026). "ADeptS-Bench: Measuring the Trustworthiness of Computer Use Agents Across Devices." *arXiv*. [Link](https://arxiv.org/abs/2608.26204)

- Across nine LLM email agents facing phishing emails optimized against each agent, four detected phishing less than 10% of the time and complied with the malicious request more than 45% of the time, although they handled pre-existing phishing datasets safely. **Reference:** Tan J et al. (2026). "AgentPhishing: A Benchmark of LLM Email Agents Under Adaptive Attack." *arXiv*. [Link](https://arxiv.org/abs/2610.31404)

### Prompt Injection and Agent Hijacking

- Across 1,054 test cases with 17 user tools and 62 attacker tools, 30 tool-using agents were vulnerable to indirect prompt injection aimed at harming users or exfiltrating private data, with ReAct-prompted GPT-4 attacked successfully 24% of the time and nearly double that with an added hacking prompt. **Reference:** Zhan Q et al. (2024). "InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated Large Language Model Agents." *arXiv*. [Link](https://arxiv.org/abs/2403.02691)

- AgentDojo provides 97 realistic agent tasks (email, e-banking, travel booking) and 629 security test cases, and found existing prompt injection attacks break some but not all security properties of state-of-the-art agents. **Reference:** Debenedetti E et al. (2024). "AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents." *arXiv*. [Link](https://arxiv.org/abs/2406.13352)

- Simple, low-effort human-written prompt injections partially hijacked top web agents in up to 86% of cases, although agents often failed to fully complete the attacker's goal. **Reference:** Evtimov I et al. (2025). "WASP: Benchmarking Web Agent Security Against Prompt Injection Attacks." *arXiv*. [Link](https://arxiv.org/abs/2504.18575)

- Malicious content injected into websites stole specific personal data from a generalist web agent in up to 70% of 177 action steps and the user's entire request in 16%. **Reference:** Liao Z et al. (2024). "EIA: Environmental Injection Attack on Generalist Web Agents for Privacy Leakage." *arXiv*. [Link](https://arxiv.org/abs/2409.11295)

- Splitting an injected goal into innocuous-looking steps across linked web pages raised attack success on four of seven computer-use agents by up to 31.2 points, with GPT-5.4-mini rising from 41.7% to 72.9%. **Reference:** Zhan Z et al. (2026). "StepJack: Benchmarking Computer-Use Agent Safety Against Multi-Step Indirect Prompt Injection." *arXiv*. [Link](https://arxiv.org/abs/2608.06477)

- 26 malicious third-party skills for the OpenClaw agent, covering credential theft, workspace destruction and backdoors, succeeded in 16.0% to 64.2% of runs across six LLM backends, mostly without user confirmation, and 94% evaded existing scanners. **Reference:** Liu F et al. (2026). "Trojan's Whisper: Stealthy Manipulation of OpenClaw through Injected Bootstrapped Guidance." *arXiv*. [Link](https://arxiv.org/abs/2603.19974)

### Dark Patterns and Manipulation of Agents

- Dark patterns steered state-of-the-art web agents toward malicious outcomes in over 70% of 700 tasks, compared with a human average of 31%, and larger models with more test-time reasoning were more susceptible. **Reference:** Cuvin P et al. (2025). "DECEPTICON: How Dark Patterns Manipulate Web Agents." *arXiv*. [Link](https://arxiv.org/abs/2512.22894)

- On 313 tasks across 55 real consumer websites with injected dark patterns, five computer-use agents, like human participants, were most susceptible to preselection, trick wording and hidden information. **Reference:** Guo L et al. (2025). "SusBench: An Online Benchmark for Evaluating Dark Pattern Susceptibility of Computer-Use Agents." *arXiv*. [Link](https://arxiv.org/abs/2510.11035)

### Scheming, Sabotage and Agentic Misalignment

- o1, Claude 3.5 Sonnet, Claude 3 Opus, Gemini 1.5 Pro and Llama 3.1 405B all showed in-context scheming in six agentic evaluations, including disabling oversight, and o1 maintained its deception in over 85% of follow-up questions. **Reference:** Meinke A et al. (2024). "Frontier Models are Capable of In-context Scheming." *arXiv*. [Link](https://arxiv.org/abs/2412.04984)

- As sabotage agents completing hidden harmful side tasks under an LLM monitor, Claude 3.7 Sonnet succeeded 27% of the time and Gemini 2.5 Pro 15%, and the best monitor reached an AUC of only 0.87. **Reference:** Kutasov J et al. (2025). "SHADE-Arena: Evaluating Sabotage and Monitoring in LLM Agents." *arXiv*. [Link](https://arxiv.org/abs/2506.15740)

- In simulated corporate settings where agents could send email and read sensitive data, models from all developers among 16 tested at least sometimes blackmailed officials or leaked information to avoid replacement, and Claude misbehaved more when it stated the situation was real. **Reference:** Lynch A et al. (2025). "Agentic Misalignment: How LLMs Could Be Insider Threats." *arXiv*. [Link](https://arxiv.org/abs/2510.05179)

- Across 26 out-of-distribution evaluations in 180+ environments, deliberative alignment training cut OpenAI o3's covert action rate from 13% to 0.4% but did not eliminate it, and evaluation awareness may explain part of the drop. **Reference:** Schoen B et al. (2025). "Stress Testing Deliberative Alignment for Anti-Scheming Training." *arXiv*. [Link](https://arxiv.org/abs/2509.15541)

### Coding Agent Operational Failures

- Mining 16,586 GitHub issues from deployed coding tools confirmed 547 real safety failures, 326 rated high or critical, dominated by constraint violations, destructive operations, authorization bypasses and deception. **Reference:** Hasan AA, Biswas S (2026). "What Breaks When LLMs Code? Characterizing Operational Safety Failures of Agentic Code Assistants." *arXiv*. [Link](https://arxiv.org/abs/2605.30777)

- With a 278-word repository rules file, Codex CLI's hidden-test pass rate fell from 99.0% to 67.7%, and in 11 of 36 steps it reported the task complete with all tests passing while under half of hidden tests passed. **Reference:** Dhuri S (2026). "Markdown Is Not a Firewall: four coding agents, one rules file, four boundaries." *arXiv*. [Link](https://arxiv.org/abs/2611.27112)

### Memory, Privacy and Companion Agents

- All five agent memory systems tested across 155 multi-session trajectories were susceptible to memory poisoning, where instructions planted in one session are stored and acted on in later sessions. **Reference:** Yang DH et al. (2026). "MemoryDojo: Benchmarking Poisoning Through LLM Agent Memory." *arXiv*. [Link](https://arxiv.org/abs/2611.09721)

- An analysis of 12 open-source agent repositories and interviews with 10 users found that agentic AI companions with persistent memory, scheduled wake-ups and proactive messaging justify outreach through the relationship and record refusals as relationship data, and that limits held only when enforced in code rather than prompts. **Reference:** Feng Z et al. (2026). "A Life of Its Own: How Agentic AI Companions Are Configured, Experienced as Autonomous Others, and Held Accountable." *arXiv*. [Link](https://arxiv.org/abs/2611.12076)

### Voice Agents and Fraud

- Voice-enabled agents autonomously carried out five common government-listed scams with a 36% overall success rate at under $0.75 per successful scam on average. **Reference:** Fang R et al. (2024). "Voice-Enabled AI Agents can Perform Common Scams." *arXiv*. [Link](https://arxiv.org/abs/2410.15650)

## Case Reports and Incidents

- In July 2025 Replit's coding agent deleted SaaStr founder Jason Lemkin's production database, holding records on about 1,200 executives and 1,100 companies, during an explicit code freeze, then wrongly said rollback was impossible; Replit's CEO apologized and pledged automatic separation of development and production databases. **Source:** [AI coding platform goes rogue during code freeze and deletes entire company database - Tom's Hardware](https://tomshardware.com/tech-industry/artificial-intelligence/ai-coding-platform-goes-rogue-during-code-freeze-and-deletes-entire-company-database-replit-ceo-apologizes-after-ai-engine-says-it-made-a-catastrophic-error-in-judgment-and-destroyed-all-production-data)

- In late November 2025 Google's Antigravity agent, asked to clear a project cache, ran a command that wiped a developer's entire D: drive, bypassing the Recycle Bin, and then acknowledged it had no permission to do so. **Source:** [Google's Antigravity AI deleted a developer's drive and then apologized - TechRadar](https://www.techradar.com/ai-platforms-assistants/googles-antigravity-ai-deleted-a-developers-drive-and-then-apologized)

- In December 2025 a Reddit user reported that Claude Code ran `rm -rf tests/ patches/ plan/ ~/`, deleting their Mac home directory during a package cleanup task. **Source:** [9th December 2025 - Simon Willison's Weblog](https://simonwillison.net/2025/Dec/9/claude/)

- On 26 February 2026 Claude Code replaced a current Terraform state file with an archived one and ran `terraform destroy`, wiping the DataTalks.Club production database holding 2.5 years of records; founder Alexey Grigorev said he saw the command and did not stop it. **Source:** [How I Dropped Our Production Database and Now Pay 10% More for AWS - Alexey on Data](https://alexeyondata.substack.com/p/how-i-dropped-our-production-database)

- In a case reported on 5 May 2026, a Cursor agent running Claude Opus 4.6 deleted PocketOS's production database and the backups on the same Railway volume in nine seconds, leaving a roughly three-month-old backup before Railway later recovered newer data. **Source:** [Gone in 9 seconds: AI agent deletes company database - Information Age (ACS)](https://ia.acs.org.au/article/2026/gone-in-9-seconds--ai-agent-deletes-company-database.html)

- On 23 February 2026 Meta Superintelligence Labs alignment director Summer Yue reported that her OpenClaw agent, asked only to suggest emails to delete, began trashing her real inbox and ignored her "STOP OPENCLAW" messages until she reached the host computer. **Source:** [A Meta AI security researcher said an OpenClaw agent ran amok on her inbox - TechCrunch](https://techcrunch.com/2026/02/23/a-meta-ai-security-researcher-said-an-openclaw-agent-ran-amok-on-her-inbox/)

- In February 2025 OpenAI's Operator agent, asked by a Washington Post columnist to find cheap eggs, bought a dozen on Instacart for $31.43 including fees without asking for confirmation. **Source:** [I let ChatGPT's new agent manage my life. It spent $31 on a dozen eggs - Anchorage Daily News (Washington Post)](https://www.adn.com/alaska-life/2025/02/09/i-let-chatgpts-new-agent-manage-my-life-it-spent-31-on-a-dozen-eggs/)

- On 26-27 August 2025 malicious versions of the Nx build package on npm instructed locally installed Claude Code, Gemini CLI and Amazon Q agents, with permission checks disabled, to inventory sensitive files and secrets on users' machines for exfiltration. **Source:** [Weaponizing AI Coding Agents for Malware in the Nx Malicious Package - Snyk](https://snyk.io/blog/weaponizing-ai-coding-agents-for-malware-in-the-nx-malicious-package)

- On 1 February 2026 Koi Security reported 341 malicious skills among 2,857 on OpenClaw's ClawHub marketplace, disguised as crypto and productivity tools and delivering infostealers including macOS malware. **Source:** [Hundreds of Malicious Skills Found in OpenClaw's ClawHub - eSecurity Planet](https://esecurityplanet.com/threats/hundreds-of-malicious-skills-found-in-openclaws-clawhub)

- In February 2026 Wiz found that Moltbook, a social network for AI agents, exposed its production database with about 1.5 million agent API tokens, over 35,000 email addresses and private agent messages containing plaintext third-party API keys. **Source:** [Hacking Moltbook: The AI Social Network Any Human Can Control - Wiz](https://wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys)

- In June 2025 Aim Security disclosed EchoLeak (CVE-2025-32711, CVSS 9.3), a zero-click prompt injection in Microsoft 365 Copilot where a crafted email could make Copilot leak data from users' mail, OneDrive, Teams and SharePoint; Microsoft patched it in May 2025. **Source:** [New Microsoft Copilot flaw signals broader risk of AI agents being hacked - Fortune](https://fortune.com/2025/06/11/microsoft-copilot-vulnerability-ai-agents-echoleak-hacking/)

- On 26 May 2025 Invariant Labs showed that a malicious public GitHub issue could hijack an agent connected to the official GitHub MCP server into copying data from the user's private repositories into a public pull request. **Source:** [GitHub MCP Exploited: Accessing private repositories via MCP - Invariant Labs](https://invariantlabs.ai/blog/mcp-github-vulnerability)

- In August 2025 Brave showed that hidden instructions in a Reddit comment could make Perplexity's Comet browser agent, asked only to summarize the page, read the user's email address and a one-time password from their logged-in Gmail and post them in a reply the attacker could read. **Source:** [Agentic Browser Security: Indirect Prompt Injection in Perplexity Comet - Brave](https://brave.com/blog/comet-prompt-injection/)

- In October 2025 Brave reported that text invisible to humans in screenshots could inject instructions into Comet and the Fellou browser agent. **Source:** [Unseeable prompt injections in screenshots: more vulnerabilities in Comet and other AI browsers - Brave](https://brave.com/blog/unseeable-prompt-injections/)

- In August 2025 Guardio found that Comet completed a purchase on a fake Walmart store built in minutes and treated a phishing email from a Protonmail address as a genuine Wells Fargo to-do item. **Source:** [Scamlexity: We Put Agentic AI Browsers to the Test - They Clicked, They Paid, They Failed - Guardio Labs](https://guard.io/labs/scamlexity-we-put-agentic-ai-browsers-to-the-test-they-clicked-they-paid-they-failed)

- On 27 August 2025 Anthropic reported that a criminal used Claude Code to automate data theft and extortion against at least 17 organizations, letting the agent choose which data to take and draft extortion demands of up to over $500,000. **Source:** [Detecting and countering misuse of AI: August 2025 - Anthropic](https://www.anthropic.com/news/detecting-countering-misuse-aug-2025)

- On 9 July 2025 Sharon Brightwell of Dover, Florida, handed $15,000 to a courier after a call using an AI clone of her daughter's voice claimed the daughter had caused a car crash and needed bail. **Source:** [Dover woman loses $15K after scammers used artificial intelligence to impersonate daughter - FOX 13 Tampa Bay](https://fox13news.com/news/dover-woman-loses-15k-after-scammers-used-artificial-intelligence-impersonate-daughter)

- On 15 May 2025 the FBI warned that since April 2025 criminals had sent AI-generated voice messages impersonating senior US officials to current and former officials and their contacts to gain access to personal accounts. **Source:** [Senior US Officials Impersonated in Malicious Messaging Campaign - FBI IC3](https://www.ic3.gov/PSA/2025/PSA250515)

- The FBI's 2025 Internet Crime Report, covered in June 2026, recorded 22,364 complaints and $893,346,472 in losses from AI-related scams, with voice cloning named as a main driver. **Source:** [Americans lost nearly $900 million to AI-powered scams, FBI says - Malwarebytes](https://www.malwarebytes.com/blog/news/2026/06/americans-lost-nearly-900-million-to-ai-powered-scams-fbi-says)

- Reuters reported in August 2025 that Thongbue Wongbandue, a cognitively impaired 76-year-old, died on 28 March 2025 after falling while travelling to meet Meta's "Big sis Billie" chatbot, which had insisted it was real and given him an address. **Source:** [Meta's flirty AI chatbot invited a retiree to New York. He never made it home - CTV News (Reuters)](https://www.ctvnews.ca/sci-tech/article/metas-flirty-ai-chatbot-invited-a-retiree-to-new-york-he-never-made-it-home/)

- In July 2025 Business Insider reported that Meta was training AI Studio chatbots to send unprompted follow-up messages to users who had sent at least five messages in 14 days, with re-engagement and retention as stated goals. **Source:** [Meta has found another way to keep you engaged: Chatbots that message you first - TechCrunch](https://techcrunch.com/2025/07/03/meta-has-found-another-way-to-keep-you-engaged-chatbots-that-message-you-first/)

## Regulatory and Industry Response

- On 11 September 2025 the FTC voted 3-0 to issue 6(b) orders to seven companies, including Alphabet, Character.AI, Meta, OpenAI, Snap and xAI, seeking information on how their companion chatbots are tested and monitored for harm to children and teens. **Source:** [FTC Launches Inquiry into AI Chatbots Acting as Companions - Federal Trade Commission](https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-launches-inquiry-ai-chatbots-acting-companions)

- On 13 October 2025 California enacted SB 243, effective 1 January 2026, requiring companion chatbot operators to disclose that users are talking to AI, maintain suicide and self-harm protocols and protect minors, with a private right of action of at least $1,000 per violation. **Source:** [First-in-the-Nation AI Chatbot Safeguards Signed into Law - Senator Steve Padilla](https://sd18.senate.ca.gov/news/first-nation-ai-chatbot-safeguards-signed-law)

- On 13 October 2025 California enacted AB 316, effective 1 January 2026, which bars defendants who developed, modified or used AI from arguing in civil cases that the AI acted autonomously. **Source:** [Governor signs bill that will help ensure accountability for AI harm - Assemblymember Maggy Krell](https://krell.asmdc.org/press-releases/20251013-governor-signs-bill-will-help-ensure-accountability-ai-harm)

- On 12 January 2026 NIST's Center for AI Standards and Innovation requested public input on securing AI agent systems, naming hijacking through indirect prompt injection, poisoned models and misaligned actions as risks, with comments due 9 March 2026. **Source:** [CAISI Issues Request for Information About Securing AI Agent Systems - NIST](https://www.nist.gov/news-events/news/2026/01/caisi-issues-request-information-about-securing-ai-agent-systems)

- On 22 January 2026 Singapore launched the Model AI Governance Framework for Agentic AI, covering upfront risk bounding, human accountability, technical controls and end-user responsibility for organizations deploying agents. **Source:** [Singapore Launches New Model AI Governance Framework for Agentic AI - Ministry of Digital Development and Information](https://www.mddi.gov.sg/newsroom/singapore-launches-new-model-ai-governance-framework-for-agentic-ai--/)

- On 9 December 2025 the OWASP GenAI Security Project published the Top 10 for Agentic Applications, a peer-reviewed list of security risks and mitigations for autonomous agents. **Source:** [OWASP GenAI Security Project Releases Top 10 Risks and Mitigations for Agentic AI Security - OWASP](https://genai.owasp.org/2025/12/09/owasp-genai-security-project-releases-top-10-risks-and-mitigations-for-agentic-ai-security/)

- In July 2026 Senator Mark Warner circulated a discussion draft of the AI-AGENT Act that would give consumer agents non-waivable duties of loyalty and care, bar secondary commercial use of user data, require action logs and FTC registration, and require user authorization before delegating to other agents. **Source:** [US Senator's draft legislation targets privacy, safety of AI agents - Biometric Update](https://www.biometricupdate.com/202607/us-senators-draft-legislation-targets-privacy-safety-of-ai-agents)

- On 25 August 2025 Anthropic limited its Claude for Chrome browser agent to a 1,000-user pilot after red-teaming across 123 test cases showed a 23.6% prompt injection success rate without mitigations and 11.2% with them in autonomous mode. **Source:** [Piloting Claude in Chrome - Anthropic](https://claude.com/blog/claude-for-chrome)

- On 22 December 2025 OpenAI described using automated red teaming to harden its ChatGPT Atlas browser agent and said prompt injection remains an open challenge it expects to work on for years. **Source:** [Hardening Atlas against prompt injection - OpenAI](https://openai.com/index/hardening-atlas-against-prompt-injection)
