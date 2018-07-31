# Design Guides
* [Amazon Alexa Voice Design Guide](https://developer.amazon.com/designing-for-voice/) documentation from Amazon Alexa
* [Guide: 10 Things Every Alexa Skill Should Do](https://build.amazonalexadev.com/10_things_every_skill_should_do_v2.html) downloadable document from Amazon Alexa
* [Guide: How Building for Voice Differs from Building for the Screen](http://dev.amazonappservices.com/vuivsgui_guide_download_page.html) downloadable document from Amazon Alexa
* [Voice Design 101: An Introduction](https://www.youtube.com/watch?v=XdUooJoTKcA) video from Amazon Alexa
* [Google Assistant - Conversation Design](https://designguidelines.withgoogle.com/conversation/conversation-design/welcome.html#welcome-how-to-use-this-site) documentation
* [How to Design Voice User Interfaces](https://www.interaction-design.org/literature/article/how-to-design-voice-user-interfaces) article, 2018
* [Alexa best practices](https://developer.amazon.com/blogs/alexa/post/7f0e24f5-8957-4fa2-a243-ceffc95750eb/best-practices-to-make-your-alexa-skills-eligible-for-amazon-promotion?&sc_category=Owned&sc_channel=SM&sc_campaign=BlogHow&sc_publisher=SM&sc_content=Content&sc_funnel=Visit&sc_country=WW&sc_medium=Owned_SM_BlogHow_SM_Content_Visit_WW_Unknown&sc_segment=Unknown)

# Design Experience
* [Adventures in conversational interface: designing for the Amazon Echo](https://medium.com/cbc-digital-labs/adventures-in-conversational-interface-designing-for-the-amazon-echo-be15d792ae49), CBC/Radio-Canada blog post, 2017
* [Intelligent Assistants Have Poor Usability: A User Study of Alexa, Google Assistant, and Siri](https://www.nngroup.com/articles/intelligent-assistant-usability/)

# Designing your first skill
* [Building Alexa Skills from Scratch - Start With the Script [Episode 3]](https://www.youtube.com/watch?v=CgvtzFSISn0&index=3&list=PL2KJmkHeYQTNwlZqLh_ptZhSNZf93e8Sp) video, 2018
* [Building Alexa Skills from Scratch - From Script to VUI [Episode 4]](https://www.youtube.com/watch?v=CgvtzFSISn0&index=3&list=PL2KJmkHeYQTNwlZqLh_ptZhSNZf93e8Sp) video, 2018

# Design Tools
There are several design tools to help design and even deploy Alexa Skills. Some are free while others follow the Freemium pricing model.

For this Proof-of-Concept, we will concentrate our efforts on using [Amazon Storywriter](https://storywriter.amazon.com/) for simple conversations and [Twinery.org Web App](https://twinery.org/2) for more complex conversations that look like [decision trees](https://en.wikipedia.org/wiki/Decision_tree).

|Design Tool|Free|Conversation|Flowchart|Deploy|Analytics|
|---|:---:|:---:|:---:|:---:|:---:|
|[Amazon Storywriter](https://storywriter.amazon.com/)|Free|Yes|No|No|No|
|[VoiceX](https://anilkk.github.io/voicex/)|Free|Yes|No|No|No|
|[Twinery.org Web App](https://twinery.org/2)|Free|Yes|Yes|No|No|
|[Twinery.org for Desktop](https://twinery.org/)|Free|Yes|Yes|No|No|
|[Draw.io](https://www.draw.io/)|Free|No|Yes|No|No|
|[Botsociety](https://botsociety.io/)|Freemium|Yes|Yes|No|No|
|[BotMock](https://botmock.com/prototyping-for-amazon-alexa/)|Freemium|Yes|Yes|No|No|
|[Storyline](https://getstoryline.com/)|Freemium|Yes|Yes|Yes|Yes|

There are also cross-assistant frameworks that allow you to simultaneously target Amazon Alexa, Google Assistant, Microsoft Cortana and many bot-capable apps (i.e. Facebook Messenger, Slack, Skype, Kik, LINE, Twilio, Twitter, Viber).

|Design Tool|Free|Conversation|Flowchart|Deploy|Analytics|GUI|CLI|
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|[Jovo](https://www.jovo.tech/) ([Video](https://www.youtube.com/watch?v=8IQfhX2WJ_I&list=PLQm9P1qjjvxve36zlBLZ8i2_fhMjdgN0r&index=25))|Freemium|No|No|Yes|No|No|Yes|
|[Google Dialogflow](https://dialogflow.com/) ([Video](https://www.youtube.com/watch?v=ADD-rvsS5z4))|Freemium|No|No|?|?|Yes|?|
|[Adobe Sayspring](https://www.sayspring.com/) ([Video](https://www.youtube.com/watch?v=6SQBbdFmW3o&index=29&list=PLQm9P1qjjvxve36zlBLZ8i2_fhMjdgN0r))|Freemium|Yes|?|?|?|Yes|No|
|[Baidu KITT.AI ChatFlow](https://login.kitt.ai/) ([Docs](http://docs.kitt.ai/chatflow/alexa_advanced.html))|Freemium|No|Yes|?|?|Yes|No|

# Design Templates and Forms
## Use Case Templates
* [Simplifed Use Case Template](http://imgus.me/img/) as an image
* [Detailed Use Case Template](https://www.ibm.com/support/knowledgecenter/SSWSR9_11.4.0/com.ibm.pim.dev.doc/pim_ref_usecasetemp.html?view=embed) from IBM that is ideal for copy and paste

## User Story Templates
* [User Story Template](https://www.c-sharpcorner.com/article/what-is-user-story-in-agile-scrum/) in Agile Scrum

## Dialogue Design Templates
* [Alexa Dialogue Design - Simple](https://www.amazon.com/clouddrive/share/5WMoGXcKHSWWSoRiC3VNFmBnEveQBdPnLZq711Iu3d?ref_=cd_ph_share_link_copy) from [alexa-cookbook tools](https://github.com/alexa/alexa-cookbook/tree/master/tools)
* [Alexa Dialogue Design - Detailed](https://www.amazon.com/clouddrive/share/PLKDyDip6Jv1HK450NTTGzJZJB4QjDyYxTMlQgmWDCQ?ref_=cd_ph_share_link_copy) from [alexa-cookbook tools](https://github.com/alexa/alexa-cookbook/tree/master/tools)
* [Twinery.org](https://twinery.org/2/) is an open-source tool for designing interactive nonlinear stories. The output of Twinery can be directly used as-is for the implementation.

## Test Case Templates
* [Test Case Template](http://softwaretestingfundamentals.com/test-case/)

## Skill Forms
* [Alexa Skill Store Form](https://developer.amazon.com/docs/devconsole/launch-your-skill.html)
