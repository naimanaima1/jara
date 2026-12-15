# How I built JARA

People with curly and coily hair kept telling me the same thing: they buy product after product and can't say which ones helped. So I built a journal that remembers every wash day for you and shows what your best days have in common.

## It starts with what people said

The JARA quiz asks people with curly and coily hair what gets in their way. Their answers shape the plan:

- "I can't tell which products work. I keep buying, never sure what helped."
- "I can't tell if it's growing. Shrinkage hides everything."
- "Every wash day turns out different."
- "I forget when I last did things."

Each answer is a memory problem, not a product problem. That became JARA's core belief: a routine you keep beats the next new product, and you can only keep a routine you can see.

## How I built it

I built JARA with Lovable and Claude Code, starting in October 2026. The hard part wasn't the screens. It was the rules: what counts as a "best day", how length is measured, and when a reminder fires.

A few choices that mattered:

1. **One positioning doc rules everything.** Every page, email and app label is checked against it, including a list of things JARA never says, like claiming a product caused a result.
2. **Insights come only from your own logs.** JARA waits for three rated wash days before it shows a pattern, and 90 days of length checks before it grades retention, so it never guesses.
3. **Payments are verified on the server.** Pro is one payment through Stripe, and access is only granted after the server confirms it.
4. **Designs are tested on sample data.** I try new screens on test pages with a sample journal first, so experiments never touch a real person's records.

## What I'd tell someone building their first app

- Write down who it's for and their exact words before you build. It settles most design arguments.
- Keep a short file of decisions and the reason for each, so you never undo a choice you made on purpose.
- Make the free version genuinely useful. People pay for depth, not for access to their own data.

## What's next

- An iPhone app from the same codebase.
- A public demo with a sample journal, so you can try JARA without signing up.
- Deeper links with [The Good Coil Library](https://library.thegoodcoil.com/?utm_source=github&utm_medium=showcase&utm_campaign=jara) for ingredients.

Try the free journal at [itsjara.com](https://itsjara.com/?utm_source=github&utm_medium=showcase&utm_campaign=jara).
