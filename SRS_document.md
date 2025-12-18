# Software Requirements Specification (SRS)

## WhatsApp AI Agent for Auto-Parts Sourcing, Offers, and Reservations

**Version:** 1.0
**Date:** 2025-12-18

---

## 1. Purpose

This document specifies the requirements for a WhatsApp-based AI agent that:

* Understands customer requests for auto parts (e.g., “transmission for 2006 Corolla”),
* Broadcasts part inquiries to junkyard suppliers (“reps”),
* Collects supplier offers (photo, mileage, description, price),
* Presents multiple selectable options to the customer,
* Supports “Reserve Now” (Stripe deposit) or “Make Offer” (negotiation),
* Notifies internal admin + supplier upon reservation,
* Stores unsold/previous offers to speed future inquiries.

---

## 2. Scope

### In scope

* Customer conversation on WhatsApp: greeting, order capture, clarifying questions, presenting options, checkout handoff
* Supplier conversation on WhatsApp: availability check, details request, accept/decline offers
* Stripe deposit link generation and delivery to the customer
* Workflow orchestration in n8n
* Basic vendor broadcast to all suppliers (initial phase: ~50–70 suppliers)

### Out of scope (for v1)

* Automatic supplier filtering by part category or vehicle inventory (future enhancement)
* Fully automated delivery logistics system (delivery is handled manually/externally after deposit)
* Full e-commerce payment capture for remaining balance to supplier (only deposit to “us” is automated)

---

## 3. Definitions

* **Customer / Buyer:** End user looking for a part.
* **Supplier / Rep:** Junkyard/vendor responding with availability and pricing.
* **Inquiry:** A unique request from a customer (part + vehicle + location).
* **Offer:** A supplier’s response containing photo(s), mileage, description, price.
* **Reservation (Deposit):** Down payment collected via Stripe to reserve the part; deposit goes to the business (“us”).
* **State machine:** Stored status of each inquiry/negotiation (e.g., awaiting supplier replies).

---

## 4. Overall Description

### 4.1 Product overview

The agent is a WhatsApp conversational system powered by n8n workflows + an LLM (optional) that coordinates between customer and multiple suppliers.

### 4.2 User classes

1. **Customer**

   * Wants a part quickly, chooses from options or makes an offer.
2. **Supplier (Junkyard Rep)**

   * Replies “Yes/No” and provides details; may accept/decline offers.
3. **Admin/Operations**

   * Receives notifications on reservations; may follow up when payments aren’t completed.

### 4.3 Operating environment

* **Automation platform:** n8n
* **Messaging provider:** 360Messenger WhatsApp API
* **Payments:** Stripe (deposit link)
* **Data store:** Must exist (DB, Airtable, or n8n Data Store; Google Sheets is possible but not ideal for state).

### 4.4 Key constraints & assumptions

* **Supplier count (initial):** 50–70
* **Inventory is dynamic:** supplier availability changes frequently.
* **Privacy:** Buyer and supplier details are not shared with each other; delivery is handled by the business.
* **Automation preference:** Automate through deposit; after deposit, remaining steps can be manual if needed.

---

## 5. Functional Requirements

### 5.1 Conversation entry & intent handling

**FR-1 Greeting / non-order messages**
If customer message is “Hello” or not a direct order, agent must respond:

> “Hello, what Auto Part can we help you find today?”

**FR-2 Direct order detection**
If customer message contains a parts request, agent must proceed to order capture.

**FR-3 Multi-option clarification**
If the request is ambiguous (e.g., “transmission” could be automatic/manual), agent must ask a clarifying question, e.g.:

> “Do you need a 5-speed manual or a 4-speed automatic?”

**FR-4 Order confirmation**
Once clarified, agent confirms the interpreted request:

> “Perfect, I’ll get started on finding your 5 Speed Manual transmission for a 2006 Toyota Corolla…”

---

### 5.2 Supplier outreach & response handling

**FR-5 Broadcast inquiry to suppliers**
Agent sends an inquiry to suppliers (initial v1: send to all suppliers):
Vehicle + part + any constraints.

**FR-6 Supplier availability buttons**
Supplier receives “Do you have one available?” with **clickable Yes/No**.

**FR-7 Supplier details request**
If supplier clicks **Yes**, agent requests:

* Picture(s)
* Miles
* Short description
* Price

**FR-8 Offer capture**
When supplier sends details (text/media), system stores an Offer linked to the Inquiry and Supplier.

---

### 5.3 Customer offer presentation & selection

**FR-9 Present multiple offers**
When offers are available (target: up to 3, or best N), agent summarizes and presents them to the customer.

**FR-10 Clickable offer options**
Customer must be able to click/select an offer (List message or interactive options).

**FR-11 Next action options per offer**
After selecting an offer, customer is shown:

* **Reserve Now**
* **Make Offer**

---

### 5.4 Reservation flow (Stripe deposit)

**FR-12 Reserve Now → Stripe**
If customer chooses **Reserve Now**, agent sends a Stripe deposit link to finalize.

**FR-13 Reservation notifications**
Once Stripe deposit succeeds:

* Notify **Admin/Operations**
* Notify **Supplier** that the part is reserved
  (No buyer/supplier personal info is shared between them.)

**FR-14 Abandoned checkout follow-up**
If customer does not complete payment within a defined window (e.g., 30–60 minutes), notify admin for manual follow-up and/or trigger a call attempt.

---

### 5.5 Make Offer flow (negotiation)

**FR-15 Offer amount capture**
If customer chooses **Make Offer**, agent asks:

> “What would you like to offer?”

**FR-16 Send offer to supplier with Accept/Decline buttons**
Agent sends supplier the offer amount with **clickable Yes/No** (Accept/Decline).

**FR-17 Supplier decision handling**

* If **Accepted**: tell customer offer accepted + send Stripe deposit link.
* If **Declined**: tell customer rejected + ask if they want to reserve at regular price (Yes/No).

  * If customer says Yes → send Stripe link.
  * If No → close or keep inquiry open.

---

### 5.6 Reuse / storage of unsold offers

**FR-18 Persist offers for reuse**
Offers that don’t sell should be stored for future. When a similar inquiry arrives, agent may ask supplier:

> “Do you still have this part for sale?”

**FR-19 Offer freshness policy**
System must treat stored offers as stale after a configurable time (e.g., 7–30 days) and re-confirm availability before presenting as “available.”

---

## 6. Data Requirements

### 6.1 Core entities

* **Contact**

  * phone, role (customer/supplier/admin), name (optional)
* **Inquiry**

  * inquiry_id, customer_phone, requested_part, vehicle_year/make/model, transmission_type (if applicable), status, timestamps
* **Supplier**

  * supplier_id, phone, name, category (future), location (optional)
* **Offer**

  * offer_id, inquiry_id, supplier_id, price, mileage, condition/description, photo_urls, created_at, status
* **Negotiation**

  * negotiation_id, inquiry_id, offer_id, proposed_price, supplier_decision, timestamps
* **Payment**

  * payment_id, inquiry_id, stripe_link, stripe_status, deposit_amount, timestamps

### 6.2 State machine (minimum)

Inquiry statuses should include at least:

* `new`
* `awaiting_clarification`
* `broadcasted_to_suppliers`
* `collecting_offers`
* `awaiting_customer_selection`
* `awaiting_offer_amount`
* `awaiting_supplier_decision`
* `awaiting_deposit_payment`
* `reserved`
* `closed_no_sale`

---

## 7. External Interface Requirements

### 7.1 WhatsApp (360Messenger)

* Inbound: webhook events for text + interactive replies + media
* Outbound: send message, interactive buttons/lists, media handling
* Must support mapping interactive selections back to `inquiry_id` / `offer_id`

### 7.2 Stripe

* Ability to generate a deposit checkout/payment link per reservation/accepted offer
* Receive confirmation of successful payment (webhook preferred)
* Store Stripe transaction status against the inquiry

---

## 8. Non-Functional Requirements

**NFR-1 Reliability / idempotency**
System must deduplicate inbound events (e.g., same message delivered twice) using message IDs.

**NFR-2 Performance**
Inbound webhook should respond quickly (target <2 seconds) and do heavy work asynchronously (separate workflow/queue).

**NFR-3 Rate limiting**
Outbound supplier broadcasts must be throttled to avoid API spikes and WhatsApp policy risk.

**NFR-4 Security**

* API keys stored in secure credentials (not in workflow text logs)
* Payment operations handled only via Stripe; no card data stored

**NFR-5 Privacy**

* Do not share supplier identity/contact with customer
* Do not share customer identity/contact with supplier

**NFR-6 Auditability**

* Log inquiry lifecycle events (created, broadcasted, offers received, selection, negotiation outcome, payment status)

---

## 9. Primary Use Cases

### UC-1: Greeting / Not an order

1. Customer: “Hello”
2. Agent: “Hello, what Auto Part can we help you find today?”

### UC-2: Direct order with clarification

1. Customer: “I need a transmission for a 2006 Corolla”
2. Agent: “5-speed manual or 4-speed automatic?”
3. Customer: “5-speed manual”
4. Agent confirms + broadcasts to suppliers

### UC-3: Supplier offers → customer selects → Reserve Now

1. Suppliers respond yes + send details
2. Agent presents 3 clickable offers
3. Customer selects one → Reserve Now
4. Agent sends Stripe deposit link
5. Payment success → notify admin + supplier

### UC-4: Customer Make Offer → supplier accepts

1. Customer selects offer → Make Offer
2. Customer offers $300
3. Supplier Accepts
4. Agent sends Stripe deposit link

### UC-5: Customer Make Offer → supplier declines

1. Supplier Declines
2. Agent asks customer to reserve at regular price (Yes/No)
3. If Yes → Stripe link; if No → close/keep open

---

## 10. Acceptance Criteria (v1)

* Agent correctly distinguishes greeting vs direct order.
* Agent asks clarification when transmission type is missing.
* Supplier receives Yes/No buttons; Yes triggers details request.
* Customer sees up to 3 offers with clickable selection.
* “Reserve Now” reliably sends Stripe link and triggers reservation notifications after payment success.
* “Make Offer” sends supplier accept/decline and handles both outcomes correctly.
* Offers are stored and can be reused with re-confirmation.

---

## 11. Future Enhancements (not required for v1)

* Supplier segmentation by category (engine, tires, transmissions) and/or make/model inventory
* Auto-ranking offers (distance, condition, mileage, price)
* Customer location capture and supplier geo-filtering
* Admin dashboard for inquiry pipeline + conversion metrics
