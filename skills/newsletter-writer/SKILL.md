---
name: newsletter-writer
description: Write a complete newsletter edition with hook, body, CTA, and PS using proven newsletter structures.
---

# newsletter-writer

## Trigger Description

Use this skill to write a complete newsletter draft. Applies the 7 universal section templates and one of 5 writing voices. Can use the full AI prompt for a first draft or build section-by-section manually.

Trigger phrases:
- "Write my newsletter"
- "Draft this week's newsletter"
- "Help me write a newsletter issue"
- "Write a newsletter about [topic]"
- "I need a newsletter draft"
- "Write a first draft of my newsletter"
- "Build out this newsletter"

Do NOT use for writing the subject line (→ `newsletter-subject-line-writer`) or repurposing existing newsletters (→ `newsletter-repurposer`).

## Inputs Required

- Newsletter topic (specific, not broad — e.g., "How to buy your first rental property and start making money in the first 90 days," not "Real Estate")
- Target audience (specific — e.g., "For indie hackers who want to build their first SaaS platform to $10k/mo," not "For entrepreneurs")
- Writing voice (pick one of the 5 — see Stage 1)
- Optionally: sponsor details, product/service offers, additional context

## Process

### Stage 1: Choose a Writing Voice

Pick the voice that best fits the newsletter's tone and the creator's personality. Copy the name and description exactly into the AI prompt.

**5 Writing Voices:**

1. **The Storyteller** — Use personal or curated stories to emphasize each main point.
2. **The Opinionator** — Use declarative language to emphasize each main point.
3. **The Fact Presenter** — Use relevant stats, studies, or trend data to emphasize each main point.
4. **The Frameworker** — Break each main point down into clear steps (listicle).
5. **The F-Bomber** — Use declarative, crass, even sarcastic language to emphasize each main point.

### Stage 2: Understand the 7 Universal Newsletter Sections

Every newsletter can be built from these 7 building blocks. They can be mixed, matched, and reordered. You don't need all 7 in every issue.

**Section #1: The Opener**

Start with a punchy opener that sets the tone. If the first line doesn't grab attention, readers move on. Use a question, strong opinion, or striking contrast.

Template:
```
Hey there,
{1 Sentence Strong Opinion opener}

{3-5 Sentences Elaborate On Problems and why they should listen to you}

{1 Sentence Transition To "What We're Going To Talk About Today"}
{3 succinct bullets}

{Quick segue sentence}
```

---

**Section #2: Curated Links, Tools, or Resources**

Give readers easy access to the best content on the topic without them doing research. Keep it relevant and short. Gather links, case studies, prior issues, books, podcasts, tools, YouTube videos.

Template:
```
If you're {short synopsis about where the reader is on their journey, and what their goals are}, then here are the resources you need to dig into to {achieve that goal}:
# Weekly Resource List:
* {Resource Name + Link} (Reading Time) Description…
* {Resource Name + Link} (Reading Time) Description…
* {Resource Name + Link} (Reading Time) Description…
* {Resource Name + Link} (Reading Time) Description…
* {Resource Name + Link} (Reading Time) Description…
```

---

**Section #3: The Deep Dive**

Share insights, original thinking, and perspective. Structure using any proven long-form framework: Step-By-Step Guide, Biggest Mistakes, Reasons Why, Lessons Learned, Breakdowns, etc.

Template:
```
# {Number} {Things} To {Get Outcome} With {Benefit} Even if {Obstacle}
{In order to achieve X, you're going to need a handful of things.}
{Quick transition to the main points}
Repeat the below section for each point
# {Subhead #}
{Tell the reader the first thing they need in order to be successful.}
{Now, tell them why. Get specific. What is it about this "thing" that is going to make all the difference? More importantly, what do they need to do with it? What instructions do they need in order to be successful here?}
```

---

**Section #4: Promotions & Offers**

If monetizing the newsletter, this is where the sponsor shoutout or product offer goes. Keep it 3-5 sentences. Align the offer to the newsletter issue theme for higher click-through.

Template:
```
# Sponsored By: [Sponsor Name]
[1 sentence hook]
[3 sentences highlight a key benefit or unique feature of the sponsor's offering that aligns with the topic]
[Call to action (CTA) encouraging readers to check out the sponsor's site, product, or offer]
```

Tip: Try moving this section around — before the intro, in the middle of the deep dive, or as part of the P.S.

---

**Section #5: The Conclusion**

Wrap up with a quick close. Remind the reader what they learned, leave them with a parting thought, give more resources, or point to products and services.

Template:
```
That's it.
Here's what you learned today:
- [Key takeaway 1]
- [Key takeaway 2]
- [Key takeaway 3]
[Reinforce the importance of applying what was learned in a practical way]
[Provide a specific action step or tool for the reader to use]
```

---

**Section #6: The Poll**

Ask for quick feedback. One click, one tap. Keep it simple.

Template:
```
Tell us what you thought of today's email.
* Good?
* Ok?
* Bad?
Hit reply and let us know why.
```

---

**Section #7: The P.S.**

The most valuable real estate in any newsletter. The reader is ready to take action. Use to nudge toward a next step, ask for a referral, or take a survey.

Template:
```
PS...If you're enjoying [NEWSLETTER], please consider referring this edition to a friend. {Benefit for making a referral}.

And whenever you are ready, there {Number} ways I can help you:
1. [Offer 1]
...
```

---

**Pro Tip — Mix & Match Combinations:**

Experiment to see what readers respond to. Strong combinations:
1. Intro + Curation + Conclusion
2. Intro + Deep Dive + Poll
3. Curation + Promotion + PS
4. Deep Dive + Poll + PS
5. Intro + Promotion + Curation + Conclusion

Study analytics after each send. Iterate on the format. Double down on the winning combination.

---

### Stage 3: Run the Full AI Newsletter Prompt

Use this to generate a complete 700-900 word first draft in one pass. Fill in all INPUT fields before running. The more specific the inputs, the higher the quality of the output.

```
I want you to write a 700-900 word Substack email newsletter.
Please follow the INPUT, VOICE, and TEMPLATE instructions.
<INPUT>
Topic = {Insert your topic.}
Sponsor = {Insert any sponsor details.}
Offers = {Insert your product/service offers}
Additional topic detail = {Insert any additional context.}
<AUDIENCE>
{Insert your target audience}
</AUDIENCE>
<VOICE>
{Insert your voice}
</VOICE>
</INPUT>
<SUBJECT_AND_PREVIEW>
Create a subject line that:
- Creates curiosity
- Is short, concise, casual (45-50 characters or less)
- Uses writer's perspective
- Makes bold statement or asks strange question
- Describes reader benefit
- Uses numbers when appropriate
- Creates urgency
Provide a brief preview text that complements the subject line.
</SUBJECT_AND_PREVIEW>
<TEMPLATE>
Subject: {Email Subject Line }
Preview: {Preview text / email sub-subject}
Hey there,
{1 Sentence Strong Opinion opener}
2 line feeds
{3-5 Sentences Elaborate On Problems and why they should listen to you}
2 line feeds
{1 Sentence Transition To "What We're Going To Talk About Today"}
{3 succinct bullets}
2 line feeds
{Quick segue sentence}
[TASK: Perform a Bing search for my TOPIC and fill in the below template]
If you're {short synopsis about where the reader is on their journey, and what their goals are}, then here are the resources you need to dig into to {achieve that goal}:
# Weekly Resource List:
* {Resource Name + Link} (Reading Time) Description…
* {Resource Name + Link} (Reading Time) Description…
* {Resource Name + Link} (Reading Time) Description…
* {Resource Name + Link} (Reading Time) Description…
* {Resource Name + Link} (Reading Time) Description…
-----
# Sponsored By: [Sponsor Name]
[1 sentence hook]
[3 sentences highlight a key benefit or unique feature of the sponsor's offering that aligns with the topic]
[Call to action (CTA) encouraging readers to check out the sponsor's site, product, or offer]
-----
# {Number} {Things} To {Get Outcome} With {Benefit} Even if {Obstacle}
{In order to achieve X, you're going to need a handful of things.}
{Quick transition to the main points}
Repeat the below section for each point
# {Subhead #}
{Tell the reader the first thing they need in order to be successful.}
{Now, tell them why. Get specific. What is it about this "thing" that is going to make all the difference? More importantly, what do they need to do with it? What instructions do they need in order to be successful here?}
That's it.
Here's what you learned today:
- [Key takeaway 1]
- [Key takeaway 2]
- [Key takeaway 3]
[Reinforce the importance of applying what was learned in a practical way]
[Provide a specific action step or tool for the reader to use]
-----
Tell us what you thought of today's email.
* Good?
* Ok?
* Bad?
Hit reply and let us know why.
-----
PS...If you're enjoying [NEWSLETTER], please consider referring this edition to a friend. {Benefit for making a referral}.
And whenever you are ready, there {Number} ways I can help you:
1. [Offer 1]
...
Think step-by-step. Ensure you deliver on the promise of the introduction.
</TEMPLATE>
Remember: Follow the template.
```

**How to use:**
1. Copy/paste into Claude or ChatGPT
2. Complete the Input, Voice, and Audience sections
3. Optionally add, remove, or rearrange sections in the template

---

### Stage 4: Bonus Templates (Alternative Formats)

Use these two templates as alternatives to the full AI prompt when you want a simpler or more human-written feel.

---

**Newsletter Template #1: "Original Thinking"**

*Hey {Reader}!*

*This week I want to talk about {topic}:*

- *{Main Point #1}*
- *{Main Point #2}*
- *{Main Point #3}*

*The reason is because {explain why this topic is so commonly misunderstood}. But once you understand {topic}, then {outcomes the reader unlocks once they understand what you're about to explain to them}.*

*Let's dive in!*

### *{Big Idea}*

*In order to {accomplish goal}, you first need to make sure you don't make a few of the most common mistakes:*

- *{Mistake #1}: {Explain}*
- *{Mistake #2}: {Explain}*
- *{Mistake #3}: {Explain}*

*The reason people tend to make these mistakes is because {underlying reasons why}. And as a result, they keep themselves stuck {unfortunate outcomes they experience as a result}.*

*So, here's how to fix it:*

### *{Main Point #1 / Step 1}*

*The very first step to {achieving goal} is {Step 1}.*

*{Explain the reason why}*

*{Explain the myth or mistake that keeps people from being successful here}*

*{Explain the step/what to do instead}*

*{Explain the step using a clear example}*

*{Summarize the takeaway for the reader}*

### *{Main Point #2 / Step 2}*

*The next step to {achieving goal} is {Step 2}.*

*{Explain the reason why}*

*{Explain the myth or mistake that keeps people from being successful here}*

*{Explain the step/what to do instead}*

*{Explain the step using a clear example}*

*{Summarize the takeaway for the reader}*

### *{Main Point #3 / Step 3}*

*And finally, the last step to {achieving goal} is {Step 3}.*

*{Explain the reason why}*

*{Explain the myth or mistake that keeps people from being successful here}*

*{Explain the step/what to do instead}*

*{Explain the step using a clear example}*

*{Summarize the takeaway for the reader}*

### *That's it!*

*As always, thanks for reading.*

***Hit reply and let me know what you found most helpful this week—I'd love to hear from you!***

*See you next {day of the week you hit publish},*

*{Name}*

---

**Newsletter Template #2: "Curation"**

*Hey {Reader}!*

*This week's roundup is all about {topic}:*

- *{Emoji} {Sub-topic example}*
- *{Emoji} {Sub-topic example}*
- *{Emoji} {Sub-topic example}*

*If you're {short synopsis about where the reader is on their journey, and what their goals are}, then here are the resources you need to dig into to {achieve that goal}:*

### *Weekly Resource List:*

1. *{Resource Name + Link} (Reading Time) Description…*
2. *{Resource Name + Link} (Reading Time) Description…*
3. *{Resource Name + Link} (Reading Time) Description…*
4. *{Resource Name + Link} (Reading Time) Description…*

### *Favorite **Tip Of The Week:***

*Lastly, here's my favorite tip about {topic} of the week.*

*It's from {Resource Name + Link}, and this completely changed the way I thought about {solving problem}.*

***Here's a quick breakdown:***

- *Step 1: {Explain}*
- *Step 2: {Explain}*
- *Step 3: {Explain}*

*Hope this helps!*

### *Other {Industry} News*

*Want to stay on the cutting edge?*

*Here's what else is happening in {industry} you should know about:*

- ***{News Item}:*** *According to {source}, {event happened}. This is a big deal because {explain why}. Personally, I think this means {hypothesis of what's going to happen in the future as a result}.*
- ***{News Item}:*** *According to {source}, {event happened}. This is a big deal because {explain why}. Personally, I think this means {hypothesis of what's going to happen in the future as a result}.*
- ***{News Item}:*** *According to {source}, {event happened}. This is a big deal because {explain why}. Personally, I think this means {hypothesis of what's going to happen in the future as a result}.*

### *That's it!*

*As always, thanks for reading.*

***Hit reply and let me know what you found most helpful this week—I'd love to hear from you!***

*See you next {day of the week you hit publish},*

*{Name}*

---

### Stage 5: Pre-Writing Checklist (The Creator's Checklist)

Before hitting publish, verify:

- [ ] Wrote the headline/subject line FIRST (before writing the body)
- [ ] "Prepped The Page" — used formatting (headers, bullets, white space) before writing
- [ ] Bounced between different sections naturally
- [ ] Organically wove in CTAs to email captures or product offers
- [ ] Linked to relevant companies/resources in the signature
- [ ] Used the P.S. to drive readers somewhere else (referral, product, next step)

**Formatting rule (70/30):** 70% of a newsletter's performance is formatting. 30% is content. Make it VISUALLY appealing, VISUALLY organized, VISUALLY easy to skim and read. If it's hard to consume, nobody reads it — regardless of how good the content is.

## Output Specification

- Complete newsletter draft: 700-900 words
- Subject line + preview text included at the top
- All sections clearly labeled with headers
- P.S. at the end
- Voice is consistent throughout

## Examples

**Full example newsletter (ghostwriting topic — from creator's live-write walkthrough):**

---

Subject Line: 3 ways to follow-up with potential ghostwriting clients.

Sub-text: I guarantee there's a $5,000 client sitting in your inbox right now. Let's go get them!

~

Dear Ghostwriter,

When was the last time you followed-up with a client?

Last week? Last month?

What if I told you that *you should be following up with potential clients every 24-48 hours…* over and over again… until they call the cops!

I have been ghostwriting for almost a decade now—and have mentored over 1,000 ghostwriters inside our Premium Ghostwriting Academy—and I can tell you, without fail, the biggest mistake new ghostwriters make is ***they wait for clients to circle back around with them.***

NO! NO! NO! NO! NO!

DO NOT PUT THE BURDEN ON THE CLIENT!

Instead, here's some basic math for how you should think about following-up with potential clients, and how often:

- Let's say you reach out to 10 potential clients this week
- You should follow-up with all 10 within 48 hours
- Then, all 10 again 48 hours after that
- Then, all 10 again 48 hours after that

And you should continue following-up with them until they explicitly tell you they're not interested.

(And even THEN you should consider sending them a proposal or Loom pitch… because now you have their attention!)

Which means the big question is, "How?"

How can you follow-up with clients in a kind, helpful, but persistent way?

Well, here's 3 follow-up tips to help you out:

# Follow-Up Tip #1: Send them another email/DM.

Put yourself in the client's shoes for a second:

- 58 unopened text messages
- 1,824 unopened emails
- Working from home, screaming kid in the other room
- Slack notifications going off every 3 seconds

This is every business owner & entrepreneur's life.

Which means, just because they didn't respond to your first message, DOESN'T MEAN THEY AREN'T INTERESTED.

They're just busy. *We all are.*

So, send them another email or DM (or text message… wherever you've been communicating with them). As a general rule of thumb, you should aim to follow-up with prospects at LEAST 10 times before deciding they're not interested.

And here's a golden phrase that I have used for years, that you can use, to follow-up and be persistent while also being compassionate and giving them the benefit of the doubt.

You can say:

*"I'm sure you've been swamped, just wanted to bump this up in your inbox…".*

# Follow-Up Tip #2: Send a new, exciting idea.

Now, let's say you get a reply:

- Maybe they're interested and want to chat immediately.
- Or maybe they say they're interested but are too busy to chat this week/month.
- Or maybe… they say they're NOT interested.

Doesn't matter!

Here's a good rule of thumb: ***If the client responds, they should now be considered a warm lead.***

Any response is a good response.

And so the way that you can stay top-of-mind with potential clients (even the ones who INSIST they don't want/need your services…) is by following up with new, exciting ideas. All roads lead back to Dale Carnegie's *How To Win Friends & Influence People*. People want to do business with people who they feel like are their friends. And, more specifically, people want to do business with people who just can't stop thinking about their business (and how to make it better).

You can say:

*"I was just thinking about you and had an idea…"* and then either a) tell them the idea, or b) ask if they have time for a quick call (and propose a specific date/time) for you to walk them through it.

# Follow-Up Tip #3: Send a GIF

Now, the last thing you can do is send a funny GIF to the prospect.

Why does this work?

- It's a pattern interrupt—it's not something a prospect is "expecting."
- It humanizes you—and shows this whole interaction doesn't have to be so "serious."
- And hopefully, it triggers a reaction—even an "lol" from the prospect is a positive.

Use this as ONE of your follow-up attempts max. The rest should just be:

- Some variation of, "I'm sure you've been swamped, just wanted to bump this up in your inbox."
- Or some variation of, "I was just thinking about your business and had another idea for you."

And with this funny GIF, you can say:

*"This is me right now."*

See you next week,

Cole

PS - We currently have about 15 slots open for our Premium Ghostwriting Academy this month. If you'd like our help implementing these ghostwriting tips into your business, and scaling your way up to $10k per month, click here to book a call. We'd love to have you!

---

## Chaining

- **Receives from:** `newsletter-content-calendar` — the week's newsletter topic, headline, audience archetype, and 2-3 sentence description
- **Passes to:** `newsletter-subject-line-writer` — pass the completed newsletter draft
- **Standalone:** Yes — if the user provides topic, audience, and voice directly
