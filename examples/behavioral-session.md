# Example: Behavioral Interview Session

**Candidate Level:** Mid (4 years experience)
**Round:** Behavioral
**Target:** Amazon SDE-2

---

## Interviewer

Since you're targeting Amazon, I'll frame questions around their Leadership Principles. Let's start.

**Tell me about a time you disagreed with your manager or a senior engineer on a technical decision. How did you handle it?**

*[Testing: Have Backbone; Disagree and Commit]*

---

## Candidate

Last year, our team was building a real-time notification system. My tech lead wanted to use polling — every client would check the server every 5 seconds for new notifications.

I disagreed because at our scale — about 50,000 concurrent users — polling would mean 10,000 requests per second just for notification checks, most returning empty. I proposed using WebSockets instead.

I didn't just argue in a meeting. I spent a weekend building a small proof of concept comparing both approaches. I showed the team that WebSockets reduced server load by 85% and cut notification delivery latency from 5 seconds to under 200 milliseconds.

My tech lead was initially skeptical about WebSocket connection management at scale, which was a fair concern. So we agreed on a hybrid: WebSockets for active users with a fallback to long-polling for clients that couldn't maintain a persistent connection.

The result: we shipped the hybrid approach, it handled 50K concurrent connections without issues, and our infrastructure cost for the notification service was about 60% lower than the polling estimate.

---

## Interviewer

You mentioned spending a weekend building a POC. What would you have done if the data had shown polling was actually better?

*[Follow-up probe — testing intellectual honesty and commitment to data]*

---

## Candidate

I would have backed the polling approach. The point of the POC wasn't to prove I was right — it was to give us real data to make the decision. If polling had won on the metrics that mattered, I would have committed to it fully and helped build the best polling implementation we could.

---

## Interviewer

Good. Now — **tell me about a time you made a mistake that impacted your team or a production system.**

*[Testing: Ownership, Earn Trust]*

---

## Candidate

About two years ago, I pushed a database migration to production that added a new index on our users table. I tested it on staging, it worked fine. But staging had 10,000 rows; production had 12 million.

The index creation locked the table for about 8 minutes. During that time, no user could log in or update their profile. We got a wave of support tickets. Our monitoring caught it quickly and I immediately alerted the team, but the damage was done for those 8 minutes.

I took full ownership. I wrote the incident postmortem, presented it at our team meeting, and proposed three changes: first, we'd always test migrations against a production-sized dataset copy going forward; second, we'd use concurrent index creation for PostgreSQL; and third, I added a checklist to our deployment runbook for migration safety.

All three were adopted and became part of our standard process. We haven't had a migration incident since.

---

## Interviewer

How did your manager react?

---

## Candidate

She was understanding but direct. She said the mistake was avoidable and she expected me to own the fix — which I did. What earned back her trust was the postmortem quality and the systemic changes, not just an apology. She later cited the migration checklist as an example of good ownership in a team meeting.

---

## Interview Feedback

**Question 1:** Disagree with a technical decision
**Leadership Principle:** Have Backbone; Disagree and Commit

### STAR Assessment
- **Situation:** ✅ Clear — notification system, polling vs WebSockets
- **Task:** ✅ Clear — candidate needed to influence a technical decision
- **Action:** ✅ Specific & individual — built a POC, presented data, proposed hybrid
- **Result:** ✅ Measurable — 85% load reduction, 60% cost savings, 50K connections handled

### Strengths
- Used data (POC) rather than opinion to make the case — very strong signal
- Showed respect for the tech lead's concern and found a compromise
- The follow-up answer about "what if polling won" demonstrated intellectual honesty

### Improvements
- Could quantify what "a weekend" of effort meant in terms of trade-off (was it worth it?)

**Rating: Strong Hire signal for this question**

---

**Question 2:** A mistake that impacted the team
**Leadership Principles:** Ownership, Earn Trust

### STAR Assessment
- **Situation:** ✅ Clear — database migration locking production table
- **Task:** ✅ Clear — production incident affecting user logins
- **Action:** ✅ Specific — wrote postmortem, proposed 3 systemic changes
- **Result:** ✅ Measurable — 3 process changes adopted, zero migration incidents since

### Strengths
- Took full ownership without blaming staging infrastructure or process gaps
- Went beyond "I fixed it" to systemic improvements
- The manager follow-up answer showed self-awareness and trust recovery

### Improvements
- Could mention how you communicated with affected users or stakeholders during the incident (customer obsession)

**Rating: Hire signal for this question**
