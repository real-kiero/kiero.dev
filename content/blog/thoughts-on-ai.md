+++
title = "Personal Thoughts on AI"
description = "Where I've landed on using AI as a developer, and why I think there's finally a middle ground."
date = 2026-12-09
+++
### Preface
This blog has been a bit neglected, so finally I thought I'd weigh in on something very current.

I use AI every day at work. Claude Code is now built into how I develop, start to finish, and I used it to tidy up and check this
article too. It's a powerful tool, but it's also very divisive. If you follow topics relating to AI, it can feel like there are only 
two camps: all in, or avoiding it at all costs. The second camp has habitually labelled this post "slop" already, just for mentioning AI... 

But I think AI has developed enough that there's finally a middle ground, and I wanted to disclose where I sit with AI and how it's made me question 
my value as a developer. I've talked about this at length with peers and family, and I'm of the belief AI is going to shift every facet of knowledge work, 
development included.

### Pandora's box
AI is the latest monster out of Pandora's box, and no matter what people tell themselves, it isn't going back in. That leads me to think you can either embrace
it and adapt, or bury your head in the sand. I've chosen to embrace it, but not without some turmoil.

### I'm not the only one wrestling with this
Working in a team has shown me that everyone's figuring this out as they go. Between hackathons, company projects and the
day-to-day, I've heard a lot of mixed opinions on how AI should be used.

Recently a colleague of mine came back after a year away and was thrown in at the deep end. In that time the team had started leaning
heavily on Claude Code and running "human on the loop". An AI agent reads the Jira ticket through an MCP server (a connector that
lets the AI use tools like Jira) and makes the change itself. Some run as Ralph loops, where the agent keeps working the same task
until it's done. The human mostly turns up at the end to review the pull request, and increasingly AI helps with that too. It's a
useful second pair of eyes, but with AI reviewing AI's code, you have to ask what the human sign-off is really adding. I could only
imagine what it must have been like walking into this.

In our team, we have an agent skill that reads Jira tickets, pulls and reads the respective codebase, leveraging README files and latest commits, works out which dev
is the best fit for the task and even posts questions back as comments to stakeholders where there is any ambiguity. Essentially translating business requirements into 
something a developer can pick up and run with. This was usually the arduous responsibility of a designated member of the team and to a degree is still managed and maintained
by our team's product owner, but as you can imagine the process has been heavily streamlined.

This raised some eyebrows at a department hackathon, where each team had to replicate our refinement workflow. My hackathon team was made up of developers
from other dev teams, where AI adoption isn't nearly as heavy as in mine. As we were scaffolding and planning this out, it rattled them how much AI was doing.
One reaction was bluntly "this is my job", which somewhat derailed the assignment and made the task feel more doom and gloom. I could sympathise, though.
On the surface, it looked like we were building an automation for 
AI to take away human responsibilities which used to be a core aspect of the role. But, to put people at ease I described AI as *probabilistic* and "polymorphic" (using the
traditional definition) in that agents like Claude are smart enough to remember our conversations and shape their answers around our style. This is why I don't like the
tools comparison. A hammer doesn't change its shape to meet the needs of each nail it strikes.

Therefore AI can't be treated the same as the tools that came before it, even though it's technically a tool. Given the same input twice, it produces different answers and 
to further complicate things, because it changes based on previous context, how it answers differs from person to person. Owing to this, it can't possibly be right 100% of
the time and critically needs someone at the helm sense checking it.

That's why our team has been proactive in governing itself. We regularly talk as a group about how we feel about AI, agree where we should and shouldn't use it, and hold
each other to that. Best practice doesn't need to be defined by top firms or [FAANG](https://en.wikipedia.org/wiki/Big_Tech) companies. Our small team working it out honestly 
feels as good a place to start as any.

### From writing code to designing solutions
From my perspective, development looks to be transitioning away from the traditional model of shipping code and more towards something closer to solutions architecture. My
day-to-day is already leaning that way. I spend far less time writing "organic grass-fed code" and more time framing problems, giving the AI the right context
and judging what it responds with. Essentially I'm thinking about what needs to be built and steering a fleet of agents to do all the busywork.

This seems scary but LLMs are getting better and better with every release. Experience has shown me that given enough context, AI work is on par 
with a human developer's. I'll be upfront, I've used AI to completely automate pieces of work albeit mostly on projects where the deadlines were "optimistic". 
Truthfully, I'd love to say the result was disastrous and lessons were learnt, but that wasn't the case. Formal testing found very few defects compared to 
projects built the traditional way, "organically".

That's equal parts deeply troubling and impressive and it's also a large part of why I take AI seriously. I've committed the sins...

### What good looks like
The best example I've seen of AI used well is someone senior I work with. What he's able to do with AI is crazy. He's built a
shared library of AI skills that people use every day for refining tickets, writing solution design documentation and preparing
change requests.

He's an engineer through and through. He checks, and more importantly **understands**, what he's building, but he also trusts AI
a great deal, and that has caught him out now and then. Mostly he hands off the admin, the stuff that eats your day but doesn't
need his judgement. I think that's the right philosophy: let AI take the busywork, and keep the thinking for yourself.

But his trust was built over a long career before AI came along. How does someone just starting out build the competency to earn
it?

### Why understanding worries me
I've got my own career to think about and it's very easy to develop bad habits and use AI the wrong way. AI can easily wear 
away at your understanding if you use it as a means to outsource your work and this has been somewhat proven.

Anthropic, the company behind Claude, ran a [randomised trial](https://www.anthropic.com/research/AI-assistance-coding-skills)
where developers learning a new library with AI scored 17% lower on a quiz about it than those who coded by hand. The biggest gap
was in debugging, which for me is telling considering most of the participants were junior developers. 
An [MIT study](https://arxiv.org/abs/2506.08872) found something similar with essay writing and called it "cognitive debt": most 
people who wrote with ChatGPT couldn't accurately quote what they'd supposedly just written. Both are small studies, but the two 
landing in roughly the same place does concern me.

To be fair to Anthropic, their findings had a hopeful side. People who used AI to ask questions and get explanations kept their
understanding. It was the ones who just let it write the code that didn't. So then it's about using it the "right way". 

The problem is, how many people follow best practice in the real world? Are university students actually sticking to the
curriculum? When I was younger I definitely didn't follow the "correct process" every time. We keep being told judgement is the
thing that'll still be ours, but if you don't understand what you're architecting, I can't see how you judge it, and you won't
spot what the AI got wrong in something you couldn't have built yourself. Most of what I know I learnt by writing code, getting
it wrong and fixing it. If AI does that part for everyone, I don't know how the next generation builds the judgement we'll all
end up depending on.

### Being honest about the bad habits
I've had a mix of good practice and bad. Hands up, there are two things I'm guilty of:

* Alarm fatigue - The AI asks for approval so often that you end up clicking yes without properly reading it.

* Gaps in understanding - I read what I approve, but I've approved approaches I'd never have come up with because in truth I 
  didn't know the approach existed. I've only vaguely understood them, and passing them because they didn't fail the smell test isn't 
  really a fair review of work I'm putting my name to.

These are my mistakes. Nobody forced me to click yes. But give anyone a tool this fast with similar deadlines and I'd bet they end up
in the same place, because review is usually the first thing to get squeezed.

Some readers, potential employers included, might see that as a red flag. I'd argue the bigger red flag is a developer who
otherwise says it never happens.

Now I slow down at the point of approval. I read prompts properly, and if an approach is new to me, I do
ask AI to explain it first. If I couldn't explain it to a colleague, it doesn't go in. I also take the time to evidence my work.
Capturing screenshots and tracing the code by hand is tedious, but it pays dividends when I have to speak to what's been built in
stakeholder meetings or hand over to test.

### What smarter people than me think
Andrej Karpathy, an OpenAI co-founder and former head of AI at Tesla, coined "vibe coding". He's about as pro-AI camp as it gets so you'd expect 
him to be all in, and mostly he is. By [January 2026](https://x.com/karpathy/status/2015883857489522876) he'd gone from "80% manual+autocomplete
coding and 20% agents in November to 80% agent coding and 20% edits+touchups in December". But only a few months earlier he said on the 
[Dwarkesh Podcast](https://www.dwarkesh.com/p/andrej-karpathy) that agents "just don't work" yet, and at the end of 2025 he 
[admitted](https://www.businesstoday.in/technology/news/story/never-felt-this-behind-openai-co-founder-admits-ai-is-evolving-so-fast-its-refactoring-how-developers-work-508391-2025-12-28) he'd never felt this far behind as a programmer. Even now he says agents "bloat abstractions, they don't clean up dead code
after themselves" and "don't push back when they should". The guy who named vibe coding is telling you the output still needs a
human reviewing it.

Bjarne Stroustrup, another big fish who created C++, is more in the other camp. On [Ryan Peterman's podcast](https://www.developing.dev/p/creator-of-c-bell-labs-negative-overhead)
he said AI-generated code isn't there yet for the performance and safety critical systems he works on: "They generate more
bugs, more security holes." But he said it might be fine for a large share of the world's software, just not where
failure really matters. So the enthusiast still wants a human checking the work, the sceptic accepts AI has its place, and
neither really sits in one camp.

The [2026 Stack Overflow Developer Survey](https://survey.stackoverflow.co/2026/) backs that up. Six in ten developers view AI at
work favourably, but the most common answer on trust, at 48%, was "I trust it when I can easily verify the output", and only
6.6% trust it with important decisions. That's pretty much where I've landed too.

### Where I stand
The needle is tilting much more pro on the AI gauge. At the end of the day, AI is here and not going anywhere. Not using it would put me at a disadvantage to engineers
who do but I'm sceptical enough to want to protect what actually makes me useful: my judgement and my understanding of what I'm building. In practice that means 
using AI to move faster on what I already understand, and treating it more like a tutor on what I don't. I read what it gives me, I ask it why, and every now and 
then I *painstakingly* write the hard parts myself like a caveman.

My senior colleague put it to me like this: "You'll not lose your job to AI, you'll lose your job to someone using AI" and I think this is the wisdom that makes him
worth following. Someone always has to be at the helm checking it, and you can only check what you understand. My colleague earned his trust in
AI over a whole career, and I haven't yet.

AI lets us run before we can walk. Sitting with a problem until you understand it is more legwork than it used to be, and some
days it takes real willpower not to just grab the answer, especially if you're lazy like me. Letting the AI do it is far more
appealing because it's easy, and far faster with the minimal apparent downsides due to how fast AI is improving. But pushing past that is the only way
I know to stay capable.

That's my middle ground. Going all in risks putting my name to work I can't stand behind, and avoiding AI altogether means
falling behind. Right now it's the best way I know. 
