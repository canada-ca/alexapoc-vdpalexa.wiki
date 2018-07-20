# Create a new project using ASK CLI 
## Instructions for Windows
```batch
REM Windows Key + R
cmd
REM Enter Key
mkdir alexa-projects
cd alexa-projects
ask init
ask new
REM Notes for helloworld: a-z A-Z - _ (no space)
dir
cd helloworld
code .
REM Once you're done exploring and modifying the code,
REM run the next command to deploy your code in Alexa Skills
ask deploy
```

# Explore the project
* skill.json
  * publishingInformation corresponds to the Distribution tab in the developer.amazon.com website
  * rename the en-US and to en-CA, or add a duplicate in en-CA to support both locales (en-US and en-CA)
  * add another locale for fr-CA once Alexa supports it (not the case as of July 2018)
  * change the examples used to launch the skill
* models folder
  * rename en-US.json to en-CA.json
  * change the invocationName "greeter" to your skill name such as "Hello World"
  * intents are functions
    * samples will trigger the functions
  * slots are variables
    * slots have slot types that can be Amazon defined or custom defined
  * custom slot types
    * slot values and a list of synonyms
* lambda/custom folder
  * package.json holds npm references
  * package-lock.json holds the list of npm packages that are installed in the node_modules folder
  * index.js holds your business logic
  * Go over the .speak, .reprompt, getresponse

# Intents and Slots
* Slot types: default from Amazon such as the one listed slottype-reference.html
  * Date
  * PhoneNumber: for US only
  * SearchQuery: Free form text
  * Actor
* Add a slot and slot type AMAZON.FirstName to the HelloWorld example
  * Use AMAZON.SearchQuery or AMAZON.FirstName|AMAZON.Literal to capture any name
* Demo of the Parks Canada skill
* Modification of the skill to add a new Slot Type
  * From the code and then ask deploy
  * From the developer portal and then ask clone

# Debugging
* Output messages using console.log() and CloudWatch
  * Start, message, end, report
* Live testing is supported with 3rd party tools but out-of-scope for the PoC
* Demo "Open Hello World say hello John" would show in the logs that the Launch intent was skipped and the HelloWorldIntent was invoked
