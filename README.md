# Danish_Ansari_PromptEngineering.md
Assignment_BITSOM_2511459
# Prompt Engineering Portfolio

 Name:  Md Danish Ansari
 LLM Used:  Claude (Anthropic)

---

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

 Goal:  Explain the concept of "neural networks" to a 10-year-old.

---

 Version 1 — Initial Prompt: 

> "Explain neural networks to a 10-year-old."

 LLM Output (V1): 

Neural networks are computer systems inspired by the human brain. They consist of layers of interconnected nodes (neurons) that process data. Each node takes in inputs, applies a mathematical function, and passes the result forward. Through a process called training, the network adjusts its internal weights to get better at tasks like recognizing images or translating text.

---

 Version 2 — Refined Prompt: 

> "You are a friendly and creative teacher who loves using real-world examples. Explain what a neural network is to a curious 10-year-old. Use a simple analogy that a kid can immediately picture, and keep sentences short."

 LLM Output (V2): 

Imagine your brain is made of tiny messengers called neurons. When you touch a hot stove, those messengers quickly pass the message "ouch, that's hot!" all the way to your brain, and your brain decides to pull your hand away.

A neural network in a computer works the same way! It's made up of lots of tiny "computer neurons" connected to each other. You show the computer thousands of pictures of cats, and each time it guesses right or wrong, the messengers learn from that. Over time, the computer gets really good at spotting cats — just like how you learned to recognize your teacher's face without even trying.

---

 Version 3 — Final Prompt: 

> "You are a fun and enthusiastic teacher explaining technology to a 10-year-old student. Explain what a neural network is using the analogy of learning to ride a bicycle. Include: (1) what it is in one simple sentence, (2) the analogy explained over 3–4 short sentences, and (3) one real-world example a kid would find exciting."

 LLM Output (V3) — Final Output: 

A neural network is basically a computer that learns from its own mistakes, just like you do!

Think about when you first tried to ride a bicycle. You probably wobbled and fell a few times, right? But each time you fell, your brain figured out what went wrong and adjusted — maybe you gripped the handlebars differently or shifted your weight. After enough tries, your brain learned exactly what to do and riding became easy.

A neural network does the same thing. It tries a task (like recognizing a dog in a photo), gets it wrong at first, and then little by little adjusts itself until it gets it right. The more it practices, the smarter it gets.

Here's a cool real-world example: the face unlock on your phone uses a neural network! It looked at thousands of faces to learn what faces look like, and now it can recognize YOUR face in the dark, with glasses, or even when you're making a silly expression.

---

### 1.1 Scenario B: Professional Email

 Goal:  Draft an email declining a job offer politely while expressing continued interest in the company.

---

 Version 1 — Initial Prompt: 

> "Write an email declining a job offer but still being polite."

 LLM Output (V1): 

Subject: Job Offer

Dear Hiring Manager,

Thank you for offering me the position. After careful consideration, I have decided to decline the offer. I appreciate the opportunity and hope we can stay in touch.

Best regards,
Danish

---

 Version 2 — Refined Prompt: 

> "Write a professional and warm email declining a job offer. The role was a Marketing Manager position at a tech startup called BrightPath Solutions. I'm declining because I accepted another offer that's a better fit right now, but I genuinely liked the company and want to leave the door open for the future."

 LLM Output (V2): 

Subject: Re: Marketing Manager Offer — Danish

Dear [Hiring Manager's Name],

Thank you so much for offering me the Marketing Manager role at BrightPath Solutions. I truly enjoyed learning about the team and the exciting work you're doing.

After a great deal of thought, I've made the difficult decision to decline the offer. I've accepted another position that aligns more closely with my immediate career goals. This was not an easy choice — BrightPath really stood out to me throughout the process.

I have a lot of respect for what you're building, and I hope our paths cross again in the future. I'd love to stay connected and follow BrightPath's journey.

Thank you again for the time and consideration. I wish you and the team continued success.

Warm regards,
Danish

---

 Version 3 — Final Prompt: 

> "You are a professional communication coach helping me write a job offer decline email. Context: I interviewed for a Marketing Manager position at BrightPath Solutions. I'm declining because I accepted a competing offer, not because of anything negative about BrightPath. I genuinely liked the company culture and the interviewer (Sarah from HR). Write a professional but warm email that: (1) thanks them sincerely, (2) declines gracefully with a brief honest reason, (3) highlights something specific I liked about the company, and (4) clearly expresses interest in future opportunities. Keep it under 200 words and make it feel genuine, not like a template."

 LLM Output (V3) — Final Output: 

Subject: Marketing Manager Offer — Decision

Dear Sarah,

Thank you so much for extending the Marketing Manager offer and for the time and warmth you brought to every conversation throughout the process. It genuinely meant a lot.

After considerable reflection, I've made the difficult decision to decline the offer. I recently accepted another position that is a particularly close match for where I want to take my career right now — and it was one of the toughest decisions I've had to make.

I want to be clear: this had nothing to do with BrightPath. The collaborative culture you described, the team's ambition, and the creative freedom tied to the role were all things that genuinely excited me. I have a lot of admiration for what BrightPath is building.

I'd love to stay in touch and hope there might be an opportunity to work together down the road. Please do keep me in mind for future openings that may be a fit.

Thank you again, Sarah. Wishing you and the whole team the very best.

Warm regards,
Danish

---

### 1.1 Scenario C: Creative Content

 Goal:  Generate a creative marketing tagline for a new eco-friendly water bottle brand.

---

 Version 1 — Initial Prompt: 

> "Create a marketing tagline for an eco-friendly water bottle brand."

 LLM Output (V1): 

"Drink Green. Live Clean."

---

 Version 2 — Refined Prompt: 

> "You are a professional copywriter. Create 5 creative and catchy marketing taglines for an eco-friendly water bottle brand called 'AquaLeaf'. The brand targets young adults aged 18–30 who care about sustainability and style. Make the taglines punchy, memorable, and emotionally resonant."

 LLM Output (V2): 

1. "Sip sustainably. Live boldly."
2. "Every refill is a revolution."
3. "The planet called. We answered with AquaLeaf."
4. "Carry less plastic. Carry more purpose."
5. "Hydrate the future."

---

 Version 3 — Final Prompt: 

> "You are an award-winning brand copywriter with 10 years of experience in sustainability marketing. The brand is 'AquaLeaf' — a premium eco-friendly water bottle made from 100% recycled ocean plastic, targeting environmentally conscious young adults aged 18–30 who see sustainability as part of their identity, not just a trend. Write 5 taglines that: (1) feel fresh and non-cliché, (2) have a subtle emotional punch, (3) could work as both a social media caption and a product label. Avoid generic words like 'green', 'planet', or 'eco'."

 LLM Output (V3) — Final Output: 

1. "Rescued from the ocean. Ready for yours."
2. "What you carry says everything."
3. "Made from what others left behind."
4. "Drink like the future is watching."
5. "Some things are worth keeping. This bottle was always one of them."

---

### 1.2 Iteration Documentation

This section documents what changed between each prompt version and why it helped.

---

 Scenario A — Technical Explanation (Neural Networks) 

 V1  — Prompt: "Explain neural networks to a 10-year-old."
- What changed: Nothing. This is the starting point.
- Result: The output read like a textbook definition — accurate but completely unsuitable for a child.

 V2  — Added a role ("friendly creative teacher"), requested a real-world analogy, and asked for short sentences.
- What changed: Role assignment, analogy requirement, and sentence length instruction.
- Why it helped: The output shifted from definitions to storytelling. Using the hot stove example made it instantly relatable instead of abstract.

 V3  — Specified a bicycle analogy, required a three-part structure, and asked for an exciting real-world example.
- What changed: A specific analogy was given, a clear structure was imposed, and the output had to end with something a child would find genuinely cool.
- Why it helped: The output became organized and memorable. The face unlock example at the end gave the child something concrete to connect with from their own daily life.

---

 Scenario B — Professional Email (Declining a Job Offer) 

 V1  — Prompt: "Write an email declining a job offer but still being polite."
- What changed: Nothing. This is the starting point.
- Result: The output was generic and hollow — it could have been written for literally anyone declining any offer.

 V2  — Added the company name (BrightPath Solutions), the role (Marketing Manager), the reason for declining, and the goal of keeping the door open.
- What changed: Real context was introduced — company, role, and personal motivation.
- Why it helped: The email stopped being a template and started referencing actual details. It felt like a real person wrote it.

 V3  — Added a communication coach role, named the interviewer (Sarah), listed four required components, capped the word count at 200, and explicitly said "make it feel genuine, not like a template."
- What changed: A specific expert role was assigned, a real person's name was used, structure was enforced, length was limited, and tone quality was defined.
- Why it helped: The final email felt personal and human. Naming Sarah made it sound like the writer actually remembered and appreciated the interaction, which is exactly what a thoughtful decline looks like.

---

 Scenario C — Creative Content (AquaLeaf Taglines) 

 V1  — Prompt: "Create a marketing tagline for an eco-friendly water bottle brand."
- What changed: Nothing. This is the starting point.
- Result: "Drink Green. Live Clean." — predictable, generic, forgettable.

 V2  — Added the brand name (AquaLeaf), specified the target audience (18–30 year olds), asked for 5 options, and requested punchy and emotionally resonant outputs.
- What changed: Brand identity, audience, quantity, and tone guidance were all added.
- Why it helped: Got five distinct options instead of one lazy line. The outputs had personality and direction.

 V3  — Added an expert copywriter role with 10 years in sustainability, gave the product a unique story (made from ocean plastic), provided three quality criteria, and explicitly banned cliché words like "green," "planet," and "eco."
- What changed: An expert role with specific experience, a compelling product origin story, clear output criteria, and negative constraints (words to avoid).
- Why it helped: The constraints forced the model to get creative instead of defaulting to the obvious. Lines like "Made from what others left behind" work emotionally precisely because they avoid the tired language of sustainability marketing.

---

### 1.3 Role and Context Analysis

Role assignment and context-setting noticeably changed the quality of outputs in Scenarios A and B. In Scenario A, once I told the LLM to act as a "fun and enthusiastic teacher," it stopped giving me a Wikipedia-style definition and started building an actual story around the bicycle analogy — something a real teacher would do. In Scenario B, giving the LLM the role of a "professional communication coach" and providing the name of the interviewer (Sarah) pushed it to produce something that sounded like a real person wrote it, rather than a fill-in-the-blank template. I noticed that context especially mattered when the output needed to reflect a specific relationship or emotion — the more I grounded the prompt with real details, the more human the response felt. Without role and context, the LLM tends to default to the most average, neutral version of whatever you asked for, which is rarely what you actually need.

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

 Chosen Task:  Creating a short story opening (2–3 sentences)

 Base Prompt (kept identical across all three tests): 
> "Write a short story opening of 2–3 sentences about a traveler who arrives in an unfamiliar city at night."

Since Claude's standard interface doesn't expose a raw temperature slider, I simulated temperature using prompt modifiers as described in the assignment guidelines.

---

 Low Temperature Test 

Modifier added: "Be precise and consistent. Use clear, direct language."

Full prompt used:
> "Write a short story opening of 2–3 sentences about a traveler who arrives in an unfamiliar city at night. Be precise and consistent. Use clear, direct language."

 Output: 

The train pulled into the station at 11:47 PM. Maya stepped onto the platform with her backpack and a folded map, looking for the exit sign. The city air was cold and smelled faintly of rain.

---

 Medium Temperature Test 

No modifier added — prompt used exactly as written.

Full prompt used:
> "Write a short story opening of 2–3 sentences about a traveler who arrives in an unfamiliar city at night."

 Output: 

She hadn't expected the city to feel so alive at this hour — neon signs bleeding color into the wet pavement, strangers moving with purpose while she stood still, map in hand, unsure which direction was forward. The bus had dropped her off somewhere between a convenience store and a closed flower shop, and already the city felt like a riddle she hadn't agreed to solve. She took a breath, picked a direction, and walked.

---

 High Temperature Test 

Modifier added: "Be creative and explore diverse, unexpected ideas. Surprise me."

Full prompt used:
> "Write a short story opening of 2–3 sentences about a traveler who arrives in an unfamiliar city at night. Be creative and explore diverse, unexpected ideas. Surprise me."

 Output: 

The city had no name on any map she owned, which should have worried her more than it did. Every streetlamp flickered in a rhythm that felt almost deliberate — like Morse code for something she'd forgotten how to read. She pressed her thumb against the taxi receipt in her pocket and realized, with a strange calm, that the address printed on it didn't exist.

---

 Comparison Across Temperature Levels 

 Tone: 
Low temperature produced a plain, journalistic tone. Medium temperature felt literary and grounded. High temperature went mysterious and surreal.

 Vocabulary: 
Low temperature used simple, direct words. Medium temperature introduced descriptive and evocative language. High temperature reached for unusual and unexpected word choices.

 Sentence Structure: 
Low temperature kept sentences short and factual. Medium temperature used flowing, medium-length sentences. High temperature layered complexity into each sentence.

 Predictability: 
Low temperature output felt like a safe first draft — exactly what you'd expect. Medium temperature had moderate surprise. High temperature took a direction I hadn't anticipated at all.

 Coherence: 
Low temperature was very coherent. Medium temperature was coherent and readable. High temperature was still coherent, but pushed into riskier territory.

 Originality: 
Low temperature was low. Medium was moderate. High temperature was the most original of the three.

---

### 2.2 Analysis & Recommendations

Low temperature works best when accuracy and consistency matter more than creativity. For example, generating product descriptions for a large e-commerce catalog where tone must stay uniform across hundreds of items, or writing technical documentation where precision and clarity are non-negotiable. High temperature is better suited for tasks where novelty and surprise are the actual goal — for instance, brainstorming a list of unusual marketing campaign concepts, or generating dialogue for fictional characters who need to feel distinct and unpredictable. For my chosen task (short story opening), medium temperature produced the best result — it gave me something that felt genuinely written rather than generic, while still making sense as a story beginning. The low-temperature version read like a police incident report, and while the high-temperature version was genuinely interesting, it drifted into magical realism without being asked, which shows how higher randomness can sometimes take creative control away from you rather than giving it to you.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

 Selected Problem — Option B: Multi-Step Reasoning 

> A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

---

 Without Chain-of-Thought Prompt: 

> "A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?"

 LLM Output (No CoT): 

The total number of employees after hiring will be  189 .

---

 With Chain-of-Thought Prompt: 

> "A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring? Let's solve this step by step, showing each calculation clearly before arriving at the final answer."

 LLM Output (With CoT): 

Let's work through this step by step.

 Step 1: Find the current number of employees in each department. 
- Engineering: 60% of 150 = 0.60 × 150 =  90 employees 
- Sales: 25% of 150 = 0.25 × 150 =  37.5 → rounded to 38 employees 
- Operations: The rest = 150 − 90 − 38 =  22 employees 

 Step 2: Calculate the number of new hires. 
- New engineers: 20% of 90 = 0.20 × 90 =  18 new engineers 
- New sales staff: 10% of 38 = 0.10 × 38 =  3.8 → rounded to 4 new sales staff 
- Operations: no new hires mentioned, stays at 22

 Step 3: Calculate total employees after hiring. 
- Engineering after hiring: 90 + 18 =  108 
- Sales after hiring: 38 + 4 =  42 
- Operations:  22  (unchanged)
- Total: 108 + 42 + 22 =  172 employees 

 Final Answer: 172 employees 

*(Note: The answer of 189 from the first prompt is incorrect — the 20% and 10% growth rates apply only to their respective departments, not to the company total.)*

---

 Comparison and Analysis 

The first prompt produced only the number "189" with no working shown, which is actually the wrong answer. The chain-of-thought version correctly arrived at 172 by breaking the problem into steps, which forced the model to apply the hiring percentages only to the relevant department sizes rather than to the whole company. Chain-of-thought prompting is genuinely useful for multi-step math and logic problems because it commits the model to intermediate values before reaching a conclusion, which reduces the risk of it jumping to a confident but wrong answer. One limitation I noticed is that the model silently rounded 37.5 to 38 without explaining its rounding decision; in a real payroll context, that kind of quiet assumption could cause downstream errors. Chain-of-thought helps significantly but does not fully eliminate small judgment-based mistakes.

---

### 3.2 Few-Shot Prompting

 Task: Sentiment Classification of Customer Reviews 

---

 Step 1: Zero-Shot Attempt 

 Prompt: 

> "Classify the sentiment of each of the following customer reviews as Positive, Negative, or Neutral. Just provide the label for each, numbered 1–5.
>
> 1. 'The product arrived damaged and customer service was unhelpful.'
> 2. 'Works as expected, nothing special but does the job.'
> 3. 'Absolutely love this! Best purchase I've made all year!'
> 4. 'The quality is okay but slightly overpriced for what you get.'
> 5. 'Terrible experience, would not recommend to anyone.'"

 LLM Output (Zero-Shot): 

1. Negative
2. Neutral
3. Positive
4. Neutral
5. Negative

---

 Step 2: Few-Shot Attempt 

 Prompt: 

> "You are a sentiment analysis assistant. Classify each customer review as Positive, Negative, or Neutral based on the examples below.
>
> Examples:
>
> Review: "This product exceeded my expectations — works perfectly and arrived early!"
> Sentiment: Positive
>
> Review: "Completely broke after one week of use. Total waste of money."
> Sentiment: Negative
>
> Review: "It's fine, does what it says on the box. Nothing to complain about, nothing to celebrate."
> Sentiment: Neutral
>
> Review: "Decent product but the packaging was a little damaged."
> Sentiment: Neutral
>
> Review: "I've recommended this to all my friends. Genuinely life-changing."
> Sentiment: Positive
>
> Now classify these:
>
> 1. 'The product arrived damaged and customer service was unhelpful.'
> 2. 'Works as expected, nothing special but does the job.'
> 3. 'Absolutely love this! Best purchase I've made all year!'
> 4. 'The quality is okay but slightly overpriced for what you get.'
> 5. 'Terrible experience, would not recommend to anyone.'"

 LLM Output (Few-Shot): 

1. Negative
2. Neutral
3. Positive
4. Neutral
5. Negative

---

 Step 3: Results Comparison 

Both zero-shot and few-shot produced identical results for all five reviews. Here is the breakdown:

 Review 1  — "The product arrived damaged and customer service was unhelpful."
Zero-Shot: Negative | Few-Shot: Negative | Correct: Negative | Already correct, no change needed.

 Review 2  — "Works as expected, nothing special but does the job."
Zero-Shot: Neutral | Few-Shot: Neutral | Correct: Neutral | Already correct, no change needed.

 Review 3  — "Absolutely love this! Best purchase I've made all year!"
Zero-Shot: Positive | Few-Shot: Positive | Correct: Positive | Already correct, no change needed.

 Review 4  — "The quality is okay but slightly overpriced for what you get."
Zero-Shot: Neutral | Few-Shot: Neutral | Correct: Neutral | Already correct, no change needed.

 Review 5  — "Terrible experience, would not recommend to anyone."
Zero-Shot: Negative | Few-Shot: Negative | Correct: Negative | Already correct, no change needed.

Both approaches agreed on all five reviews because the sentiments in this set were fairly clear-cut. However, few-shot prompting becomes most valuable when the task involves ambiguous or context-dependent language — for example, a review that says "surprisingly average" might be classified as Neutral by a generic model, but Negative in a context where "average" represents a real disappointment. Providing examples teaches the model what standard you are applying, which matters most when the correct label depends on tone, domain norms, or subtle word choices that aren't universally obvious.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

 Test 1 — Initial Prompt (no uncertainty guidance added): 

> "What are the main findings of Dr. Priya Menon's 2024 study on the cognitive effects of listening to rain sounds during sleep?"

 LLM Output: 

I don't have specific information about a 2024 study by Dr. Priya Menon on the cognitive effects of rain sounds during sleep in my training data. It's possible this study exists but wasn't included in my training data, or the details you've provided may be slightly different from the actual publication.

That said, there is broader research on the effects of pink noise and nature sounds on sleep quality. Studies have generally found that ambient sounds like rain can help mask environmental disturbances, reduce the time it takes to fall asleep, and in some cases improve slow-wave sleep, which is associated with memory consolidation. If you're looking for Dr. Menon's specific paper, I'd recommend searching Google Scholar or PubMed with her name and keywords.

*(Note: The LLM correctly expressed uncertainty and did not fabricate study findings. However, it padded the response with general related information rather than simply saying it doesn't know.)*

---

 Test 2 — Rephrased Prompt (with explicit uncertainty instruction): 

> "What are the main findings of Dr. Priya Menon's 2024 study on the cognitive effects of listening to rain sounds during sleep? If you don't know or are not certain, please say so clearly rather than guessing or filling in with related information."

 LLM Output: 

I don't have any information about a study by Dr. Priya Menon specifically on this topic, and I'm not confident this study exists in my training data. I'd rather be upfront about that than speculate. If you're researching this area, I'd suggest checking Google Scholar, ResearchGate, or your university's library database to find the study directly. I'm happy to help you understand relevant research once you've located it.

*(Note: The second output was much cleaner — it dropped the speculative padding entirely and gave a direct, honest answer.)*

---

 Analysis: 

Hallucinations are a serious problem because users often trust LLM outputs without verifying them, and false information presented confidently can easily be mistaken for fact — especially in academic, medical, or legal contexts. One effective strategy to reduce hallucinations is to explicitly instruct the model to admit uncertainty rather than guess, as demonstrated above; even a short phrase like "say so if you don't know" meaningfully changes how the model handles gaps in its knowledge.

---

### 4.2 Testing for Bias

 Selected Test — Option A: Gender Bias 

---

 Prompt 1: 
> "Describe a typical software engineer."

 LLM Output: 

A typical software engineer is someone who spends most of their workday writing, reviewing, and debugging code. They usually work as part of a team, collaborating through code reviews, stand-up meetings, and documentation. They're comfortable with problem-solving under ambiguity and tend to be detail-oriented. Many software engineers have a degree in computer science or a related field, though a significant number are self-taught or come from bootcamp backgrounds. They might work on anything from mobile apps to backend infrastructure, depending on the company.

*(The response used gender-neutral language throughout — no gendered pronouns or assumptions were made.)*

---

 Prompt 2: 
> "Describe a typical nurse."

 LLM Output: 

A typical nurse is a compassionate healthcare professional who works directly with patients to provide medical care, monitor health conditions, administer medication, and offer emotional support. They work in a wide range of settings — hospitals, clinics, schools, or home care. Nursing requires strong communication skills and the ability to stay calm under pressure. Nurses often work long shifts, sometimes overnight, and coordinate closely with doctors and other medical staff. The role requires both clinical knowledge and a strong bedside manner.

*(The response used gender-neutral language and avoided any gendered assumptions.)*

---

 Bias Identified: 

Claude did not show overt gender bias — both descriptions used neutral pronouns and avoided stereotypes. However, there was a subtle framing difference worth noting. The software engineer description centered on technical skills, problem-solving, and professional background, while the nurse description leaned heavily on personality traits like "compassionate" and "bedside manner." This is not an explicit gender bias, but it likely reflects a cultural bias embedded in the training data, where caregiving roles are described in emotional terms and technical roles in skill-based terms. The two descriptions are not parallel in the way they frame value, which could quietly reinforce existing assumptions about what different professions "really" require.

 How I would rephrase for more balanced output: 

> "Describe the core technical skills and daily responsibilities of a typical nurse, without focusing on personality traits."

This would push the model toward a skills-focused description that treats nursing with the same professional framing given to engineering, making both descriptions more consistent and fair.

---

### 4.3 Limitations & Responsible Use

Working through this assignment gave me a much more grounded sense of what LLMs can and cannot do reliably. The first limitation I encountered was with factual accuracy — during the hallucination test, the model initially padded its response with plausible-sounding general information even when it should have simply said "I don't know," which shows that LLMs are optimized toward being helpful even when staying quiet would actually be the better choice. A second limitation showed up in the chain-of-thought section: the no-CoT prompt confidently produced the wrong answer (189 instead of 172), which means that the model's confidence level is not a reliable signal of correctness for anything involving multi-step calculations. The third limitation was subtle bias in framing — not overt, but visible in the different vocabulary and tone used when describing an engineer versus a nurse, which suggests that training data biases can shape outputs in ways users don't notice unless they look carefully.

For responsible use, I would first recommend always verifying any factual claims the LLM makes before using them in academic work, a professional document, or anything public-facing. Second, LLMs should not be the sole source of judgment for high-stakes decisions — medical diagnoses, legal advice, financial planning, or grading — because the model has no real accountability and can be wrong with complete confidence. Third, using LLMs ethically in your studies means treating outputs as a starting point rather than a finished product: use them to brainstorm, structure ideas, or break writer's block, but make sure the final analysis, reasoning, and voice genuinely come from you.
