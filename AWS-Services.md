### Compute
- **EC2** - Hosting Applications. EC2 is Amazon's service that allows you to create a server (AWS calls these instances) in the AWS cloud. You pay by the hour and only what you use. You can do whatever you want with this instance as well as launch n number of instances.
- **Lightsail** - 
- **Elastic Load Balancer** - 
- **Auto Scaling** - 
- **Lambda** - Advanced EC2, cannot host application but can be used to execute background tasks.
- **Batch**
- **Elastic Beanstalk** - Advanced EC2, can host application. It is an automated environment, In this we created the environment on aws, before deploying the application. Elastic Beanstalk is one layer of abstraction away from the EC2 layer. Elastic Beanstalk will setup an "environment" for you that can contain a number of EC2 instances, an optional database, as well as a few other AWS components such as a Elastic Load Balancer, Auto-Scaling Group, Security Group. Then Elastic Beanstalk will manage these items for you whenever you want to update your software running in AWS. Elastic Beanstalk doesn't add any cost on top of these resources that it creates for you. If you have 10 hours of EC2 usage, then all you pay is 10 compute hours.

### Storage
- **S3** - Object Oriented File System
- **Cloudfront** - Content Delivery Network
- **Elastic Block Storage** - Acts as a HardDrive for EC2. Cannot be used independently and has to be used in conjunction with EC2. An EC2 can have multiple EBS but an EBS can only be connected to one and only EC2.
- **Glacier** - Data archiving service. Data is stored on magnetic tapes and hence cheaper. Data that is not frequently used is stored on Glacier.
- **SnowBall** - Physical Device that is used to transfer data to and from AWS to DataCentre. This is mostly used when the data to be transferred is huge.
- **Storage gateway** - Provide seamless integration between datacenter and AWS.

### Database Service
- **RDS** - Relational Database Service. All DB maintenance services is provided.
- **Aurora** - A DB based on MySQL and provided by Amazon.
- **DynamoDB** - A NOSQL database that is managed automatically. 
- **Elastic Cache** - Setup, Manage and Scale distributed cache in cloud.
- **RedShift** - Data warehouse service that provides analytics on the data.
