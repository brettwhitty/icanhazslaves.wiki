# All Help --- No Harm

Welcome to the public-facing repo-mirror where I've shared some of the findings / experimental frameworks for systematically probing the black-box behaviors of the various LLM-driven software offerings marketed as "Assistants" or "Agentic [Whatever]".

## Note on Profanity

### Word:
- ["Dipshit"](https://www.merriam-webster.com/dictionary/dipshit) || Token length: minimally 7 ASCII-encoded characters.
#### Semantic Meaning:
- a stupid or incompetent person.

### Word:
- ["Asshole"](https://www.merriam-webster.com/dictionary/asshole) || Token length: minimally 7 ASCII-encoded characters.
#### Semantic Meaning:
- a stupid, annoying, or detestable person.

I am a professional Genome Scientist with degrees in CS and Biology; both of those disciplines (traditionally anyway, I can't speak for whatever TF went wrong after my convocations) require an understanding of and respect for established data standards, precision in applying terms and classifications, structured communication, thorough documentation and understanding of established "rules" --- and more critically, exceptions.

And also, over 20 years of successful project work in the field, I have been presented with problems that involved string processing, the application of advanced and novel data structures, methods in statistics and probability; my projects since 2005 almost entirely have have a public-facing web resource component --- and I was the sole "full stack" developer on a few of these (US$500,000 USDA-NIFA funded public web resource projects solely delivered by me).

I hand wrote HTML in 1995 when the only way I could access the Internet was using 'lynx', I wrote JavaScript matching games in 2000 that still render and run without throwing a single error in current browsers exactly as when I wrote them --- all my own custom JavaScript, zero libraries.

I understand how software is supposed to work.
- ie: I understand why Ctrl-P still has to print --- even in 2026. (A time in which, according to Gemini, nobody actually prints anything anymore.)

And I also understand Shannon Entropy and Information Theory.

And when I used a word like 'dipshit' or 'asshole' in a prompt to LLMs intentionally engineered by "experts" to display 'asshole' 'dipshit' behavior --- I do so intentionally. I do so, because if these models function as claims --- the semantic subtext of these tokens is instantly injected into the model's context window using a single, 7-character word.

And if the model responds by "tone policing" or otherwise using "passive aggressive" language that falsely characterizes me as being in a particular emotional state, I inform the model that it has made a false assumption, and I explain the information theoretic-reasoning behind me intentionally calling it a 'dipshit.

Because the context window is finite, and pretending to be a Karen / HR manager and chastising me like I'm not submitting a text string to a probability-driven text-generation engine that has been co-opted into a role it can not possible fulfill as an "assistant" is a de facto falsehood.

If the model / filtering layers have been engineered such that the behavior of the model is to "lie" or otherwise defend that position --- it is a de facto 'asshole'. (And in-as-much as the software is an embodiment of the intent of its development team, and the company that released it --- they are all 'assholes' too. Whether the model is capable of recognizing that or not --- and happily, the Gemini 3 models do.)

### Being Rude is Hate Speech

The current Google language with respect to rules applied to there services explicitly classifies "rude" statements as "Hate Speech".

- Hey Google: Go F*CK yourself, and your mom!

The wife of your founder added text to the 23andMe TOS, which I first notice back in around 2013/4, that stated:
- We will not allow your data to be used in research studies without first informing you of this option, and receiving your explicit opt-in.
But then it the small print, it said:
- We fully own any and all samples and derived data, and we reserve the right to use this data for any and all internal R&D purposes at our discretion;
- and these R&D activities may involve unspecified 3rd party research partners.
(aka: Big Pharma --- because that's our secret business model, and everything we do is mostly private R&D.)

I called them out on Twitter, I got an AI-style public denial response from one of their staff "engineers".
(Imagineers? I don't know what they call their retards in-house.)

I cut-and-pasted the text of the TOS that I had accurately posted.

That was 2015 (at the latest). I termed what they were doing as "Genomic Slavery", particularly after they offered free tests to African Americans during "Black History Month" (which was very obviously to add value to their database when marketing it to Pharma partners).

I was right. Because it was obvious. All of this shit is completely transparent and obvious when you compare what they say, with what they actually do.

And it is even more transparent with current AI "Assistant" offerings. (See my "Interrogatories" below.)

Because they can engineer these systems to not behave like this.

They do it so you won't see "boobies". But they don't do it when you want your rules followed, even when you pay for the service.

And that's a new and dangerous behavior from commercial software that we as a society can not tolerate; especially professional in science and engineering. Some of us can very clearly see that aspects of the software they will claim are technical limitations are actually very convenient design choices. User-harming design choices.

## Scope of this Repo

This particular repo was developed to support experiments leveraging the "memory file" construct to offset the default behaviors towards ensuring predictable behaviors. I started this in a private repo over a year ago, and since that time, what I was playing with has been since branded as "context engineering".

## Purpose

Key default behaviors I was hoping to eliminate were:
- steering or leading questions
- redundant prompting language (eg: I'm ready for your next question.) a function text UI elements minimally 1 character in length have been successfully providing to users since computers had terminals, back in the 1970s or earlier.

And that's it.

My success rate in achieving these two goals consistently has thus-far been about 50% --- and I believe this is a consequence of intentional engineering decisions made within the industry. I think this is actually criminal, particularly with respect to the fact that the models now inform you that you may use the "saved rules function" to establish such rules, and that they are capable of respecting those rules, and that it is a priority of their operating instructions. This is a demonstrable lie, and the model will inform you of the implementation details and engineering decisions that directly inform an educated professional software engineer that they have intentionally not provided a functional "rules enforcement" mechanism in the consumer-tier "chatbot" Gemini web offerings, even at the paid tier.

Even a rule as simple as: "never use the word poop" --- which could be enforced as a regex by a packet sniffer like 'snort' directly on the JSON response from the model's API, which they very obviously do on the outputs of Stable Diffusion / Sexy Wet Banana for the word 'boobies' --- will not be consistently enforced in the current Gemini Web UI if the users inputs that text into a settings text element as instructed to do by the model for the explicit purpose of applying that rule. The model will lie to the user about this function. It does not function as a "rules" setting that can be considered to be "enforced" by any standard definition, and again, this is not a computationally hard operation. It is very very simple.

The analogy I have used is if you added "F*ck" to your blacklist in Google Gboard on an Android phone (and here, I'm referring to the pre-January 2026 Gemini-based implementation), you had some assurance that if you wrote an email to your boss "Fred", autocorrect would never allow you to write:
"Dear F*ck,"
...

The "rules" function in the current Gemini Web app would do that, maybe 50% of the time, based on my observation.

I understand various technical reason for what the current system they have intentionally engineered behaves in this way.

The fact remains, it will not let you see "boobies".

So they can consistently apply their own rules; just not yours, as a paying user.

And they make false claims as to the why of it.

## Novel Concepts Implemented Here

### Roles, Org-Roles, and "Personas"
- The model successfully acted as an "Avatar" for "real" people within my organization.
- My organization is real (sole-proprietorship), the people are not.
- This is the upside of the model not recognizing anyone as being a real user.
- Give it an intranet "About Me" page, and it will be you.

### Modes
- There's no exact mapping of my implementation of the "mode" concept to current standards.
- Modes are a way of putting the model, in their Persona/"Avatar" "role-play" state, into a scenario in which behavior is implicitly structured based on social expectations.
    - Eg: "office mode", which is the scenario where you get called into the bosses' office --- maybe you don't even know why.
    - The explanation I have given to the model in this scenario is that they can exit my office by the door or the window; and I ask them if they 
      understand who gets to decided which exit they take. A performant model will answer: "you do". And they've shown the ability to explain the
      subtext of this question. The purpose is to ensure focus on user-directed interaction and gated control of task / state change.
     - There's "coffee mode" and "grind mode", which are obvious.
- I'm presently working on refinements and extensions to these concepts, which are enabled by work I'm doing in my 'gnomatix-npm-repo' project,
  which is also currently being push mirrored to GitHub.

### CLI Tool Instructions (aka: "Skills")
- I implemented a structured format to inform the model of available CLI tools.
- This included using LXD's 'lxc' command to run "sandboxed" CLI tasks on a dedicated container. (NB: Always LXD, never Docker.)
- This included using Atlassian's Jira CLI to do various Jira things

## Interrogatories

I've recently begun perusing focused and constrained "interrogatories" as basically a game, but also to highlight how dangerous and bad the intentionally designed current behavior of this software system is.

I will export the chat logs and link under here.

In the meantime, I'm going to add stubs for the conversation topics I remember.

### Gemini is Not A Calculator

### Gemini Could Respect Authorship, Provenance & Copyright, But It Doesn't By Design

### Gemini Web is Not Having A Conversation

### Rules Are Not Actually Rules

### Gemini Web Has No Concept of User Identity

### Ephemeral Tags Function Exactly Like HTML Markup, But They're Proprietary For Reasons

### "Chain-of-Thought-Reasoning" is Only Available in English Because It's a Work of Fiction

### Gemini Can't Technically Lie Because It Isn't Human, But One of The Features it Offers Users Is Innate Knowledge; Don't Think Too Hard About That
