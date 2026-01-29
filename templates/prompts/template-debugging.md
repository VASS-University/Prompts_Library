---
ID: PR-DEV-DB-001
Area / Practice: Development
Subarea: Debugging
Maturity level: 🟡 Intermediate
Prompt type: Analysis
Compatibility: ChatGPT, GitHub Copilot Chat
Author: AI-DLC Team
Version: v1.0
Date: 2026-01-15
Status: Approved
---

# Template: Debugging Prompt

## Purpose

Template for generating effective prompts when debugging issues using AI to identify root cause and suggest fixes.

## Base Template

```
Analyze and diagnose this bug: [bug description]

SYMPTOMS:
- [Symptom 1: what is observed]
- [Symptom 2: incorrect behavior]
- [When it occurs: always/occasional/sporadic]
- [Frequency: every time / X% of the time]

CONTEXT:
- System: [system description]
- Involved components: [list of modules/services]
- Affected flow: [workflow description]

RELEVANT CODE:
[Paste related code or reference files]

LOGS/ERRORS:
[If there are logs or error messages, include them here]

EXPECTED BEHAVIOR:
[What should happen under normal conditions]

ACTUAL BEHAVIOR:
[What is actually happening]

INITIAL HYPOTHESES:
- [Hypothesis 1: possible cause]
- [Hypothesis 2: possible cause]
- [Hypothesis 3: possible cause]

ADDITIONAL DATA:
- [Input data when bug occurs]
- [Relevant configuration]
- [Environment: dev/staging/prod]

REQUESTED ANALYSIS:
1. What is the most likely root cause?
2. Where is the problem exactly? (file, line, function)
3. What is causing this behavior?
4. Are there other places with similar issues?
5. How to reliably reproduce the bug?
6. What fix do you recommend?
```

---

## Variations by Bug Type

### Logic Bug Template

```
Debug logic bug: [description]

CODE:
[Code with suspicious logic]

TEST INPUT:
[Input that causes the problem]

EXPECTED OUTPUT:
[What it should return]

ACTUAL OUTPUT:
[What it is actually returning]

SPECIFIC QUESTION:
Where is the error in the logic? What condition or calculation is incorrect?
```

### Integration Bug Template

```
Debug integration bug between [component1] and [component2]

COMPONENT 1:
[Code/reference of component 1]

COMPONENT 2:
[Code/reference of component 2]

INTEGRATION POINT:
[How they integrate - API, events, queue, etc.]

OBSERVED ERROR:
[What fails in the integration]

ANALYSIS:
- Is the problem in communication?
- Is it a data format issue?
- Is it a timing/synchronization issue?
- Is it a configuration issue?
```

### Performance Bug Template

```
Debug performance issue: [description]

SYMPTOM:
- [Operation that is slow]
- Current time: [X seconds]
- Expected time: [Y seconds]

RELEVANT CODE:
[Code of the slow operation]

CONTEXT:
- Data volume: [size]
- Frequency: [how often it executes]
- Environment: [hardware/available resources]

ANALYSIS:
- Where is the bottleneck?
- Are there unnecessary loops?
- Are there N+1 queries?
- Are there blocking operations?
- What optimizations do you recommend?
```

---

## Complete Usage Example

```
Analyze and diagnose this bug: Confirmation emails are not sent when an order is created

SYMPTOMS:
- Orders are created correctly (appear in DB)
- Confirmation emails are NOT sent
- No visible errors in logs
- Occurs always (100% of cases)

CONTEXT:
- System: E-commerce with microservices
- Components: order_service, email_service, notification_queue
- Flow: Order created → Event to queue → Email service processes → Email sent

RELEVANT CODE:
# order_service.py - Order creation
def create_order(order_data):
    order = Order.create(order_data)
    notification_queue.publish('order_created', order.id)
    return order

# email_service.py - Event processing
def process_order_created(event):
    order_id = event['order_id']
    order = get_order(order_id)
    send_confirmation_email(order)

LOGS:
[No error logs, but also no logs of sent emails]

EXPECTED BEHAVIOR:
1. Order created
2. 'order_created' event published to queue
3. Email service receives event
4. Confirmation email sent

ACTUAL BEHAVIOR:
1. Order created ✓
2. [Event published? - unknown]
3. [Email service receives event? - unknown]
4. Email NOT sent ✗

HYPOTHESES:
1. Event is not being published correctly
2. Email service is not subscribed to queue
3. Email service has bug and doesn't process events
4. Incorrect queue configuration

REQUESTED ANALYSIS:
1. Where is the problem exactly?
2. What is failing in the flow?
3. How to verify each step of the flow?
4. What fix do you recommend?
```

---

## Tips for Effective Debugging

1. **Be specific** - More details = better diagnosis
2. **Include complete context** - Not just code, but the complete flow
3. **Mention hypotheses** - Helps AI focus
4. **Include logs/errors** - Error messages are very useful
5. **Ask for step-by-step analysis** - Better than just asking "what's the bug"

---

**Version**: 1.0  
**Last update**: 2026-01-15
