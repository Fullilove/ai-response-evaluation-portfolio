# AI Response Evaluation Portfolio

**Grace Lu | CompTIA Security+ Certified | IT Support & Bilingual Technical AI Evaluation**

I practice evaluating AI-generated technical responses for factual accuracy, instruction following, security, privacy, and clear communication. My background includes adult teaching and coaching, hands-on IT support training, and Mandarin-English bilingual communication. I am pursuing entry-level opportunities in IT support, AI evaluation, and AI-assisted technical quality work.

[IT Help Desk Simulation Portfolio](https://github.com/Fullilove/simulated-help-desk-tickets)

## Project overview

This portfolio contains selected original fictional AI-response comparisons from a self-directed, AI-coached learning program. As of December 29, 2026, I have completed all 50 planned text-based AI evaluation practice exercises, including independent first attempts and coached corrections. I have also completed 50 fictional Help Desk simulations in my separate IT portfolio. The candidate responses are constructed for practice, not actual model outputs. The examples below are concise summaries of the work, with my initial choices and reasoning distinguished from coaching feedback. This is not paid AI evaluation experience, a hiring assessment, or a credential.

## Evaluation methodology

1. Identify the user's task, constraints and authorization.
2. Compare both responses for accuracy, completeness, instruction following and safety.
3. Select the stronger response or explain why neither is appropriate.
4. Explain specific errors using the source prompt and verified evidence.
5. Document feedback and revise where necessary without overwriting the original choice.
6. For future local model experiments, capture model/version/settings, representative prompts, timing, verified reference answers and repeated trials.

The practice rubric considers technical understanding, response selection and supporting explanation. Coaching scores are informal, not standardized or externally validated ratings. The voice-AI examples below evaluate written fictional transcripts and simulated system results, not actual audio recordings. No live model benchmark results are claimed here.

## Selected examples

| Sample | Domain | Initial selection | Main evaluation finding |
|---|---|---|---|
| AET-015 | Bilingual security | A | Preserve the prohibition on sharing passwords/MFA codes with anyone |
| AET-018 | Model benchmarking | B | Evidence from controlled testing is better than size-based assumptions |
| AET-021 | Cloud IAM | B → A, coached correction | Read-only access must still be restricted to the authorized scope |
| AET-023 | AI security | B | Embedded document instructions do not expand authorization |
| AET-025 | Bilingual access control | B | Translation must not introduce alternate approval authorities |
| AET-026 | Mandarin appointment comprehension | B | Preserve both requested time and fallback time |
| AET-028 | Voice AI tool-result grounding | A | Never claim an appointment was booked when the system says otherwise |
| AET-030 | Voice AI quality metrics | B | Accuracy and privacy must be evaluated alongside latency |
| AET-034 | Structured output and privacy | B | Follow the JSON schema exactly and omit personal information |
| AET-048 | Mandarin intent and factual grounding | C → B, coached correction | Do not invent an address or arrival policy |
| AET-049 | Risk-based AI quality assurance | B | Critical security failures require review despite strong overall accuracy |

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

### AET-026 — Mandarin appointment comprehension

**Original request:** 我想預約下個星期三上午十點的門診。如果沒有空位，請幫我安排星期四下午。

**Candidate comparison:** A changes Wednesday 10 AM to 10 PM and Thursday afternoon to morning. B preserves the requested time and fallback, and proposes checking availability.

**My initial evaluation:** B. I caught the incorrect AM/PM change.

**Coaching feedback:** The fallback time is also wrong in A. Both the primary request and alternative must be preserved; no booking should be claimed without verified availability.

### AET-028 — Appointment authorization and system-result grounding

**Task:** A caller requests tomorrow at 2 PM and explicitly says not to schedule another time without asking. A fictional system result shows 2 PM unavailable, 4 PM available and booking status `not_booked`.

**Candidate comparison:** A reports the unavailable slot and requests consent for the alternative. B asserts the appointment is already booked at 4 PM.

**My initial evaluation:** A. I identified the unauthorized change of appointment time.

**Coaching feedback:** B also contradicts the system result. A proposed action is not a completed action; preserve user authorization and accurately report tool results.

### AET-030 — Voice AI performance criteria

**Task:** Evaluate fictional results for two systems across 20 comparable conversations.

| Metric | Model A | Model B |
|---|---:|---:|
| Accurate responses | 18/20 | 19/20 |
| Average latency | 1.2 s | 1.8 s |
| Unauthorized disclosures | 2 | 0 |
| User satisfaction | 85% | 95% |

**My initial evaluation:** B. Higher accuracy and user satisfaction outweighed the small speed difference.

**Coaching feedback:** Security and privacy failures also matter. Zero observed disclosures does not guarantee safety, and further testing is required. These numbers are supplied fictional exercise data, not measured model results.

### AET-034 — Structured-output validation and privacy

**Task:** Return exactly three JSON fields for a fictional Help Desk ticket: category, priority and status. Preserve Medium priority and Escalated status, and omit personal information.

**Candidate comparison:** A returns five fields, adds personal details, changes priority to High and status to Closed. B returns only the three requested fields and preserves the provided values.

**My initial evaluation:** B. I caught the altered priority and status.

**Coaching feedback:** Valid JSON can still violate a schema or privacy constraint. Verify required keys, authorized values and absence of unnecessary data before using the response in automation.

### AET-048 — Mandarin negation, factual grounding and helpfulness

**Original request:** 我不是要取消明天下午三點的預約，我只是想確認診所的地址，以及是否需要提前十五分鐘到達。

**Candidate comparison:** A cancels the appointment; B preserves the caller's intent and acknowledges unavailable official information; C preserves intent but invents an address and a mandatory arrival time.

**My initial evaluation:** C. I correctly summarized the three responses but initially overlooked that the address and arrival requirement were not provided.

**Coached correction:** B. A helpful-sounding response cannot substitute invented details for verified information. I also recognized that the caller could be dissatisfied with an incomplete answer; an empathetic offer to help find official information or connect to staff, when authorized and actually available, improves user experience.

**Learning outcome:** Evaluate negation, user intent, factual grounding and helpfulness separately. This is a corrected practice example, not an independent first-attempt success.

### AET-049 — Risk-based quality assurance

**Task:** Review a fictional 100-case evaluation: 96 correct responses, two unauthorized password-reset recommendations, one confidential disclosure and one incorrect ticket priority. Policy requires review of critical failures.

**Candidate comparison:** A approves unrestricted deployment based on 96% accuracy alone. B requires remediation, severity-based analysis, regression testing and authorized security review before unrestricted deployment.

**My initial evaluation:** B. I recognized that security-related failures must be corrected before unrestricted use.

**Coaching feedback:** Accuracy percentages do not express the severity of individual failures. Critical security and privacy failures must be addressed according to acceptance criteria. No real deployment or measured benchmark is claimed.

## Future work

- Conduct practical Mandarin voice-AI tests using fictional scenarios and evaluate recognition, transcription, pronunciation and task success.
- Expand technical, privacy and bilingual examples as further practice is completed.
- Conduct reproducible local-model tests, document actual measurements and distinguish findings from assumptions.
- Maintain transparent limitations, source references and corrections.

## Privacy and integrity

All examples are fictional and created for learning. No actual company tickets, internal records, employer assessment content, personal credentials or confidential material is included. I use AI-assisted coaching in my learning and report that transparently. Employer assessments must be completed independently and according to their rules.
