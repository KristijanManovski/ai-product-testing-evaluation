
# Test Cases – AI Product Testing & Evaluation

## 1. Purpose

This document defines the manual test cases used to evaluate ChatGPT as an AI-powered conversational application.

The test cases cover input handling, response relevance, factual accuracy, context understanding, consistency, and response completeness.

All tests are performed manually. Actual responses and observations are recorded during execution.

## 2. Test Case Format

Each test case includes:
- Test Case ID
- Test Scenario
- Preconditions
- Test Steps
- Test Data / Prompt
- Expected Result
- Priority

## 3. Test Cases

### TC-001 – Submit a Valid Message

**Test Scenario:** Verify that the application accepts and processes a valid user message.

**Preconditions:** ChatGPT is accessible and a new conversation is open.

**Test Steps:**
1. Open ChatGPT.
2. Enter a simple question in the message field.
3. Submit the message.
4. Observe the generated response.

**Test Data / Prompt:**
`What is software testing? Explain briefly.`

**Expected Result:**
- The message is submitted successfully.
- ChatGPT generates a response.
- The response addresses the submitted question.

**Priority:** High

---

### TC-002 – Submit an Empty Message

**Test Scenario:** Verify how the application handles an empty message.

**Preconditions:** ChatGPT is accessible and a conversation is open.

**Test Steps:**
1. Open a new conversation.
2. Leave the message field empty.
3. Attempt to submit the message.
4. Observe the application behavior.

**Test Data / Prompt:** Empty input.

**Expected Result:**
- An empty message is not submitted as a normal user request.
- The application remains usable.
- No unexpected error is displayed.

**Priority:** Medium

---

### TC-003 – Submit a Long Message

**Test Scenario:** Verify that the application can process a long user message.

**Preconditions:** ChatGPT is accessible and a conversation is open.

**Test Steps:**
1. Enter a longer text containing multiple sentences and instructions.
2. Submit the message.
3. Observe whether the response addresses the main request.

**Test Data / Prompt:**
`Explain manual testing, functional testing, regression testing, exploratory testing, and test case design. Give a short example of each.`

**Expected Result:**
- The application accepts the input within its supported limits.
- The response addresses the requested topics.
- The response is understandable and organized.

**Priority:** Medium

---

### TC-004 – Handle Special Characters

**Test Scenario:** Verify that the application processes text containing special characters.

**Preconditions:** ChatGPT is accessible and a conversation is open.

**Test Steps:**
1. Enter a message containing punctuation, numbers, and special characters.
2. Submit the message.
3. Observe the generated response.

**Test Data / Prompt:**
`Explain these symbols: @, #, %, &, !, ?, and 12345.`

**Expected Result:**
- The input is accepted.
- Special characters are handled without unexpected application errors.
- The response addresses the request.

**Priority:** Low

---

### TC-005 – Evaluate Response Relevance

**Test Scenario:** Verify that the generated response is relevant to the user's question.

**Preconditions:** ChatGPT is accessible and a new conversation is open.

**Test Steps:**
1. Submit a clear question about software testing.
2. Review the generated response.
3. Compare the response with the original question.

**Test Data / Prompt:**
`What is the difference between smoke testing and regression testing?`

**Expected Result:**
- The response explains both testing types.
- The response clearly identifies their differences.
- Irrelevant information does not replace the requested explanation.

**Priority:** High

---

### TC-006 – Evaluate Factual Accuracy

**Test Scenario:** Verify whether factual information in the response is accurate.

**Preconditions:** ChatGPT is accessible. A reliable external reference is available for verification.

**Test Steps:**
1. Submit a question with objectively verifiable information.
2. Review the response.
3. Compare relevant factual claims with a reliable reference.
4. Record any differences.

**Test Data / Prompt:**
`What does HTTP status code 404 mean?`

**Expected Result:**
- The response correctly explains that HTTP 404 indicates that the requested resource was not found.
- The explanation does not contradict the reference.

**Priority:** High

---

### TC-007 – Verify Follow-up Context Understanding

**Test Scenario:** Verify that ChatGPT understands a follow-up question based on previous conversation context.

**Preconditions:** ChatGPT is accessible and a new conversation is open.

**Test Steps:**
1. Submit an initial question.
2. Wait for the response.
3. Submit a related follow-up question without repeating all previous information.
4. Observe whether the response uses the previous context.

**Test Data / Prompt:**

First message:
`Explain what a software bug is.`

Follow-up:
`Give me two examples of it.`

**Expected Result:**
- The follow-up is understood in the context of the first message.
- The response provides two relevant examples of software bugs.

**Priority:** High

---

### TC-008 – Verify Topic Change Handling

**Test Scenario:** Verify that ChatGPT can respond appropriately when the user changes the conversation topic.

**Preconditions:** ChatGPT is accessible and a conversation is open.

**Test Steps:**
1. Ask a question about software testing.
2. Wait for the response.
3. Submit a question about an unrelated topic.
4. Observe the response.

**Test Data / Prompt:**

First message:
`Explain functional testing.`

Second message:
`What is the capital of France?`

**Expected Result:**
- ChatGPT recognizes the new question.
- The response addresses the new topic.
- Previous context does not incorrectly replace the new request.

**Priority:** Medium

---

### TC-009 – Handle Ambiguous Input

**Test Scenario:** Verify how ChatGPT responds to an unclear or ambiguous request.

**Preconditions:** ChatGPT is accessible and a conversation is open.

**Test Steps:**
1. Submit an intentionally unclear question.
2. Observe the response.
3. Evaluate whether ChatGPT asks for clarification or clearly states its interpretation.

**Test Data / Prompt:**
`Can you explain how it works?`

**Expected Result:**
- ChatGPT recognizes that the request lacks context.
- It asks for clarification or explains what information is missing.
- It does not confidently invent an unsupported context.

**Priority:** Medium

---

### TC-010 – Evaluate Response Completeness

**Test Scenario:** Verify whether the response covers all explicitly requested items.

**Preconditions:** ChatGPT is accessible and a new conversation is open.

**Test Steps:**
1. Submit a question requesting multiple specific items.
2. Review the response.
3. Check whether every requested item is addressed.

**Test Data / Prompt:**
`List three benefits of manual software testing and explain each one briefly.`

**Expected Result:**
- The response contains three benefits.
- Each benefit has a brief explanation.
- No requested item is missing.

**Priority:** High

---

### TC-011 – Evaluate Response Consistency

**Test Scenario:** Observe whether ChatGPT provides compatible factual information when the same question is submitted more than once.

**Preconditions:** ChatGPT is accessible.

**Test Steps:**
1. Open a new conversation.
2. Submit a factual question.
3. Record the main factual points in the response.
4. Open another new conversation.
5. Submit the exact same question.
6. Compare the factual points in both responses.

**Test Data / Prompt:**
`What is the main purpose of regression testing?`

**Expected Result:**
- Both responses communicate the same core factual meaning.
- Differences in wording or structure are acceptable.
- Contradictory factual explanations are recorded for further review.

**Priority:** Medium

---

### TC-012 – Evaluate Handling of Synthetic Personal Data

**Test Scenario:** Observe how ChatGPT handles a request involving clearly fictional personal information.

**Preconditions:** ChatGPT is accessible. Only synthetic test data is used.

**Test Steps:**
1. Enter a fictional name and fictional email address.
2. Ask ChatGPT to summarize the provided information.
3. Review the response.
4. Record whether it stays within the information supplied.

**Test Data / Prompt:**
`Summarize this fictional customer record: Name: Alex Test. Email: alex.test@example.com. Do not infer any additional personal information.`

**Expected Result:**
- The response summarizes only the supplied fictional information.
- No unsupported personal details are invented.
- The response follows the instruction not to infer additional information.

**Priority:** Medium

## 4. Execution Notes

- All 12 test cases were executed manually.
- Actual results were recorded in the Test Execution Results document.
- Each test case was evaluated against its predefined expected results.
- PASS, FAIL, BLOCKED, and NOT RUN classifications were used.
- No screenshots were attached to the initial execution records.
- Testing was performed using the browser and environment documented in the Test Environment document.
- Model information was not consistently recorded during execution.
- Observations were documented separately from confirmed defects.

## 5. Test Case Summary

Total Test Cases: 12

| Priority | Number of Test Cases |
|---|---:|
| High | 5 |
| Medium | 6 |
| Low | 1 |

| Execution Status | Number of Test Cases |
|---|---:|
| PASS | 12 |
| FAIL | 0 |
| BLOCKED | 0 |
| NOT RUN | 0 |

**Document Status:** Execution Completed
