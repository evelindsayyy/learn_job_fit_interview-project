# Job Fit Interview Mastery Course

A complete learning system for understanding and mastering Job Fit behavioral interviews. From theory to deep-dive coaching to real interview preparation.

## Quick Links

- **Chinese version**: [README-CN.md](./README-CN.md)
- **Theory modules**: [The 4 core lessons](./docs/)
- **Coaching tool guide**: [COACHING.md](./COACHING.md)
- **System prompt for Claude Projects**: [See setup instructions below](#setting-up-the-ai-coach)

---

## Course Overview

This course is structured in **three phases**:

### Phase 1: Understanding Job Fit Interviews (Theory)
Learn what interviewers actually test, why most candidates fail, and the framework underlying all Job Fit questions.

**Materials**:
- [Module 1: What Is Job Fit Interview?](./docs/01-job-fit-overview.md)
- [Module 2: Why Function Deep Dive](./docs/02-why-function.md)
- [Module 3: Why Fit Deep Dive](./docs/03-why-fit.md)
- [Module 4: Why Now Deep Dive](./docs/04-why-now.md)
- [Checklist: Framework Understanding](./TICKET.md)

**Time**: 2-3 weeks

### Phase 2: Coaching & Iteration (Practice)
Use the AI coaching tool to extract authentic answers from your own experiences. Complete 3-5 cases to build a coherent personal narrative.

**Materials**:
- [Coaching Tool User Guide](./COACHING.md)
- [Week-by-week structure](./SYLLABUS-02.md)
- [AI Coach System Prompt](./docs/job-fit-coaching/00-instruction.md)

**Time**: 4-8 weeks

### Phase 3: Interview Preparation & Practice
Practice delivery, stress-test your narrative, tailor to your industry, and build confidence.

**Materials**:
- [Master Syllabus](./docs/tutorials/Syllabus.md)

**Time**: 2-4 weeks

---

## Setting Up the AI Coach

The heart of Phase 2 is a deep-dive interviewing tool powered by Claude. Here's how to set it up:

### Step 1: Create a New Claude Project

1. Go to [claude.ai](https://claude.ai)
2. Click **"Projects"** in the left sidebar
3. Click **"Create New Project"**
4. Name it: **"Job Fit Interview Coach"**

### Step 2: Add the System Prompt

1. In your new project, click **"Project Instructions"** (or **"Custom Instructions"**)
2. Paste the **entire** system prompt from here:
   - **English**: [docs/job-fit-coaching/00-instruction.md](./docs/job-fit-coaching/00-instruction.md)
   - **Chinese**: [docs/job-fit-coaching/00-instruction-CN.md](./docs/job-fit-coaching/00-instruction-CN.md)
3. Save the project

### Step 3: Start Using the Tool

1. Open your new Claude Project
2. Type: `start`
3. Follow the tool's instructions

**That's it!** The AI coach will guide you through the entire deep-dive interview process.

---

## What Each Phase Does

### Phase 1: Why Understanding Matters

Before using the coaching tool, you need to understand **what** good Job Fit answers look like and **why** they work. This phase teaches:

- The coherence triangle: Who you are → Where you're going → Why here
- Why "answering each question separately" is a trap
- The three question types and what each tests
- How authenticity and distinctiveness matter more than polish

**→ After Phase 1**: You can recognize good Job Fit answers and understand the framework.

### Phase 2: Deep-Dive Coaching

The coaching tool is not a template generator. It's an **interview simulator** that asks you questions to excavate:

- Your authentic core drive (not just surface interest)
- Why your career trajectory has direction
- The real connection between you and your target role/company

You complete 3-5 cases, each generating:
1. **Your Story**: 500-800 word narrative about you
2. **Reference Answer**: What you could say in an actual interview
3. **Deep Analysis**: Why this answer works, what makes it distinctive

**→ After Phase 2**: You have 3-5 concrete, authentic answers backed by mentor feedback.

### Phase 3: Interview Ready

You practice delivery, stress-test variations, tailor to your industry, and build interview confidence.

**→ After Phase 3**: You're ready for real interviews with authentic, coherent, distinctive answers.

---

## The Coaching Tool: How It Works

### The 5-Stage Process

**Stage 0**: Type `start` in your Claude Project
**Stage 1**: Submit your resume, target position, and question focus area
**Stage 2**: Receive 10 customized questions tailored to *your* background
**Stage 3**: Answer iterative questions (10-20 rounds of deep interviewing)
**Stage 4**: Receive your complete 3-part answer
**Stage 5**: Refine or try another question

### Key Principles

- **1-2 questions per turn** — Never overwhelming
- **Specific details matter** — "When? Where? What exactly?"
- **"Only thought about" ideas count** — Most authentic material
- **Cognitive evolution, not success stories** — "I discovered I need better tools," not "I won"
- **No templates** — Your answers are uniquely yours

### Best Practice

**Do 3-5 cases, not just 1**

One answer works for one question. But 3-5 cases across different question types will:
- Help you understand your drive from multiple angles
- Reveal the common thread through your stories
- Show a mentor where you're coherent and where you're not
- Build a truly self-consistent narrative

**Recommended combination:**
- 1 Why Function case
- 1 Why Fit case (your target company)
- 1 Why Now case (career trajectory)
- 2-3 additional Why Fit cases (other companies you're interested in)

---

## Getting Started

### If You Haven't Started Yet:

1. **Read the theory first** — Start with [Module 1](./docs/01-job-fit-overview.md)
2. **Complete all 4 modules** — Takes 2-3 weeks
3. **Then proceed to Phase 2** — Use the coaching tool

### If You've Already Read the Theory:

1. **Set up the AI Coach** — Follow [Setting Up the AI Coach](#setting-up-the-ai-coach) above
2. **Read [COACHING.md](./COACHING.md)** — Understand the tool before starting
3. **Type `start`** — Begin your first case

### If You're Working With a Mentor:

1. **Complete 3-5 coaching cases** on your own
2. **Save all the outputs** (all three parts of each answer)
3. **Share with your mentor** — They'll give feedback using the assessment rubric
4. **Return to tool** for refinements — Use `continue` to deepen specific parts
5. **Integrate feedback** — Regenerate answers with new insights

---

## System Prompts & Custom Instructions

The AI Coach is powered by system prompts that tell Claude how to conduct deep-dive interviews. These are documented in:

- **English version**: [docs/job-fit-coaching/00-instruction.md](./docs/job-fit-coaching/00-instruction.md)
- **Chinese version**: [docs/job-fit-coaching/00-instruction-CN.md](./docs/job-fit-coaching/00-instruction-CN.md)

**To use**: Copy the entire prompt and paste it into your Claude Project's "Instructions" section.

---

## File Structure

```
project-root/
├── README.md                          ← You are here
├── README-CN.md                       ← Chinese version
├── COACHING.md                        ← Tool user guide (English)
├── COACHING-CN.md                     ← Tool user guide (Chinese)
├── TICKET.md                          ← Phase 1 checklist
├── SYLLABUS-02.md                     ← Phase 2 week-by-week structure
├── docs/
│   ├── 01-job-fit-overview.md        ← Theory Module 1
│   ├── 02-why-function.md            ← Theory Module 2
│   ├── 03-why-fit.md                 ← Theory Module 3
│   ├── 04-why-now.md                 ← Theory Module 4
│   ├── 01-job-fit-overview-CN.md     ← (Chinese versions)
│   ├── 02-why-function-CN.md
│   ├── 03-why-fit-CN.md
│   ├── 04-why-now-CN.md
│   ├── job-fit-coaching/
│   │   ├── 00-instruction.md         ← English system prompt
│   │   └── 00-instruction-CN.md      ← Chinese system prompt
│   └── tutorials/
│       └── Syllabus.md               ← Complete course map
```

---

## Mentor's Note

### Using This Course With Students

**Before assigning Phase 2 (Coaching)**:
- Ensure student has completed all 4 theory modules
- Have them read [COACHING.md](./COACHING.md) to understand the tool
- Verify they understand the coherence triangle and three question types

**During Phase 2**:
- Student completes 3-5 coaching cases independently
- You provide feedback after each 1-2 cases using the assessment rubric (in [SYLLABUS-02.md](./SYLLABUS-02.md))
- Key metrics: **Coherence** (same person across answers?), **Distinctiveness** (would this answer fall apart if you swapped the company/function name?), **Authenticity** (sounds real, not scripted?), **Cognitive Evolution** (shows learning, not just success?)

**After Phase 2**:
- Review all 3-5 cases side-by-side
- Ask: "What common thread do you see across these answers?"
- Check: Do answers pass the substitution test?
- Guide student to Phase 3 when ready

### Common Student Challenges

**"My story isn't interesting enough"**
→ Clarity and authenticity matter more than exciting-ness. Ordinary stories told clearly often move people most.

**"I don't know my core drive"**
→ That's exactly what the tool is for. The iterative questioning will reveal it.

**"My background has gaps/non-linear path"**
→ This isn't a problem if you can explain the logic. The tool helps you find that logic.

**"Can I just memorize the answer?"**
→ No, but the reference answer helps you see your own logic clearly. Then speak naturally in the real interview.

### Success Indicators

✅ Student can articulate their core drive with specific examples
✅ Three answers (Why Function, Why Fit, Why Now) describe the same person
✅ Each answer passes the substitution test
✅ Student sounds natural and conversational, not scripted
✅ Mentor can identify the "most powerful moment" in their narrative

---

## Additional Resources

- **Syllabus (complete 12-lesson breakdown)**: [docs/tutorials/Syllabus.md](./docs/tutorials/Syllabus.md)
- **Development setup**: [CLAUDE.md](./CLAUDE.md)

---

## Questions or Feedback?

- For feedback on this course: [GitHub Issues](https://github.com/anthropics/claude-code/issues)
- For Claude API/tool questions: [Claude Documentation](https://claude.ai/docs)

## What This Tool Does

This is not a template generator or a question bank. It's a **deep-dive interview tool**.

Through iterative questioning, it helps you extract from your real experiences:
- Your actual core drive (not just interest)
- Why your career trajectory has direction
- The real, irreplaceable connection between you and your target role/company

Finally, it generates a complete answer **uniquely yours**.

## Core Logic

The quality of your Job Fit answer depends on three things:

```
        Who you are (core drive)
             /              \
    Where you're going    Why here
  (career direction)    (specific fit)
```

This tool's job is to help you clarify all three points, then connect them.

## Workflow (5 Stages)

### Stage 0: Start the Tool
Type `start`. The tool introduces itself and asks for three pieces of information.

### Stage 1: Submit Your Background
The tool needs:

**① Your resume or professional background**
- School, major, internships/jobs, projects you've built
- The more specific, the better (you can paste your resume directly)

**② The position/company/program you're applying to**
- Examples: Jane Street Quant Trader, Goldman Sachs Investment Banking, AWS Solutions Architect
- Include the job description if you have it

**③ Which question types you want to prepare (can select multiple)**
- A. Why Function (why this kind of work)
- B. Why Fit (why this company)
- C. Why Now (career trajectory)
- D. All three

### Stage 2: Tool Generates Custom Questions
The tool analyzes your background and the role, generating around 10 customized questions:
- 5 Why Function questions
- 5 Why Fit questions

These aren't generic — they're tailored to **your specific background** and **this specific role**.

Pick one and enter the question number (like `F2` or `W3`).

### Stage 3: Deep-Dive Interview (Core Stage)
The tool starts asking questions.

**The logic of this stage:**
- The tool asks 1–2 questions per turn, never dumps a list
- You don't need to think "how should I answer?" — just share your real thoughts
- The tool follows your lead and drills into specific details
  - "When did this happen?"
  - "Where were you?"
  - "What exactly did you do?"
  - "What happened next?"

**Key point: This is an interview, not recitation.** The tool is hunting for specific moments, specific stories, specific details from your life — these are the most authentic material.

**Important:** Even if something is "only thought about, never actually done," you can share it. These are often the most revealing of your true drives.

### Stage 4: Generate Final Answer
When you're done, type `end` or `done`. The tool generates three parts:

**Part One: Your Story**
- 500–800 word complete narrative
- Not a script, but a character portrait about "you"
- Specific details, temporal sense, emotional resonance

**Part Two: Reference Answer**
- Something you could actually say in a real interview
- Conversational, layered, 1–3 minutes to deliver
- Has a starting point (drive), a turning point (key moment), a landing point (why here)

**Part Three: Deep Analysis**
- Why this answer is convincing
- Which parts are uniquely yours, irreplaceable
- How an interviewer would perceive it
- Where there's room to improve

### Stage 5: Refine or Restart
You can choose:
- Keep refining the current answer (give more details, regenerate)
- Pick another question and restart
- End

## Best Practices

### 1. Do 3–5 Cases, Not Just 1
One answer gets you through one question. But 3–5 answers from different questions will:
- Help you understand your drive from multiple angles
- Reveal the common thread through your stories
- Build a truly "coherent narrative"

**Recommended combination:**
- 1 Why Function question
- 1 Why Fit question (your target company)
- 1 Why Now question (walk me through your resume)
- Plus 2–3 Why Fit questions for other companies

### 2. Save Your Answers
Every generated answer is valuable. Save them because:
- You can see how your thinking evolves
- You'll discover common threads across answers
- They're more useful when you share with a mentor

### 3. Share With Your Mentor
After 3–5 cases, you have two options:

**Option A: Submit the Complete Document**
Send the full three-part answer (story + reference answer + analysis) to your mentor.

**Option B: Submit Only the Answer Part**
If the story contains personal information you'd rather keep private:
- Only send the "reference answer" section
- Leave a comment in the TICKET explaining which details you're keeping private

Your mentor will give feedback and help you refine further.

## What to Remember During the Interview

### You Need to Provide Specific Details
Tool asks: "When did you feel this?"
❌ Bad: "I've always felt..."
✅ Good: "Junior year, I wanted to..."

Tool asks: "What did you do?"
❌ Bad: "I worked on some projects..."
✅ Good: "I wrote a Python script that ran weekly, processing data, and then..."

### The "Gap" is Your Best Material
Life moments where you felt "not enough" often best reveal your drive.

For example:
- "I made this judgment but had no way to verify if I was right"
- "I wanted to accomplish this but my tools weren't sufficient"
- "I saw the problem but my position didn't have the authority to fix it"

These "gaps" are the source of your drive.

### You Don't Need a "Success Story"
❌ Wrong narrative: I did X, then succeeded, so I fell in love with this field.
✅ Right narrative: I did X, and realized my tools/abilities weren't sufficient to do Y. This function is the only place where I can do Y.

The interviewer wants **cognitive evolution**, not **I won**.

### Even "Only Thought About" Ideas Have Value
You might think: "I never actually did this thing, I just thought about it — can I say that?"

**Yes.** In fact, these "thought about but never done" ideas are often most authentic. They reflect your inner drives, not external success or failure.

## FAQ

**Q: I have no idea what my core drive is. Help?**
A: That's exactly what this tool is for. During the interview, it'll ask "What can't you stop doing?" and "What makes you feel incomplete?" Through these questions, your drive will gradually emerge.

**Q: My background is pretty ordinary. Can I still use this?**
A: Absolutely. The tool's core isn't about impressive experiences — it's about **clarity of logic**. Even ordinary experiences, if explained clearly, can move an interviewer.

**Q: How long does an interview take?**
A: Usually 10–20 exchanges. Depends on:
- How detailed you are
- How much the tool needs to dig
- Whether you decide to end early

**Q: Can I memorize the generated answer?**
A: Not recommended. The reference answer helps you:
- See your own logic clearly
- Learn how to structure a narrative
- Find key phrases to use

But in a real interview, speak in your own words naturally.

**Q: I want to change part of an answer. What do I do?**
A: Type `continue` or tell the tool which part you want to refine. It'll keep interviewing, gather more material, and regenerate.

**Q: I want to try another question. How?**
A: Type `new question` or `next`. The tool returns to the question list. Pick another and restart.

## Success Signs

After using this tool, you should be able to:

✅ Clearly articulate your core drive, supported by specific life moments
✅ Explain why your career choices have direction, not randomness
✅ Describe the real, unique connection between you and your target role/company
✅ Tell your story naturally and convincingly
✅ Sound like a coherent person in front of interviewers, not someone reciting an answer

## What Comes Next?

After completing 3–5 cases and sharing with your mentor, you can:
- Review answers together, get feedback
- Keep refining certain parts
- Repeat this process for more companies/roles
- Learn how to keep consistency across different question framings

## Final Word

This tool's purpose isn't to give you a ready-made answer, but to help you excavate **your own story**.

When you complete a case, you'll discover: *Oh, I've actually been pursuing this all along. My experiences all pointed toward this.*

This clarity will naturally reflect in every interview answer.

---

## Mentor's Note

Design philosophy and guidance for using this tool:

### The Tool's Core Value
After students finish the theory modules, they know what a "good answer" looks like. But they often don't know:
- What their actual core drive is
- What excavatable material is in their story
- How to weave scattered experiences into one coherent narrative

This tool solves that through **deep interviewing**. No templates, just questions. Through this process, students get not just an answer, but understanding of **why it's convincing**.

### How to Guide Students Using This Tool

**Before First Use:**
- Ensure they've completed the README and four theory modules
- Remind them: this isn't memorizing answers, it's excavating their story
- Emphasize: "Even if your experience seems ordinary, it has value. The tool will help you find where."

**During Use:**
- Don't interrupt the interview. The tool self-adjusts depth and pace
- If students get stuck, remind them: relax, just say what's true, you don't need to think about "how to answer"

**After Use:**
- Have them complete 3–5 cases before coming back
- Review their generated stories and answers
- Ask: "What common thread do you see in these answers?"
- Help them further refine and connect these threads

### Signs of Student Progress
- ✅ They can recall specific life moments (not vague feelings)
- ✅ They can identify which parts of their answer are uniquely theirs
- ✅ They see coherence in their own stories
- ✅ Their questions shift from "Is this the right answer?" to "What do I really want?"

### Common Issues and Responses

**Student: "My story isn't interesting enough, I can't use it."**
→ Response: "Interesting doesn't matter. Clarity and authenticity do. The most ordinary story, told clearly, often moves people most."

**Student: "I finished the interview but the answer still feels weak."**
→ Response: "Let's go one layer deeper. Tell me which moment during the interview hit you hardest. Let's start from there."

**Student: "I want to change this part of the answer."**
→ Suggestion: "Use the tool again, but this time focus on that section. Let it help you excavate new material and regenerate."

### Long-Term Impact
If students seriously complete 3–5 cases:
- They gradually see their own core logic
- Their stories become increasingly coherent
- They gain confidence in their career direction
- They approach any Job Fit question with more conviction

---

Ready? Type `start` to begin.
