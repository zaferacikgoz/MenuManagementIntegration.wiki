General Requirements, Project Architecture, and Addressed Issues for the Menu Management Integration Project:

General Project Requirements:

1. Menu Management Integration:
   - Transition from the current method of managing restaurant menus through the "Pilaki" application with local servers to a global application called "Vendor Portal" for all restaurant management functions.

2. Request Creation and Approval Process:
   - Restaurants will create requests through various methods such as email and interfaces. Agents will evaluate these requests and, upon approval, update the menus accordingly.

3. Pilaki Application Integration:
   - Ensure the Pilaki application is fed from the Vendor Portal application. This integration should be reliable and unaffected by network interruptions.

4. Daily Request Volumes:
   - Aim to seamlessly transfer an average of 10,000 daily requests to the Pilaki application.

Key Aspects of Project Architecture:

1. Vendor Portal and Pilaki Integration:
   - Develop a reliable integration mechanism for the Vendor Portal application to provide data to the Pilaki application.

2. Queue-Based Structure Setup:
   - Establish a queue-based structure on AWS to ensure the uninterrupted transfer of daily requests to the Pilaki application.

3. Uninterrupted Data Transfer:
   - Implement secure communication mechanisms to ensure the continuous transfer of daily requests to the Pilaki application, unaffected by network interruptions.

4. Performance and Scalability:
   - Conduct performance and scalability tests to ensure the system can adapt to increasing request volumes and growing data sizes.

5. Security:
   - Adhere to security standards for data transfer and integration points. Implement measures to prevent unauthorized access.

Issues Addressed by the Project:

1. Transition from Local to Global Management:
   - Consider potential issues during the transition from the existing local application to the global Vendor Portal application, and address user training processes.

2. Uninterrupted Communication and Data Transfer:
   - Account for network interruptions and potential Pilaki application downtimes to ensure continuous data transmission solutions are in place.

3. Performance Issues:
   - Address potential performance concerns associated with processing 10,000 daily requests to prevent adverse effects on database and system performance.

4. Security Risks:
   - Evaluate security vulnerabilities and unauthorized access risks during data transfer and implement necessary security measures.

By considering these general requirements and the outlined project architecture, the project aims to successfully navigate the challenges and achieve its objectives.

Project Architecture:
![MMS Integration Archtitecture](https://github.com/zaferacikgoz/MenuManagementIntegration/blob/main/wiki_images/MMSIntegrationArchitect.jpeg)

In the visual representation, the blue-highlighted section represents the Vendor Portal, while the green-highlighted sections symbolize the Pilaki project. The remaining components, including the Proxy API, Queues, and Lambda functions, are hosted on AWS and constitute the elements integral to this project.

The API Gateway layer not only enables us to make hundreds of thousands of asynchronous API calls but also assists in authorization for security purposes. Additionally, IP authorizations are configured along with the Virtual Private Cloud (VPC) established on AWS.

After the message reaches the API Gateway layer, the relevant messages are sent to the Amazon SQS service. This ensures that message processing becomes asynchronous, and in case of any potential issues, messages can be stored in dead letter queues associated with these SQS services for up to two weeks. Amazon SQS operates on a pub/sub model.

Lambda functions retrieve messages from the respective SQS queues, perform necessary checks, and then conduct the required mapping for the message to be understandable by the Pilaki API. Finally, they transmit the message to the Pilaki API. A Lambda function is a serverless piece of code written in .NET Core. Each Lambda function can process up to 10 messages concurrently from SQS. Lambda functions can be dynamically scaled up or down in parallel based on demand.

With this architecture, a highly fault-tolerant, high-available, and robust message delivery system that can transmit messages concurrently in batches of 10 is implemented.

For monitoring, application metrics can be monitored on CloudWatch. These metrics can be sent as Slack notifications or emails for timely notifications.
