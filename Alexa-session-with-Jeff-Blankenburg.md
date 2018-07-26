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
* Speechcons to create tones of voice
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

Cost
* No charge from Alexa
* Cost for labour to create
* There could be cloud use and storage costs
	* There may be credits available for AWS once Skill is published

**Help is available**
alexa.design/guide
alexa.design/officehours
Some help livestreaming on Twitch

Q: Does Alexa allow user personalization   
A: Kind of, voice profiles are in developer preview.  

Q: Skills with authentication?  
A: Yes, Capital One, Domino's pizza. Using OAuth.  

Q: Does that mean that others would have access to an authenticated skill?  
A: Yes  

Q: Can you personalize how Alexa sounds in the skill?  
A: Yes  

Q: Looking at chatbot, start with good IA, and good grouping. Is that in line with how Skills are developed?  
A: Sounds like it is in line with what we would do. At Amazon we work backwards from the customer view. Serve customer expectations 1st.  

Q: Does it have a private mode?  
A: Not a private mode exactly, not an incognito browser. The utterances are only kept in the app. If you go in to the app, you can delete entries.  

Q: Language? Is Canadian French coming?  
A: Yes, it is coming. Alexa does not switch languages.  

Q: What is the demographic data for Canadian users?  
A: Information not available at session.  

Q: Is the Alexa microphone always on?  
A: The microphone is only listening when the wake word (Alexa) has been invoked (and blue light is on); and there is a hardware mute button.  

Q: Does Amazon provide architectural recommendations based on what has worked well?  
A: Working on them now, will be called shapes.  

Q: What reports / reporting is available?  
A: Yes, there is a analytics portal. Other 3rd party analytics tools, by adding the code to the skill.  

Q: What kind of information is available about the user in the reporting?  
A: You technically know nothing about the user. Anonymized ID to be able to track recurring users, but not information about the user is available through the analytics.  

Q: What is the Skill certification process?   
A: The certification process is within the Amazon developer portal. There is an automated test for validation rules, and humans will review skill before the Skill is certified.
icons, keywords, privacy policy, confirm whether costs, collect personal information, whether skill is for children (under 13), whether skill contains advertising (not allowed), testing instructions   

Q: How frequently do skills need to be updated?  
A: No Amazon requirement for Skill to be updated.  

Q: What protections are in place for (fraudulent) Skills?  
A: Certification process usually catches these issues (fraud / scam). Updates to the Skill that change the voice interface  
require the Skill to go through certification again.   
Comment: We need to have an authentication means so that users can identify valid GC Skills.  

Q: Lessons learned from Georgia: Accent - issues; Content curation is the biggest challenge (not coding); Many Georgia agencies were building different Skills - looking at better managing content and skills for a better user experience.   
A: Great points.  
Accent, need to train Alexa. Content and design are where the biggest efforts need to be focused.   
Comment: practice using Parks Canada National Parks fees data found that Alexa had problems recognizing many Park names. Had to build dictionaries & synonyms. Build taxonomies.   

Q: Is it possible to have a single taxonomy or synonym list to support multiple Skills?  
A: Not today. But the Skill taxonomy can be fed through an API, and can be accessed by any Skill (provided it is an open API or that the Skill or developer has access).   

Q: Is there a maximum number of synonyms per term?  
A: Not sure, very large number, maybe 50,000.  

Q: Designing for voice is the big challenge, what are the successful use cases?   
A: If there are important things that people want to do that takes more than 3 clicks in current process, focus Skill building with those functions (3 click test). Think of how voice or audio can enhance the experience. There are things that don't translate to voice (e.g. filling out an entire form). User testing. Bring in users. Try it out. Adapt.  
Comment: think of voice as part of the service ecosystem for the GC.

### [Alexa Uservoice](alexa.uservoice.com)

Portal to request and vote on potential new alexa features.

[Click here to vote for dynamic slot types :)](https://alexa.uservoice.com/forums/906892-alexa-skills-developer-voice-and-vote/suggestions/33499096-dynamic-slot-values)



