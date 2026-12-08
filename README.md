<p align="center">
<img width="60%" src="./certificate.PNG">
</p>

# ICCA Certification — Cloud Computing Study Guide

This reference brings together the main concepts covered in INE's ICCA training course. It is intended as a revision guide for the certification exam.

Original study material: [@!abdu11ah](https://iabdullah.vercel.app/profile) (reported exam score: 90%).

- [ICCA certification information](https://ine.com/learning/certifications/internal/icca-ine-certified-cloud-associate)
- [ICCA exam experience and review](https://iabdullah.vercel.app/posts/ICCA-Exam-Review)

## 1. Introduction to Cloud Computing

### Cloud architecture and delivery models

**Study topics:** cloud architecture, cloud service models, and methods of connecting to cloud resources.

An on-premises environment is one in which an organization keeps its hardware, software and supporting infrastructure at its own physical location. Modern environments rely heavily on virtualization, so applications commonly run on virtual machines rather than directly on individual physical computers.

The layers of a traditional on-premises environment can be viewed as follows, starting with the workload and moving down toward the facility:

| Layer | Examples and requirements |
| --- | --- |
| Workload | The workload being executed |
| Services | MongoDB and MySQL |
| Virtual machines | Windows and Linux distributions |
| Virtualization software | Virtualization platform, maintenance and updates |
| Physical infrastructure | Storage, networking, racks and electrical power |
| Physical facility | Building space, security and personnel |

Cloud computing uses a similar architectural structure to on-premises computing. The key difference is that the provider takes care of the facility, physical infrastructure and virtualization software. In simple terms, cloud computing means using computing resources hosted on someone else's equipment.

| Cloud architecture layer | Purpose or examples |
| --- | --- |
| Workload | The workload itself |
| Services | MongoDB and MySQL |
| Virtual machines | Windows and Linux distributions |
| Management plane | Strategies and practices for cloud resource management |
| Virtualization software | Platform operations, maintenance and updates |
| Physical infrastructure | Power, networking, racks and storage |
| Physical facility | Space, physical protection and staff |

**Management planning**

- A **Data Management Plan (DMP)** deals with the entire data lifecycle, from creation and storage to sharing, protection, archiving and deletion.
- A **General Management Plan** has a wider scope: it addresses the administration of compute, networking, storage, applications and other cloud services.

**Service delivery options**

- **IaaS (Infrastructure as a Service):** An example is moving an existing on-premises virtual machine and its workload into the cloud. This migration approach is called *lift and shift*, because the cloud is primarily being used as infrastructure.
- **PaaS (Platform as a Service):** Using a cloud platform to host a web application or database is an example of this model.
- **SaaS (Software as a Service):** The complete workload is managed as a service. Microsoft 365 is a typical example.

These models are not separated by perfectly rigid boundaries; different offerings allow different amounts of customization. Moving from IaaS toward SaaS generally makes administration simpler while decreasing the customer's direct control over the environment.

Cloud services can be reached using public endpoints, both from inside the organization's premises and from external locations. For a more private connection, an organization can use a VPN tunnel or arrange a dedicated circuit with its provider. A private fiber-optic circuit costs more but can provide higher throughput. The cloud can be thought of as a wide area network (**WAN**).

![image](Images/image1.png)

### Major cloud vendors and the cloud market

This topic introduces the cloud market, AWS, Azure, Google Cloud Platform (GCP), and other providers.

The following figures reflect the course notes rather than a current market survey:

| Provider | Starting year in the notes | Approximate portfolio in the notes |
| --- | --- | --- |
| Amazon Web Services (AWS) | 2006 | More than 175 products and services |
| Microsoft Azure | 2010 | Around 170 services |
| Google Cloud Platform (GCP) | 2010 | Around 90 products and services |

AWS is described in the course notes as the largest provider.

**Revision question:** What figure was closest to the projected cloud market size for 2025?  
**Answer:** $1 trillion.

### Business and economic reasons for adopting cloud services

The important concepts here are cloud economics, capital expenditure (CapEx), operational expenditure (OpEx), consumption-based costs, practical benefits and reasons to retain on-premises infrastructure.

Cloud adoption is not automatically the best choice for every workload. Cloud economics can be broken down into storage, compute and networking. In this discussion, storage and compute can also be grouped under compute because they behave similarly from a capacity perspective.

Storage is a common reason for moving to the cloud because a local data center may run out of available space. Compute presents a similar problem: buying enough equipment to meet a temporary demand spike may leave expensive hardware unused afterward. With cloud resources, it is much easier to increase capacity, even by adding thousands of machines when required.

![image](Images/image2.png)

Two spending approaches to remember are capacity-based expenditure (typical of on-premises environments) and consumption-based expenditure.

**Exam review**

- Which two benefits are associated with cloud resources? — Cloud compute does not require upfront capital investment, and cloud storage is effectively unlimited in most situations.
- What might justify staying with on-premises infrastructure? — An existing investment in a data center.

## Cloud Administration

### Interfaces for resource management

Cloud management covers graphical web interfaces, command-line tools and application programming interfaces (APIs).

There are three principal ways to administer cloud resources:

1. A web-based management interface.
2. A command-line interface (CLI).
3. A REST API, which allows cloud operations to be performed through API requests.

Microsoft names its web interface the **Portal**, while AWS and GCP use the term **Console**. A browser-accessible command-line environment used to administer resources is known as **Cloud Shell**.

For example, the following provider-specific commands retrieve instance information:

| Cloud vendor | CLI command |
| --- | --- |
| AWS | `aws ec2 describe-instances` |
| GCP | `gcloud compute instances list` |
| Azure | `az vm list` |

**Knowledge check:** Besides a downloadable CLI, what command-line environment do providers commonly make available?  
**Answer:** Cloud Shell.

### Understanding and controlling cloud expenditure

The main areas of study are pricing, billing, cost monitoring and cost optimization.

| Feature | Capacity pricing | Consumption pricing |
| --- | --- | --- |
| Typical resources | Virtual machines and databases | Storage and serverless computing |
| Charging method | Time-based (hours, minutes or seconds) | Based on actual usage |
| Budget planning | More predictable | More difficult to predict |

Third-party products and vendor support obtained through a cloud marketplace can introduce extra charges; this is referred to as marketplace billing.

Providers also monitor usage patterns and offer tools that help customers identify spending issues or opportunities to optimize costs. The course examples are Azure Advisors, AWS Cost Anomaly Detection and GCP Recommenders.

Selecting the appropriate resource size (right-sizing) is an important part of keeping cloud costs under control.

### Provider support and service commitments

**Key areas:** ownership of cloud resources, service level agreements and cloud support.

![image](Images/image3.png)

The management plane represents a boundary between the provider's responsibilities and the components that the customer manages. If a problem occurs, the responsible party depends on which side of the boundary the affected component belongs to.

**SLA** stands for **Service Level Agreement**.

## 3. Types of Cloud Services

### Infrastructure-level offerings

This section focuses on IaaS, networking, compute and storage.

Infrastructure as a Service is the lowest cloud service layer discussed here. The provider supplies and operates the components beneath the management plane.

**Networking terminology and diagram notes**

- V-NET: Virtual Network; VPC: Virtual Private Cloud.
- In the diagram, gateways are drawn as boxes overlapping the network boundary.

![image](Images/image4.png)

- The outer rectangle represents a network, and the smaller rectangles represent its subnets.
- NSG means Network Security Group; ACL means Access Control List.
- Gateways may provide a VPN connection or a private circuit connection.
- LB is short for Load Balancer, and FW refers to a Firewall.

Examples of cloud network architecture:

![image](Images/image5.png)

![image](Images/image6.png)

**Storage products by provider**

| Provider | Storage services |
| --- | --- |
| AWS | S3 Buckets, EFS and EBS |
| Azure | Storage Account and Managed Disks |
| GCP | Storage Bucket and Compute Engine Disks and Images |

EBS (Elastic Block Store, described as Elastic Block Storage in the course notes) provides disk storage for EC2 instances.

### Scaling workloads and maintaining service availability

Topics include regional computing, scalability and availability.

A **region** is a geographical location in which a cloud provider maintains data centers and related infrastructure to deliver cloud services. AWS, Azure and GCP all use this concept.

**Scalability** can be illustrated by spreading a workload that was originally handled by one virtual machine across several virtual machines. **Availability** describes whether a service is accessible when it is required.

Availability zones are associated with data centers. If a data center or zone becomes unavailable, another availability zone can be used to keep the workload operating.

![image](Images/image7.png)

If an entire region experiences an outage, a workload can be moved to a different region.

### Platform-level offerings (PaaS)

Study areas: application hosting, data hosting and other platform services.

![image13.png](Images/image13.png)

AWS Lambda, Azure Function Apps and GCP Cloud Functions represent equivalent types of function-based services. The bottom row in the diagram shows the container-oriented PaaS offerings.

![image14.png](Images/image14.png)

The data services shown above include both relational and non-relational approaches.

### Ready-to-use cloud applications (SaaS)

Software as a Service includes products such as Salesforce, Microsoft 365, G Suite, collaboration services and other hosted applications.

Rather than developing a complete application yourself, you obtain an existing software service. Microsoft 365 supports low-code and no-code customization, while G Suite offers similar functionality to Microsoft 365.

Examples of collaboration applications include Slack, Zoom, Meet and Microsoft Teams.

## 2. Cloud Management Principles

### Dividing responsibilities between provider and customer

This model covers operational management, security, resiliency and workload responsibilities.

Regardless of the delivery model, the cloud provider handles the facility, underlying infrastructure, virtualization and cloud management plane, including their security. The customer remains responsible for identities and access to the subscription.

| Service model | Customer's role |
| --- | --- |
| IaaS | Manage the virtual machines and the layers above them. |
| PaaS | Manage the workload. |
| SaaS | Manage usage and any applicable customizations, follow good practices and meet compliance requirements; the provider manages the full stack. |

![image](Images/image8.png)

**Exam review**

- Which responsibility is shared by both parties? — Standards compliance.
- Which component is not invariably managed by the provider? — The virtual machine.

### Cloud resource lifecycle

Resource management involves provisioning, configuration, maintenance, monitoring and change management.

Resources are generally configured using the same management methods through which they are provisioned. Ongoing maintenance involves the codebase, the data and security. Governance is particularly important in cloud environments. Change-management tools may be specific to a platform or independent of a particular vendor.

**Knowledge check**

- Name two data-plane components in IaaS that are not in the customer's PaaS data plane. — Services and virtual operating systems.
- Which item is not one of the provider management tools discussed? — A Windows application.

### Observability, notifications and automation

The three areas are cloud monitoring, unified monitoring and proactive resource management.

Cloud monitoring includes both resource-level and system-level monitoring. These tools present information through a common framework, including graphs and similar visual representations.

Nagios, Splunk and PRTG are examples of unified monitoring solutions. Proactive management includes cloud alerts and automation, with automation built on top of alerting capabilities.

**Exam reminder:** CloudWatch belongs to AWS.

## Identity and Access in the Cloud

This part covers cloud-based identity and access management.

At the root level there are two main components: the identity component and the resource component. GCP uses roles, whereas AWS uses policies to describe groups of permissions that can be assigned.

A **federated user** is a user whose account is managed by an external identity system (such as Active Directory) and synchronized with the cloud provider.

![image](Images/image9.png)

Some aspects of this approach resemble traditional on-premises identity management.

![image](Images/image12.png)

![image](Images/image10.png)

![image](Images/image11.png)

## Cloud Security, Identity and Compliance Essentials

### Core principles of cloud security

The focus is on shared responsibility, securing cloud resources and defense in depth.

Security duties depend on the division of responsibilities between the consumer and the provider. The underlying layers beneath the control plane are managed by the cloud provider.

![image15.png](Images/image15.png)

With IaaS, the consumer is responsible for the three upper layers illustrated in the diagram. With PaaS, the consumer focuses on the workload itself.

The **control plane** is used to interact with and administer resources, whereas the **data plane** is concerned with accessing the data within those resources.

![image16.png](Images/image16.png)

Encryption of stored data (at rest) and moving data (in transit) forms a basic part of cloud security.

### Typical cloud threats

This topic examines the targets of attacks and common attack categories.

The three main assets targeted are identities, data and services. Identity-related attacks can affect SaaS accounts as well as identities associated with the data plane.

Common threat categories include incorrect configurations, compromised accounts, service hijacking and malicious software.

### Administering users and resource permissions

The following diagrams relate to accessing and managing cloud resources, managing users and controlling access to those resources.

![image17.png](Images/image17.png)

![image18.png](Images/image18.png)

### Identity risks and protection mechanisms

Continuing the IAM topic, the focus remains on users, cloud resource administration and access permissions.

![image19.png](Images/image19.png)

| Account-related risks | Authentication-related risks |
| --- | --- |
| Weak passwords | Unusual IP addresses or locations |
| Exposed credentials | Password spraying |
| General threat intelligence | Brute-force attacks |

![image20.png](Images/image20.png)

Identity management terminology across the three providers:

| AWS | Azure | GCP |
| --- | --- | --- |
| IAM Users | Azure AD Users | Google Account |
| IAM Roles | Azure AD Service Principal | Service Account |
| IAM Policies | Azure AD Managed Identities Roles | Roles |
| — | Roles | Policy |

Examples of identity protection services and tools from the course:

| AWS | Azure | GCP |
| --- | --- | --- |
| CloudTrail | Identity Protection | Advanced Protection Program |
| Trusted Advisor | Azure AD Logs | G Suite alert center |
| — | — | Titan Security Keys |

### Handling a compromised identity: the five Rs

The incident response process can be remembered as five stages:

| Stage | Action |
| --- | --- |
| R1 — Revoke | Remove permissions and isolate the affected identity. |
| R2 — Reset | Reset session tokens, API keys and resource access keys. |
| R3 — Review | Examine the incident together with IT personnel and stakeholders. |
| R4 — Remediate | Resolve the issue, produce reports and record lessons learned. |
| R5 — Return | Restore normal operations and continue monitoring. |

### Securing cloud data

Key topics are data categories, protection at rest and in transit, connections to data and recommended protection practices.

| File data | Relational data | Non-relational data | Big data | Sensitive data |
| --- | --- | --- | --- | --- |
| Blobs | Managed | Managed | Semi-structured | Keys |
| Buckets | Proprietary | Proprietary | — | Certificates |
| File services | IaaS-hosted | IaaS-hosted | — | Audit data |

A relational database management system (RDBMS) stores information in tables and makes it possible to retrieve and recombine information using relationships between tables. A non-relational database does not use tables as its primary organizational structure.

![image21.png](Images/image21.png)

The recommended data protection practices include restricting access, using encryption, protecting against failures and carrying out auditing.

**Revision question:** What device do cloud providers commonly offer to protect sensitive items such as cryptographic keys and certificates?  
**Answer:** Hardware Security Module (HSM).

### Protecting cloud networks

The subject includes the provider's network, tenant network security, protection of cloud networks and good network security practices.

![image22.png](Images/image22.png)

![image23.png](Images/image23.png)

In the Azure version of the networking model, the Network ACL and Security Group are represented by a Network Security Group (NSG).

![image24.png](Images/image24.png)

### Securing compute resources

Study areas: infrastructure and platform compute protection, patching, confidential computing and compute monitoring.

Infrastructure compute protection involves maintaining patches, managing resources, reducing the attack surface, monitoring systems and hardening operating systems. Using the features of the cloud platform itself accounts for a significant portion of compute protection.

![image15.png](Images/image25.png)

An **enclave** provides an isolated boundary around a computing environment. This boundary can be implemented at the hardware or software level. Its purpose is to prevent unauthorized access to data and protect code against corruption.

![image15.png](Images/image26.png)

### Meeting regulatory requirements in cloud environments

The main areas are the provider's regulatory support, the tenant's obligations and common categories of protected data.

![image28.png](Images/image27.png)

![image29.png](Images/image29.png)

**Final knowledge check:** Who must make sure that the cloud services selected for a sensitive workload satisfy the relevant compliance requirements?  
**Answer:** The customer.
