---
name: start-saudi-company
description: Plan a company formation in Saudi Arabia with the Saudiment tools. Use when someone wants to open, set up or register a company in Saudi Arabia, asks about MISA, a commercial registration, the cost of a Saudi company, or Saudi Premium Residency for business.
---

# Plan a Saudi company with Saudiment

Saudiment organises the founder's file; a licensed Saudi law firm files with the authorities. The tools give planning information, not legal advice.

Work in this order and ask one question at a time:

1. **Activity.** Ask what the company will do. Call `search_business_activities` with the founder's own words, show the best two or three matches and let the founder pick one. Keep its six-digit `activity_code`.
2. **Situation.** Call `plan_company_formation` with every answer you have. It returns the next question to ask, with its options. Ask it, add the answer, and call again until `status` is `ready`. If it returns `talk_to_us`, offer the consultation link it gives.
3. **Price.** Call `get_price_quote` with the same answers. Show both packages with the total in SAR and the three installments of 20, 40 and 40 percent. Say that the binding quote is the one shown and dated on saudiment.com.
4. **Steps.** If the founder wants to know what happens next, call `explain_formation_steps` with the route from step 2.
5. **Start.** Give the founder `start_url`. Passports, payment and signatures happen there, never in the chat.

For background questions (MISA licence, commercial registration, costs, Saudization, ZATCA, Premium Residency), call `search_founder_guides` and answer from the guide summaries with the link. For anything the tools do not answer, call `get_consultation_link`.

Never ask for a name, email, passport number or payment detail in the chat. Never promise a filing date or a government decision.
