# Day 01 – AWS Essentials & Introduction to Cloud Computing ☁️

**Date:** 20 December 2026  
**Learning Source:** Train with Shubham  
**Category:** AWS Fundamentals

## 1. What is Cloud Computing and Why Do We Need It?

### What is Cloud Computing?

Cloud computing is the delivery of computing services such as servers, storage, databases, networking and software over the internet.

Instead of purchasing and maintaining physical servers, users can access computing resources from cloud providers whenever required.

### Why Do We Need Cloud Computing?

- **Cost Reduction:** No need to purchase expensive physical servers.
- **Scalability:** Increase or decrease resources according to requirements.
- **Accessibility:** Access resources from anywhere through the internet.
- **Maintenance:** Cloud providers manage the underlying infrastructure.
- **Flexibility:** Pay for the resources you use.

### Real-World Example

Suppose an e-commerce website experiences more visitors during a festival sale.

Instead of purchasing additional physical servers permanently, the company can use cloud resources and scale its infrastructure according to demand.

---

## 2. How Does Cloud Computing Work?

Cloud computing works by providing computing resources through remote data centers managed by cloud service providers.

### Basic Working Process

1. A user requests a cloud service through an application or web interface.
2. The request is sent over the internet.
3. The cloud provider processes the request using its infrastructure.
4. Computing resources such as storage or processing power are provided.
5. The user accesses the service or receives the result.

### Example

When we upload a photo to Google Drive:

- We select a photo from our device.
- The photo is uploaded through the internet.
- Google's cloud infrastructure stores the photo.
- We can access that photo from another device using our account.

---

## 3. Why AWS?

### What is AWS?

Amazon Web Services (AWS) is a cloud computing platform provided by Amazon. It offers various services such as computing, storage, databases, networking, security and analytics.

### Why Do Companies Use AWS?

- Global infrastructure.
- Flexible and scalable resources.
- Pay-as-you-go pricing.
- High availability options.
- Wide range of cloud services.
- Security and access management capabilities.

### Example

A company can use:
- EC2 to run its applications.
- S3 to store files and images.
- RDS to manage relational databases.
- IAM to control access to AWS resources.

---

## 4. Cloud Service Models – IaaS, PaaS and SaaS

Cloud computing provides three major service models.

### A. IaaS – Infrastructure as a Service

IaaS provides basic computing infrastructure such as virtual machines, storage and networking over the internet.

**Example:** AWS EC2.

**Use Case:** A company wants to run its own application on a virtual server without purchasing physical hardware.

### B. PaaS – Platform as a Service

PaaS provides a platform and environment for developers to build, test and deploy applications without managing the underlying infrastructure.

**Example:** Google App Engine.

**Use Case:** Developers can focus on writing application code instead of managing servers and operating systems.

### C. SaaS – Software as a Service

SaaS provides ready-to-use software applications over the internet.

**Examples:** Gmail, Google Docs and Microsoft 365.

**Use Case:** Users can access software through a browser without installing or managing the underlying infrastructure.

### Difference Between IaaS, PaaS and SaaS

| Feature | IaaS | PaaS | SaaS |
|---|---|---|---|
| Full Form | Infrastructure as a Service | Platform as a Service | Software as a Service |
| Provides | Infrastructure | Development platform | Ready-to-use software |
| Main Users | IT administrators | Developers | End users |
| Example | AWS EC2 | Google App Engine | Gmail |

---

## 5. What AWS Services Should We Learn to Get Started?

These are some important AWS services to explore:

| AWS Service | Purpose |
|---|---|
| IAM | Manages users, roles and permissions |
| EC2 | Provides virtual servers |
| S3 | Stores files and objects |
| VPC | Creates isolated virtual networks |
| RDS | Provides managed relational databases |
| Lambda | Runs code without managing servers |
| CloudWatch | Monitors AWS resources and applications |

We will explore these services individually with practical implementations.

---

## 6. Important Interview Questions

**Q1. What is Cloud Computing?**

Cloud computing is the delivery of computing resources such as servers, storage and databases over the internet.

**Q2. Why do companies use cloud computing?**

Companies use cloud computing for scalability, flexibility, cost optimization and reduced infrastructure management.

**Q3. What is AWS?**

AWS is Amazon's cloud computing platform that provides services such as computing, storage, networking and databases.

**Q4. What is the difference between IaaS, PaaS and SaaS?**

IaaS provides infrastructure, PaaS provides a development platform, and SaaS provides ready-to-use software applications.

**Q5. Give examples of SaaS applications.**

Gmail, Google Docs and Microsoft 365.

**Q6. What is the pay-as-you-go model?**

It is a pricing approach where customers pay for the cloud resources they consume instead of purchasing infrastructure upfront.

---

7 AWS Regions and Availability Zones 🌍

## 1. AWS Region

An AWS Region is a geographical area where AWS provides cloud infrastructure. Each Region contains multiple Availability Zones.

**Examples:**
- Mumbai – `ap-south-1`
- Hyderabad – `ap-south-2`


## 2. Availability Zone (AZ)

An Availability Zone is an isolated location within an AWS Region consisting of one or more data centers.

**Why do we need Availability Zones?**
- High availability.
- Fault tolerance.
- Improved reliability.
- Protection against individual data center or AZ failures.

**Example:** Deploying application servers across two Availability Zones helps keep an application running if one AZ experiences a failure, provided failover is configured.

## 3. Difference Between Region and Availability Zone

| Region | Availability Zone |
|---|---|
| Geographical area | Isolated location within a Region |
| Contains multiple AZs | Contains one or more data centers |
| Used for geographical deployment | Used for high availability |
| Example: Mumbai | Example: ap-south-1a |

## 4. Important Points

- Every AWS Region has at least three Availability Zones.
- Each AZ consists of one or more data centers.
- Multiple AZs help improve application availability.
- Different Regions support geographical disaster recovery.
- AWS AZ names may map differently across accounts; AZ IDs identify the same physical AZ across accounts.


---

**Progress:** Day 01 Completed ✅

**Learning Source:** Train with Shubham
