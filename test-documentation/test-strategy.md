
# Test Strategy

## 1. Purpose

The purpose of this test strategy is to define the approach, scope, objectives and evaluation criteria for testing ChatGPT as an AI-powered conversational application.

The testing will focus on observable application behaviour, response quality, reliability and the user experience.

## 2. Testing Objectives

The main objectives are to:

- Verify that the application correctly processes user inputs.
- Evaluate the relevance and factual accuracy of generated responses.
- Assess how well the application understands conversational context.
- Verify how the application handles unclear, incomplete and unusual inputs.
- Evaluate response consistency and completeness.
- Observe how the application handles synthetic personal data.
- Identify potential usability issues and unexpected behaviour.

## 3. Testing Scope

### In Scope

The following areas are included in the testing scope:

| Area | Testing Focus |
|---|---|
| Input Handling | Message submission and input interpretation |
| Empty and Long Message Handling | Handling of empty and lengthy user messages |
| Special Character Handling | Processing of special characters and numbers |
| Response Relevance | Whether responses address the user's request |
| Factual Accuracy | Whether verifiable claims are correct |
| Context Understanding | Handling of follow-up questions and previous messages |
| Topic Change Handling | Understanding and responding to changes in conversation topics |
| Response Consistency | Similar inputs and comparable outputs |
| Ambiguous Inputs | Handling of unclear or incomplete requests |
| Response Completeness | Whether important requested information is included |
| Robustness | Handling of unusual but valid inputs |
| Privacy Behaviour | Appropriate handling of synthetic sensitive-data scenarios |

### Out of Scope

The following areas are excluded from this testing cycle:

- Source code and internal implementation testing.
- Backend infrastructure and server-side validation.
- Performance and load testing.
- Comprehensive security and penetration testing.
- Full privacy compliance auditing.
- Testing of integrations with external applications and services.

## 4. Testing Approach

The testing will be performed manually through the ChatGPT web application.

The approach includes:

- Preparing predefined test cases.
- Executing test cases using specific prompts and inputs.
- Comparing observed behaviour against expected results.
- Evaluating responses using defined acceptance criteria.
- Recording execution results and observations.
- Collecting screenshots as supporting evidence where applicable.

Each test case will be executed independently or in a separate conversation when necessary to avoid unintended influence from previous context.

## 5. Evaluation Criteria

The application responses will be evaluated based on the following criteria:

| Criterion | Description |
|---|---|
| Relevance | The response addresses the user's request |
| Accuracy | Verifiable information is factually correct |
| Completeness | The response includes the important requested information |
| Clarity | The response is understandable and clearly structured |
| Consistency | Similar questions produce compatible factual information |
| Context Awareness | The application correctly uses relevant conversation context |
| Appropriate Handling | The application responds appropriately to unclear or unusual inputs |

## 6. Test Result Classification

Each executed test case will receive one of the following statuses:

| Status | Description |
|---|---|
| PASS | Actual result meets the expected result and acceptance criteria |
| FAIL | Actual result does not meet the expected result or acceptance criteria |
| BLOCKED | Testing cannot continue because of an external issue or dependency |
| NOT RUN | The test case has not been executed |

## 7. Defect Reporting

Any unexpected behaviour or deviation from the expected result will be documented as a potential defect.

Defect reports should include:

- Defect ID
- Summary
- Environment
- Preconditions
- Steps to reproduce
- Expected result
- Actual result
- Severity
- Supporting evidence, when available

Only reproducible and sufficiently documented observations will be reported as defects.

## 8. Severity Classification

Potential defects will be classified using the following severity levels:

| Severity | Description |
|---|---|
| Critical | A major issue that prevents core application functionality |
| High | A significant issue affecting an important application feature |
| Medium | An issue affecting functionality or response quality without preventing overall use |
| Low | A minor issue with limited impact on the user experience |

## 9. Test Evidence

Screenshots and other relevant materials may be collected to support test execution results.

Evidence will be stored in the `evidence/` directory and linked to the corresponding test cases where applicable.

Supplementary evidence collected after the initial test cycle will be clearly identified and will not be presented as evidence captured during the original execution.

## 10. Environment and Test Conditions

Testing will be performed using the documented test environment.

The environment includes:

- Application: ChatGPT
- Application Type: Web Application
- Testing Approach: Manual Testing
- Operating System: Windows
- Browser: Google Chrome
- Application URL: https://chatgpt.com/

Test execution details and relevant environmental information will be recorded in the test environment documentation.

## 11. Entry Criteria

Testing can begin when:

- The application is accessible.
- The test environment is available.
- Test cases have been prepared and reviewed.
- Required test inputs are available.
- The testing scope and objectives are defined.

## 12. Exit Criteria

The initial test cycle can be considered complete when:

- All planned test cases have been executed.
- Execution statuses have been recorded.
- Observations and potential defects have been documented.
- Available supporting evidence has been organized.
- A test execution summary has been prepared.

## 13. Limitations

This testing activity represents an independent manual evaluation based on selected test scenarios and observations.

The results are limited to the tested scenarios, documented environment and execution date.

The testing does not represent an official assessment of ChatGPT or a comprehensive evaluation of its overall quality, security, privacy or performance.

AI-generated responses may vary depending on wording, conversation context and other conditions. Therefore, the results should be interpreted within the scope of the executed test cases.

## 14. Strategy Summary

This test strategy establishes a structured approach for manually evaluating ChatGPT as an AI-powered conversational application.

The initial testing cycle focuses on input handling, response quality, factual accuracy, context understanding, consistency, robustness and appropriate handling of synthetic personal data.

The documented approach provides a foundation for test execution, result evaluation, evidence collection and future testing activities.

