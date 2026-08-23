# Suspension Criteria Workflow in Software Testing

This diagram shows the test suspension and resumption process in software testing. It explains when testing should be paused and when it should be resumed or completed.

![alt text](image-9.png)

* **Define Suspension Criteria:** Before testing starts, conditions are defined that determine when testing should be paused (e.g., critical bugs, environment failure).
* **Execute Test Cases:** Test cases are run as part of the normal testing process.
* **Suspension Criteria Met?** – A decision point checks whether the defined suspension conditions have occurred.
No -> Loop back to Execute Test Cases (testing continues normally).
Yes -> Move to Suspend the Testing (testing is halted due to blocking issues)
* **Developer Fix the Fail Cases?:** A decision point checking whether developers have resolved the defects that triggered suspension.
No -> Loop back to Suspend the Testing (testing remains paused).
Yes -> Loop back to Execute Test Cases (testing resumes).
* **Finish the Testing:** Reached only when suspension criteria are never triggered, meaning testing is completed successfully without blocking issues.