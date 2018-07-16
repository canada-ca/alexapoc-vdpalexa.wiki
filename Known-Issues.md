# Known Issues
## Proxy Settings for Node.js npm and Git
### Reset the Proxy Settings for Node.js npm
It's is possible that you already had Node.js installed and configured to work with your workplace proxy server. To disable the proxy server run the following commands in the command prompt:
```
npm config rm proxy
npm config rm https-proxy
```
### Reset the Proxy Settings for Git
It's is possible that you already had git installed and configured to work with a proxy server. To disable the proxy server run the following commands in the command prompt:
```
git config --global --unset http.proxy
git config --global --unset https.proxy
```

## AWS Lambda Defaults Node.js to 6.10 instead of 8.10
Several code sample are built to work with Node.js 8.10. However, when deploying a skill for the first time, it is possible that the Lambda gets set to 6.10. Follow these steps to set the Lambda Node.js version to 8.10.
* Clone a GitHub repo
* Open VSCode
* In the Terminal window, type "ask deploy"
* Visit your Alexa developer console
* Click on the Build tab and take note of the invocation name
* Click on the Test tab and enable testing
* Type the invocation name in the chat box
* This is where Alexa might say that there was a problem with the request skill's response
  * The JSON Output may be null or
  * The JSON Output message is very short
  * See the screenshot of the failed test
* This is where you need to change the Node.js version for your Lambda from 6.10 to 8.10
  * Navigate to your Lambdas in your AWS console
  * Locate your Lambda of your Alexa Skills
  * In the Function Code section, change the Runtime from Node.js 6.10 to 8.10
  * Click on Save at the top right of your screen
* Go back to your Test tab in your Alexa Developer Console
* Type the invocation name one more time
  * You should see your skill come alive

## Language Related Issues
### English(US) vs. English(CA)
It's important to develop skills in the preferred language of the end users. But when it comes to English, the user may have left the Echo device in its default language English (US). In that case, Alexa Skills developed uniquely in English (CA) will not work. Be sure to set your Echo device in the language for which the skill is being developed.

### Limitations of the Test tab of developer.amazon.com
The Test tab in the developer.amazon.com website is a great place to interact with the Alexa Skills you just developed. But when it comes to audio testing, the website doesn't fully work.

To test the audio capabilities of your Alexa Skills (e.g. Briefings), use any of the following:
* Alexa app on your mobile device
* Amazon Echo
* Web-based Solutions
  * [Echoism.io](https://echosim.io/welcome) by iQuarius Media that was mentioned in the following GitHub project [Alexa GitHub - Adventure Game](https://github.com/alexa/skill-sample-nodejs-adventure-game)
* [Reverb](https://reverb.ai/) by RAIN Labs that was mentioned in the following tutorial video on [Building an Alexa flash briefing manager with Node.js]( https://youtu.be/OqMwmXag7-Q?list=PLQm9P1qjjvxve36zlBLZ8i2_fhMjdgN0r&t=818)

## GitHub Timeouts
It is possible to lose the connection with GitHub. You will see a [Unicorn!](https://github.com/503.html) when that happens. Stay calm and keep monitoring the situation by visiting the [GitHub Status](https://status.github.com/messages) page.