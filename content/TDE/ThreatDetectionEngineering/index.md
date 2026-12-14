---
title: "Threat Detection Engineering" 
date: 2026-03-24
tags: [""]
author: ["Victor"]
description: "" 
summary: "" 
cover:
    # image: "paper1.png"
    alt: ""
    relative: true
editPost:
    URL: "https://github.com/victor25264/e-Portafolio"
    Text: "Victor's E-portafolio"

---
---

#### Threat Detection Engineering

##### Motivation

- The right person needs to get the relevant information about cyberattacks in a timely fashion. This is the primary objective of detection engineering.

##### Definition

- Identifying potential security incidents quickly is a fairly complicated problem to solve.
- A good detection engineering program typically needs to implement four main processes:
  - Discovery: This involves collecting detection requirements.
  - Design, development, and testing: The detection requirement is interpreted, and a plan for implementing the detection is formulated.
  - Implementation and post-implementation monitoring: Detection is implemented in the production detection environment.
  - Validation: Routine testing to determine the effectiveness of the detection engineering program
- There is no one definition for good detection. 
- As a detection engineer, you must identify metrics and evaluation criteria that align with your organization’s needs.
- These evaluation criteria can be broken into three areas:
  - The ability to detect the adversary
  - The cost of that ability to the cyber security organization
  - The cost to the adversary to evade that detection
- Our ability to detect the adversary does not come without costs to the cyber security organization.
- The confidence of a detection measures the probability that the alert is a true positive
- The actionability of a detection defines how easy it is for a SOC analyst to leverage the detection to either further analyze the threat or remediate it.
- The specificity of a detection supports this actionability by explaining what was detected.
- the cost to the adversary, identifying parts of an attack with lower volatility allows the defender to increase the durability of their detection.
- While detection solutions from any given vendor are typically bundled with vendor-provided detections, these detections are created based on a customer-agnostic approach to detection. 
- By establishing a detection engineering program, you have control over the focus of your detections and can plan them in such a way that they cover the use cases specific to your environment.

##### Benefits

- Standardized and version-controlled detection code
  - set the standards for how detections are written.
  - easily understood and compatible with detection solutions
  - detection repository will be version-controlled, peer-reviewed and tested before it’s implemented in production
- Automated testing
  - reduce the risk of new or modified detection code introducing errors into production environments
  - less time detection engineers must spend manually testing code
- Cost and time savings
  - The largest cost and time savings deduction results from reducing the probability of a network breach
- Identify areas of improvement in monitoring, maintenace, metrics and validations

##### Phases
- Requirements discovery
  - Input: Findings from detection requirement sources
  - Output: results in detection requirements
  - detection engineers need to work with the stakeholders who will be submitting detection requirements
    - Requesting organization: The organization that requested the requirement.
    - Description: What needs to be detected? Any links to open source material, analysis performed by the requesting team, or other information
    - Reason: the reason may be self-evident from the description. the reason can be used to help triage the importance of implementing the detection
    - Exceptions: Under what conditions should an alert not be triggered?
    - Scope: The scope describes where the detection should be applied. The scope can also inform the detection engineer of the purpose of the detection, types of telemetry available, or limitations of the detection.
    - Evidence: Links to malware, logs, PCAP, or other data collected that can be used to create or test the detection.
  - Detection requirement sources refer to where the information used to create the requirement originated. 
    - Threat intelligence:  it is important to prioritize your efforts toward threats that you are likely to face in your environment.
    - Business security requirements: Organizations often have acceptable use policies that define how their devices should be used.
    - Red Team exercises: If their activity is not successfully detected, it indicates the need for improvements to detection systems.
    - SOC requests: SOC may start observing new threats before the DE team has identified the need for new detection. it is important to have a constant feedback loop between SOC analysts and detection engineers. important to define the process by which this feedback loop occurs.
    - Continuous activities: As part of continuous activities, such as monitoring and validation, the DE program will identify where their existing detections fall short as it pertains to their validation criteria. 
- Triage
  - Input: Detection requirement created during the previous phase
  - Output: Triaged and prioritized detection requirement
  - Using a first-in first-out queue or predefined priority is not preferable
  - depend upon several factors
    - Threat severity
      - impact of the threat if it is not detected.
      - operational environment can affect this rating of severity.
    - Organizational alignment
      - describes how a detection relates to the company or network it is protecting.
      - start by leveraging threat intelligence to identify external threats’ motivations, targets, capabilities, and infrastructure.
      - requested detection falls within the overlap of the external threats and what is being internally protected, it has organizational alignment.
    - Detection coverage
      - Understanding your current detection capabilities can inform the triage process.
      - analyze whether the request is an improvement on existing detections
    - Active exploits
      - Quickly protecting against newly identified active exploits may be one of the most visible ways to show the value of the DE team.
      - understanding the exploit and its impact is important
- Investigate
  - Input: Triaged detection requirement
  - Output: Detection of technical specifications and data engineering requirements (if applicable)
  - can be broken into four steps
    - Identify the data source
      -  identify the relevant data sources needed to satisfy the detection requirement.
      - understand the intent and scope of the detection, to identify the assets in scope.
      - This informs you of the specific type of data that will need to be operated on to produce the relevant detection, and therefore the teams that need to be engaged
      -  data source deficiencies will also be identified
    - Determine detection indicator types
      - Detection indicator types can be static, behavioral, statistical, or hybrid.
      - static indicators tend to be the easiest to implement,  low long-term value but high short-term tactical value
      - Behavioral indicators are more complex and can operate on multiple data entity types
    - Research
      - analysts need to understand the detection and classify it based on attacker goals and the associated tactics and techniques
      - this step will reveal whether similar tactic coverage already exists within the detection environment
    - Establish validation criteria
      - ideal circumstances, realistic data will always be available to determine whether a detection query runs as expected
      - Investigate phase involves sourcing or generating test data that can be used to validate the effectiveness of the detection being reviewed.
- Develop
  - Input: Detection of technical specifications
  - Output: Detection code
  - requires rigorous planning
  - New detections need to not only satisfy the requirements but must also integrate with the rest of the detections within the environment.
  - can be divided into three sub-processes
    - Design
      - plans the approach for implementing a new detection.
      - complex requirements, developers often need to devise strategies for collecting, transforming, and processing data from multiple data stores
    - Development
      - converts the designed solution into a rule or capability that can be run by the detection appliance
    - Unit testing
      - detection is executed against a test dataset to ensure the expected results are returned
- Test
  - validate the efficacy of your detection and reduce its noisiness before deploying it within a production environment.
  - should not be relegated to occurring only after development is complete.
  - Test-driven development is a software development technique that adapts well to this purpose.
  - Types of test data
    - Known bad: any telemetry that represents the adversary’s activity.
    - Known good: captured from benign activity within a clean environment.
  - ad hoc tests should keep the following goals in mind
    - Identify possible scenarios for false positives.
    - Identify potential for evading detection.
    - Identify possibly incomplete detections.
- Deploy
  - Input: Tested detection code
  - Output: Deployed detection code
  - useful method for representing the maturity stages of a detection
  - criteria for the experimental, test, and stable maturity stages:
    - Experimental
      - extensive testing on its performance in a real environment has not been tested
      - detection engineer should closely monitor the results to ensure that the rule works as expected
      - Other analysts, beyond the author, should not review alerts associated with experimental detections
    - Test
      - rule that is believed to be ready for a broader audience, the test stage can occur.
      - tag signals that all analysts should review the alerts from the detection
      - these alerts are lower fidelity and thereby may be of lower priority than alerts resulting from stable detections
    - Stable
      - Analysts should have high confidence in the accuracy of detections tagged as stable
      - if changes are needed based on false positives or negatives identified alongside the additional sources of events, a ticket should be submitted to the DE team
---
#### Threat Detection Engineering
- https://www.amazon.com/Practical-Threat-Detection-Engineering-hands/dp/1801076715