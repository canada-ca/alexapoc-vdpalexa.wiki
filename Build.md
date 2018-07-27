# Building your first Alexa Skill
## Building the Voice Interface

### Design-First Approach using the Developer Console
* [The New Alexa Skills Kit Developer Console Is Now Generally Available](https://developer.amazon.com/blogs/alexa/post/8914b24e-8546-4775-858c-becd800a3c2f/the-new-alexa-skills-kit-developer-console-is-now-generally-available) Amazon Alexa blog post, 2018
* [Building your first Amazon Alexa Skill (Mar 2018)](https://www.youtube.com/watch?v=ei_q4saWwcE) video
* [Alexa Development 101 - Full Amazon Echo tutorial course in one video!](https://www.youtube.com/watch?v=4SXCHvxRSNE)
* Use [skillinator.io](https://skillinator.io/) to quickly generate the Lambda code from the corresponding Interaction Model that was built on the web. This tool was mentioned in this [video](https://www.youtube.com/watch?v=YmYLOLHBVg4&index=6&list=PL2KJmkHeYQTNwlZqLh_ptZhSNZf93e8Sp). From your terminal or command prompt, use **ask clone** to get a copy of the Interaction Model (en-CA.json file).

### Code-First Approach using ASK CLI
* [Quick Start Alexa Skills Kit Command Line Interface (ASK CLI)](https://developer.amazon.com/docs/smapi/quick-start-alexa-skills-kit-command-line-interface.html) ASK-CLI Documentation
* [Introduction to the Alexa Skills Kit CLI (ASK-CLI)](https://www.youtube.com/watch?v=p-zlSdixCZ4) video, 2017
* [ASK Software Development Kits](https://github.com/alexa?utf8=%E2%9C%93&q=alexa-skills-kit-sdk-for) source code posted on GitHub
* Known Issues: Please refer to the [[Known Issues]] page for possible problems related to AWS Lambda defaulting Node.js runtime to 6.10 instead of 8.10.

### Internationalization
* [Develop Skills in Multiple Languages](https://developer.amazon.com/docs/custom-skills/develop-skills-in-multiple-languages.html) Amazon Alexa documentation
* Known Issues: Please refer to the [[Known Issues]] page for possible problems related to English-US vs. English-CA.

## Building the Back-end Business Logic
### Getting Started with AWS Lambda
* [Building Alexa Skills from Scratch - Adding Our Backend Part 1 [Episode 5]](https://www.youtube.com/watch?v=Vi3oGj1k0W0&list=PL2KJmkHeYQTNwlZqLh_ptZhSNZf93e8Sp&index=5) video, 2018
* [Building Alexa Skills from Scratch - Adding Our Backend Part 2 [Episode 6]](https://www.youtube.com/watch?v=YmYLOLHBVg4&list=PL2KJmkHeYQTNwlZqLh_ptZhSNZf93e8Sp&index=6) video, 2018

### Connect to Web Services
* [Add Dynamic Content to Your Skill to Keep Users Engaged over Time](https://developer.amazon.com/blogs/alexa/post/8be10dbe-48e4-4d7c-9638-8657ffdbeb9e/add-dynamic-content-to-your-skill-to-keep-users-engaged-over-time) Amazon Alexa blog post, 2017
* Practical Node packages for await
  * [node-fetch](https://www.npmjs.com/package/node-fetch)
  * [request-promise-native](https://www.npmjs.com/package/request-promise-native)

## Customize Alexa's Voice and Add Sounds
* [Building Alexa Skills from Scratch - ASK Sound Library [Episode 8]](https://www.youtube.com/watch?v=lt0_jcXQpkI&index=7&list=PL2KJmkHeYQTNwlZqLh_ptZhSNZf93e8Sp) video, 2018
* [Building Alexa Skills from Scratch - Adding Our Backend Part 3 [Episode 7]](https://www.youtube.com/watch?v=rYFRgdEcd-U&index=8&list=PL2KJmkHeYQTNwlZqLh_ptZhSNZf93e8Sp) video, 2018
* [Speech Synthesis Markup Language (SSML) Reference](https://developer.amazon.com/docs/custom-skills/speech-synthesis-markup-language-ssml-reference.html)

# Building Conversations

## Alexa's Dialog Interface
* [Build Advanced Alexa Skills: Confirm What Customers Want with Dialog Management](https://developer.amazon.com/blogs/alexa/post/3a23c045-b568-4a6a-8a8c-fd5511a08053/build-advanced-alexa-skills-confirm-what-customers-want-with-dialog-management) Amazon Alexa blog post that covers the Dialog Management and .addDelegateDirective(), 2018
* [Enable Multi-Turn Dialog with Decision Tree Sample Skill](https://developer.amazon.com/blogs/alexa/post/5b0efd02-0ed0-42d5-b922-5ee594d30a38/new-alexa-skills-kit-template-build-an-alexa-decision-tree-skill) Amazon Alexa blog post, 2018
* [Dialog Interface Reference](https://developer.amazon.com/docs/custom-skills/dialog-interface-reference.html) documentation
* [Alexa Skill Sample - Alexa Pet Match Skill](https://github.com/alexa/skill-sample-nodejs-petmatch) on GitHub

## Multiple Choice Dialog
* [Alexa Skill Sample - Adventure Game](https://github.com/alexa/skill-sample-nodejs-adventure-game) on GitHub, uses [Twinery.org](http://twinery.org/2/)
* [Introduction to Twine 2](https://www.youtube.com/playlist?list=PLFgjYYTq6xyjBtXJTvEaBTVUWxirY6q24) YouTube video, 2016

## Capture User Choices
### Review User's Utterances
* [Review the Intent History for a Custom Skill](https://developer.amazon.com/docs/custom-skills/review-intent-history-devconsole.html) documentation that can help in the design of better conversations

### AMAZON.SearchQuery
* [Enhance Speech Recognition of Your Alexa Skills with Phrase Slots and AMAZON.SearchQuery](https://developer.amazon.com/blogs/alexa/post/a2716002-0f50-4587-b038-31ce631c0c07/enhance-speech-recognition-of-your-alexa-skills-with-phrase-slots-and-amazon-searchquery) Amazon Alexa blog post, 2018

### AMAZON.LITERAL
_No longer recommended. Please use the more recent AMAZON.SearchQuery._
* [Why a Custom Slot is the Literal Solution](https://developer.amazon.com/blogs/alexa/post/Tx3IHSFQSUF3RQP/why-a-custom-slot-is-the-literal-solution) Amazon Alexa blog post, 2018
* [Tips and gotchas using Alexa custom slots](https://medium.com/voiceflow/tips-and-gotchas-using-alexa-custom-slots-b88f97f26b06) blog post that explains the use of [AMAZON.LITERAL](https://developer.amazon.com/docs/custom-skills/literal-slot-type-reference.html), 2017

## Remember User Choice
### Session Attributes
* [Build Advanced Alexa Skills: Confirm What Customers Want with Dialog Management](https://developer.amazon.com/blogs/alexa/post/3a23c045-b568-4a6a-8a8c-fd5511a08053/build-advanced-alexa-skills-confirm-what-customers-want-with-dialog-management) Amazon Alexa blog post that covers Session Attributes, 2018
* [How to Use Session Attributes in Your Alexa Skill to Enhance the Voice Experience](https://developer.amazon.com/blogs/alexa/post/08edaa00-59e2-46b7-aace-4080f2a87450/using-session-attributes-in-your-alexa-skill-to-enhance-the-voice-experience)

### Store and Retrieve values form DynamoDB
* [Persistence - Training Module #4 by Big Nerd Ranch](https://developer.amazon.com/alexa-skills-kit/big-nerd-ranch/alexa-implementing-persistence) Amazon Alexa video and blog post, 2016

# API References
* [alexa-sdk](https://www.npmjs.com/package/alexa-sdk)
* [alexa skill manifest](developer.amazon.com/docs/smapi/skill-manifest.html)