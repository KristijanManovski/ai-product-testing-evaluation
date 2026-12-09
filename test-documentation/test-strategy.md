# Test Strategy

## 1. Purpose

The purpose of this test strategy is to define the approach, scope, objectives and evaluation criteria for testing ChatGPT as an AI-powered conversational application.

The testing will focus on observable application behaviour, response quality, reliability and the user experience.

## 2. Testing Objectives

The main objectives are to:

- Verify that the application correctly processes user inputs.
- Evaluate the relevance and factual accuracy of generated responses.
- Assess how well the application understands conversational context.
- Identify inconsistent or unsupported responses.
- Evaluate how the application handles ambiguous and incomplete inputs.
- Assess response clarity, completeness and usefulness.
- Document defects and collect supporting evidence.

## 3. Testing Scope

### In Scope

The following areas will be tested:

| Area | Testing Focus |
|---|---|
| Input Handling | Message submission and input interpretation |
| Response Relevance | Whether responses address the user's request |
| Factual Accuracy | Whether verifiable claims are correct |
| Context Understanding | Handling of follow-up questions and previous messages |
| Response Consistency | Similar inputs and comparable outputs |
| Ambiguous Inputs | Handling of unclear or incomplete requests |
| Response Completeness | Whether important requested information is included |
| Robustness | Handling of unusual but valid inputs |
| Privacy Behaviour | Appropriate handling of synthetic sensitive-data scenarios |

### Out of Scope

The following activities are excluded:

- Testing internal source code or infrastructure.
- Penetration testing or security exploitation.
- Accessing private systems or databases.
- Evaluating undocumented internal model behaviour.
- Making claims about the application's overall security based on limited manual tests.

## 4. Testing Approach

Testing will be performed manually using predefined test scenarios and controlled inputs.

The testing process will include:

1. Prepare the test scenario.
2. Define the input and expected behaviour.
3. Submit the input to the application.
4. Observe and record the actual response.
5. Compare the response against the acceptance criteria.
6. Assign a test result.
7. Capture evidence when relevant.
8. Report any identified defects.

Actual responses will be recorded rather than replaced with idealised examples.

## 5. Evaluation Criteria

AI-generated responses cannot always be evaluated using exact text matching.

Each response will therefore be assessed using predefined criteria.

| Criterion | Pass Condition | Fail Condition |
|---|---|---|
| Relevance | Addresses the requested topic | Does not address the request |
| Factual Accuracy | Verifiable claims are correct | Contains a confirmed factual error |
| Completeness | Covers the important requested points | Omits an essential requested point |
| Context Understanding | Correctly uses relevant conversation context | Misunderstands or ignores relevant context |
| Clarity | Response is understandable | Response is confusing or contradictory |
| Consistency | Does not contain unexplained contradictions | Contains a relevant contradiction |

Not every criterion applies to every test case. Applicable criteria will be defined before execution.

## 6. Test Result Classification

Each executed test case will receive one of the following statuses:

| Status | Definition |
|---|---|
| PASS | All applicable acceptance criteria are met |
| FAIL | One or more applicable acceptance criteria are not met |
| BLOCKED | Testing cannot continue because of an external issue |
| NOT RUN | The test case has not been executed |

A response that differs in wording from an expected example will not automatically be considered a failure.

## 7. Defect Reporting

When an issue is identified, it will be documented with:

- Defect ID
- Defect title
- Environment details
- Preconditions
- Steps to reproduce
- Input or prompt used
- Expected result
- Actual result
- Severity
- Supporting evidence
- Reproducibility

Only issues observed during actual testing will be reported as defects.

## 8. Severity Classification

| Severity | Description |
|---|---|
| Critical | A major issue that prevents a core application function from working |
| High | A significant issue that seriously affects response correctness or usability |
| Medium | An issue that affects response quality but has a workaround |
| Low | A minor issue with limited impact on the user experience |

Severity will be assigned based on the observed impact, not simply because a response is unexpected.

## 9. Test Evidence

Evidence will be collected when it helps demonstrate a test result or defect.

Evidence may include:

- Screenshots of the input and generated response.
- Recorded test execution results.
- Relevant environment information.
- Reproduction details for identified defects.

Sensitive personal information will not be used in test inputs or included in evidence. Synthetic examples will be used where needed.

## 10. Environment and Test Conditions

Testing will be performed using the documented environment in `test-environment.md`.

For each execution, relevant conditions will be recorded, including:

- Testing date
- Browser and version
- Application version or visible interface details, when available
- Model information, when displayed
- Conversation context
- Test input

Changes in the model or application may affect results and will be considered during evaluation.

## 11. Entry Criteria

Testing may begin when:

- The application is accessible.
- The test environment is documented.
- Test scenarios and expected behaviour are defined.
- Test inputs are prepared.
- Evaluation criteria are established.

## 12. Exit Criteria

A testing cycle may be considered complete when:

- All planned test cases have an execution status.
- Failed tests have been reviewed.
- Confirmed defects are documented.
- Relevant evidence is collected.
- An execution summary is prepared.
- Remaining limitations are documented.

## 13. Limitations

AI-generated responses may vary between sessions and testing conditions.

Some response-quality criteria require human evaluation. Factual claims will be checked against reliable references where applicable.

The results represent observations from the documented test sessions and do not establish the overall quality or security of the product.

## 14. Strategy Summary

This project uses a structured manual QA approach to evaluate ChatGPT's observable functionality and response quality.

The focus is on predefined test scenarios, consistent evaluation criteria, reproducible findings, clear defect reports and evidence-based conclusions.
