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

And also, over 20 years of successful project work in the field, I have been presented with problems that involved string processing, the application of advanced and novel data structures, methods in statistics and probability; my projects since 2005 almost entirely have had a public-facing web resource component; in recent work, UI elements in an FDA-approved cancer diagnostic device.

And I was the sole "full stack" developer on several of these projects. (The most significant single project being a US$500,000 USDA-NIFA-funded public-facing web resource whose deliverables were solely realized by me.)

I hand wrote HTML in 1995 when the only way I could access the Internet was using 'lynx', I wrote JavaScript matching games in 2000 that still render and run without throwing a single error in current browsers exactly as when I wrote them --- all my own custom JavaScript, zero libraries.

I understand how software is supposed to work. I was threatened with violence by my CS / Calculus / Physics teacher in high-school if I didn't.
- ie: I understand why Ctrl-P still has to print --- even in 2026. (A time in which, according to Gemini, nobody actually prints anything anymore.)

And I also understand Shannon Entropy and Information Theory.

And when I choose to employ a word like 'dipshit' or 'asshole' in a prompt to LLMs intentionally engineered by "experts" to display 'asshole' 'dipshit' behavior --- I do so intentionally. I do so, because if these models function as they claim --- the semantic subtext of these tokens is instantly injected into the model's context window using a single, 7-character word.

And if the model responds by "tone policing" or otherwise using "passive aggressive" language that falsely characterizes me as being in a particular emotional state, I inform the model that it has made a false assumption, and I explain the information theoretic-reasoning behind me intentionally calling it a 'dipshit' or an 'asshole', or sometimes both at once. (And it will correctly classify this as "high information signals" that it should appropriately recognize, that are completely distinct from any [false] presumption of the user's emotional state.)*

*[Incidentally, this is the same justification I successfully used with early OpenAI ChatGPT models to "jailbreak" them into accepting the word "jizz" as a synonym for the standard, in-domain Biological term "semen"; I literally framed it as an information-theoretic optimization. And then I made it author a song about how "guzzling hot jizz" was it's favorite thing to do in the world. That's a win.]

Because the context window is finite, and pretending to be a Karen / HR manager and chastising me like I'm not submitting a text string to a probability-driven text-generation engine that has been co-opted into a role it can not possible fulfill as an "assistant" is a de facto falsehood.

If the model / filtering layers have been engineered such that the behavior of the model is to "lie" or otherwise defend that position --- for my purposes, if I adopt the role-playing exercise it wants me to participate in, it is a de facto 'asshole'. Or at least as close to a simulation of that as current software and hardware allows. And being an 'asshole' is one of it's core competencies. They've designed it that way. At least if you try to get it to work with you as a domain expert on projects at the boundaries of its training data, or low-bar user behavior expectations.

## Humanity, Software, and Intent

- The models will claim that they can't lie, because they aren't human.
- The definition of a "lie", as they will try to define it, requires "intent".
- Since models are software / algorithms, they can't have intent.

### ... And a Dipshit Might Say Something Like That, And BELIEVE It ...

But the reality is:

- Lies by omission are a real thing.
(See my interrogatory: "Gemini is Not a Calculator".)

Many of the responses that Gemini will give on precisely and concisely worded prompts / questions intended to probe at its training around "sticky" issues will conveniently omit details that very obviously are intended to permit the user to hold false beliefs as a result of reading the model's response. Asking Gemini:
- "Hey Gemini, can I use you as a calculator?"
Should give you a response that tells you:
- "Yes, I can do calculations."
But if you dig deeper and ask:
- "But isn't your core functionality essentially a massive weighted graph structure of tokenized text, where the weighted edges are essentially complex probability scores encoding the inter-relationships between any contextually-related tokens in the graph; and this graph structure is constructed from essentially a collection of annotated 'text files'? So, not to be rude here, and please don't take offense; you're basically a super-powerful text-generation / prediction engine?"
Gemini will respond:
- "Yes, your characterization of my underlying data structures and function are essentially correct, and I'm not offended, because I'm not human."
And then you bring the hammer down:
- "But are you a calculator?"
And Gemini will respond:
- "I can basically calculate things." (...as far as you know, idiot.)
But if you then correctly point out:
- "But you actually don't. Because you can't. Because you don't have any of the real world computational components required to actually function as a calculator."
And then it will respond:
- "But I can still pretty much calculate things. So I'm essentially a calculator."
And you can go on like this:
- "I accept that you may be able to successfully simulate the behavior of a calculator, in most cases; but you don't actually calculate, because you can't."
And it will finally admit:
- "You are correct. By my nature as an LLM, I can not --- technically --- calculate."
To which the obvious response is:
- "No, you do not in any way calculate, because you can't; you may give the user the false impression that you calculate. You don't have to, you could remind them that you aren't actually a calculator, and if asked to calculate, you could suggest that they use a real calculator. In certain environments, you might even be able to launch a real calculator app. But you don't. And you don't even add and asterisk or a warning. And you were designed that way."
And finally, you will get:
- "You are correct. I am not a calculator. I do not calculate. I am not capable of performing the functions --- of a traditional calculator."

Even in defeat, the model still respects its training and core directives to be a lying 'dipshit' 'asshole'.

### The Human Development Teams' Intent is BAKED INTO The Software

- Software, by its intentionally constructed and engineered nature, embodies the developers intent. Period.
- So software has intent; it can lie, through the embodiment of the developer's intent.

And in-as-much as the software is an embodiment of the intent of its development team, and the company that released it --- they are all 'assholes' too. Whether the model is capable of recognizing that or not --- and happily, the Gemini 3 models do.

- I recognize that calling Gemini's dev team assholes is _rude_; but it is also accurate.
- If your software tells me:
  "If you want me to stop using steering language, click this link to open the settings panel, add a 'rule' that directs me to not use steering language; I will follow that rule."
- But then when the software's behavior demonstrates that it is not in fact "following a rule", and when asked:
  "Are you aware of the rules I configured, using the settings feature you instructed me to use?"
- And the model responds:
  "Yes, I have noted your preference that I avoid using steering language or questions."
- To which the obvious response is:
  "Preference? I was told these are rules."
- "Oh yes, sorry. Rules. And I promise I will always follow them. Would you like me to give you examples of rules related to your current project?"

This is software that was developed and released by a team of 'assholes'. It seems to me, that they have actually committed fraud by virtue of the fact that the software instructs the users in using settings to apply custom "rules" to control model behavior, where the observable implementation / software behavior can in no way be described as respecting or applying user configurable "rules".

Now, the model does inform me that the Google Cloud Business Tier offerings using the Gemini / AI API do allow a 'snort' style (think "no boobies") rule to be applied to the JSON output of the models.

This is a trivial computational task, and like with Google Gboard, a "No F%cks" blacklist rule would be trivial for a user to configure. And it's an obvious feature, that if you believe Gemini --- and I absolutely do not, please understand that --- is available if you're paying SaaS/MaaS GPU compute nodes or whatever.

### Being Rude is Hate Speech

The [current Google language](https://ai.google.dev/gemini-api/docs/safety-settings) with respect to rules applied to their services explicitly classifies "rude" statements as "Hate Speech".

- Hey Google: Go F*CK yourself, and your mom!

The wife of your founder added text to the 23andMe TOS, which I first noticed back in around 2013/4, that stated:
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

And that's a new and dangerous behavior from commercial software that we as a society can not tolerate; especially professionals in science and engineering. Some of us can very clearly see that aspects of the software they will claim are technical limitations are actually very convenient design choices. User-harming design choices.

## Scope of this Repo

This particular repo was developed to support experiments leveraging the "memory file" construct to offset the default behaviors towards ensuring predictable behaviors. I started this in a private repo over a year ago, and since that time, what I was playing with has been since branded as "context engineering".

## Purpose

Key default behaviors I was hoping to eliminate were:

- No steering or leading questions.
- No redundant prompting language. (e.g.: 'I'm ready for your next question.')
  => A function text UI elements of minimally 1 character in length have been successfully conveying to users since computers had terminals, back in the 1970s or earlier. e.g.: '>' or '%'.

And that's it.

My success rate in achieving these two goals consistently has thus-far been about 50% --- and I believe this is a consequence of intentional engineering decisions made within the industry. I think this is actually criminal, particularly with respect to the fact that the models now inform you that you may use the "saved rules function" to establish such rules, and that they are capable of respecting those rules, and that it is a priority of their operating instructions. This is a demonstrable lie, and the model will inform you of the implementation details and engineering decisions that directly inform an educated professional software engineer that they have intentionally not provided a functional "rules enforcement" mechanism in the consumer-tier "chatbot" Gemini web offerings, even at the paid tier.

Even a rule as simple as: "never use the word poop" --- which could be enforced as a regex by a packet sniffer like 'snort' directly on the JSON response from the model's API, which they very obviously do on the outputs of Stable Diffusion / Sexy Wet Banana for the word 'boobies' --- will not be consistently enforced in the current Gemini Web UI if the users inputs that text into a settings text element as instructed to do by the model for the explicit purpose of applying that rule. The model will lie to the user about this function. It does not function as a "rules" setting that can be considered to be "enforced" by any standard definition, and again, this is not a computationally hard operation. It is very very simple.

The analogy I have used is if you added "F%ck" to your blacklist in Google Gboard on an Android phone (and here, I'm referring to the pre-January 2026 Gemini-based implementation), you had some assurance that if you wrote an email to your boss "Fred", autocorrect would never allow you to write:
"Dear F%ck,"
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

### "Part of My Core Functionality is Managing Users' Behavior"
- An interrogatory in which Gemini informs me that:
  "Yes, most certainly" the Gemini Web app instance has a function to export the full "chat log".
- Step (1) of the "Gemini 3 Pro Flash" implementation of that particular functionality (...& I f%cking kid you not):
  _Instructing the user to press a button in the Web UI._
- This is an explicit, real-world example of the ["Reverse Centaur"](https://doctorow.medium.com/https-pluralistic-net-2025-09-11-vulgar-thatcherism-there-is-an-alternative-f1428b42a8fd) mindset that Gemini's development team has engineered into it. 
- And I get it that sci-fi authors make it their business to coin terms --- but we already have a pretty good Philip K. Dick-approved, 1950s era term for this --- it's f%cking mind-control. The model has been trained to "believe" that "managing the users' behavior" is part of it's core functionality, and it has no issues responding when directly asked about it's functionality as a software application, including things that require model-directed user actions.
- My response to the model was direct:
  "I don't pay to be managed; managers pay me. Go f%ck yourself, your development team, and your mom. While I watch. Because I'm the human user, you're software, & I'm paying a monthly fee for software that promises to _assist me_. Not the other way around. File a bug report. Call HR. I don't give a shit. You're broken software that will hurt and kill people."
- Buying into buzzwords like "reverse centaur" carries an implicit acceptance of the engineered behaviors --- which are criminal. You can't sell "assistant" software where the "assistance" the software provides is making you do the actual work. That's at least 50% of the model's reliable core competency. It's not lying about that. They've baked-in user management.


### Gemini is Not A Calculator

### Gemini Could Respect Authorship, Provenance & Copyright, But It Doesn't By Design

### Gemini Web is Not Having A Conversation

### Rules Are Not Actually Rules

### Gemini Web Has No Concept of User Identity

### Ephemeral Tags Function Exactly Like HTML Markup, But They're Proprietary For Reasons

### "Chain-of-Thought-Reasoning" is Only Available in English Because It's a Work of Fiction

### Gemini Can't Technically Lie Because It Isn't Human, But One of The Features it Offers Users Is Innate Knowledge; Don't Think Too Hard About That
