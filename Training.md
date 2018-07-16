On this page you will find tutorials, webinars and sample code to get you started with
* JavaScript
* Node.js
* Amazon Alexa

# JavaScript 
JavaScript is also known as [ECMAScript](https://en.wikipedia.org/wiki/ECMAScript)

## JavaScript Tutorials
* [JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide) from Mozilla Developer Network
* [A re-introduction to JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript) from Mozilla Developer Network
* [JavaScript Portal](https://developer.mozilla.org/en-US/docs/Web/JavaScript) from Mozilla Developer Network
* [The Modern JavaScript Tutorial](https://javascript.info/)

## Asynchronous programming and promises
* [JavaScript Promises for Dummies](https://scotch.io/tutorials/javascript-promises-for-dummies)
* [Async functions - making promises friendly (Google Developers)](https://developers.google.com/web/fundamentals/primers/async-functions)
* [JavaScript Promises: an Introduction (Google Developers)](https://developers.google.com/web/fundamentals/primers/promises)
* [Promises, async/await (The Modern JavaScript Tutorial)](https://javascript.info/async)
* [NodeJS for Building Alexa Skills - Video #5: Using Promises, async & await](https://www.youtube.com/watch?v=Ze6krw1W-mg&index=6&list=PLQm9P1qjjvxve36zlBLZ8i2_fhMjdgN0r) from Dabble Lab
# Node.js

## Node.js Tutorials
* [Node.js Tutorial](https://www.w3schools.com/nodejs/) from W3 School
* [Node.js v8.x API](https://nodejs.org/dist/latest-v8.x/docs/api/)
* [Node.js Guides](https://nodejs.org/en/docs/guides/)

## Node.js Videos
* [Node.js Tutorial for Beginners: Learn Node in 1 Hour](https://www.youtube.com/watch?v=TlB_eWDSMt4&feature=youtu.be) on YouTube
* [DEV Track Day1- Node.js for .NET Developers](https://channel9.msdn.com/Events/MVP-Virtual-Conference/MVP-Virtual-Conference-Americas-2015/DEV-Track-Day1-Nodejs-for-NET-Developers) from Channel 9

## Node.js Courses
Advanced courses if interested - _not required for the Alexa POC_
* [Specialization in Server-Side Development with Node.js, Express and MongoDB](https://www.coursera.org/learn/server-side-nodejs) from Coursera
* [The Complete Node.js Course](https://codewithmosh.com/p/the-complete-node-js-course) from MOSH

# Amazon Alexa
## Alexa Tutorials
* Travel Browser [code](https://github.com/robm26/travel-browser) and [webinar](https://www.twitch.tv/videos/283586720)

## Alexa Videos
* [Amazon Alexa Development 101](https://www.youtube.com/watch?v=QkbXjknPoXc) on YouTube
* [In-depth Alexa tutorials](https://www.youtube.com/channel/UCfY-LopSxGekh9LruXLjffg/playlists) from Dabble Lab - the creator of Amazon Alexa Development 101 on YouTube
* Prime Your Skills For Prime Day [Blog Post](https://developer.amazon.com/blogs/alexa/post/2b9f00a1-551e-461a-ae13-88b3323b353f/how-to-prime-your-skill-for-prime-day) and [webinar](https://www.twitch.tv/videos/283810575) on twitch.tv
* [Amazon Alexa Twitch.tv Channel](https://www.twitch.tv/amazonalexa/videos/all)

## Alexa Courses
* [Introduction to Alexa](https://www.codecademy.com/learn/learn-alexa) on codecacademy

## Alexa Code Samples
* [Alexa Cookbook](https://github.com/alexa/alexa-cookbook) on github.com

## Known Issues
### Lambda Node.js Defaults to 6.10 Instead of 8.10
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
