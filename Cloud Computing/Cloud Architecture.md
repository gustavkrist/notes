---
id: "Cloud Architecture"
aliases: []
tags: []
---
## AWS Well-architected Framework

![[Pasted image 20261116123352.png]]

- Principles and best practices in each pillar
- Design questions

### Operational Excellence Pillar

- Focus: Run and monitor systems to deliver business value and continually improve supporting processes and procedures
- Key topics:
  - Managing and automating changes
  - Responding to events
  - Defining standards to successfully manage daily operations
- Design principles:
  - Perform operations as code
  - Annotate documentation
  - Make frequent, small, reversible changes
  - Refine operations procedures frequently
  - Anticipate failure
  - Learn from all operational events and failures
- More in Operational Excellence Pillar White Paper

### Security Pillar

- Focus
  - Protect information, systems, and assets while delivering business value through risk assessments and mitigation strategies.
- Key topics
  - Identifying and managing who can do what
  - Establishing controls to detect security events
  - Protecting systems and services
  - Protecting confidentiality and integrity of data
- Design principles:
  - Implement a strong identity foundation
  - Enable traceability
  - Apply security at all layers
  - Automate security best practices
  - Protect data in transit and at rest
  - Keep people away from data
  - Prepare for security events
- More in Security Pillar White Paper

### Reliability Pillar

- Focus
  - Prevent and quickly recover from failures to meet business and customer demand.
- Key topics
  - Setting up
  - Cross-project requirements
  - Recovery planning
  - Handling change
- Design principles
  - Test recovery procedures
  - Automatically recover from failure
  - Scale horizontally to increase aggregate system availability
  - Stop guessing capacity
  - Manage change in automation
- More in Reliability Pillar White Paper

### Performance Efficiency Pillar

- Focus
  - Use IT and computing resources efficiently to meet system requirements and to maintain that efficiency as demand changes and technologies evolve.
- Key topics
  - Selecting the right resource types and sizes based on workload requirements
  - Monitoring performance
  - Making informed decisions to maintain efficiency as business needs evolve
- Design Principles
  - Democratize advanced technologies
  - Go global in minutes
  - Use serverless architectures
  - Experiment more often
  - Have mechanical sympathy
    - I.e. consider data access patterns when choosing storage
- More in Performance Efficiency Pillar White Paper

### Cost Optimization Pillar

- Focus
  - Run systems to deliver business value at the lowest price point.
- Key topics
  - Understanding and controlling when money is being spent
  - Selecting the most appropriate and right number of resource types
  - Analyzing spending over time
  - Scaling to meeting business needs without overspending
- Design Principles
  - Adopt a consumption model
  - Measure overall efficiency
  - Stop spending money on data center operations
  - Analyze and attribute expenditure
  - Use managed and application-level services to reduce cost of ownership
- More in Cost Optimization Pillar White Paper

## Reliability

- Think of reliability in statistical terms
  - Probability that entire system will function as intended for a specified period
  - Commonly measured in **mean time between failures (MTBF)** - total time in service/number of failures
    - **Mean time to fail (MTTF)**
    - **Mean time to repair (MTTR)**
    - **Mean time between failures (MTBF)** = MTTF + MTTR

![[Pasted image 20261116124829.png]]

### Availability

- Normal operation time / total time
- Percentage of uptime over time (i.e. 99.9 percent over a year)
- Number of 9s - Five 9s = 99.999% availability
- **High availability** - Can remain available despite some degradation
  - Downtime minimized
  - Minimal human intervention required

| Availability | Max Disruption(per year) | Application Category                                       |
| ---          | ---                      | ---                                                        |
| 99%          | 3 days 15 hours          | Batch processing，data extraction，transfer，和load jobs   |
| 99.9%        | 8 hours 45 minutes       | Internal tools like knowledge management，project tracking |
| 99.95%       | 4 hours 22 minutes       | Online commerce，point of sale                             |
| 99.99%       | 52 minutes               | Video delivery，broadcast systems                          |
| 99.999%      | 5 minutes                | ATM transactions，telecommunications systems               |


#### Factors influencing availability

-Fault tolerance
  - The built-in redundancy of an application's components and its ability to remain operational.
- Recoverability
  - The process, policies, and procedures that are related to restoring service after a catastrophic event.
- Scalability
  - The ability of an application to accommodate increases in capacity needs without changing design.

## AWS Trusted Advisor

- Online tool that provides  real-time guidance
  - Provision resources following AWS best practices
  - Looks at entire AWS environment
  - Helps with:
    - Cost optimization
    - Performance
    - Security
    - Fault tolerance
    - Service limits
- Can use as soon as you start building environment
  - Don't wait for a full production-ready environment

## Werner Vogels Principle

- Design for constant failure
- Enforce strict service ownership
- Keep complex distributed systems predictable and simple

## Sixth Pillar

- Sustainability
