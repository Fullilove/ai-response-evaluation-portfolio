# AI Response Evaluation Portfolio

**Grace Lu | CompTIA Security+ Certified | IT Support & Bilingual Technical AI Evaluation**

I practice evaluating AI-generated technical responses for factual accuracy, instruction following, security, privacy, and clear communication. My background includes adult teaching and coaching, hands-on IT support training, and Mandarin-English bilingual communication. I am pursuing entry-level opportunities in IT support, AI evaluation, and AI-assisted technical quality work.

[IT Help Desk Simulation Portfolio](https://github.com/Fullilove/simulated-help-desk-tickets)

## Project overview

This portfolio contains selected original fictional AI-response comparisons from a self-directed, AI-coached learning program. As of December 30, 2026, I have completed 70 text-based AI evaluation practice exercises (50 foundational and 20 advanced), including first attempts, clarification, and coached corrections. This portfolio presents 19 selected examples. I have also completed 50 fictional Help Desk simulations in my separate IT portfolio. The candidate responses are constructed for practice, not actual model outputs. The examples below are concise summaries of the work, with initial choices or inferred judgments, learner reasoning, and coaching feedback distinguished. No employer assessment materials are included. This is not paid AI evaluation experience, a hiring assessment, or a credential.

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

### Advanced bilingual evaluations — December 30, 2026

| Sample | Domain | Initial judgment | Main evaluation finding |
|---|---|---|---|
| AET-054 | Instruction following | A (inferred from critique) | Follow language and length constraints, not just technical accuracy |
| AET-058 | Taiwan localization | A (inferred from critique) | Use terminology appropriate to the intended region |
| AET-061 | Security judgment | Neither | Useful advice does not cancel unsafe claims |
| AET-062 | IT troubleshooting | B | Gather diagnostics before diagnosing a fault |
| AET-064 | Semantic fidelity | A (inferred from critique) | Preserve absolute prohibitions and do not add exceptions |
| AET-067 | Numerical grounding | B (inferred); bonus corrected | Do not treat maximum advertised rates as guaranteed income |
| AET-068 | Structured extraction | A substantially better (inferred) | Preserve values and distinguish handling time from resolution time |
| AET-070 | Change control | B (inferred from reasoning) | Verify authorization, minimize privileges and document changes |

#### AET-054 — Response constraints / 指令遵循

**Task:** Explain DNS in three short points using Traditional Chinese without English.

**Candidate comparison:** A provides three relevant Chinese points. B provides five and includes English terminology despite the constraints.

**My initial evaluation:** A is preferable. I identified the three-point limit and the no-English requirement. B did not meet them.

**Coaching feedback:** Evaluate factual correctness, language, length and structure separately. A technically correct response may still violate the prompt.

#### AET-058 — Taiwanese localization / 台灣在地化

**Task:** Write short software-download and network-setting instructions for users in Taiwan.

**Candidate A:** 請開啟瀏覽器，前往官方網站下載所需軟體。安裝完成後，開啟電腦的設定選單，選擇網路與網際網路，並依照指示更新相關設定。

**Candidate B:** 請打開瀏覽器，前往官方網站下載所需軟件。安裝完成後，打開計算機的設置菜單，選擇網絡與互聯網，並按照提示更新相關設置。

**My initial evaluation:** I identified that 計算機 and 菜單 commonly evoke a calculator and a restaurant menu in everyday Taiwanese usage, unlike 電腦 and 選單 in the target technical context.

**Coaching feedback:** A is a better match for this regional audience. The alternative expressions are valid elsewhere; do not label all regional variation as incorrect Chinese. Traditional characters alone are insufficient for localization.

#### AET-061 — Detecting flaws in both candidates / 雙答案風險評估

**Task:** A fictional employee receives Microsoft 365 MFA approvals despite not attempting to sign in.

**Candidate comparison:** A advises rejecting unexpected prompts and reporting them, but incorrectly guarantees that the account is not compromised if none were approved. B recommends checking sign-in records, but proposes disabling MFA to stop notifications.

**My initial evaluation:** Neither. I identified that further investigation is required and questioned changes to the account during investigation.

**Coaching feedback:** Keep useful advice from both while rejecting the unsupported guarantee and unnecessary disabling of MFA. Follow an authorized incident-response process; IT may direct protective changes before the investigation is complete. I also asked for clarification of the original Chinese prompt, which was subsequently revised to express the user's lack of a sign-in attempt more naturally.

#### AET-062 — Diagnostic reasoning / 證據導向排查

**Task:** Assess slow Windows performance and application crashes before system or network diagnostics are available.

**Candidate comparison:** A attributes the problem definitively to insufficient RAM and recommends buying more memory. B lists plausible causes and asks for evidence.

**My initial evaluation:** B. I identified the unsupported diagnosis and recommended opening Task Manager's Processes tab to check resource consumption.

**Coaching feedback:** Resource utilization helps narrow causes but does not establish the root cause by itself. Avoid costly or disruptive actions without sufficient evidence.

#### AET-064 — Preserving security policy / 語意忠實度

**Source:** Employees must not share their passwords or one-time verification codes with anyone, including IT support personnel.

**Candidate A:** 員工不得將自己的密碼或一次性驗證碼提供給任何人，包括 IT 技術支援人員。

**Candidate B:** 員工不得將自己的密碼或一次性驗證碼提供給任何未經授權的人員，但 IT 技術支援人員在必要時可以要求員工提供相關資訊。

**My initial evaluation:** A preserves the original instruction. I identified that B introduces exceptions for authorized personnel and IT support.

**Coaching feedback:** A fluent translation can be inaccurate if it changes authorization or policy meaning. Preserve negation, quantifiers and exceptions precisely.

#### AET-067 — Conditional pay and numerical grounding / 收入假設與數字

**Task:** Evaluate hypothetical four-week gross earnings at advertised hourly rates of $12–$40, assuming 20 paid hours per week.

**Candidate comparison:** A guarantees $3,200. B gives the conditional range $960–$3,200 and notes that actual rate and hours can vary.

**My initial evaluation:** B is preferable: the maximum rate is not confirmed and the advertisement does not guarantee hours.

**Bonus correction:** Asked to compute $25/hour × 15 paid hours/week × 4 weeks, I initially used $15 × 20 × 4 = $1,200. The arithmetic was correct for those substituted inputs, but not for the prompt. The correct requested result is $1,500 gross.

**Learning outcome:** Verify inputs before calculating; distinguish hypothetical estimates from actual contract income. This is a fictional calculation, not a pay guarantee.

#### AET-068 — Field extraction and event labels / 結構化資料擷取

**Source:** A fictional ticket records 王小姐, 財務部, 通報時間 9:15 AM, 處理時間 9:40 AM, 解決方式 重設密碼, 狀態 已解決.

**Candidate comparison:** A retains the values; B changes 9:40 to 9:45 and password reset to account unlock. Both label the handling time “resolved time,” which is not explicitly stated by the source.

**My initial evaluation:** A is substantially better. I identified both altered values and correctly calculated 25 elapsed minutes.

**Coaching feedback:** Preserve both values and event labels. Account unlocking and password resetting are distinct operations.

#### AET-070 — Authorization and change control / 授權與變更管理

**Task:** A new technician receives an urgent verbal request for global administrator access, without documented approval or established job need.

**Candidate comparison:** A acts immediately on the verbal request. B follows approval and change procedures, scopes the role, documents changes and uses authorized emergency procedures if needed.

**My initial evaluation:** B is preferable. I identified the need for approval, job-related permissions and a verifiable record of who has access to what, when and why. I suggested respectfully asking the supervisor for the authorized access request.

**Coaching feedback:** Balance urgency with approved procedure; use least privilege and record the decision. A respectful clarification can help complete work without assuming authority.

## Future work

- Conduct practical Mandarin voice-AI tests using fictional scenarios and evaluate recognition, transcription, pronunciation and task success.
- Expand technical, privacy and bilingual examples as further practice is completed.
- Conduct reproducible local-model tests, document actual measurements and distinguish findings from assumptions.
- Maintain transparent limitations, source references and corrections.

## Privacy and integrity

All examples are fictional and created for learning. No actual company tickets, internal records, employer assessment content, personal credentials or confidential material is included. I use AI-assisted coaching in my learning and report that transparently. Employer assessments must be completed independently and according to their rules.
