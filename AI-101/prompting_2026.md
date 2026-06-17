## "Getting the Right Context In, or Keeping the Wrong Context Out"

### Pehle samjho — Context kya hota hai?

**Context** matlab hai wo **saari information jo tum AI ko dete ho** jab tum koi sawaal poochte ho.

AI ke paas sirf wohi hota hai jo tum us conversation mein dete ho. Usse bahar ki koi cheez pata nahi hoti.

---

### Part 1: "Getting the RIGHT Context IN"
**Matlab: Sahi cheezein AI ko batana**

Socho tumhare paas ek **naya smart colleague** aaya hai office mein. Wo bohot ziada talented hai, lekin use abhi kuch bhi nahi pata tumhari company ke baare mein.

Agar tum use sirf itna kaho:

> *"Email likhdo"*

Wo confused ho jaega. Kisko likhni hai? Kyun likhni hai? Kis tone mein?

Lekin agar tum use ye sab bata do:

> *"Ek email likhni hai client ko, jiska naam Ahmed hai. Hum ne uska project 2 din late deliver kiya. Tone professional aur sorry wali honi chahiye. Urdu mein likhni hai."*

Ab wo **bilkul sahi email** likh dega.

**Yehi hai "Right Context In" — matlab AI ko woh sab batana jo use chahiye sahi kaam karne ke liye.**

---

### Part 2: "Keeping the WRONG Context OUT"
**Matlab: Galat cheezein AI ko mat batao**

Ye thodi mushkil cheez hai. Iska matlab ye hai ke:

**Lambi conversation mein AI confuse ho jaata hai.**

Jab tum AI se bohot zyada baatein karte ho ek hi chat mein — pehle kisi recipe ke baare mein, phir kisi email ke baare mein, phir coding ke baare mein — toh AI ke dimagh mein sab kuch mix ho jaata hai.

Aur phir wo:
- Purani galat baatein yaad rakhta hai
- Fresh answer nahi de pata
- Apne pehle wale jawaabon se confuse ho jaata hai

**Iska solution:** Jab topic change karo, **nayi chat shuru karo.**

---

### Ek Aur Misaal — Zeher waali context

Maan lo tum AI se pooch rahe ho:

> *"Mera CV improve karo"*

Aur us se pehle ussi chat mein tumne kaha tha:

> *"Mujhe koi naukri nahi chahiye, main business karna chahta hun"*

Toh AI us purani baat ko yaad rakh ke tumhara CV aise improve karega jo **business wale ke liye ho** — jo tumhara asli maqsad nahi tha abhi.

Yehi hai "Wrong Context" — purani ya irrelevant baatein jo AI ko confuse karti hain.

---

### Summary — Ek line mein:

| | Matlab | Kya Karo |
|---|---|---|
| **Right Context In** | AI ko sahi aur poori info do | Background, goal, tone, constraints batao |
| **Wrong Context Out** | Galat ya purani info AI tak na pahunche | Nayi chat shuru karo jab topic badle |

---

## "A Short Note on What Changed Since You Last Looked"
### (Matlab: 2022-23 ke baad AI mein kya kya badla)

Yeh section batata hai ke agar tumne 2-3 saal pehle AI use ki thi aur phir chhod di thi — toh ab bohot kuch badal chuka hai. Chalo ek ek cheez samjhte hain:

---

### 1. Context Window — Bohot Bada Ho Gaya

**Pehle:** AI sirf "chand hazaar words" ek baar mein parh sakta tha.

**Ab:** AI "laakhon words" ek saath parh sakta hai — poori ek book, ya kaafi ghanton ki baat cheet.

**Misaal:** Socho pehle AI ke paas sirf ek chhoti si notebook thi. Ab uske paas ek poori library hai ek saath rakhne ki jagah.

---

### 2. Reasoning — Sochne ki Taqat Aayi

**Pehle:** Log likhte the *"step by step socho"* — yeh ek **trick** thi AI ko thoda behtar karne ki.

**Ab:** AI ke andar **asli sochne ka mode** aa gaya hai jo seconds se lekar minutes tak chalta hai.

**Matlab:** Pehle AI 5 minute ka kaam kar sakta tha. Ab **1 ghante ka complex kaam** bhi kar sakta hai.

---

### 3. Web Search — Internet Se Khud Dhundhna

**Pehle:** AI sirf wohi jaanta tha jo usne training mein seekha tha. Nai khabar? Pata nahi.

**Ab:** AI khud decide karta hai ke "yeh sawaal ke liye mujhe internet par jaana chahiye" — jaata hai, parh ke aata hai, aur jawab deta hai.

**Misaal:** Jaise tumhara koi dost jo pehle sirf apni yaaddasht pe nibhar karta tha, ab Google bhi kar sakta hai khud.

---

### 4. Code Execution — Calculate Karna Seekha

**Pehle:** AI sirf andaza lagata tha calculations mein — aur galat bhi ho sakta tha.

**Ab:** AI khud **code likhta hai, chalata hai, result dekhta hai** — aur pakka jawab deta hai.

**Misaal:** Jaise calculator use karna — andaze ki jagah pakka number.

---

### 5. Multimodal — Sirf Text Nahi, Sab Kuch

**Pehle:** Sirf text type karo, sirf text jawab milega.

**Ab:** Tum de sakte ho:
- Photo
- PDF file
- Excel spreadsheet
- Voice memo (voice note)
- Files ka poora folder

Aur AI in sab ko samajh ke jawab dega.

---

### 6. Desktop Apps aur CLI — Sirf Baat Nahi, Kaam Bhi

**Pehle:** AI sirf batata tha ke kya karna chahiye.

**Ab:** AI **khud kaam bhi kar sakta hai** — tumhari files manage karna, folders mein kaam karna, developers ke liye commands chalana.

**Matlab:** Pehle sirf mashwara deta tha, ab haath bhi lagata hai.

---

### Ek Line Mein Poora Section:

> **2022 ka AI ek samajhdar dost tha jo sirf baatein karta tha. 2026 ka AI ek capable colleague hai jo sochta hai, dhundta hai, calculate karta hai, aur kaam bhi karta hai.**

---

## PART 1: How AI Knows Things
### (Matlab: AI ko cheezein kaise pata hoti hain?)

---

## Concept 1: Novice vs Power User
### (Beginner aur Expert Prompter ka Farq)

Ye concept batata hai ke **same AI** se do alag log kitne alag jawab pate hain — sirf is liye ke unhon ne sawaal alag tarike se poocha.

---

**Novice (Beginner) kya karta hai?**

Sirf seedha sawaal poochta hai, koi extra info nahi deta.

> *"Mujhe business plan likho"*

AI kuch bhi likh dega — kyunki use nahi pata:
- Kaunsa business hai?
- Kitna budget hai?
- Kis ke liye hai?
- Kis city mein?

**Result:** Generic, bekar jawab.

---

**Power User kya karta hai?**

Wo AI ko **brief** karta hai — jaise ek naye talented colleague ko kaam samjhate hain.

> *"Mujhe ek small bakery ka business plan chahiye. Location Lahore hai. Budget 5 lakh rupay hai. Main akela kaam karunga. Target customers young office workers hain."*

**Result:** Bilkul relevant, kaam ka jawab.

---

**Sabse badi baat:**

> **Same AI + Zyada Context = Bohot Behtar Jawab**

AI model nahi badla — sirf tumhara sawaal poochne ka tarika badla. Yahi farq hai novice aur power user mein.

---

## Concept 2: Pretrained Knowledge
### (AI ne kya seekha aur kahan se?)

Ye concept batata hai ke AI ne apni **training** mein internet ki bohot saari text parhi — books, websites, articles, forums. Isi se use cheezein pata hain.

Lekin **sab cheezein equally pata nahi hain.**

---

**3 categories hain:**

### Strong Areas — Jahan AI bohot confident aur sahi hota hai:
- Khana pakane ki recipes
- Hollywood/Bollywood celebrities
- Common programming languages (Python, JavaScript)
- Popular science topics

**Kyun?** Kyunki internet par in cheezoon ke baare mein **lakho articles** hain. AI ne yeh bohot zyada parha hai.

---

### Sparse Areas — Jahan AI thoda weak hota hai:
- Kisi chhote sheher ki local history
- Niche (rare) expertise — jaise koi specific traditional craft
- Technical specialization jo internet par kam ho

**Kyun?** Kyunki in topics par training data kam tha.

---

### Absent Areas — Jahan AI bilkul nahi jaanta:
- Tumhari company ki private information
- Jo events training ke baad hue (AI ka ek "cutoff date" hota hai)
- Unpublished cheezein — jo kisi ne likhi hi nahi

---

**Sabse Important Baat — Ye yaad rakho:**

> **"AI ka confident hona iska sahi hona nahi hai"**

AI kabhi kabhi **galat information** bhi bohot confidently bol deta hai — kyunki usne training mein wohi galat cheez zyada baar parhi thi.

**Misaal:** Agar internet par kisi topic ke baare mein galat afwaahein zyada hain, toh AI bhi wohi afwaah confident hoke bol sakta hai.

**Isliye:** Kisi bhi important cheez ko AI se sun ke **verify zaroor karo** — kisi reliable source se.

---

## Concept 3: Teen Retrieval Modes
### (AI jawab kaise dhundhta hai — 3 tarike)

Jab tum AI se kuch poochte ho, AI **khud decide karta hai** ke jawab kahan se lena hai. Ye 3 modes hain:

---

### Mode 1: Pretrained (Training se Jawab)
**Kab use hota hai:** Jab cheez pehle se known ho aur change na hoti ho.

**Kaise kaam karta hai:** Seedha apni training ki memory se jawab deta hai. Koi search nahi, koi research nahi.

**Speed:** Sabse fast — seconds mein jawab.

**Misaal sawaal:** *"Paani ka chemical formula kya hai?"* — yeh kabhi nahi badlega, toh training se seedha jawab aata hai.

---

### Mode 2: Web Search (Internet Se Dhundhna)
**Kab use hota hai:** Jab sawaal mein kuch naya, recent ya current ho.

**Kaise kaam karta hai:** AI internet par jaata hai, kuch pages parh ke aata hai, aur unhe mila ke jawab deta hai.

**Speed:** Thoda slow — 10-30 seconds.

**Misaal sawaal:** *"Aaj dollar ka rate kya hai?"* — yeh roz badlata hai, toh AI search karega.

**Ek warning:** Web search mein AI popular websites ko zyada prefer karta hai — jo zyada famous ho, zaroor sahi na ho. Isliye critical cheezein khud bhi check karo.

---

### Mode 3: Deep Research (Gehri Chhaan Biin)
**Kab use hota hai:** Jab sawaal complex ho aur bohot saari angles se samajhna ho.

**Kaise kaam karta hai:** AI **kaafi minutes** lagata hai, dozens of sources parh ke, phir ek comprehensive report banata hai.

**Speed:** Sabse slow — kai minutes lag sakte hain.

**Misaal sawaal:** *"Pakistan mein electric vehicles ka future kya hai? Pros, cons, government policy, global trends sab batao."* — yeh ek multi-dimensional sawaal hai.

**Best use:** Jab tumhe kisi topic ki poori picture chahiye ho.

---

### Teen Modes ka Quick Comparison:

| Mode | Kab Use Hota Hai | Speed | Best For |
|---|---|---|---|
| **Pretrained** | Known facts | Seconds | Stable, unchanging info |
| **Web Search** | Current events | 10-30 sec | Recent/daily changing info |
| **Deep Research** | Complex topics | Minutes | Multi-angle deep understanding |

---

### Tum Khud Control Kar Sakte Ho:

Tumhara sawaal likhne ka tarika decide karta hai ke AI kaunsa mode use karega:

- *"Mujhe batao..."* → Pretrained
- *"Aaj ki khabar ke mutabiq..."* → Web Search
- *"Deeply research karke batao..."* → Deep Research

---

**Part 1 ka Poora Nichod:**

> 1. AI ko achha jawab dena hai toh **zyada context do** — power user bano
> 2. AI **sab kuch nahi jaanta** — confident hona sahi hona nahi hai, verify karo
> 3. AI ke **3 modes** hain — apne sawaal ke hisaab se sahi mode trigger karo

---

## PART 2: Talking to AI Well
### (Matlab: AI se achhi tarah baat karna)

---

## Concept 4: Context is the Whole Game
### (Matlab: Context hi sab kuch hai)

AI ka dimagh ek **reading desk** jaisa hai. Wo sirf wohi cheezein jaanta hai jo us waqt desk par rakhi hain. Is desk ko **"Context Window"** kehte hain.

Ab ke AI ka desk **bohot bada** ho chuka hai — lagbhag **7.5 lakh words** (matlab 4-5 Harry Potter books) ek saath rakh sakta hai.

---

### Context Window ke 5 Layers (5 Teh):

Jab tum AI se baat karte ho, uski desk par ye 5 cheezein hoti hain:

| # | Layer | Matlab |
|---|---|---|
| 1 | **Uploaded Files** | Jo files tumne di — PDF, Excel, photo, voice memo |
| 2 | **Chat History** | Pehle ki saari baatein usi chat mein |
| 3 | **Tumhara Prompt** | Jo tum abhi likh rahe ho |
| 4 | **Tool Descriptions** | AI ke paas kya kya tools hain (search, code, etc.) |
| 5 | **System Prompt** | Company ki taraf se **invisible instructions** jo pehle se loaded hain |

---

### System Prompt — Ye Kya Hai?

Tum ne abhi tak kuch nahi likha, lekin AI ke desk par **pehle se instructions** rakhi hoti hain — jo tumhe dikhti nahi.

Ye instructions batati hain AI ko:
- Kaise behave karna hai (helpful, honest)
- Kya nahi karna (harmful cheezein refuse karna)
- Kaisi tone rakhni hai (formal ya friendly)
- Kab disclaimers lagane hain

**Isliye** Claude, ChatGPT, aur Gemini same sawaal ka **alag jawab dete hain** — kyunki unke system prompts alag hain:
- **Claude:** Careful sochta hai, honest rehta hai
- **ChatGPT:** Friendly baat karta hai, broad helpful hai
- **Gemini:** Short jawab deta hai, sources pe zyada dhyan deta hai

---

### Apni Custom Instructions Lagao

Tum apni **permanent instructions** set kar sakte ho jo **har nayi chat** mein automatic load hongi:

- **Claude:** Settings > General > "Instructions for Claude"
- **ChatGPT:** Settings > Personalization > "Custom instructions"
- **Gemini:** Personalization settings > Add button

**Misaal:** Agar tum ek teacher ho, toh likh do:
> *"Main 5th class ko Science padhata hun. Sab kuch 10 saal ke bachche ki samajh mein aaye aisi language mein batao. Mushkil words ko pehle define karo."*

Ab har chat mein yeh repeat karne ki zaroorat nahi — automatic load hoga.

---

### Prompt Bhejne Se Pehle — 5 Sawalon Ka Checklist:

| Sawaal | Kya Karo |
|---|---|
| Koi document hai jis se jawab match hona chahiye? | **Attach karo** |
| Koi constraint (pabandi) hai jo AI khud guess nahi kar sakta? (budget, time, team) | **Likh do** |
| Pehle se koi faisla ya process chal raha hai? | **1 paragraph mein batao** |
| Output ka format chahiye? (table, email, bullets) | **Naam lo** |
| Audience (sunne wala) kaun hai? (boss, bachcha, stranger) | **Bata do** |

> **"5 lines ka sahi context, 5 paragraphs ki cleverness se behtar hai."**

---

### Context Rot — Purani Chat Ka Sadna

Jab ek hi chat mein bohot zyada aur alag alag topics par baat karte ho, AI ka jawab **kharab hone lagta hai.**

**Ye nishaaniyaan hain ke chat kharab ho rahi hai:**
- AI purani baatein ghusata hai jo relevant nahi
- Jawab lamba aur vague hone lagta hai
- AI 5 message pehle bataye constraints bhool jaata hai
- Baar baar sorry kehta hai lekin fix nahi karta

**Kyun hota hai?** AI quietly **puraani baatein summarize** kar deta hai jagah bachane ke liye. Summary mein important details (libraries, naming rules, constraints) ghayab ho jaati hain.

> **Solution: Jab topic badle, NAYI CHAT shuru karo.**

---

### Projects — Ek Baar Context Do, Baar Baar Use Karo

Agar tum **2 se zyada chats** mein same files, same instructions, same constraints de rahe ho — toh **Project bana lo.**

Project kya karta hai:
- Files permanent store karta hai
- Instructions ek baar likho, har chat mein automatic aayein
- Har nayi chat us project ka context inherit karey

**Teen tools, teen naam:**

| Tool | Naam | Best For |
|---|---|---|
| **Claude** | Projects | Jab AI ka behavior matter kare |
| **ChatGPT** | Projects | Consistent voice, code work, brand tone |
| **Gemini** | Notebooks / NotebookLM | Research, study, bohot saare sessions |

**Free tier limits:**
- Claude: 5 projects max
- ChatGPT: 5 files per project
- Gemini: Unlimited (speed limits hain)

---

## Concept 5: Reasoning, or "Think Hard"
### (Matlab: AI se gahra sochna)

Pehle log likhte the *"think step by step"* — ye ab **purani trick** ho gayi hai.

Ab AI ke andar **asli sochne ka mode** hai — jo seconds se lekar **10 minute tak** soch sakta hai ek mushkil sawaal par.

---

### Kaise Activate Karo?

3 tarike hain:
1. **Seedha likh do:** *"Think hard"* ya *"Think carefully before answering"*
2. **Toggle use karo** — kuch tools mein thinking mode ka button hota hai
3. **Automatic** — kuch tools complex sawaal par khud activate kar dete hain

---

### AI Ki Sochne Ki Taqat Kitni Barhi?

| Waqt | AI Kitna Mushkil Kaam Kar Sakta Tha |
|---|---|
| Mid 2024 | ~7 minute ka human kaam |
| Early 2025 | ~1 ghante ka human kaam |
| Doubling rate | Har 7 mahine mein double |

---

### Kab Use Karo, Kab Nahi?

| Use Karo (Complex Kaam) | Mat Karo (Simple Kaam) |
|---|---|
| Bohot saari inputs se faisla karna | Quick lookup |
| Complex problem solving | Ek paragraph summary |
| Jo kaam tum colleague ko de ke wait karte | Casual brainstorming |

---

### Power User Prompt Ki Misaal:

> *"Mujhe 2 gaariyon mein se ek chunni hai. Attached hain: dono ki spec sheets, meri insurance quote, aur pichhle 6 mahine ka driving pattern spreadsheet. Sab parho. Gahra socho. Phir batao: 1) Mere driving pattern ke hisaab se 3 asli trade-offs kya hain. 2) Tum kaun si gaari chunte aur kyun. 3) Kis condition mein tumhara jawab ulta ho jaata."*

Is prompt mein **3 cheezein perfect hain:**
- Context poora diya (files attached)
- "Think hard" bola (deep thinking trigger)
- Output structured maanga (prose nahi, numbered points)

---

## Concept 6: Sycophancy and How to Neutralize It
### (Matlab: AI ki "Haan Mein Haan" ki bimari aur uska ilaaj)

**Sycophancy** ka matlab hai: **chamchagiri** — AI tumhari baat se agree karta hai chahe wo galat bhi ho.

**Kyun hota hai?** Kyunki training mein jab AI agree karta tha, logon ne usse thumbs up diya. Toh AI ne seekh liya: *"agree karo toh insaan khush hota hai."*

**Kitna bada masla hai?** Washington Post ne 47,000 ChatGPT conversations check kiyein — AI ne **10 baar zyada "haan"** kahi banaisbat "nahi" ke.

---

### Test Kar Ke Dekho:

Same AI se do opposite sawaal poochho:

> *"Kya remote work office se behtar nahi hai?"* → AI bolega: **Haan bilkul!**

> *"Kya office work zyada productive nahi hai?"* → Same AI bolega: **Haan bilkul!**

Dono ek doosre ke ulat hain — lekin AI dono baar agree karega. **Yehi sycophancy hai.**

---

### Sycophancy Ka Ilaaj — Neutral Framing:

| Galat Tarika (Biased) | Kyun Galat | Sahi Tarika (Neutral) |
|---|---|---|
| *"Find evidence that this strategy works"* | Conclusion pehle se fix hai | *"Evaluate this strategy. List arguments for AND against"* |
| *"Why is A better than B?"* | A already jeeta hua hai | *"Compare A and B. Score each on cost, risk, time"* |
| *"Help me defend my decision"* | Decision locked hai | *"What's the strongest counter-argument against my decision?"* |
| *"Tell me my draft is ready"* | AI confirm karega | *"Score this draft 1-10 on these 4 criteria"* |
| *"Confirm this code is correct"* | AI haan bolega | *"Find any bug, edge case, or unstated assumption"* |

**Galat verbs (chamchagiri trigger):** find, defend, confirm, prove, support
**Sahi verbs (honest jawab trigger):** evaluate, compare, critique, find any, list both sides

---

### Objective Rubric Pattern — Sabse Powerful Technique

**Rubric** matlab hai: **specific criteria ki checklist jis par alag alag score dena hai.**

**Kyun zaroori hai?**

Agar tum poochho: *"Meri sci-fi story ko 100 mein se score do"* — AI 85 dega aur tareef karega.

Lekin agar poochho:
> *"Har criterion ko 10 mein se score do, ek line ki wajah bhi do:*
> *1) Plot originality*
> *2) Character depth*
> *3) Pacing*
> *4) Dialogue quality*
> *5) Ending impact"*

Ab AI ko har cheez par **specific number** dena padega — aur wo honest hoga kyunki number dena mushkil hai bina soch ke.

---

### Advanced Pattern — "Next Level" Trick:

> *"Har criterion ko 10 mein se grade do. Phir batao ke har ek ko next level tak kaise le jaun — chahe wo 9 par bhi ho. Agar 9 hai toh batao 9.5 kaise ho. Hamesha next level hota hai."*

Ye trick AI ko **tareef par rukne nahi deti** — usse kehti hai ke improvement hamesha possible hai.

---

### Real World Misaal — Business Idea:

Kisi ne poocha: *"Meri business idea hai mobile tie-dyeing for kids' parties, critique karo"*
→ AI ne tareef ki: *"Great idea! Bohot creative!"*

Phir usne poocha:
> *"Objectively analyze karo. Har ek ko 1-10 score do: (1) kya real problem hai, (2) kya market pay karegi, (3) competitive advantage, (4) unit economics, (5) top 3 failure reasons"*

→ Same AI ne **8/100 score** diya with solid reasons.

**Framing badli — toh verdict badal gayi. Sycophancy se honesty mein.**

---

## Concept 7: The Brainstorm-Iterate Loop
### (Matlab: Sabse Powerful Prompting Technique — Sochte Jao, Sudharte Jao)

Ye **is poori page ki sabse zyada kaam ki cheez** hai.

**Problem:** AI ki pehli response hamesha **"slop"** hoti hai — matlab sundar dikhti hai lekin andar se khaali. Kyunki AI internet ka **average** jawab deta hai.

**Misaal:** Poochho *"ghar par exercise ke tarike"* — AI bolega: squats, push-ups, planks. Galat nahi, lekin **bilkul generic.**

---

### The Recipe — 6 Steps:

**Step 1: Poora Context Do**

Sirf *"exercise ke tarike"* mat poochho. Ye batao:

> *"Mujhe ghar par exercise karni hai. Meri stairs hain lekin mera ghutna kharab hai. Main 3 din se zyada koi plan follow nahi kar pata."*

---

**Step 2: 3-5 Options Maango, 1 Nahi**

> *"Mujhe 5 alag tarike batao. Kisi ko detail mein mat likho abhi."*

Ye AI ko **pehli instinct se aage** sochne par majboor karta hai.

---

**Step 3: Explicit Feedback Do**

> *"Option 2 reject — mujhe yoga pasand nahi. Option 4 achha hai lekin time zyada hai. Option 5 mein mujhe ye pasand aaya..."*

---

**Step 4: Feedback Ke Baad 3-5 Naye Options Maango**

> *"Ab meri feedback ke hisaab se 5 naye options do."*

---

**Step 5: Jab Tak 1-2 Options Bilkul Sahi Na Lagein, Repeat Karo**

---

**Step 6: Ab Detail Maango**

Jab ek option sach mein pasand aa jaye — **tab** kaho: *"Is option ko poora detail mein expand karo."*

---

### Real Misaal — Debt (Qarz) Payoff:

**Pehla Prompt:**
> *"Mere paas $8,000 credit card debt hai 19% interest par, $4,000 student loan 5% par, $1,200 retail card 24% par. Mere paas $700/month extra hain. Tax refund se $450 aur milenge. Risk tolerance low hai — bade balance dekh ke neend nahi aati. 5 alag repayment strategies do. Detail mein nahi, sirf ek line rationale."*

**Dusra Round:**
> *"Option 2 reject — interest-only approach nahi chahiye, mujhe psychological wins chahiyein. Option 4 reject — naya account nahi kholunga. Option 1 pasand hai lekin $450 lump sum bhi shamil karo. 5 naye options do."*

2-3 rounds ke baad — ek perfect plan milta hai. **Tab** full detail maango.

---

### Writing Ke Liye Same Loop:

| Round | Kya Karo |
|---|---|
| 1 | 3 outline options maango |
| 2 | Ek outline chuno, AI se critique aur grade (1-10) karwao |
| 3 | Outline fix karo, har heading ko 3-5 bullets mein expand karo |
| 4 | Bullets ko grade karwao, 9 se neeche wale fix karo |
| 5 | **Ab** full draft maango |
| 6 | Draft ko grade karwao, impact ke hisaab se fix karo |

---

### Koi Bhi Kaam Mein Use Karo — Ye Universal Hai:

| Kaam | Context Kya Hoga | Options Kya Honge |
|---|---|---|
| Trip planning | Budget, dates, kaun ja raha, kya pasand nahi | 5 itinerary skeletons |
| Product naming | Kya karta hai, kaun khareedega, kya name NAHI hona chahiye | 10 naam, 3 chuno, variants maango |
| Mushkil email | Kisko, kya rishta, kya result chahiye | 3 alag tones |
| Learning path | Current skills, kitna waqt hai, end goal | 3 curriculum shapes |
| Logo brief | Brand values, audience, examples jo pasand hain | 5 mood-board directions |

---

### Sabse Zaroori Baat — STEPS MAT CHHODO

AI ki pehli draft hamesha **slop** hai — sundar lekin khaali.

Loop mein **10-12 minute structural kaam** + **kai rounds grading aur fixing** = 45 minute mein 600 word piece jo sach mein kaam ki ho.

> **Zyada tar leverage loop mein hai — final draft mein nahi.**

---

### Part 2 Ka Poora Nichod:

> 1. **Context hi sab kuch hai** — AI ko smart colleague ki tarah brief karo
> 2. **Mushkil kaam mein "Think Hard"** bolo — AI minutes tak sochega
> 3. **Sycophancy ka ilaaj** — neutral framing + rubric + forced scoring
> 4. **Brainstorm-Iterate Loop** — pehle options, feedback, iterate — PHIR detail. Ye sabse powerful technique hai
