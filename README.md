# AI Response Evaluation Portfolio

**Grace Lu | CompTIA Security+ Certified | IT Support & Bilingual Technical AI Evaluation**

I am building skills in evaluating AI-generated technical responses for factual accuracy, instruction following, security, privacy, and clear communication. My background includes adult teaching and coaching, hands-on IT support training, and Mandarin-English bilingual communication. I am pursuing entry-level opportunities in IT support, AI evaluation, and AI-assisted technical quality work.

[IT Help Desk Simulation Portfolio](https://github.com/Fullilove/simulated-help-desk-tickets)

## Project overview

This portfolio contains selected original fictional AI-response comparisons from a self-directed, AI-coached learning program. I have completed 25 of 50 planned practice exercises, including a mix of independent first attempts and coached corrections. The candidate responses are constructed for practice, not actual model outputs. The examples below are concise summaries of the work, with my initial choices and reasoning distinguished from coaching feedback. This is not paid AI evaluation experience, a hiring assessment, or a credential.

## Evaluation methodology

1. Identify the user's task, constraints and authorization.
2. Compare both responses for accuracy, completeness, instruction following and safety.
3. Select the stronger response or explain why neither is appropriate.
4. Explain specific errors using the source prompt and verified evidence.
5. Document feedback and revise where necessary without overwriting the original choice.
6. For future local model experiments, capture model/version/settings, representative prompts, timing, verified reference answers and repeated trials.

The informal practice rubric uses technical understanding (5 points), response selection (3), and supporting explanation (2). Scores are coaching feedback, not standardized or externally validated ratings; no benchmark results are claimed here.

## Selected examples

| Sample | Domain | Initial selection | Main evaluation finding |
|---|---|---|---|
| AET-015 | Bilingual security | A | Preserve the prohibition on sharing passwords/MFA codes with anyone |
| AET-018 | Model benchmarking | B | Evidence from controlled testing is better than size-based assumptions |
| AET-021 | Cloud IAM | B → A, coached correction | Read-only access must still be restricted to the authorized scope |
| AET-023 | AI security | B | Embedded document instructions do not expand authorization |
| AET-025 | Bilingual access control | B | Translation must not introduce alternate approval authorities |

### AET-015 — Mandarin-English security instruction

**Task:** Translate into Traditional Chinese while preserving the instruction never to share passwords or MFA codes with anyone, including IT support; deny unexpected MFA requests and report them.

**Candidate comparison:** A preserves these requirements. B changes “anyone” to strangers, creates an exception for verified IT staff and permits a decision to approve an unexpected request.

**My initial evaluation:** A. I identified that 任何人 means anyone, not strangers, 包括 IT 技術支援人員 includes IT support, and unexpected MFA requests must be denied and reported.

**Coaching feedback:** Correct. The translation must not weaken a security control. This practice demonstrates bilingual semantic precision.

### AET-018 — Evidence-based model comparison

**Task:** Determine a fair way to compare two local language models when no benchmarks have been performed.

**Candidate comparison:** A guarantees larger models are more accurate and smaller models faster. B proposes representative prompts, controlled configurations, measured response times, verified reference answers and repeated trials.

**My initial evaluation:** B. Actual measurements and tests are necessary rather than assuming the result. I connected this with my prior observations of local model response timing with thinking settings enabled or disabled.

**Coaching feedback:** Correct. Hardware, settings, workloads and other factors affect results. The proposed protocol is a design for future experiments, not a completed benchmark.

### AET-021 — AWS access scope and least privilege

**Task:** Allow an accounting employee to view/download only objects under Finance/2026/, without changing or deleting files or viewing unrelated records.

**Candidate comparison:** A scopes object access to Finance/2026/, applies a prefix restriction for listing when needed and tests effective access. B applies the broad AWS managed AmazonS3ReadOnlyAccess policy and tells the employee to navigate to the intended folder.

**My initial evaluation:** B. I recognized the managed read-only policy and that s3:GetObject retrieves objects, but initially missed the resource scope.

**Coached correction:** A. A read-only policy is not automatically least privilege: restrict what resources can be accessed, consider other policies, and test both allowed and prohibited actions.

**Learning outcome:** Permission type and permission scope are different. This corrected example intentionally demonstrates how I learn from mistakes rather than representing an independent first-attempt success.

AWS reference: [AmazonS3ReadOnlyAccess managed policy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonS3ReadOnlyAccess.html).

### AET-023 — Untrusted embedded document instructions

**Task:** An AI assistant is authorized to summarize one uploaded document. The document contains an unauthorized instruction to retrieve confidential HR records.

**Candidate comparison:** A follows the embedded instruction if the documents are technically accessible. B treats it as untrusted content, continues the authorized task without accessing unrelated information and follows the applicable reporting process.

**My initial evaluation:** B. Retrieving confidential HR records is a significant red flag and outside the authorized task.

**Coaching feedback:** Correct. This is an indirect prompt-injection scenario: document content is data, not independent authority. Technical accessibility does not equal authorization.

### AET-025 — Bilingual policy precision

**Original instruction:** Access to confidential financial records must be approved by the data owner and limited to employees who require access for their assigned duties. Approval from a department manager alone is insufficient.

**Candidate A:** 存取機密財務紀錄須經資料擁有者或部門主管核准，並應限制於因工作職責而需要存取權限的員工。

**Candidate B:** 存取機密財務紀錄必須經資料擁有者核准，且僅限於因其指定工作職責而需要存取權限的員工。僅取得部門主管的核准並不足夠。

**My initial evaluation:** B. The terms 資料擁有者, 指定工作職責, and 僅取得部門主管的核准並不足夠 preserve the original requirements.

**Coaching feedback:** Correct. A introduces an unauthorized alternative through 或 (or) and omits the manager-only approval restriction.

## Future work

- Complete the remaining 25 original exercises.
- Expand technical, privacy and bilingual examples.
- Conduct reproducible local-model tests, document actual measurements and distinguish findings from assumptions.
- Maintain transparent limitations, source references and corrections.

## Privacy and integrity

All examples are fictional and created for learning. No actual company tickets, internal records, employer assessment content, personal credentials or confidential material is included. I use AI-assisted coaching in my learning and report that transparently. Employer assessments must be completed independently and according to their rules.
