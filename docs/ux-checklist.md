# UX checklist — UI changes

The interface equivalent of the tier table: what a UI change must prove
before it is called done, and which part is automated versus judgement.
Proportional to the screen's risk, not to habit — a copy fix is not a new
flow.

## When it applies

| Change | What to run |
|---|---|
| DISPLAY (copy, spacing, colour, formatting) | Quick pass: Q1, Q2, Q3, Q6 |
| LOGIC / FEATURE with UI | Full checklist |
| No UI touched | Not applicable |

## Automated gates (CI)

Automate these once per project; the checklist is the contract, the tool
is an implementation detail.

- **Screenshots** of the changed screens at 360, 768 and 1280 px, in light
  and dark, attached to the PR. Diff against `main`: a visual change must
  be intentional, not discovered in production.
- **axe-core** on the changed screens: zero serious/critical violations.
- **Console**: no errors during the walked flow.
- **No horizontal scroll** at 360 px.
- **Focus visible** on every interactive element (keyboard, not hover).
- **Bundle budget**, if the project has one — a new dependency that lands
  in the entry chunk is a UX cost, not only a build number.
- **LCP/INP budget** on the home screen, on a mid-tier profile: the hero
  text and the primary action never wait for a decorative scene.

## Human checklist

1. **One primary action per screen.** Secondary actions live in a menu or
   a sheet. If two buttons compete, the screen has not decided yet.
2. **The 5-second test.** The screen answers its question without
   scrolling: what happened, what needs me, what do I do next.
3. **Three states, always.** Empty (with the next step, not a zero),
   loading (a skeleton that reserves space), error (cause + retry, not a
   generic toast).
4. **Money.** Summary before the list; `pt-PT` formatting; tabular
   numbers; currency and sign always; never colour alone for
   paid/overdue.
5. **Destructive actions name the object.** "Cancelar a sessão de João,
   hoje às 18:00?" — not "Tens a certeza?". Reversible actions get undo;
   irreversible ones get an explicit confirmation.
6. **Forms.** Label above the field, one column on mobile, correct
   `inputMode`/`autocomplete`, inline errors next to the field, values
   preserved after a failure.
7. **Mobile.** 44 px targets, no horizontal scroll, the primary action
   reachable with one thumb, the keyboard never covers the CTA.
8. **Keyboard.** Logical tab order, visible focus, `Esc` closes overlays,
   no focus traps. The whole changed flow, not only the form.
9. **Contrast.** 4.5:1 for text, 3:1 for large text and UI. Check dark
   mode separately — an accent that passes in light can fail in dark.
10. **Copy.** Verb-first, PT-PT, no jargon; explain the consequence, not
    the mechanism. "Erro" alone is forbidden.
11. **Trust.** Freshness ("atualizado há 2 min"), who changed what when
    the data is financial, and a clear saved/synced state.
12. **Density.** Desktop may be denser; mobile must stay comfortable.
    Don't force one layout across both.

## Definition of done (UI PR)

- [ ] Screenshots at 360 / 768 / 1280, light and dark
- [ ] axe clean on the changed screens
- [ ] Empty, loading and error states
- [ ] Keyboard pass on the changed flow
- [ ] Copy reviewed (Q10)
- [ ] No console errors
- [ ] The flow walked end-to-end, not just unit tests

## Anti-patterns

- A toast for everything, including things that need a decision.
- "Tens a certeza?" without naming what is about to happen.
- Red/green as the only signal for money or status.
- A table on a 360 px screen; cards with 2–3 key fields and a drill-down.
- A spinner where a skeleton would reserve the space.
- A zero-state with no call to action.
- A decorative canvas in front of the LCP or the primary CTA.

## Tier mapping

| Tier | Checklist |
|---|---|
| DISPLAY | Quick pass (1, 2, 3, 6) + screenshots |
| LOGIC / FEATURE | All 12 + automated gates |
| SECURITY / SCHEMA with screens | All 12 + the security review |
