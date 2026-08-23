# Test Strategy and Test Planning

## 1. Test Strategy

Test strategy is a high level plan consisting of principles that guide the overall software testing process.  
It is done at a organisation level.  

It provides a structure approach to the entire QA team, guiding them towards achievtng testing
objectives in the most efficient way.

## Why Test Strategy?

1. To make sure that all purposes are covered entirely and understood by all stakeholders
2. To support quality assurance with respect to planning of resorces, language, test, roles and responsibilities etc.

### Test Strategy document

It is a well described document in software which defines the exact software testing objectives of software application

* **Components of Test Strategy**
  * Scope & Overview  
  * Testing methodology
  * Testing environment  
  * Testing tools  
  * Risk analysis  
  * Review and approvals  

## 2. Test Plan

A test plan is a project-level document that defines what will be tested, how testing will be conducted, and who will perform the testing. It serves as a blueprint for the QA team.

* Prepared by the Test Manager before testing begins
* Guides and coordinates all testing activities
* Shared with stakeholders like BAs, PMs, and the Development Team 


### Types of Test Plan

There are three main types of test plans, each focusing on different levels and aspects of testing:

![alt text](image-7.png)

* **Master Test Plan:** Defines the overall testing approach for the entire project, including scope, strategy, resources, schedule, and test deliverables.
* **Specific Test Plan:** Describes detailed test planning for a particular feature, module, or testing type with focused test objectives and cases.
* **Phase Test Plan:** Defines the testing activities for a specific phase of the testing lifecycle such as system testing, integration testing, or user acceptance testing.

### Test Planning Process

Below are the eight steps that can be followed to write a test plan:

![alt text](image-8.png)

* **Analyze the Product:** Study the product requirements to understand its features, functionality, and user expectations before planning testing activities.
* **Design Test Strategy:** Define the overall testing approach including testing types, tools, resources, and testing methods.
* **Design Test Objectives:** Identify what needs to be tested and define the goals that should be achieved through testing.
* **Design Test Criteria:** Set entry and exit conditions to decide when testing can start and when it is considered complete.
* **Resource Planning:** Identify and allocate required resources such as testers, tools, devices, and environments for testing.
* **Plan Test Environment:** Set up the required hardware, software, and network configuration needed to execute test cases.
* **Schedule & Estimation:** Define the timeline for testing activities and estimate the effort required for completion.
* **Determine Test Deliverables:** Identify all documents and reports to be produced such as test cases, defect reports, and test summary reports.

### Components and Attributes of Test Plan

A standard test plan typically includes the following components:

1. **Objective** : It speaks about the aim of writing the test plan. we can mention which model is used and what process is used
2. **Scope**: Here we mention features which need to be tested and features which need not to be tested.
3. **Test methodology**: Based on type of application , we decide what type of testing needs to be done.
    * Web based application
    * Client server application
    * Stand-alone application\

4. **Test approach** : It explains how we test the application. several approaches are:
    * Writing test cases
    * Writing test scenarios
    * Writing test cases and test scenarios
    * Writing the flowchart

5. **Assumption**: While writing test plan, team will assume few aspects:
    * Assumption from resource point of view
    * Assumption from technology pov
    * Assumption from development pov
    * Assumption from knowledge pov
    * Assumption from supporting documents pov

6. **Risk** : When assumption fails, we will be in Risk, to overcome it, we have a Backup plan.

7. **Backup plan/Mitigation Plan**: If assumption fails, will lead to 100% risk, by having a Backup plan we can reduce risk to 20%. Example: Let's say 3 TE's are working on a project, due to some reasons, 1 TE quits job suddenly. Now the team is at risk as we are supposed to finish the project in a given deadline. To overcome this risk, we will initially assign a secondary TE, so that they can act as a Backup and ensure software is tested in a given timeline before it is released to the customer.

8. **Roles & Responsibilities of a Test Engineer** :
    * Understand customer requirement  
    * Write Test scenarios & Test cases  
    * Conduct Brainstorming meeting for better test case coverage & get test cases reviewed
    * Always do optimised testing  
    * Conduct Smoke. Functional, Integration, System, ad hoc testing etc  
    * Perform Test case execution  
    * Log the defect to the defect tracking tool  
    * Give Knowledge Transfer to other team members  

9. **Scheduling**: In this section, we mention the start and end date or each and every testing activity

10. **Defect Tracking**: As soon as TE finds any defect, he will login to the Defect tracking tool and log the defect, generate a defect port, and a unique id will be created. TE will communicate this defect to the developer and the
developer will fix the defect and give it back to TE. TE will retest to check if the defect is really fixed or not. If the defect is fixed, TE will close the defect. This process is called Defect Tracking.

11. **Test environment**: It is an environment configured for testing, where in TE will test the application by executing the test cases. Test environment consists of hardware, software, database, OS, CPU etc details.

12. **Entry & Exit criteria**: These are the set of conditions that should be met in order to start and end the project. It is also the key attribute of Test plan.
    * **Functional Testing**:  
        * Entry criteria:  
            * Coding should be done
            * WBT should be done
            * Software should be installed
            * Smoke testing should be done
            * Functional Test scenarios & Test cases should be ready
        * Exit criteria:
            * Based on number of test cases executed, test case pass% should be 85%
            * Based on number of defects found: There should be no blocker defects. Critical defects should not be more than 20%. Major defects should not be more than 50%. Minor defects should not be more than 80%
    * **Integration Testing**:
        * Entry Criteria:
            * It should match exit criteria of functional testing
            * Functional test scenarios & Test cases should be ready
            * Resource should be ready
        * Exit criteria:
            * Based on number of test cases executed, test case pass% should be 95%
            * Based on number of defects found, there should be no blocker and critical defects
            * Major defects should not be more than 20%
            * Minor defects should not be more than 40%
    * **System Testing**:
        * Entry Criteria:
            * It should match exit criteria of Integration Testing
            * Integration Test scenario Test cases should be ready
            * Resource should be present
        * Exit criteria:
            * Based on number of test cases executed, test case pass% should be 99%
            * Based on number of defects there should be no blocker, critical defects
            * Major defects should not be more than 10%
            * Minor defects should not be more than 20%

13. **Test Automation**: Here we mention which automation tool we use on a project, which features to be tested and which need not be tested, which automation framework we use.  

14. **Test Deliverables**: These are the outcomes of the Testing team. This section contains what we are going to give to customers by the end of the project.
The document includes — Test plan document, Test scenario & Test case document, Traceability matrix
document, Test execution report document, Defect report document, Release notes, Graphs & metrics  

**Question** - **What do you mean by Release notes?**  
Answer - These are the set of documents given to the customer along with software which is signed off by the Test manager.
Release notes consist of — List of Pending and open defects, List of defects fixed in current release found
in previous release, platform on which software is tested, platform on which software is not tested, list
of features added, deleted, modified, procedure to install the software, version of software.

15. **Templates**: Here, we mention all the empty templates which will be used in future by TE's.  
Templates include — Test case template, Test case review template, Traceability matrix template, Test
case execution template, Defect report template, Test plan template.

### Roles and Responsibilities in Test Plan

* **Test Manager / Test Lead:** Prepares and manages the test plan, defines strategy, scope, and ensures proper allocation of resources and timelines.
* **Test Engineer / QA Tester:** Executes test cases, reports defects, and verifies fixes to ensure the application meets quality standards.
* **Business Analyst:** Provides detailed requirements and helps design test scenarios based on business needs and user expectations.
* **Developer:** Fixes reported defects, supports testers in resolving technical issues, and performs unit testing before release.
* **Project Manager:** Monitors project progress, coordinates between teams, and ensures timely delivery within scope and schedule.
* **Client / Stakeholder:** Reviews and approves the test plan and validates the product during UAT to ensure it meets business requirements.

### Best Practices

* **Understand Requirements:** Clearly analyze functional and non-functional needs with stakeholder input.
* **Define Objectives and Scope:** Specify testing goals and clearly mark in-scope and out-of-scope areas.
* **Develop a Test Strategy:** Choose appropriate testing types, techniques, and tools.
* **Create Strong Test Cases:** Cover all major scenarios and maintain requirement traceability.
* **Prepare Test Environment:** Ensure proper setup that mirrors production.
* **Plan Data and Reporting:** Use realistic test data and establish clear reporting and defect tracking processes.
