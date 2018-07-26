# Notes from July 26 morning session:

## Opening remarks (Patrick Lagioia)
* OneGC vision to allow for seamless access to government services and information. So that citizens receive any service, on any Platform, on any Device, with any Partner 
* We are helping the GC explore the use of emerging technologies, engage with partners and collaborate to create better outcomes.
* Operates within the Digital Enablement Unit within CIOB
* Looking at emergent & disruptive technologies to realize service innovations
* Voice assistant technology shows promise, other jurisdictions have been using
* To foster innovation in the GC, we have been working with 4 departments (CRA, HC, ISED, and TC) to explore the use of voice assistants
* Thank Amazon for stepping up to work with us

## Amazon introduction (Ray Hession)
* AWS is passionate about providing modern digital services to Canadian citizens and we are thrilled to be involved with OneGC and it's GC client departments to identify new and innovative ways to deliver voice assisted services from Amazon Alexa.

## Jeff Blankenburg
* Voice represents the next big disruption
* Alexa is available for free through the Alexa Voice Service
* Alexa enables convenient laziness
* Many uses for Alexa for business
* Global expansion
	* Intention is to have Alexa wherever Amazon is.
* Need for skills that answer general questions
	* Jeff has built a Skill that answers questions for developers
	* Demo [Dev Tips Skill](https://www.amazon.com/Amazon-Alexa-Devs-Dev-Tips/dp/B076KTL1QG)
	* Can simulate Alexa at [echosim.io](https://echosim.io/)
* 2 sides to every Skill:
	* Voice interface
	* Code side (recommend to start on AWS Lambda)
* [Alexa Skills Kit](https://developer.amazon.com/alexa-skills-kit)
* Natural language processing
	* Take speech to utterances to intention (intent)
	* Imagine a DVD player, the buttons could be considered "intents" or commands that the DVD player can perform
	* Fallback intents are for utterances that are not expected or that cannot be executed by the Skill
	* For each intent, there is code behind it
* Alexa does not (yet) understand emotional voice cues
* Automatic Speech Recognition (ASR)
	* To provide context for Alexa to better provide what the user is asking
	* Use a "wake word" to start Alexa = Alexa
	* Use "open" to launch
	* Use an "invocation name" to open a Skill
	* Utterances start commands
	* Slots provide more context to the command / utterance
	* Slots can be calculated (e.g. next Tuesday or within 4 miles)
	* Recommend 7-10 examples when creating utterances (HelloIntent = Hi or Howdy or Hello or ...)
* Requests & Responses
* Tools
	* Echosim
	* Developers portal 
	* SDK
SSML
* Can add pauses
* Speechcrons to create tones of voice
* To control speech, pitch & volume 
* Add sound effects

Demo of Skill using sound effects or audio files to replace Alexa voice  
Skills not using Alexa voice: [The Wayne Investigation](https://www.amazon.com/Warner-Bros-The-Wayne-Investigation/dp/B01C9AX5VY/ref=sr_1_1?s=digital-skills&ie=UTF8&qid=1532617334&sr=1-1) or Lie Swatter 

**Designing for voice:**
1. Have a clear purpose
1. Make it discoverable
1. Think through the interaction / conversation with the user
1. Handle unexpected utterances gracefully
1. Watch real customers using your skills. Even before coding, try playacting.
1. Simulate human speech as much as possible.

Q: Is there a geo-lock down when naming a Skill? What if there is a name collision?
A: Duplicate Skill names are allowed in the Skill Store. If a user has installed more than 1 Skill with the same name, Alexa will invoke in the order it was enabled.



