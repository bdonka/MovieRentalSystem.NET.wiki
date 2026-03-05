# Rules of Cooperation

This page defines the rules for collaboration during the mentoring project.  
The goal is to maintain clear communication, encourage independent problem-solving, and keep all relevant knowledge documented inside the repository.

## 1. Issue Closure Policy

Every GitHub Issue must have a **clear resolution before being closed**.

An issue can only be closed if **one of the following conditions is met**:

### 1. Pull Request Associated with the Issue

A Pull Request addressing the issue has been created and **merged into the main branch**.

The Pull Request must reference the issue using GitHub linking syntax.

### 2. Written Confirmation in the Issue

If the issue does not require code changes, it must contain a **written explanation** in the comments describing:

- what actions were taken
- why the issue is considered resolved
- any important conclusions or decisions

Closing issues without meeting any of these conditions is **not allowed**.

## 2. Problem-Solving Workflow

When encountering a problem during implementation, the student must follow the escalation process below.

### Step 1 — Use LLM Assistance

The student should first attempt to solve the problem using a Large Language Model (LLM), such as:

- ChatGPT
- GitHub Copilot Chat
- Claude
- similar tools

The goal is to quickly explore explanations, debugging strategies, or implementation ideas.

### Step 2 — Perform Independent Research

If the problem cannot be solved using LLM assistance, the student should perform independent research, including:

- Google search
- official documentation
- StackOverflow
- GitHub discussions or issues

This step ensures the student develops the ability to **find reliable technical information independently**.

### Step 3 — Create a Sub-Issue

If the problem or question remains unresolved after the previous steps, a **sub-issue must be created**.

Sub-issues are used for:

- technical problems
- additional questions
- clarification requests
- architectural or implementation doubts

## 3. Sub-Issue Requirements

Each sub-issue must contain a **detailed description** including:

- reference to the **parent issue**
- a clear explanation of the **problem or question**
- what has already been attempted
- links to documentation or resources consulted
- relevant error messages
- code snippets if applicable
- logs or screenshots when helpful

The goal is to make the problem **clear and reproducible** without additional clarification.

## 4. Communication Policy

Once a sub-issue is created:

- **all communication should happen directly inside the sub-issue**
- discussion should remain **public and documented**

This ensures that:

- knowledge is preserved in the repository
- solutions are visible for future reference

## 5. Direct Communication

Direct communication with the mentor (e.g., call, meeting, chat) will be scheduled **only when necessary**, for example when:

- the issue requires real-time debugging
- the problem is too complex to explain efficiently in text
- architectural discussion is required

In such cases, the discussion outcome should still be **summarized in the sub-issue comments**.

## 6. Quality of Questions

Questions should always include context and prior investigation.

Low-effort questions such as:

> "It doesn't work."

are not acceptable.

Instead, the question should describe:

- expected behavior
- actual behavior
- steps already attempted
- relevant errors or logs

## 7. Documentation Culture

Whenever solving a problem leads to useful insights, the student should consider:

- adding comments in code
- updating project documentation
- summarizing conclusions in the issue discussion

This ensures knowledge remains **inside the repository and accessible in the future**.
