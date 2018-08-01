## Announcement
* [Tweet by Patrick Lagioia](https://twitter.com/p_lagioia/status/1019986278324973568)

## Presentation
* [AWS Slides posted on GCCollab.ca](https://gccollab.ca/event_calendar/view/977182/alexa-proof-of-concept-developer-session)

## Notes from July 19
* AWS infrastructure in Regions
* Availability zones within each region
* Availability zones - Geographically separated data centres
  * Failover & latency
  * [Global Cloud Infrastructure | Regions & Availability Zones | AWS](https://aws.amazon.com/about-aws/global-infrastructure/)
Security
* Customers are responsible for security **in** the cloud
* AWS is responsible for security **of** the cloud
* 3rd party compliance and audit of security assurance
* When in doubt, select encryption checkbox
* Turn on [AWS CloudTrail](https://aws.amazon.com/cloudtrail/)
* Lambda is provisioned across availability zones
* AWS regions supported by Alexa
  * Tokyo
  * Oregon
  * North Virginia
  * Ireland

## Homework
* Check out the whitepapers in the [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

## Tips & Links
* [AWS code management services](https://aws.amazon.com/products/developer-tools/)
* Use an AWS organization with sub-accounts to set service control policies
	* [AWS Landing Zone](https://aws.amazon.com/answers/aws-landing-zone/) multi-account AWS structure
* Costing estimator: [Amazon Web Services Simple Monthly Calculator](https://calculator.s3.amazonaws.com/index.html)
* [Government of Canada Security Control Profile for Cloud-based GC Services](https://www.canada.ca/en/treasury-board-secretariat/services/information-technology/cloud-computing/government-canada-security-control-profile-cloud-based-it-services.html), see PBMM
* [Region Table - Amazon AWS](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) - to find out the services offered per region

## Outstanding Questions and Follow-up Answers

1. Information on Capital One Alexa use case (specifically interested in client authentication);
* Answer: [Captial One website Alexa offering page](https://www.capitalone.com/applications/alexa/)
* Answer: [re:Invent session – How Capital One Developed a Skill for Alexa](https://www.youtube.com/watch?v=1bE3WeVlhGM)

2. Lambda runtime versions, when will:
* a. Node.js 10 be available?
* b. Java 9 be available (as 8 is deprecated)?
* c. What are official update cycles for runtimes?

3. How long do authorization tokens last, and how can we adjust the default token time
* a. In relation to ElasticSearch continuing to access S3 after permissions revoked;

4. How get visibility into ElasticSearch instance cutover time/background activities
* a. RE: charged for m4 instance type for multiple hours after console indicated switch to t2
* b. Any way to power-down an ElasticSearch instance without destroying it?

5. Want better visibility into billing and account activities;

6. Amazon developer account password issues
* a. Password always rejected and can only login with token
Answer: Please change your developer portal password and let me know if you continue to have issues.
 
7. I didn’t fully understand this question as we changed topics: you were struggling with the asynchronous nature of Lambda.  What specifically is your question or challenge.  Please elaborate.

8. Currently when developing for Lambda we have two options, a) type code inline, and b) pull from a local zip file.  Can we instead pull directly from a Git repository (Github)?

9. Provide the Lambda performance whitepaper (re: preferred languages)
* Answer: [Lambda Best Practices whitepaper](https://d1.awsstatic.com/whitepapers/serverless-architectures-with-aws-lambda.pdf) – please see this whitepaper, specifically page 27/28 – “Performance Efficiency Best Practices” and “Language Runtime Performance” sections.  Great whitepaper covering many Lambda Best Practices.
 
10. Alexa + Chatbot
* a. Can code be shared between, how best structure?
* b. How does this change the development approach?

11. Account deletion process
* a. Specifically what is the recovery period;
* Answer: 90 days. See [Reopen AWS Account](https://aws.amazon.com/premiumsupport/knowledge-center/reopen-aws-account/).
 
12. Provide details on Landing Zone and Transit VPC architectures
* a. Does Landing zone vending machine allow multiple accounts per email address;
* Answer: Onboarding to AWS – suggest you watch this 1hr re:Invent session - [Architecting Security and Governance Across a Multi-Account Strategy (SID331)](https://www.youtube.com/watch?v=71fD8Oenwxc).
* Answer: The [AWS Landing Pad solution](https://aws.amazon.com/answers/aws-landing-zone/) essentially automates most of the above solution, providing prescriptive guidance to Enterprises customers onboarding with AWS (account structure, security, logging, billing, etc).  This was developed based on our experience with several of our largest customers over the last several years and provides an excellent baseline or template for onboarding Enterprise customers.
* Answer: From a networking perspective the [Transit VPC Solution](https://aws.amazon.com/answers/networking/aws-global-transit-network/) fits within the Landing Pad Solution and provides the network architecture being used by our larger customers (multi-account, multi-VPC).
 
13. Does Amazon/AWS have any Alexa specific certifications – without taking AWS specific certifications (DevOps, SAA, etc);

14. Wish to be connected with Gov’t of Australia – copy/build on some of their successes;
* Answer: Simon will follow-up but wants to know which agencies you are interested in connecting with.
 
15. Provide a link to the AWS Services by Region table;
* Answer: [Region Table](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) page
* Answer: We are customer driven – if you foresee needing a service in Montreal, let me know and I’ll a) check where on the roadmap it is, b) add you to a PFR to push to get it brought to Canada sooner than later.
 
16. Provide a link to the AWS Simple Monthly Calculator;
* Answer: [AWS Simple Monthly Calculator](https://calculator.s3.amazonaws.com/index.html)
 
17. Info on DynamoDB secondary indexes;

18. How best work around DynamoDB case sensitivity issue – ElasticSearch overkill, duplicate fields?
