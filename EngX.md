# Code analyzing tools

- SonarCube
- [Fortify](https://www.microfocus.com/portfolio/application-security) is a static code analyzer that performs automated security testing
- [Codacy](https://www.codacy.com/)
- Arachni, w3af, Skipfish, OWASP ZAP - Dynamic Application Security Testing (DAST) tools
- For automated security testing, EPAM utilizes the Carrier Platform
- Automation of findings from manual security testing is performed using the Vividus framework


# Code Review

- Peer review - teammate reviews MR.
- Specialist's review - review of a specialist who has specific skills and in-depth knowledge in a particular area, usually this specialist is not part of a dev team.
- Instant review - allows several team members to review code simultaneously. It is usually conducted as pair programming: when two team members write code and review it line by line.

## References

[Code review practices from google](https://google.github.io/eng-practices/)

## Developers' Checklist

- My code contains changes for only one issue
- My code compiles (e.g., linting passed, tests are passed, quality gates are passed).
- My code has been developer-tested and includes unit tests.
- My code is well-documented.
- My code is tidy (I paid attention to indentation and line length, and I avoided commented-out code, spelling mistakes, etc.)
- I have eliminated unused imports and code editor warnings.
- My code follows my team’s established coding standards.
- There are no hardcoded, development-only details still in the code.
- I considered performance and security.
- No code can be replaced with calls to external reusable components or library functions.


## Reviewers' Checklist

### Functional Correctness/Business Logic

New changes should not break the existing business logic, and the code author should implement all requested behaviors.

### Structural Correctness/Design

When it comes to implementation, the main task of the reviewer is to think whether the code:

Handles enough edge cases
Could be shorter or faster
Could be safer
Could be replaced with a more effective functional equivalent

In addition, the reviewer should also ensure that:

Appropriate patterns are used for solving the problem
Redundancies are eliminated
Dependencies introduced by the code change are needed or worthwhile
All other "clean code" principles are followed

### Readability/Complexity

This area covers your reading experience as a reviewer. There are certain questions you should ask:

Am I able to grasp the concepts in a reasonable amount of time?
Is the flow logical, and are the variables and the method names easy to follow?
Am I able to keep track through multiple files or functions?
Is there any inconsistent naming that is confusing?
Is the code consistent with the project in terms of style, API conventions, etc.?
Does this code have TODO comments?

### Test Correctness

As a reviewer, to check maintainability and tests, you should:

Read the tests. If there are no tests, but there should be, ask the author to write them. While truly untestable features are rare, untested implementations of features are unfortunately common.
Check the tests themselves. Are they covering edge cases? Are they readable? Does the code change lower overall test coverage?
Think of ways the code could break and check if they are handled. Does the change request introduce the risk of breaking test code, staging stacks, or integration tests? Specific things to look for are changes in artifact layout/structure and removal of test utilities or path changes in configuration.
Verify consistency. Style standards for tests are often different from the core code, but they are still important.
Check if there is enough documentation or if the test covers all use cases of business logic.
 Non-Functional Hidden Implications
Identifying hidden implications is an important part of review. You should:

Verify that the code does not have security vulnerabilities. For example, API endpoints should perform appropriate authorization, and authentication should be consistent with the rest of the codebase.
Check for other common weaknesses, like weak configuration, malicious user input, missing log events, etc.
When in doubt, you can refer a change request to an application security expert, if possible, and check OWASP recommendations.

Other examples of potential problems are:

Unobvious/uncounted behaviors of implementation methods
Use of standards and features not supported in required systems/browsers
Use of libraries with license types that are not permitted on the project

# QA

## Recommended Test Case Management Tools

- Zephyr for Jira
- Rally
- Azure DevOps
- Test Rail
- Jama
- QaSpace (used by EPAM Systems, Inc)

## Performance Testing

- Stress testing checks an application under extreme workloads to see how it handles high traffic or data processing. It helps identify the breaking point of an application.
- Load testing verifies an application’s ability to perform under anticipated user loads.
- Endurance testing checks whether software can handle the expected load over a long period of time.
- Volume testing checks a software application’s performance under varying database volumes.
- Scalability testing determines how effectively an application scales up to support an increase in user load. Scalability testing helps your team plan capacity additions to a software system.
- Spike testing checks the software’s reaction to sudden large spikes in the load generated by users.

# Security Tools

- Vault by HashiCorp is a tool for securely persisting credentials or crucial data, such as API keys, passwords, certificates, etc
- KeePass Password Safe - open source password manager, which helps you to manage your passwords in a secure way
- LastPass, password manager, saves your passwords and gives you secure access from every computer and mobile device
- SIEM tools aggregate and analyze data from multiple systems to catch abnormal behavior or potential cyberattacks. They provide a powerful threat detection method, real-time reporting, and long-term security logs and events analytics
- Luminate is a Software-Defined Perimeter tool used for protecting web applications in EPAM-related projects
- FileStorage solution provides enterprise-level file storage/distribution service with first-class security features that include malware scanning and a unique system of data sanitization (powered by OPSWAT Metadefender Core). Don’t forget to apply antivirus protection for any files uploaded to an application

Offline password manager with cloud sync option (Onedrive)