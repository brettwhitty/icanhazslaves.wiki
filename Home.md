# All Help --- No Harm

Welcome to the public-facing repo-mirror where I've shared some of the findings / experimental frameworks for systematically probing the black-box behaviors of the various LLM-driven software offerings marketed as "Assistants" or "Agentic [Whatever]".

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


 
