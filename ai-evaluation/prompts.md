# CEP146 | AI prompt log

**AI in Recruitment — Is a Robot Rejecting Your Resume?**

[Entry template](#entry-template) · [6.3 Astra](#6.3 Astra) · [Claude](#claude) · [Gemini](#gemini) · [Microsoft Copilot](#microsoft-copilot) · [Other assistants](#other-assistants)

## Entry template

Copy the block below into the section for the assistant you used. Add one entry per message, including follow-ups. Keep the original wording and line breaks. If you used another assistant, add its name as a heading.

````markdown
### YYYY-MM-DD | Full name | Purpose

**Model** — Enter the version if known, or write “ChatGPT”.

```text
Paste the exact prompt here.
```

**Optional notes** — What did you use, verify or correct? Link any relevant files.
````

For the two final grading requests, also save each full prompt and response in `ai-evaluation/` and link the corresponding file in the notes.

## ChatGPT

### 2026-12-12 | Jeneeshan Uthayakumar | Brainstorm project topics

**Model** — 6.3 Astra

```text
Can you come up with 5 topics I can choose from for this project?
```

**Attachment** — `project-ai-2026.md`

### 2026-12-12 | Jeneeshan Uthayakumar | Research AI in recruitment

**Model** — 6.3 Astra

```text
I like topic 3. AI in Recruitment — Is a Robot Rejecting Your Resume?
Can you provide me more information regarding this along with some sources
```

### 2026-12-12 | Jeneeshan Uthayakumar | Prepare SOURCES.md

**Model** — 6.3 Astra

```text
can you add the sources to an md file for myself to update
```

**Output** — [SOURCES.md](SOURCES.md)

### 2026-12-15 | Jeneeshan Uthayakumar | Create the group prompt log

**Model** — 6.3 Astra

```text
For this project, we are required to write down each of out prompt entries on a file. I'd prefer it to be on markdown. Can you create a markdown file where my group members and I can add each of our prompt entries based on the ai agent (chartgpt, claude etc) used and who is entering it
```

### 2026-12-15 | Jeneeshan Uthayakumar | Simplify AI prompt template

**Model** — ChatGPT

```text
I'd like to have it a bit simplier. Just each block have the prompt itself, who it's by and what AI assistant
```

**Optional notes** — Requested a simplified version of the prompt log to make it easier for group members to contribute.

---

### 2026-12-15 | Jeneeshan Uthayakumar | Develop initial presentation script

**Model** — ChatGPT

```text
given these slides along with these sources, can you creat4 a script for me to read from for each slide? Remember, we have to keep the video 3 minutes at most
```

**Optional notes** — ChatGPT generated an initial slide-by-slide narration script using the presentation slides and research sources. The script targeted a presentation length of approximately 2 minutes and 45 seconds. The group later revised the script.

**Attachments** — Presentation slides and research sources.

---

### 2026-12-15 | Jeneeshan Uthayakumar | Update GitHub README

**Model** — ChatGPT

```text
https://github.com/Defender-067/cep_group_project_2/tree/main

Given my grtoup's repo and the project information provided, can you update our readme file
```

**Optional notes** — ChatGPT reviewed the repository and generated an updated README containing the project overview, group members, responsibilities, research findings, discussion question and references.

**Output** — [README.md](../README.md)

---

### 2026-12-15 | Jeneeshan Uthayakumar | Conduct ChatGPT project evaluation

**Model** — ChatGPT

```text
My group member has added his portion of the evaluation on his claude. Can you add to it for our portion. Which is my usage of chatgpt. btw the following is the github link again
https://github.com/Defender-067/cep_group_project_2/blob/main/ai-evaluation/ai-model-1.md
```

**Optional notes** — ChatGPT reviewed the GitHub repository, presentation materials, research notes, reflection and existing Claude evaluation. It applied the same three-category grading rubric and suggested a grade of 57/75 (76%). ChatGPT verified the video's duration through YouTube metadata but could not watch the recording.

**Attachment** — [Claude Evaluation](ai-model-1.md)

**Output** — [ChatGPT Evaluation](ai-model-2.md)

---

## Claude

### 2026-12-15 | Shayan | Review research notes for gaps

**Model** — Claude Sonnet 5.5 (`claude-sonnet-5-5`)

```text
# AI in Recruitment: Research Notes

**Research question:** Does Ontario's AI disclosure rule give applicants enough information to challenge an unfair rejection?

---

## 1. Ontario employment standards guide

- From Jan 1, 2026, employers using AI to screen, assess or select applicants must say so in public postings. This includes when a recruiter does the screening.
- A bare statement that AI is used is enough. No description of the tool or how it's used is required.
- Only interviewed applicants get a follow-up, and only on whether a hiring decision has been made (within 45 days). Preliminary screening doesn't count as an interview.
- Exempt: employers with fewer than 25 employees, the Crown, and internal-only postings.
- The page describes ministry enforcement but gives applicants no way to contest a rejection.
- **Link to question:** applicants learn AI is involved, but not where, how much, or on what criteria.

## 2. O. Reg. 476/24

- Correction: s. 1 is only the under-25 exemption. S. 2 holds the definitions: a broad AI definition, plus what counts as a "publicly advertised job posting" and an "interview."
- S. 5 limits the information given to interviewed applicants to whether a hiring decision has been made.
- **Link to question:** the AI definition is broad, but the guide says whether a tool counts depends on the facts. Silence in a posting is hard to interpret.

## 3. UK ICO, *Recruitment rewired* (March 2026)

- It draws on 30+ employers who volunteered between March 2025 and January 2026.
- Main finding: many employers are likely relying on solely automated decisions without meaningful human involvement, so UK GDPR safeguards would apply. The ICO says employers also need to be more open with candidates.
- **Limitation:** it isn't an audit, and it's a UK source that says nothing about Ontario.
- **Link to question:** the UK has a legal framework for automated decisions. The Ontario sources have no equivalent.

## 4. University of Washington (Oct 2024)

- Confirmed: 550+ resumes, three LLMs. White-associated names were preferred 85% of the time, against 9% for Black-associated names.
- It also found male-associated names preferred 52% of the time, against 11% for female-associated names.
- **Limitation:** it's a names experiment, not a measure of real employer decisions. It's also a news release, so cite the linked conference paper for methods.
- **Link to question:** the lead author says there is no independent audit of these systems outside a New York City law, so bias goes unchecked.

## 5. U.S. EEOC, iTutorGroup (Sept 2023)

- The EEOC alleged that software auto-rejected women aged 55+ and men aged 60+, excluding 200+ qualified US applicants. The company agreed to pay $365,000 under the Age Discrimination in Employment Act.
- **Limitation:** these were explicit programmed rules, not learned bias. The page doesn't say how the problem was found, so my earlier note on that was an inference.
- **Link to question:** automated rejection can happen silently at scale. The Ontario sources give applicants no comparable route.

---

## Takeaway

- On these sources, the answer leans toward "not enough." The rule requires only a statement that AI is used, with no criteria and no explanation of a rejection.
- Sources 3 to 5 show why that matters, but none measures Ontario practice.
- Still missing: how an Ontario applicant would actually challenge a rejection, which would need the Act, the Human Rights Code or privacy law.                                                                           These are the research  notes made by friend on a project check if there are any gaps and if there are any gaps suggest me the changes I could give to my freind as comments on git hub
```

**Optional notes** — Claude listed gaps in the notes and drafted GitHub comments for the friend who wrote them. It had only the notes, not the underlying sources, and said any facts should be checked against the source before posting.

### 2026-12-15 | Shayan | Review the slides against the notes and gaps

**Model** — Claude Sonnet 5.5 (`claude-sonnet-5-5`)

```text
@"/mnt/user-data/attachments/f48595f1-2ca8-587a-adf9-555244b976dd/0ec71a29-sildes.pptx" see if these slides look good with info given and gaps you identified
```

**Attachment** — `0ec71a29-sildes.pptx`

**Optional notes** — Claude rendered the slides, compared them with the notes and the earlier gaps, and listed content and design issues.

### 2026-12-15 | Shayan | Apply the slide fixes

**Model** — Claude Sonnet 5.5 (`claude-sonnet-5-5`)

```text
Make these changes and generate new slides.
```

**Output** — `AI in Recruitment slides revised.pptx` (9 slides, with a new Sources slide)

**Optional notes** — Claude edited slides 3 to 8 and their speaker notes, and added the Sources slide.

### 2026-12-15 | Shayan | Change the slide background

**Model** — Claude Sonnet 5.5 (`claude-sonnet-5-5`)

```text
Also make the white background fill with something
```

**Optional notes** — Claude added a soft gradient background to the light slides.

### 2026-12-15 | Shayan | Change the colour theme

**Model** — Claude Sonnet 5.5 (`claude-sonnet-5-5`)

```text
Change couour theme I don't like the white background
```

**Optional notes** — Claude changed all slides to a dark navy theme with light text.

### 2026-12-15 | Shayan | Write the video script

**Model** — Claude Sonnet 5.5 (`claude-sonnet-5-5`)

```text
@"/mnt/user-data/attachments/f48595f1-2ca8-587a-adf9-555244b976dd/0802b362-attachment.txt" Okay now let's work on the script for the video using these slides and this info. Also keep in mind this video would be 2:30-3:00
```

**Attachment** — `0802b362-attachment.txt` (updated research notes)

**Output** — [AI in Recruitment video script](https://claude.ai/artifact/J4SP71NrFyMMe4xX6zeiMd)

**Optional notes** — The script is 409 words, about 2:45 at 150 words a minute. Claude also listed the slide changes still needed to match the script and the updated notes.

## Gemini

<!-- Add Gemini entries here. -->

## Microsoft Copilot

<!-- Add Copilot entries here. -->

## Other assistants

<!-- Add a heading for each additional assistant and paste entries below it. -->
