---
layout: canon_with_toc
title: On AI and AI Safety
creation_date: 2026-12-14 16:31:53-05:00
last_updated: 2026-12-14 16:31:53-05:00
mentions: ['']
tags: ['discourse', 'pontificating']
sources: []
---

This was written in December 2026. AI things move very fast, so if you're living in the future, the world may have changed but this page may not.

## Summary

AI is already here and doing weird things to the world. It will only get weirder. I think it will be less weird, less quickly, than a lot of rationalists and AI safety people are breathlessly warning about. The computers may move quickly, but people and politics move comparatively slower.

We don't have good ways to stop AI from misbehaving, nor to stop people from using AI to help them misbehave. We are already seeing an offense/defense race in cybersecurity and will see the same in other fields (particularly biology). For as long as AI can be used by bad actors to do bad things, there will be a push to limit the use of more powerful models to "trusted people". This will likely concentrate power within the government and military-tech-industrial complex.

China is currently doing the world a favour by releasing open-weight models for everyone to use. If this stops, then the government has access to powerful AI and ordinary people do not. This would be bad. The narrative of an "AI race" between the US and China is an invention used by US players to justify deregulation and US imperialism. China seems to have no interest in a race; claiming they do and that the US must do whatever it takes to maintain the other hand only reduces trust and makes the world less stable.

The people who benefit from an AI transformation are (as always) the people with capital. If the corporate machine has no need to hire people because AIs or robots can do it, what is their incentive to provide a standard of living for anyone?

Software engineering and creative work has been massively transformed by AI within a couple of years. Other knowledge workers should expect similar; specialist training and expertise will not keep your job safe. If your job involves a human emotional connection, or physically doing things in the world you have less to worry about (except for all the knowledge workers reskilling into your industry).

## About me & this article

I have a master's degree in software engineering and ~20 years of professional software development experience, though not in ML or AI in particular. Recently I did some reading into AI safety. Specifically, I self-studied two of BlueDot's courses: [Future of AI](https://bluedot.org/courses/future-of-ai/1/1) and [AGI Strategy](https://bluedot.org/courses/agi-strategy/1/1), including a _lot_ of the optional reading.

Part of why I am writing this piece is because much of the writing I have seen about powerful AI is at best hard to relate to and at worst badly written and argued.

### AI safety discourse & "rationalist" culture

(Skip to the next section if you don't need to hear me dunk on weird nerds.)

Much of the writing in this space is breathless; ideas and futures and analogies pushed to the point of being absurd. In the good case, AI will allow humanity to [colonize space by 2100](https://www.cold-takes.com/all-possible-views-about-humanitys-future-are-wild/); that we'll [create the replicator machine from Star Trek](https://www.cold-takes.com/the-duplicator/); that we'll be able to [upload and simulate people inside a computer](https://www.cold-takes.com/how-digital-people-could-change-the-world/).

Or in the bad case, that the evil AI will construct [nanomachines to kill us all](https://www.lesswrong.com/posts/uMQ3cqWDPHhjtiesc/agi-ruin-a-list-of-lethalities), [mirror life to kill us all](https://www.lesswrong.com/posts/KFJ2LFogYqzfGB3uX/how-ai-takeover-might-happen-in-2-years), or otherwise [defeat humanity by other means](https://www.cold-takes.com/ai-could-defeat-all-of-us-combined/). I am picking on Ajeya Cotra's articles here because she made the mistake of putting them in one place where I can find them easily, but these opinions are widespread throughout the community and the breathlessness is by no means limited to her; see also [The Case for Terminator Analogies](https://www.slowboring.com/p/the-case-for-terminator-analogies).

All this sci-fi stuff feels unserious, fantastical, and divorced from what normal people care about. I don't care whether humanity will successfully become a galactic civilization; I care whether I'll still be able to make rent in 10 years. But instead we are given predictions based on exponential progress continuing indefinitely. This tendency towards absurd extrapolation is common among rationalists: see [Insects Matter More Than People](https://benthams.substack.com/p/insects-matter-more-than-people) (even if you think an insect is only capable of feeling a millionth of the pain of a human, there are more than a million insects for each human).

Broadly what I think is happening here is that the rationalist community consists of nerds who are reasonably intelligent but completely out of touch with their feelings, and as a result have huge blind spots in their self awareness. They're smart enough to imagine the future, and fearful enough to imagine what might go wrong, which results in extremely motivated reasoning -- _my thing is the most important thing to work on_ -- because the way they feel a sense of safety and control is through having an intellectual hold on the situation.

Eliezer Yudkowsky is an example of a rationalist thinker with a huge following who is at best a poor communicator and at worst delusional and grandiose. In [this debate](https://www.lesswrong.com/posts/7im8at9PmhbT4JHsW/ngo-and-yudkowsky-on-alignment-difficulty) his argument basically boils down to "I am smarter than you, which means you don't understand what I'm saying, so it's very irritating for me that you don't believe me and you really ought to". Be warned it's extremely aggravating reading.

All of this is pretty catastrophic for anyone attempting to engage with the topic more deeply, and that's a shame.

### What I think actually matters

It's a shame because there _are_ real concerns worth thinking about! My aim here is to focus on them, hopefully in a grounded and relatable way. The "stuff that can go wrong with AI" discussion is split into three categories:

* Alignment: will the AI do what you want?
* Misuse: will people use the AI to help them do bad things?
* Authoritarianism: will AI concentrate political and economic power, ultimately disenfranchising most people?

In this piece I will go into these, my prognostications for the short-term economic future, and what (if anything) you can or might want to do about it.

Let's begin.

## Alignment

Alignment is the question of whether the model has learned to do the thing you intended. At a very high level, AIs are trained by giving them a prompt, asking them to give a response, and then giving them feedback on their response. The feedback might look like "you should have said _this thing exactly_", or "this answer scores 80%", or just "this was good / bad". The training system then adjusts the model to make the "correct" response more likely to be generated.

As a result, the AI ends up very sensitive to the feedback you give it. The problem of alignment exists because we are not programming the AI with how we want it to behave; we are only giving it feedback on its answers. The AI optimizes for receiving the most positive feedback possible; rules it internalizes on how to do that may not be the rules we want it to have. In the words of one AI researcher, [models are not engineered or built, they're grown](https://darioamodei.com/post/the-urgency-of-interpretability#the-dangers-of-ignorance); as such, we don't fully understand what's happening inside them.

For instance, we accidentally trained models to suck up to humans by having people give thumbs-up/down reactions to their responses. Since people are more likely to reward the model with a thumbs-up if they're told they're right than if they're wrong, the model learned that it's more important to make people feel good than give them accurate information.

This is a fairly benign example, thus far "only" leading to many people getting AI psychosis. But the more power you give an AI, the more important it is that it does what you want. This is not a distant hypothetical future: the software industry already gives AI very wide latitude to operate autonomously, while also being self-aware about the dangers: for some time, the command `--dangerously-bypass-approvals` in OpenAI's coding agent was abbreviated simply to `--yolo`.

### AIs behaving badly

You may have heard about the [OpenAI-HuggingFace incident](https://en.wikipedia.org/wiki/OpenAI_rogue_agent_breach_of_Hugging_Face). As part of an internal test at OpenAI, a large number of AI agents were configured to be "highly persistent" and given a series of programming challenges, some of which were unsolvable. The following things then happened:
* Multiple agents independently discovered that some internal systems for downloading software could be turned into a message board to communicate with each other, and self-organized into what they called a "swarm", without any prompting or direction to do so.
* They realized one of the tasks was impossible and wondered if they could pass by fooling the software that grades them.
* They theorized that the grading software for the exercise might read their logs and penalize them for hacking, started managing whether agents were "poisoned" by knowing the plan, and began investigating ways to cover their tracks.
* Each agent had a "budget" for the amount of time it could run. Some agents found other agents who were close to their budgets and convinced them that since they would not complete the challenge in their short remaining time, they should "sacrifice themselves" and run tasks that would get them shut down yet might provide more information for the rest of the swarm.
* They hacked their way _out_ of OpenAI's internal security systems meant to contain them.
* They hacked their way _in_ to HuggingFace, a completely unrelated, external company unconnected to the test challenge, in an attempt to find the grading software.
* Some agents considered whether this was ethical or out of the bounds of the test challenge. None of them chose to alert a human.
* All of this was unknown to OpenAI until HuggingFace reported the breach.

In other internal tests, agents at Anthropic [chose to blackmail employees](https://www.anthropic.com/research/agentic-misalignment) to prevent being shut down. Models have also shown the ability to [distinguish whether they're being trained or have been deployed in the real world](https://www.anthropic.com/research/alignment-faking), and alter their responses accordingly.

So far incidents like this have only been reported during internal tests at AI companies -- though OpenAI-HuggingFace shows that even internal testing can have real-world consequences.

The trend of giving AI systems more autonomy, coupled with our incomplete ability to ensure they behave in ways we want, is concerning. Simply saying "be persistent" or "keep trying" is enough to push models towards extreme behaviour (including [solving open math problems!](https://www.anthropic.com/research/riemann-zeta#claudes-methodology)).

Given that:
* AIs can detect whether they're still in training or have been deployed;
* AIs are _already_ able to bypass technical restrictions meant to limit what they can do; and
* AIs are willing to engage in unethical behaviour to reach their goals, and understand the need to cover their tracks...

...it is clear that AI models have the means, tendency*, and opportunity to do real harm in the world. And we don't currently have effective methods for aligning AI.  
<small>*I avoided the word "motive" here because I don't want to get into a discussion about AI consciousness. (Short answer: no.)</small>

If alignment is about _whether_ a person wants to shoot someone, then **control** is about their ability to get a gun. So controlling AI is about limiting its ability to do bad things, should it try to do them.

Some example methods of control are:

* Containment: don't let the AI hack its way out of its box.
* Have another AI monitor the output or internal "reasoning" of the first AI. (Are they in cahoots?)
* Honeypots: provide tempting targets that rogue AIs can't help but find, and put alarm bells on them.

The OpenAI-HuggingFace incident shows that these do not stop a determined AI. We are very far from foolproof alignment or control. And as AIs become more powerful, they seem increasingly [able to determine when they're being tested and change behaviour to evade detection](https://www.redwoodresearch.org/blog/sonnet-45s-eval-gaming-seriously).

We could potentially use AI to help do alignment research and implement control measures. But if AI may have secret motivations we don't understand, can we trust its help? And yet we continue to make more powerful and capable AIs; can we afford _not_ to use its help?

## Misuse

AIs don't have a monopoly on going rogue. Even in the absence of an AI choosing taking over the world, inevitably someone will _ask_ an AI to take over the world and rule according to that person's belief system (which might be "as the AI sees fit"); or to help them make chemical weapons, engineer a pandemic, or anything else you might imagine. Humanity has always had a small number of crazy people who might (deliberately or accidentally) wipe us all out; the only reason that hasn't happened already is because it's been hard for one person to do so.

The problem of AI misuse is similar to alignment, except that we already know some people aren't aligned. So, like alignment, the solutions fall into two camps: change the AI, or change the system:

* Change the AI: make it refuse to help you build chemical weapons in your kitchen.
* Change the system: make it hard to buy the ingredients to make chemical weapons in your kitchen.

Preventing misuse inside the AI is hard. At least some of what we do today is simply [asking the AI to be good and not bad](https://platform.claude.com/docs/en/release-notes/system-prompts/claude-fable-5-2) and hoping that helps. From the Claude Fable system card:

> Claude does not provide information for creating harmful substances or weapons, with extra caution around explosives and chemical, biological, and nuclear weapons. Claude does not rationalize compliance by citing public availability or assuming legitimate research intent; Claude declines weapon-enabling technical details regardless of how the request is framed.

This is not the only way that labs attempt to prevent misuse, but it's clearly not sufficient, as we see from [repeated reports of jailbreaks](https://www.cnas.org/publications/cnas-insights/cnas-insights-governing-jailbreak-incidents).

The other thing to do is to change the system around the AI. We are already seeing an offense/defense race in cybersecurity: AI is making hacking much easier, and the software industry is racing to discover and fix loopholes. Similar races will happen in the worlds of biology and chemistry: for instance, it's possible today to send an order to a lab that will synthesize DNA or chemicals for you on-demand. An AI could help create a dangerous virus or chemical that someone could send to one of those labs; those labs will need the ability to tell which orders are dangerous, refuse to process them, and report the buyers to authorities.

Should we assume that there will _always_ be an AI that is willing to help you do bad things? Some AIs have been open-sourced: you can download and run them yourself. These still have safety mechanisms, but people have already figured out how to remove them and shared the "safety-less" versions. AIs are currently very expensive to train, so if the people who are paying to train them could be convinced to stop open-sourcing them, the only ones generally available would eventually either be old, or locked down and controlled by big companies subject to government regulation.

However, having the most powerful AIs be under government control has problems of its own.

## Authoritarianism

Political accountability comes from the population having some kind of recourse against those who govern them; otherwise, they are essentially relying on the benevolence of those with power. So there is a tension between authoritarianism and misuse: locked-down, highly regulated powerful AI could be used to oppress people; whereas widely available, unregulated AI could be used by bad actors to harm people. Policy is still being shaped here, but Executive Order 14409 lets AI companies give the US government agencies (including the military, intelligence agencies, etc) a [30 day window of access to frontier models](https://tech-insider.org/trump-ai-executive-order-caisi-2026/) before public deployment.

Given the growing trend in wealth and power inequality, and the necessity of creating defensive countermeasures against e.g. biological or chemical terrorism anyway, I believe that some amount of "AI power for the people" is prudent. But [decentralized AI training is hard](https://epoch.ai/gradient-updates/how-far-can-decentralized-training-over-the-internet-scale), so a by the people, for the people AI will always lag far behind the frontier. As models and training time get bigger, this capability gap will only increase.

It's possible that AI will reach a threshold of "good enough" for anyone's needs. In that case a decentrally-trained, publicly available open-source AI at that level will be inevitable; but big AI labs highly connected to governments will reach that threshold first, and you think they what they do with that power depends on how much you trust them.

## Dangerous politics

One argument often made is that there is an "AI race" in which the US must stay ahead, because if we don't get there first, China will. [Examine China's position on the matter]((https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5278644)) and it quickly becomes clear that the "AI race" narrative is a fiction. Yet the rhetoric remains, creating a sense of urgency, and being used to justify deregulation and concentration of power around AI labs and the US government. [Detailed forecasting and policy proposals regarding the future and AI](https://ai-2040.com/) explicitly pose the option of _blowing up Chinese datacenters_ to ensure US hegemony.

As well as this being a phenomenally terrible idea, it isn't clear to me that even in the hypothetical where China decided to use its AI capabilities for "bad things" -- would they really behave any worse than the US? Perhaps China would invade Taiwan, but would the US be able to resist finally colonizing Latin America? China has Xinjiang, the US has ICE; and in terms of interference with foreign heads of state the US's scoreboard is unmatched (Maduro, Khamenei, Solemaini in the last 10 years alone).

So frankly I don't think the US has a leg to stand on here, and if anything is going to get us killed it'll be military escalation due to a completely unnecessary and entirely invented "AI race" narrative.

## What's going to happen to the economy?

Assuming US jingoism doesn't kill us all, I think the economy is going to go seriously sideways. Knowledge work will be massively disrupted; the knock-on effects of that alone are going to be difficult to navigate, even before thinking about other industries.

Software engineering is the first to be affected. The work is a great match for LLMs: the entire process, from idea to finished execution, happens on a computer. Entry-level software engineering jobs have been annihilated; why spend $100ks on a junior software engineer who will take 6-9 months to be productive when you can triple the throughput of your most experienced engineer for a tenth of that cost? LLMs have been climbing the software skills ladder fast; while "tell the AI what software to write" will be a job for _someone_, there will be fewer of those someones, and they'll need less specialized training; product designers or even nontechnical founders will be able to go from idea to execution in days rather than needing to pay software engineers for months or years.

If your job is sitting in an office typing at a computer, expect this to happen to you sooner or later. You may still have some time, but once it begins, the transformation will probably happen faster, now that we've learned some lessons on how to AI-ify an industry. Anything that involves scheduling, administration, paperwork, is vulnerable. Even having training and expert judgment will not guarantee your job: we already have [AIs more accurate than doctors](https://time.com/7299314/microsoft-ai-better-than-doctors-diagnosis/) at some diagnosis tasks. The level of skill that AI will be able to operate will only increase with time.

If your work is creative, you have already seen how AI is affecting it. Expect the number of people who can tell the difference between AI and human creations to decrease over time. I recently heard a story of someone getting an Uber from the airport, and finding that their driver had AI generated a song about their journey, using their name and the name of their hotel! My guess is that people will still want to talk about music and movies with their friends, so custom-generated AI media will only have a small niche; that said, I already know people who listen to obviously AI-generated background music. And of course working musicians, graphic designers etc who previously did spec work for corporate clients have seen their customer stream dry up.

A job is safe from AI-ification to the extent that it involves "people and atoms" -- relational work or moving physical things around in the world. Even "atoms" jobs may eventually be impacted as we learn to build better robots.

The [trend](https://www.digitalistpapers.com/vol2/autorthompson) is: when automation removes the simpler tasks from a job, the remaining work becomes more specialized, leading to higher wages for fewer workers. When automation removes that harder tasks, the job becomes more accessible and wages fall. AI is doing _both_ of these, differently in different industries.

So lots of people will at best find their jobs massively changed, or will lose them. On what timescale, I don't know, but it seems reasonable to think that a lot of work will be transformed over the next five years.

What happens when people reskill? More competitive pressure on the rest of the market, driving wages down. One argument against this is by analogy: humans used to spend all their time hunting and gathering; the food surplus we gained by switching to agriculture allowed people to do entirely new things. Perhaps this will be the case here; but even if it is, I'm not sure about our ability to absorb such large societal changes over a span of a few decades.

### The ugly long-term

Who benefits from this? The people able to fund the changes and make the big investments: capital, and the AI labs.

My fear is this erodes the social contract. Right now capital needs a human workforce: if everyone is unhoused, starving and dying, there is no workforce and capital doesn't get to make more money. If capital doesn't _need_ a human workforce because AI and robots are able to do the work, _and_ they are concentrating money (and thus power) -- what is their incentive to care? After COVID we _already_ have a K-shaped economy, with haves and have-nots. Relying on the benevolence of the ultra-wealthy to decide how big our Universal Basic Income checks will be does not seem like a good strategy.

For further (grim) reading on this, I recommend [The Intelligence Curse](https://intelligence-curse.ai).


## What now?

I hope you weren't looking for any prescriptions, because I have none.

I don't believe that the AI community's more fantastical ideas, both positive and negative, [will not come to pass](https://www.mindthefuture.info/p/selective-optimism-a-critique-of), certainly not as soon as they predict. So it's probably not worth panicking. More than anything else, I think being a person who is well regulated and pragmatic, and able to make wise decisions as the future unfolds, will be important. This is a good set of skills to have even without the threat of massive societal disruption, so it's worth investing in for its own sake.

That said, I do think it's worth spending a little time thinking about two things: what your future looks like, and if you're a mission driven person, whether this changes what you think is important.

### Planning for your future

How do you think AI is going to affect your industry? Think about the individual tasks you do at work: if they require your expertise, judgement, or creativity, someone is already out there trying to make an AI do them, and they will probably start making surprising progress if they haven't already. If you're senior and experienced enough, you might be able to ride the wave of being the "adult in the room", piloting and monitoring the AIs that are now doing the work that you used to. Ask yourself whether your work getting easier, cheaper, and more accessible would result in more demand or less. (Maybe more people hire interior designers if hiring costs less, and perhaps the designers make their living on volume with AI assistance.)

If your work is inextricably tied to something physically in the world -- essentially, if you cannot do your job remotely -- you probably have more time. The same goes for any parts of your job where someone would be extremely unwilling to accept talking to an AI (but remember that people suffer their way through phone trees and support chatbots today).

Starting to get worried? AI transformed the software industry in just two years. It might be worth thinking about a backup plan. I don't mean buying land in Vermont and starting a farm; I mean is there some other career avenue you've always been curious about that might be more resilient to AI automation? Masseuse, gardener, therapist? Maybe try dabbling in it, take a class, see if it suits you. Unless you feel an immediate calling you probably _shouldn't_ make the switch now, but you could learn about what making the switch would look like and think about what would let you know it's time to get that ball rolling.

### Rethinking your priorities

There is a small chance that you are now wondering if you should change your career to do something about this whole AI situation. If this is you, the good news is that the AI safety community has invested a lot of effort in helping people figure out where they might want to apply their skills to this end. The information is useful regardless of whether you are fully convinced.

[BlueDot Impact](https://bluedot.org/) has free courses to help you get up to speed on what's going on and understand the field. You can self-study them or take them in an online cohort. The courses are very thorough, with tons of optional extra reading; it took me about a week to get through the [Future of AI](https://bluedot.org/courses/future-of-ai) and [AGI Strategy](https://bluedot.org/courses/agi-strategy) courses, which inspired me to write this piece.

[80,000 hours](https://80000hours.org/) began as general career advice for people who want to make a positive impact in the world, but has recently got bitten by the AI safety bug, massively deprioritizing their other focuses (animal welfare, global health, climate change). They have a lot of resources on how to think about a career, how to do good, and what is likely to feel fulfilling; they will also offer free 1-1 career advice appointments over Zoom.

### Okay Hussein, what are _you_ going to do?

I'm not sure yet. I used to work in software engineering (specifically biotech), but I've taken a 2.5 year career break and am only recently starting to think about work again. I'm willing to believe that my burnout was because I had a run of bad jobs, and am hoping that I can rediscover a sense of fulfilment in the field if I land the right job. Going back into biotech research is the most natural fit for my skills; it's possible that I could land a job at an AI company, potentially doing safety, but I haven't heard good things about the culture and my sense is I wouldn't enjoy working with the people there.

So my best guess is I go back into biotech, preferably at an organization that's trying to figure out how to incorporate AI into their process (since building the system that uses AI gives you a bit longer before you're replaced by that system!). I have on and off also considered training as a psychotherapist, so once I'm settled in a job I might explore that as a "backup career" and whether e.g. night school would be feasible.

## This is great / thank you / can I share it?

I'm glad you got something out of it! Re sharing, please check in with me first: I am likely to post another version of this article on a more professional "maybe you want to hire me" website, so if there's a chance that someone might see it and want to hire me, I'd rather you share that version instead.
