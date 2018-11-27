# Instructions for Participants
## Account Setup
_It is recommend to use the same email address for all accounts_
* Get an [Amazon Alexa account](https://alexa.amazon.ca/)
* Get an [Amazon Developer Account](http://developer.amazon.com/) and then sign-in with your Amazon Alexa credentials to link your developer account with your Alexa account. Otherwise, you will not be able to install your Skill on your Alexa device.
  * Then, send an email to janice.yates@tbs-sct.gc.ca to get invited to her Government of Canada account. You'll be able to toggle between your individual account and the group account by clicking on your name tag on the top right corner of the [Amazon Developer Website](http://developer.amazon.com/). This will allow you to work on the same skills as a team.
  * If you would like to invite someone to your account, go to [Amazon Developer Account](http://developer.amazon.com/) -> Settings -> User Permissions -> Add New.
* Request a [TBS Amazon Web Services Account](https://590012697664.signin.aws.amazon.com/console) by sending an email to thomas.gohard@tbs-sct.gc.ca for the duration of the Alexa proof-of-concept or create your own [Amazon Web Services Account](http://aws.amazon.com/)
* Get a [GitHub Account](https://github.com/) and send an email to thomas.gohard@tbs-sct.gc.ca to get invited to this repository

## Developer Tools
* For Windows, install Python from [Python.org](https://www.python.org/downloads/) or from [Anaconda](https://www.anaconda.com/download/#windows) _- dependency required by the Alexa Skill Kit Command Line Interface_
* Install [Node.js 8.10](https://nodejs.org/en/download/) _- to match AWS Lambda NodeJS version_
  * Use a Node version manager like [nvm-windows](https://github.com/coreybutler/nvm-windows) to manage your various NodeJs projects with ease.
* Install [Git](https://git-scm.com/downloads) and [GitHub Desktop](https://desktop.github.com/)
* Install [Visual Studio Code](https://code.visualstudio.com/download)
* Install [Amazon Skills Kit Command Line Interface](https://developer.amazon.com/docs/smapi/quick-start-alexa-skills-kit-command-line-interface.html) (ASK CLI). On Windows, use the the [Command Prompt with elevated privileges](https://www.isumsoft.com/it/how-to-open-command-prompt-as-administrator-in-windows-10/) when installing ASK CLI.
* You'll eventually need Amazon Web Services Command Line Interface (AWS CLI). Follow these instructions to [install](https://docs.aws.amazon.com/cli/latest/userguide/installing.html) and [configure](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html) it.
  * If having troubles with install use the following command: **$ pip install awscli** instead of ~**$ pip install awscli --upgrade –user**~
* _(Optional)_ Install the Amazon Alexa app on your [Android](https://play.google.com/store/apps/details?id=com.amazon.dee.app) or your [iPhone](https://itunes.apple.com/ca/app/amazon-alexa/id944011620?mt=8)

## Known Issues
Please refer to the [[Known Issues]] page for possible problems related to the proxy configuration of Node.js npm and Git.

## Instructional Videos
* [Getting Started](https://skilltemplates.com/docs/getting-started/) from Dabble Lab. This will show you how to setup your computer and configure the different accounts accordingly.

## Pinned Websites
This is a list of websites that is worth pinning in your browser. [Google Chrome](https://www.google.com/chrome/) is the recommended browser as it's one of the few that will render [Twinery](http://twinery.org/2/) correctly.
* https://alexa.amazon.ca
* https://developer.amazon.com/alexa/console/ask
* AWS Lambda - Corporate Account
  * https://590012697664.signin.aws.amazon.com/console
* AWS Lambda - Personal Account
  * https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions
* https://console.aws.amazon.com/dynamodb/home?region=us-east-1
* https://drive.google.com/drive/my-drive
* https://developer.amazon.com/docs/ask-overviews/build-skills-with-the-alexa-skills-kit.html
* https://forums.developer.amazon.com/spaces/165/index.html
* https://www.youtube.com/dabblelab
* https://github.com/alexa
* http://twinery.org/2/

# Instructions for Organizers
## AWS Account Setup - Best Practices
* [How can I save time setting up a multi-account AWS environment?](https://aws.amazon.com/answers/aws-landing-zone/) AWS documentation