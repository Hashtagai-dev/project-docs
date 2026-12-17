# Example entries (FreshCart, an invented shop)

**Vision.** Families order fresh food before noon and get it the same day, without going to the market.

**Decisions**
- Guests can buy without an account — 2026-03-02
- ~~Deliver every day~~ → replaced: no deliveries on Sunday, there is no staff — 2026-03-09

**Proposals ⏳**

| # | Proposal | Why |
|---|---|---|
| P7 | Reserve the stock for 15 minutes at checkout | Two people can pay for the last item |

**Questions**
1. Minimum order value?
   - a) ★ None in the first month, to learn
   - b) 15 €

**Status**
- **Works (verified):** customers can search 200 products on a phone.
- **Missing:** payment fails with cards that ask for confirmation. Start in `api/src/payments/`.
- **Next:** 1. Fix the card confirmation. 2. Ask question 1.

**Roadmap**
- [ ] **F2-04 · Email receipt**: PDF with the order lines
  Agent · priority medium · 3 h · needs F2-03
  ✔ A real order arrives by email with the right total
