+++
title = "Personal Thoughts on AI"
description = "Where I've landed on using AI as a developer, and why I think there's finally a middle ground."
date = 2026-12-09
+++
# Preface
This blog has been a bit neglected, so I thought I'd weigh in on something that's very much a current topic.

I use AI every day at work now. Claude Code is built into how I develop, start to finish, and that includes this article, which
I used AI to tidy up and check over. It's a powerful tool, but if you follow the news in the AI space, it's also very divisive.
On the surface it can feel like there are only two camps. Either you've gone all in on AI, or you're doing everything you can
to avoid it. The second camp have probably already labelled this post "slop", purely because AI was mentioned in the process.
But I think AI has now developed enough that there's finally a middle ground between the two. It's still evolving, and there
are good practices and bad ones, but this is my take on where that middle ground sits and why.

AI has definitely made me more productive, but it's also made me question where my value sits as a developer. I've talked about
this at length with peers and family, and I think it's going to change all knowledge work, development included.

### Pandora's box
AI is the latest monster out of Pandora's box, and it likely isn't going back in. As I see it, you've got two options. Embrace it
and adapt, so you're not at a disadvantage in a very competitive market. Or bury your head in the sand.

So, I've chosen to embrace it, but that doesn't mean the decision hasn't come with its own turmoil.

### I'm not the only one wrestling with this
Working in a team has shown me that everyone's figuring this out as they go. Between department hackathons, company projects and
the usual day to day, I've heard a lot of opinions on how AI should be used, including from people who've fully bought in.

Recently a colleague of mine came back after a year away and was basically dropped in at the deep end. A year isn't long in
this industry, but in that time the place they'd left had radically changed. The team now leans heavily on Claude Code, and we run something called "human
on the loop". An AI agent reads the Jira ticket through an MCP server (a connector that lets the AI read and use tools like
Jira), then goes off and makes the change itself. Some of these run as Ralph loops, where the agent keeps working the same task
over and over until it's done. The human mostly turns up at the end to review the pull request. I can only imagine walking back
into that, and I think most people would find it pretty intimidating.

Ticket refinement is another AI workflow we use heavily. The AI reads the ticket, clones the right repo and reads the code, then
works out who's the best fit for the task and what questions need to go back to the stakeholders. In other words, it translates
business requirements into something a developer can quickly pick up and run with.

Traditionally that's a product owner's responsibility. During a department hackathon, we were tasked with replicating a version
of our team's refinement workflow with AI, and it rattled a few of the other teams' product owners. One reaction was "this is my
job", and I can sympathise. On the surface, it looks like AI can handle that responsibility, which is quite scary. But for better
or worse, AI is here to stay, and realistically it shouldn't be able to do all of your job.

Unlike traditional software, AI is *probabilistic*, and I've also described it as "polymorphic" in discussion. The agents I work
with keep a memory of our conversations and form their responses based on what they already understand about my style. In other
words, if I give it the same input twice I might get two different answers, and another member of my team using the same tool
could get something wildly different from me. Clearly it isn't right 100% of the time, and best practice still needs someone at
the helm checking it.

### From writing code to designing solutions
From where I'm sitting, development looks to be heading away from writing and shipping code, towards something closer to
solutions architecture. That's at least what I think from my own experience, and my day to day as a dev is already leaning that
way. I spend far less time typing out code and more time framing the problem, giving the AI the right context and judging what
comes back.

LLMs seem to be getting better with every release. In my experience, if you give them enough context, the work is on par with a
mid-level developer. I'll be upfront, I've used AI to completely automate pieces of work. To be fair, it's mostly been on projects
where the deadlines were "optimistic" and AI was the only way I could see us delivering on time. I'd love to say the result was a
mess and I learnt my lesson, but it wasn't. The end product was good, and formal testing found very few defects compared to
projects that were built "organically".

That's a big part of why I take AI seriously and, if I'm honest, it's also why it deeply worries me.

### What I strive for
The best example I've seen of AI used well is someone senior I work with, though even that's a bit of a double-edged sword. He's a
big advocate, and what he's able to do with AI is crazy. He's built up a shared library of AI skills that people now use every day,
for things like refining tickets, writing solution design documentation and preparing change requests.

He's an engineer through and through who deeply understands the technologies he works with. He does check, and more importantly
**understands**, what he's building, but he also puts a great deal of trust in AI, and not everyone agrees with that. What he
mostly hands off to AI is the admin, the stuff that eats your day but doesn't need his judgement. When you're as busy as he is,
that's understandable, but handing it off has still caught him out now and then. Even so, I
believe his philosophy is the right one. Let AI take the busywork, and keep the thinking for yourself.

But he has that trust, and it was built over a long career in development before AI came along. What about those without that
wealth of experience to fall back on? How does someone just starting down that path build the competency they need to earn that
trust?

### Why understanding worries me
Obviously, I've got my own career to think about too, and I do think that used the wrong way, AI wears away at your
understanding over time.

Anthropic, the company behind Claude and pretty much the tip of the spear in AI right now, ran a [randomised trial](https://www.anthropic.com/research/AI-assistance-coding-skills)
where developers learning a new library with AI scored 17% lower on a quiz about it than the ones who coded it by hand. The
biggest gap was in debugging, which for me is telling. An [MIT study](https://arxiv.org/abs/2506.08872) found something similar
with essay writing and called it "cognitive debt". Most of the people who wrote with ChatGPT couldn't accurately quote from what
they'd supposedly just written. Both are small studies and I don't want to overstate them, but two different studies landing in
roughly the same place does concern me.

To be fair to Anthropic, their findings end on a more hopeful note. People who used AI to ask questions and get explanations
kept their understanding. It was the ones who just let it write the code that didn't.

The problem is, realistically, how many people follow best practice in the real world? Are university students actually
sticking to the curriculum their degrees depend on? I know when I was younger I definitely didn't follow the "correct process"
every time. We keep being told judgement is the thing that'll still be ours, but if you don't understand what you're
architecting, I can't see how you make a reasonable judgement on it, and you're certainly not going to spot what the AI got
wrong in something you couldn't have built yourself. Most of what I know I learnt by writing code, getting it wrong and fixing
it. If AI does that part for everyone, I honestly don't know how the next generation of developers builds the judgement we're
all going to end up relying on.

### Where I (nearly) completely trust it
There's a handful of jobs I'd trust AI with almost completely now, and what they've got in common is that I can check the
answer quickly.

* **Knowledge search** is the big one, because in development you're doing it constantly. Unless you only ever work in the one
  framework, I don't think there's a developer out there who can keep every function in their head, let alone keep up with the
  changes. So instead of trawling through docs, I'll ask AI for a snippet and a breakdown, with links to the right
  documentation for when I need to dig deeper.

* **Document drafting.** Solution design documents are a good example. AI pulls the context from the Jira tickets and the
  codebase and I get a decent first draft. I still go through it and correct it, but it saves me hours of staring at a blank
  page.

* **Repetitive work**, things like cleaning data, pulling data out of documents or filling in gaps through research. The inputs
  are clear, it's easy to spot-check and it's the sort of work AI is good at and people find tedious.

Even then, I still check it before I rely on it.

### Being honest about the bad habits
I've had a mix of good practice and bad, and I'd rather own that than pretend otherwise. So hands up, there's two things I'm
guilty of:

* **Alarm fatigue.** The AI asks for approval or flags something so often that you end up clicking yes without properly reading
  it.

* **Gaps in understanding.** I do read what I approve, but I've approved approaches I'd never have come up with myself because I
  didn't know they existed. I can trace where the functions come from and I'm vaguely familiar with them, but I'll admit I
  don't completely understand them. I've passed that code because it didn't fail the smell test, which realistically isn't a
  fair review. I'm putting my name to it like it's my own work when I wouldn't have written it.

On top of that, I and others in the team have started using AI in the review process too. So now it's AI reviewing code AI has
written, and the human signing it off is adding even less than before. At that point I have to ask how much value the human
oversight really has.

These are my mistakes and I'm accountable for them. Nobody made me click yes. My only justification is that if you gave anyone a
tool this fast with similar deadlines, I'd bet they'd end up in the same place, because review is usually the first thing to get
squeezed.

I know some readers, potential employers included, might see that as a red flag. I'd argue the bigger red flag is a developer
who says it never happens to them.

### What smarter people than me think
Andrej Karpathy, one of the OpenAI co-founders and former head of AI at Tesla, coined the term "vibe coding", so you'd expect
him to be all in, and for the most part he is. By [January 2026](https://x.com/karpathy/status/2015883857489522876) he'd gone from "80% manual+autocomplete coding and 20% agents in
November to 80% agent coding and 20% edits+touchups in December". But he's been pretty open that it's not settled. Only a few
months before that he said on the [Dwarkesh Podcast](https://www.dwarkesh.com/p/andrej-karpathy) that agents "just don't work"
yet, and at the end of 2025 he [admitted](https://www.businesstoday.in/technology/news/story/never-felt-this-behind-openai-co-founder-admits-ai-is-evolving-so-fast-its-refactoring-how-developers-work-508391-2025-12-28)
he'd never felt this far behind as a programmer. Even now he's saying agents "bloat abstractions, they don't clean up dead code
after themselves" and "don't push back when they should". That's the guy who named vibe coding telling you the output still
needs a human reviewing it.

Bjarne Stroustrup, who created C++, is in the other camp. On [Ryan Peterman's podcast](https://www.developing.dev/p/creator-of-c-bell-labs-negative-overhead)
he said AI-generated code isn't there yet for the performance and safety critical systems he works on, because "They generate
more bugs, more security holes." He doesn't write it off completely, though. He reportedly said it might be fine for a large
share of the world's software, just not the parts where failure really matters. So you've got the enthusiast still wanting a
human checking the work and the sceptic accepting AI has its place, and neither of them really sits in one camp.

The [2026 Stack Overflow Developer Survey](https://survey.stackoverflow.co/2026/) backs that up. Six in ten developers view AI
at work favourably, but the most common answer on trust, at 48%, was "I trust it when I can easily verify the output", and only
6.6% trust it with important decisions. That's pretty much where I've landed too.

### Finding the middle ground
So for me, I'm leaning pro. AI is here to stay and pretending otherwise is just burying your head in the sand. But I'm sceptical
enough that I want to protect the one thing that actually makes me useful, which is understanding what I'm building.

In practice that means using AI to move faster on the things I already understand, and on the things I don't, treating it more
like a tutor than a ghostwriter. I read what it gives me, I ask it why, and every now and then I'll write the hard parts myself.
That's my middle ground, using AI in a way that leaves me sharper as well as faster.
