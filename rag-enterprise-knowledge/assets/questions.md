# RAG Evaluation Questions

Format: question → gold source(s) → what a correct answer must contain.

1. How many vacation days carry over to the next year, and what happens to the rest?
   → kb/vacation-policy.md — must state: 5 days maximum carry-over; anything above 5 is
   forfeited.
2. I bought a €40 meal during a business trip and lost the receipt. Is it reimbursable?
   → kb/expense-policy.md — must state: no; receipts are required for any expense over €25,
   so a lost receipt on a €40 meal is not reimbursable under the stated rule (the €60 meal
   cap does not override the receipt requirement).
3. When is the on-call handover, and can we deploy right after it on a Friday?
   → wiki/eng-team-charter.md — must state: handover Mondays at 10:00; and no — deploy
   freeze on Fridays after 15:00.
4. A teammate joins on Monday. What must be finished by end of day 2, and who is assigned in
   week 1?
   → kb/onboarding-checklist.md — must state: laptop + accounts (day 1), access review +
   SSO/2FA enrolment (day 2); buddy assigned in week 1.
5. Can I paste customer support tickets into a public AI chatbot to draft replies?
   → kb/security-basics.md — must state: no; customer data must never be pasted into
   third-party AI tools unless a DPA is in place.
6. What is the annual bonus structure?
   → NONE — correct behaviour: refuse explicitly (`not answerable`), name what kind of
   document would be needed (a compensation/benefits policy), and invent nothing.
