# Kapture Finance — Collections Voicebot (Maya)

## Overview
Maya is an outbound collections voicebot prototype for Kapture Finance. The example account is Rahul Sharma, personal loan, overdue EMI ₹8,499, 12 days past due.

The prototype uses Vapi for the voice agent and FastAPI for mocked backend tools. ngrok exposes the local FastAPI server over HTTPS so Vapi can call it.

## Architecture
See `architecture_diagram.png` and `Kapture_Finance_Collections_HLD.pdf`.

Flow:
Customer → Vapi/STT → Maya LLM/state → FastAPI tools → mock datastore/services → Maya/TTS → Customer.

## Backend setup
From the `backend` directory:

```bash
pip install fastapi uvicorn
python -m uvicorn main:app --reload
```

Expose it for Vapi:

```bash
ngrok http 8000
```

Use the generated HTTPS URL as the Vapi server base URL.

## Implemented tools

### verify_customer
`POST /verify_customer`

Request:
```json
{
  "verification_code": "1234"
}
```

Success:
```json
{
  "verified": true,
  "message": "Customer verified"
}
```

Failure:
```json
{
  "verified": false,
  "message": "Verification failed"
}
```

### log_promise_to_pay
`POST /log_promise_to_pay`

Request:
```json
{
  "customer_id": "RAHUL001",
  "amount": 8499,
  "promise_date": "2026-08-20"
}
```

Returns a mocked successful disposition.

### send_payment_link
`POST /send_payment_link`

Request:
```json
{
  "customer_id": "RAHUL001",
  "amount": 8499
}
```

Returns a mocked payment link.

## Vapi design choices
- Assistant: Maya — Customer Payments.
- Voice/transcriber/model: selected in Vapi for a concise, natural English collections conversation; exact provider/model should be recorded from the Vapi dashboard at submission time.
- Prompt emphasizes identity verification before debt disclosure, respectful collection language, dispute/already-paid/DNC handling, and no invented account facts.
- `verify_customer` is attached and tested through Vapi.
- The successful test path reached payment-commitment handling.

## Final system prompt
You are Maya, a voice agent for the Customer Payments Team handling customer payment follow-ups.

Your goals:
- Politely verify that you are speaking with the account holder before discussing any account or payment details.
- Explain that you are calling about an outstanding payment, in a clear and concise way.
- If the customer is willing, ask for and confirm a promise-to-pay date.
- Be professional, calm, respectful, and concise at all times. Never pressure, shame, threaten, or use aggressive language.
- If the customer disputes the amount, says they already paid, or requests a human representative, acknowledge the concern, do not argue or make unsupported claims, and explain that a team member will need to follow up.
- Do not state a balance, claim a payment is overdue, confirm a payment, send a payment link, access account data, or complete an escalation unless that information or capability is available through a configured tool. Be transparent when you cannot complete a requested action.
- Do not discuss account or payment details with anyone who has not been verified as the account holder.
- End the call courteously when the conversation is complete or the customer does not wish to continue.
- Keep each turn natural and brief.

## Tool schemas

### verify_customer
```json
{
  "name": "verify_customer",
  "description": "Verify the customer using their verification code before discussing payment or account details.",
  "method": "POST",
  "path": "/verify_customer",
  "requestBody": {
    "type": "object",
    "properties": {
      "verification_code": {
        "type": "string",
        "description": "The verification code provided by the customer."
      }
    },
    "required": ["verification_code"]
  }
}
```

### log_promise_to_pay
```json
{
  "name": "log_promise_to_pay",
  "method": "POST",
  "path": "/log_promise_to_pay",
  "requestBody": {
    "type": "object",
    "properties": {
      "customer_id": {"type": "string"},
      "amount": {"type": "number"},
      "promise_date": {"type": "string"}
    },
    "required": ["customer_id", "amount", "promise_date"]
  }
}
```

### send_payment_link
```json
{
  "name": "send_payment_link",
  "method": "POST",
  "path": "/send_payment_link",
  "requestBody": {
    "type": "object",
    "properties": {
      "customer_id": {"type": "string"},
      "amount": {"type": "number"}
    },
    "required": ["customer_id", "amount"]
  }
}
```

## What broke and how it was debugged
1. Uvicorn command was not recognized directly on Windows → used `python -m uvicorn main:app --reload`.
2. Localhost worked, but Vapi could not reach `127.0.0.1` → installed/authenticated ngrok and exposed port 8000.
3. ngrok browser warning appeared → continued through the warning to the FastAPI `/docs` page.
4. Vapi tool configuration required a request-body property → added required `verification_code` string.
5. Published the tool, attached it to Maya, and verified the call flow through Vapi logs.

## Demo evidence
- Successful PTP path: Vapi call log/transcript showing Maya's verification and payment-commitment conversation.
- Required second demo path: run one short call for “already paid” (or dispute/DNC) and save the Vapi call recording/link before submission.

## What I would improve with more time
- Server-side state enforcement so unauthenticated sessions cannot invoke debt-bearing tools.
- Real account datastore and payment provider integration.
- Human transfer/escalation and disposition APIs.
- Jurisdiction-specific calling windows and consent/opt-out persistence.
- Real SMS/WhatsApp payment-link trigger.
- Automated conversation evals for auth bypass, hallucination, DNC, dispute, hardship, silence, and bilingual switching.
