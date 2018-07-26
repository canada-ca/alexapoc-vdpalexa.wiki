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

Q: Do we need to clean up our data tables or is there some other way to enable good Skills?  
A: Data really needs curation in order to have good skills. 
Jeff uses airtable.com instead of DynamoDB, and saves the same response 3 different times / ways: card answer, voice answer, and display answer to ensure that the Skill works well.   

Recommend changing the invocation name, make sure that it is what a user would say.

