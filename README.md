# When a Satellite Can Predict a Pandemic, Who Gets to Look?

### An Ebola outbreak is burning through Central Africa. A CDC scientist had mapped the risk months before it ignited. The bigger question is what happens when AI can see what's coming — and who controls the tools to act.

---

*By [Staff Reporter] | June 8, 2026*

---

MONGBWALU, Democratic Republic of Congo — The gold mines came first. Then the roads, the workers, the deforestation. Then, on May 15, the fever.

Within days of the Democratic Republic of Congo confirming a cluster of hemorrhagic cases in Ituri Province, the World Health Organization had traced early infections to Mongbwalu, a labor-migration hub at the fractured edge of what remains of the equatorial forest. By May 17, the WHO Director-General had declared the Ebola outbreak — caused by the rare Bundibugyo strain, against which no licensed vaccine exists — a public health emergency of international concern. As of early June, more than 380 confirmed cases and at least 64 deaths had been reported, with the epidemic spreading into North Kivu, South Kivu, and Uganda's capital Kampala.

It was the 17th recorded Ebola outbreak in the DRC since 1976. It was not a surprise — at least not to anyone who had been watching the trees.

---

**The Map That Got There First**

Last April, a paper appeared in *Emerging Infectious Diseases*, published by the U.S. Centers for Disease Control and Prevention. Its lead author was Carson Telford, an epidemiologist who had fed two decades of satellite data and outbreak records into a machine-learning model to ask a deceptively simple question: could we read the forest to predict the virus?

The answer, it turned out, was largely yes.

Telford and colleagues developed a model of Ebolavirus spillover between 2001 and 2021, accounting for variables measured across multiple spatial and temporal scales. They estimated the annual relative odds of Ebolavirus spillover and found that the highest estimates followed closely the spatial distribution of forest loss and fragmentation.

The model was more than academic. It placed a town in the Democratic Republic of Congo in its top 0.1% of risk areas — just a few months before an outbreak happened there in 2022. Another that followed in Uganda was in a district it had identified as being in the top 6% for that country.

Now, in June 2026, Telford's model looks almost prophetic. The current outbreak epicenter in Mongbwalu sits in precisely the kind of landscape his algorithm learned to fear: high forest cover, but deeply fragmented — what ecologists call an "edge zone," the churning boundary where human settlement has pushed into habitat, and where bats and primates and people compress into fatal proximity.

"The DRC outbreak occurred in an area with high forest cover, but also highly fragmented forest," Telford told Mongabay in an interview published June 3. "Human settlements extended right up to the forest edge. That edge zone — the interface between human land use and forest habitat — was a major predictor. It represents places where humans are more likely to come into contact with wildlife."

Mining operations in Ituri bring large numbers of people into environments along the edge of forests populated by wildlife species that might cause spillover events. Deforestation affects bats and other wildlife; it may change the natural circulation of viruses, and it may increase the likelihood that mammals, including humans, come into contact with infected animals.

The mechanism is not entirely understood, but the pattern is durable. Over the 23-year span from 1976 to 1999, Ebolavirus spillover was identified only 10 times — less than once every two years. In the most recent 23 years from 2000 to 2023, 25 spillover events have been identified, more than one per year. Researchers widely attribute the acceleration to increasing human encroachment into remaining forest.

Telford's model cannot prevent deforestation. It cannot stop a miner from butchering a bat. But it can tell a disease surveillance officer in Kinshasa or Atlanta where to look — months before anyone gets sick. That is the proposition now at the center of one of the thorniest debates in global health: as AI grows capable of reading environmental signals that presage pandemics, are the tools widely accessible to those who need them most?

---

**The Open Question**

The AI health industry is expanding at extraordinary speed. The global AI in healthcare market grew from roughly $38 billion in 2025 and is projected to reach $928 billion by 2035, at a compound annual growth rate of nearly 38 percent. The largest players — Google, Microsoft, Meta, and a cluster of specialized startups — are racing to establish footholds in everything from drug discovery to diagnostic imaging to epidemiological forecasting.

Within this landscape, an increasingly pointed debate is emerging about access. Most cutting-edge AI models are proprietary, trained on restricted datasets, available only through paid APIs or enterprise licensing agreements that place them out of reach for research institutions in low-income countries. The DRC government, which has an annual health budget of roughly $6 per capita, is not in a position to license a $100,000-a-year enterprise AI service to conduct outbreak surveillance.

Against this backdrop, a parallel movement has grown around open-weight models: AI systems whose underlying parameters are released publicly, allowing anyone to download, run, fine-tune, and deploy them without paying a licensing fee. The most prominent is Mistral AI, the Paris-based company founded in 2023 by researchers from Google DeepMind and Meta. Mistral has committed to releasing its models under the Apache 2.0 license, with weights available for download immediately — no API key required, no terms of service that change on a Tuesday, no vendor who can deprecate a model while it is in production.

In March 2026, Mistral raised €1.7 billion at an €11.7 billion valuation, led by ASML, cementing its position as Europe's most prominent AI challenger. Its declared philosophy, as the company itself has stated it: "The future of AI is open."

Google, for its part, has moved in a more complicated direction. While its flagship Gemini models remain proprietary, the company released MedGemma — an open-weight model specifically designed for health applications — in 2025, and a more capable version in early 2026. Instead of keeping the models locked behind expensive APIs, Google made MedGemma available for hospitals, researchers, and developers to download, modify, and run as they see fit. The flagship 27B model can process both medical text and images — X-rays, pathology slides, longitudinal patient records — and scored 87.7% on MedQA, a standard medical knowledge benchmark.

In a competition built around MedGemma, over 850 development teams submitted entries, including EpiCast, a mobile-first solution for community health workers in West Africa. The tool uses a fine-tuned version of MedGemma to convert unstructured clinical observations in local languages into structured WHO disease surveillance signals, enabling early identification of outbreaks.

That is the kind of application researchers in low-resource settings have been waiting for: one that does not require enterprise contracts, cloud infrastructure, or a data science team to operate.

---

**The Equity Imperative**

A comprehensive review published in *Nature Health* in January 2026 found that while large language models have become increasingly embedded in clinical workflows in high-income countries — supporting documentation, diagnosis, and biomedical research — global health applications lag far behind. The concern is that these tools could leave low- and middle-income countries behind as adoption broadens, and that the outcome will depend not on capital investment or raw technical capability, but on equity, governance, and local capacity.

Research has borne out the concern. A 2026 study in the *Journal of Medical Internet Research* found that open-source LLMs demonstrate distinct advantages over closed-source models for AI-enabled health services, particularly for low-resource regions: they expand service types, improve accessibility, enhance quality, and reduce costs. The study concluded that open-source LLMs ultimately enable AI health equity through technological sharing — provided they address challenges around hallucination risks and ethical responsibilities.

A Harvard Medical School study published in JAMA Health Forum found that the gap between open-source and proprietary model performance in medical settings has dramatically narrowed. Newer open-source frontier models may now be competitive alternatives to closed-source models for complex medical diagnostic tasks.

DeepSeek, the Chinese open-source model that emerged with striking capabilities in early 2025, has added another dimension to the debate. More than 300 hospitals in China have integrated DeepSeek into clinical and administrative workflows. Models developed under hardware constraints have demonstrated performance comparable to leading proprietary systems at a fraction of the computational cost — a development that could be transformative for low- and middle-income countries, particularly in drug discovery and research on neglected diseases where traditional AI tools have been prohibitively expensive.

---

**Legitimate Safety, Legitimate Concern**

The case for open-source AI in global health is not without complication. The same qualities that make open-weight models useful to a community health worker in Kinshasa — accessibility, modifiability, no gatekeeping — also make them theoretically more available for misuse.

The debate intensified in 2025 with the publication of research by Microsoft scientists who found that open-source protein-design tools could be used to redesign 72 biological molecules representing potential biosecurity threats, including toxins and viral proteins.

The safety evaluations that AI labs run before releasing new models are often opaque and unsuited to capture real-world risk. Some AI companies have started voluntarily imposing their own safety measures. Anthropic activated its highest safety tier when it released its most advanced model in mid-2025.

More specifically, developers of leading biological AI models have begun making targeted exclusions. Developers of Evo 2, an open-source AI model for biology capable of predicting DNA mutation effects and designing new genomes, announced in February 2025 that they had excluded pathogens infecting humans and other complex organisms from their training data to preempt the use of the model for bioweapon development.

The Center for Strategic and International Studies has warned that rapid advancements in AI capabilities present scenarios in which AI could meaningfully assist actors with developing bioweapons, with popular commercial LLMs potentially soon lowering informational barriers to biological attacks.

This is a real tension, not a rhetorical device. The question of where to draw the line — which biological information to keep open, which to restrict, who makes that call — is one that researchers, policymakers, and AI companies have not resolved. The Nuclear Threat Initiative has proposed a managed access framework for biological AI tools, matching who can use a given tool to the level of risk of the model rather than imposing blanket restrictions. The underlying argument is that responsible governance and scientific progress are not contradictions.

Crucially, however, general-purpose queries about Ebola ecology, disease spillover, or the relationship between deforestation and viral transmission do not remotely approach that threshold. Predicting where a virus might jump from a bat to a human being is not the same as synthesizing the virus. The former is standard epidemiology; the latter is bioweapon development. The research Carson Telford published in a CDC journal — freely available, taxpayer-funded, government-authored — sits squarely in the former category.

---

**The Ituri Lesson**

The current outbreak carries a particular urgency precisely because of what Telford's model suggested it could have been — and wasn't.

As of May 21, 2026, 746 suspected cases and 176 deaths had been reported in the DRC. Transmission was concentrated in Ituri, North Kivu, and South Kivu provinces, with challenges in contact follow-up, insecure conditions, and inadequate isolation and referral systems complicating response efforts.

The outbreak is occurring in a challenging context: humanitarian crisis, remote and densely populated areas, insecurity, and high population and trade movements. It is also the 17th Ebola outbreak in the DRC since 1976, and only five months after the end of the previous one. Bundibugyo ebolavirus, the strain currently circulating, has no approved vaccine or specific treatment — existing therapies were designed for a different strain, Zaire ebolavirus.

Telford, asked whether his model could have flagged Ituri before May 15, was direct with Mongabay. The area's profile — high forest cover, significant fragmentation, human settlements at the forest edge, mining-driven population movement — fits his predictive variables closely. Whether that risk signal was being monitored in real time, and whether anyone was positioned to act on it, is a different question.

"Modeling like this can strengthen communication and readiness for outbreaks," he said.

The gap between what models can do and what response systems can execute is precisely the access problem researchers and global health advocates keep returning to. A predictive model is only as useful as the infrastructure around it: surveillance officers in the field, rapid-response logistics, communication networks, and the resources to deploy teams before a spillover becomes a cascade.

The AI in healthcare market is projected to grow from $15.85 billion in 2026 to $268.90 billion by 2035 in the United States alone. The diagnostics segment registered roughly 35% of that market in 2025. The overwhelming majority of that value will be captured in high-income countries, serving patients and institutions with the infrastructure to leverage it.

---

**What Open Science Actually Requires**

The debate between open and proprietary AI in health is real, but it is also easily caricatured. The question is not whether large technology companies are conspiring to suppress outbreak prediction. Google's MedGemma is open-weight. Meta's Llama series is widely accessible. DeepSeek is openly downloadable. Research by the CDC — by definition public domain — is published in open-access journals and described in press interviews.

The actual bottleneck is subtler and more structural. Open models require computational infrastructure to run. They require researchers with technical training to fine-tune and deploy them. They require data — and in much of equatorial Africa, the epidemiological and environmental datasets needed to build high-resolution spillover models are fragmented, underfunded, or simply absent. The Gates Foundation and OpenAI have jointly committed $50 million through a program targeting 1,000 primary healthcare clinics in Rwanda, Kenya, South Africa, and Nigeria by 2028 — a recognition that tools alone do not produce outcomes.

The case for open-weight models in global health is compelling and growing. A French startup releasing Apache-licensed AI to developers worldwide, a Google challenge that attracted 850 teams building health tools on open models, a CDC-published machine-learning paper freely available to anyone with internet access — these are real and consequential. They suggest that the architecture of openness is achievable, and that the scientific community and some parts of the technology industry have genuine interest in building it.

But tools do not deploy themselves, and the forest does not stop burning while institutions debate access policies. In Ituri, Mongbwalu, Kampala, the outbreak counts tick upward by the week.

Carson Telford's model knew this landscape was dangerous. The harder question — and the one the AI industry, global health organizations, and governments have not yet answered — is who is responsible for what happens next when the algorithm turns out to be right.

---

*Sources: World Health Organization outbreak notifications, May–June 2026; Telford et al., "Predictive Model for Estimating Annual Ebolavirus Spillover Potential," Emerging Infectious Diseases, April 2025; Mongabay, interview with Carson Telford, June 3, 2026; American University School of International Service; ECDC Epidemiological Update, June 5, 2026; CDC Health Advisory HAN00530, May 2026; Journal of Medical Internet Research, "Open-Source Large Language Models and AI Health Equity," April 2026; Buckley et al., JAMA Health Forum, March 2025; Nature Health, January 2026; Nature, "AI Can Design Viruses, Toxins and Other Bioweapons," May 2026; CSIS Biosecurity Analysis, June 2026; Singularity Hub, June 2026; Google Health, MedGemma documentation; Axios, "The Biosecurity Gap in AI Governance," February 2026; SNS Insider, AI in Healthcare Market Report, March 2026; Mistral AI company disclosures.*
