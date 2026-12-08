# CS 470 Final Reflection

**Name:** Austin Frey
**Date:** December 8, 2026
**Assignment:** CS 470 Final Reflection
**Presentation Video:** [YouTube link](https://youtu.be/vwmmUhKcpfA)

---

## Experiences and Strengths

### How This Course Will Help Me Reach My Professional Goals

Before CS 470, most of my full stack work ran on servers that someone had to set up, patch, and keep running. This course showed me a different way to build. Over eight weeks, I took the same full stack application through three stages. First, I containerized it with Docker. Then I orchestrated it with Docker Compose. Finally, I migrated it to a fully serverless architecture on AWS. Seeing one application move through all three stages taught me more than learning each tool on its own would have, because I could compare them directly.

My professional goal is to work as a full stack or cloud developer who can build an application and also understand where and how it runs. This course moved me much closer to that goal. Employers want developers who can deploy and support their own code in the cloud, not just write it. I can now show that I have done that with a real project from start to finish.

### Skills I Learned, Developed, or Mastered

- **Containerization with Docker.** I wrote Dockerfiles for the Angular frontend (`lafs-web`) and the API (`lafs-api`), built images, and ran each component in its own isolated container.
- **Orchestration with Docker Compose.** I used a Compose file to run the frontend, API, and MongoDB database (`lafs-db`) together on a shared network (`lafs-net`). I learned how one YAML file can replace a long list of manual `docker run` commands.
- **Static hosting with Amazon S3.** I deployed the compiled Angular application to an S3 bucket configured for static website hosting, with a bucket policy that only allows public read access.
- **Serverless APIs with API Gateway and Lambda.** I built a REST API with a `/Questions` resource and connected its methods to Lambda functions through proxy integration. My functions included `TableScan`, `GetSingleRecord`, `UpsertQuestion`, and `QuestionWithFilter`.
- **NoSQL data modeling with DynamoDB.** I migrated the data from MongoDB to DynamoDB `Question` and `Answer` tables and learned that DynamoDB has to be designed around access patterns instead of flexible queries.
- **Cloud security with IAM.** I worked with Lambda execution roles, resource-based permissions that limit which API can invoke each function, and CORS settings. I learned how much of an application's behavior depends on permissions outside the code itself.

### My Strengths as a Software Developer

My biggest strength is range. I have built front end, back end, and full stack applications using JavaScript, Node, Python, Ruby, PHP, and Visual Basic, along with HTML, CSS, front-end libraries, and responsive design. I have built real applications for companies, complete websites for medium-sized businesses, video games, and 3D scenes. That variety helps me pick up new tools quickly, which showed in this course as I moved from Docker to AWS services I had not used before.

I also bring an infrastructure mindset from working in a data center environment. I understand that applications depend on power, cooling, networking, and permissions that most developers never see. That background made the shift to cloud services feel natural, because the cloud is still someone's data center. It just exposes that infrastructure through services and APIs.

Finally, I am careful with details. During this course, I paid close attention to how permissions, CORS, and bucket policies affected the application, and I tested each piece before moving to the next.

### Roles I Am Prepared to Assume

- **Full stack developer**, especially on teams that build Angular or other JavaScript frontends backed by Node APIs.
- **Cloud application developer**, building and deploying applications on AWS with services like S3, Lambda, API Gateway, and DynamoDB.
- **Back-end or API developer**, designing REST APIs and the serverless functions behind them.
- **Junior DevOps or cloud engineer**, supporting containerized applications and helping teams move workloads to the cloud.

---

## Planning for Growth

### Using Microservices and Serverless for Efficient Management and Scale

My application already follows a microservice-style pattern. Each API route maps to its own Lambda function, so each function can be updated, tested, and scaled on its own. As the application grows, I would keep building on that pattern:

- **Split the backend by domain.** Questions and answers could become separate services, each with its own functions, tables, and IAM roles. A problem or change in one service would not affect the other.
- **Give each function its own execution role.** Each role would have only the permissions that function needs, such as read-only access for a function that lists questions.
- **Keep the frontend on S3 and add Amazon CloudFront.** S3 website endpoints only support HTTP, and AWS recommends CloudFront for HTTPS while keeping Block Public Access enabled on the bucket (Amazon Web Services [AWS], n.d.-e).
- **Tighten CORS for production.** The course build allowed any origin. A production build should only allow requests from the application's own frontend.

The biggest efficiency serverless offers is that AWS handles server maintenance, capacity provisioning, scaling, and patching (AWS, n.d.-i). With fewer servers to manage, I can spend more time on the application itself.

### Handling Scale

Each layer of the serverless stack scales without manual intervention:

- **Lambda** creates and removes execution environments automatically as traffic changes (AWS, n.d.-i).
- **DynamoDB** delivers single-digit millisecond performance at any scale and supports tables of virtually any size (AWS, n.d.-g).
- **S3** grows and shrinks automatically as data is added or removed, with no capacity planning required (AWS, n.d.-b).
- **API Gateway** can throttle requests using a steady-state rate and a burst capacity. These limits can be set per stage or per method, and usage plans can set per-client limits through API keys (AWS, n.d.-d).

Throttling matters as much as scaling. Automatic scaling means a traffic spike or a bad actor could drive up costs quickly. Throttling at API Gateway protects both the backend and the budget.

### Handling Errors

- **Logging and monitoring.** The `AWSLambdaBasicExecutionRole` managed policy lets functions write logs to Amazon CloudWatch Logs (AWS, n.d.-c). API Gateway also supports CloudWatch logging and alarms, and CloudTrail logging of API usage and changes (AWS, n.d.-f). I would set alarms on error rates and throttled requests so problems are caught before users report them.
- **Graceful throttling.** When requests exceed the limits, API Gateway can return `429 Too Many Requests`, and clients can resubmit at a slower rate (AWS, n.d.-d). The Angular frontend should handle these responses with a retry instead of failing silently.
- **Stateless function design.** Lambda invocations run independently, and state might not persist between them (AWS, n.d.-i). Every function should read and write state through DynamoDB rather than memory, so a retry or a new execution environment produces the same result.
- **Respecting limits.** Lambda event functions are limited to 15 minutes per invocation by default (AWS, n.d.-i). Long-running work, such as large exports or reports, should be moved to a better-suited service instead of forced into a function.
- **Testing permissions in both directions.** I would test that each function can do its job and that anything outside its role is denied.

### Predicting Cost

Serverless cost is predictable if I know what drives it. For this application, the main cost drivers are:

| Service | What It Charges For |
|---|---|
| Lambda | Per request plus execution time, measured in GB-seconds (AWS, n.d.-i) |
| DynamoDB | Reads and writes. One read capacity unit covers one strongly consistent read per second for items up to 4 KB, and one write capacity unit covers one write per second for items up to 1 KB (AWS, n.d.-a) |
| S3 | Storage, requests, and data transfer used (AWS, n.d.-b) |
| API Gateway | Requests made to the API |

To predict cost, I would estimate expected traffic, such as daily users, requests per user, and average function duration, and enter those numbers into the AWS Pricing Calculator. I would then compare the estimate against real usage in CloudWatch after launch and update it as the application grows. DynamoDB's billing makes this easier because its costs are tied directly to the bytes read and written. Alex DeBrie, an AWS Hero, encourages DynamoDB users to calculate their expected costs ahead of time because DynamoDB bills directly on the bytes read and written (DeBrie, 2022).

### Containers or Serverless: Which Is More Cost Predictable?

Containers are more cost predictable, while serverless is usually more cost efficient for an application like mine.

When containers run on a fixed set of EC2 instances, the bill is close to the same every month, because instances bill while they run whether they are busy or idle. AWS also offers Savings Plans that lower costs in exchange for a one- or three-year usage commitment (AWS, n.d.-h), which makes the cost even more predictable. The trade-off is paying for idle capacity and managing the servers.

Serverless cost tracks usage directly. Lambda only charges for requests and execution time, and DynamoDB can scale down to zero so there is no throughput charge when a table has no traffic (AWS, n.d.-g). That is ideal for a new application with low or unpredictable traffic. However, it also means the bill rises with traffic, so a sudden spike can produce a surprise. Throttling, alarms, and regular cost reviews are what make serverless cost manageable.

### Pros and Cons That Would Decide Expansion Plans

**Serverless**

| Pros | Cons |
|---|---|
| No servers to provision, patch, or maintain | 15-minute default limit per Lambda invocation |
| Automatic scaling in every layer | Functions are stateless, so all state must live in a database |
| Pay only for what is used, with no charge for idle capacity | Cost varies with traffic and can spike unexpectedly |
| Each function can be deployed and secured on its own | Many small pieces mean more IAM roles, permissions, and CORS settings to manage |
| | Ties the application closely to AWS services |

**Containers**

| Pros | Cons |
|---|---|
| Portable across machines and cloud providers | Servers still need to be patched and maintained |
| Consistent environments from development to production | Scaling has to be configured and monitored |
| No execution time limits | Idle capacity still costs money |
| Predictable monthly cost | Docker Compose is designed for single-host deployments (Docker, n.d.), so scaling across many hosts requires a larger orchestration tool |

For my application, the deciding factors would be traffic patterns, team size, and how much the application needs to run long processes. With unpredictable traffic and a small team, serverless is the better fit. If the application grew to steady, high-volume traffic or needed long-running jobs, I would consider moving those specific parts to containers.

### The Role of Elasticity and Pay-for-Service in Planning Growth

Elasticity and pay-for-service are the two ideas that change how I plan for growth.

Elasticity means capacity follows demand automatically. In a traditional setup, I would have to guess future traffic and buy enough capacity to handle the peak, which means paying for unused capacity most of the time. With elastic services, I do not have to guess. The application handles a slow Tuesday and a sudden spike the same way, and I can plan around features and users instead of hardware.

Pay-for-service changes the financial side of that decision. Because I only pay for what is used, the cost of starting small is low, and costs grow alongside the user base. This lowers the risk of launching new features, because an unused feature costs very little. It also means growth planning becomes a matter of monitoring usage and cost trends instead of buying capacity in advance.

Together, these two ideas guide my plan. I would start fully serverless, monitor usage and cost closely, protect the budget with throttling and alarms, and revisit the architecture once traffic becomes steady and predictable. At that point, moving high-volume, steady parts of the application to containers with committed pricing might cost less. Elasticity lets the application grow without redesigning it, and pay-for-service makes sure the cost of that growth matches its value.

---

## References

Amazon Web Services. (n.d.-a). *Amazon DynamoDB cheat sheet*. Amazon DynamoDB Developer Guide. https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/CheatSheet.html

Amazon Web Services. (n.d.-b). *Amazon S3*. https://aws.amazon.com/s3/

Amazon Web Services. (n.d.-c). *Defining Lambda function permissions with an execution role*. AWS Lambda Developer Guide. https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html

Amazon Web Services. (n.d.-d). *Throttle requests to your REST APIs for better throughput in API Gateway*. Amazon API Gateway Developer Guide. https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html

Amazon Web Services. (n.d.-e). *Tutorial: Configuring a static website on Amazon S3*. Amazon Simple Storage Service User Guide. https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html

Amazon Web Services. (n.d.-f). *What is Amazon API Gateway?* Amazon API Gateway Developer Guide. https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html

Amazon Web Services. (n.d.-g). *What is Amazon DynamoDB?* Amazon DynamoDB Developer Guide. https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html

Amazon Web Services. (n.d.-h). *What is Amazon EC2?* Amazon Elastic Compute Cloud User Guide. https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html

Amazon Web Services. (n.d.-i). *What is AWS Lambda?* AWS Lambda Developer Guide. https://docs.aws.amazon.com/lambda/latest/dg/welcome.html

DeBrie, A. (2022, August 16). *Single-table vs. multi-table design in Amazon DynamoDB*. AWS Database Blog. https://aws.amazon.com/blogs/database/single-table-vs-multi-table-design-in-amazon-dynamodb/

Docker. (n.d.). *Why use Compose?* Docker Docs. https://docs.docker.com/compose/intro/features-uses/
