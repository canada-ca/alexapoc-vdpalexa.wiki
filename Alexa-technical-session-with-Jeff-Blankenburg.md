# Notes from July 26 afternoon session:

## Opening remarks (Patrick Lagioia)
Thank you for coming. We thought we would cover the work that has been done so far by the departments working with us.

## Jeff Blankenburg
**How Alexa works**
Alexa translates speech to utterances, using:
* speech recognition
* machine learning
* natural language processing
* text to speech
Intents:
* Convert speech to intents (Alexa commands)
* Provide response to user
	* Can customize responses & train Alexa to properly pronounce the responses

Need to know:
* What are the intents that my Skill has
* What is it intended to do

## Walk through of work done
**Parks Canada National Park Fees data**
* Imported open data set to DynamoDB
* No API for that data set, so needed Alexa to have access to the data
* Structure of data had to be adjusted to import into the NoSQL DynamoDB, hosted on AWS
* Can ask for the fees for a national Park
* Sometimes the data set specifies "unknown' for specific fees
* Created a custom list type to list the Park names - to handle the names of Parks in English, French and in indigenous languages
* In the data set there are 3 different descriptions, used to convey different information.

Q: Do we need to clean up our data tables or is there some other way to enable good Skills?  
A: Data really needs curation in order to have good skills. 
Jeff uses airtable.com instead of DynamoDB, and saves the same response 3 different times / ways: card answer, voice answer, and display answer to ensure that the Skill works well.   

Recommend changing the invocation name, make sure that it is what a user would say.
Recommend when only 2 options for Alexa to give the user the answer, rather than have the user confirm the specific one


**HC Recalls and Safety Alerts**
* Skill lets you search for the recalls and find recall alerts
* A lot of data in the data set, need to refine data to be more voice-ready
* Data is from an API
* Data in stored in HTML, and there is a regular function that is scraping out the HTML for Alexa
* Looking at ways to improve the recalls database

Jeff to share his presentation of "10 things a Skill should do".

Q: Is there an architecture that allows a user to ask a question in one Skill and lets it leverage data from another Skill or launch another Skill? 
A: Ability to pass from one Skill to another is being developed.

Q: How could we manage GC Skills across departments so that there is a generic Q&A Skill that covers basic questions that span across departments?   
A: If there are obvious divisions to a user, they should be in separate Skills. The divisions should be logical from a user perspective, and not from an organizational perspective.  
This should push the adoption of micro-services & API use. Need commonality for voice commands in data structure.

Q: If a user has enabled their Alexa device in Canadian English, they cannot access American English Skills. Will there be support for multiple languages?   
A: Amazon will publish the Skill in other regions / languages (e.g. Australian English)   
Canadian developers should add other English and French languages to every Skill that is developed so that Canadian users can access the Skill in the language that they enabled in their Alexa (of the English & French languages).
**To note:** When new version of English or French are launched, it is up to the Skill provider to make sure that they are enabled for their Skill.

Q: Is there Alexa certification training?  
A: It is coming (Jeff is working with others to develop the training).  

Q: Can Alexa be used as a textchat or chatbot? Build once, use twice.
A: Amazon has a service called Lex. It is not really feasible to use Alexa as a chatbot, but it is possible to use Lex to develop a chatbot.   
The backend work could be used for Alexa, chatbot and call centre.

Q: What about sign language?   
A: Most Alexa devices don't have cameras. [Video of Alexa mod to recognise sign language](https://www.theverge.com/2018/7/24/17606614/amazon-alexa-echo-mod-sign-language-gestures-ai).

Q: How does Alexa handle speech impediments?
A: Alexa can be trained for a user's pronunciation and will learn how that person

**TC vehicle recalls**
* User can find vehicle recalls 
* To improve: use dialogue management to be able to let the user say year and make of vehicle
	* Based on pattern matching against slots in the Skill
* See Jeff's video series on Star Wars database  

Q: Can you do slot types matching based on user's speech?  
A: No, you need to build fuzzy matching behind the scenes.  
Please go to [alexa.uservoice.com](https://alexa.uservoice.com/forums/906892-alexa-skills-developer-voice-and-vote) to add feature requests. Please post them here!
* Add a postal code feature request
* #1 feature request is time zone
* [Click here to vote for dynamic slot types :)](https://alexa.uservoice.com/forums/906892-alexa-skills-developer-voice-and-vote/suggestions/33499096-dynamic-slot-values)

Q: Can Alexa send emails to users? Can you ask a user for permission to use their email address?  
A: Not yet  

Randomization of every response

Q: Should I have multiple intents to cover dynamic content? 
A: Have 1 intent with with a slot type that holds the required values.  

Q: What do we do when there are a lot of options we want to present to the user?  
A: No more than 4 choices to the user. 1 breath rule.  

Q: When will the flash briefing Skill support ATOM?  
A: Don't know, please post your feature request on [alexa.uservoice.com](https://alexa.uservoice.com/forums/906892-alexa-skills-developer-voice-and-vote/suggestions/34940041-support-for-atom-feeds-in-flash-briefing-skill).   

**CRA Canada Child Benefit Program data**
* Can ask when child benefits will be released  

Q: How do you publish a Skill that requires account linking?
A: User has to enter their account details with the provider (e.g. Telus)

Q: What security is provided for linking?  
A: OAuth protocol is supported through HTTPS.  

Q: A lot of Skills have low star rating, is there a feature within the Skill for capturing user feedback?
A: Use search query slot to capture words the users say, use that to ask about their experience with the Skill.

**[PSC Canada GC Jobs](https://www.amazon.com/Psc-canada-gc-jobs/dp/B07D7ZNFRK/ref=sr_1_1?s=digital-skills&ie=UTF8&qid=1532631309&sr=1-1&keywords=canada+gc+jobs)**
* Lists GC open jobs 
* Using DynamoDB
* Would need to do account linking in order to be able to email job listings
* Could group criteria in the same intent so that the user's speech doesn't have to be parsed by specific criteria

(Pascal, please add your question and answer here. Alexa developer tools)
More development tools:
* [https://codefresh.io/continuous-delivery/serverless/ci-cd-serverless/ ](https://codefresh.io/continuous-delivery/serverless/ci-cd-serverless/ )
* [https://read.acloud.guru/continuous-deployment-with-serverless-and-circleci-772f990820ee](https://read.acloud.guru/continuous-deployment-with-serverless-and-circleci-772f990820ee)
* [https://docs.aws.amazon.com/lambda/latest/dg/automating-deployment.html](https://docs.aws.amazon.com/lambda/latest/dg/automating-deployment.html)

Comment: use [Alexa blueprints](https://blueprints.amazon.com/)

Q: I haven't been able to get the Alexa and Cortana integration to work. Any ideas? What about Alexa browser integration?
A: Jeff is working on Cortana and also browser integration.

Q: What about notifications on Alexa?
A: Still in developer preview. Want to make sure that the notifications are not annoying to the user.

Questions about security and Protected B:
* Please post questions on the [GCcollab OneGC Group](https://gccollab.ca/groups/profile/154708/onegc-ungc)
* Also see the [Government of Canada Cloud Adoption Strategy: 2018 update](https://www.canada.ca/en/treasury-board-secretariat/services/information-technology/cloud-computing/government-canada-cloud-adoption-strategy.html)
* [Direction on the Secure Use of Commercial Cloud Services](https://www.canada.ca/en/treasury-board-secretariat/services/access-information-privacy/security-identity-management/direction-secure-use-commercial-cloud-services-spin.html)

Q: What about using frequencies that humans can't hear to invoke Alexa?  
A: The frequencies that Alexa can accept have been tightened to keep that from happening.   

Q: Compared to other public sector presentations you have done, how did this one compare?  
A: All the same data privacy & security questions. Great to see so much innovation.  

Take-aways for Skill launching:
* Do user research to know what would be helpful for users of a voice assistant
* Think about the design and conversation interaction
* Follow [voice design standards](https://developer.amazon.com/designing-for-voice/)
* Test with users
* Make the data more voice friendly & well structured

Thanks to all!!  
