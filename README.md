# JARA Hair Journal

**Know what works for your hair.** JARA is a hair journal for every hair type, made with textured hair in mind. Log a wash day in about a minute, and JARA remembers every product, trim and length check, then shows which routines give you your best wash days and whether you're keeping the length you grow.

**Try it free:** [itsjara.com](https://itsjara.com/?utm_source=github&utm_medium=showcase&utm_campaign=jara)

![JARA: the homepage, then the Plans, Log, Insights and Winning recipe app screens](docs/demo.gif)

> This is a showcase repo. JARA's code is private; this page shows what it does and how I built it.

## What you get

- **A journal that remembers for you:** every wash day, product, trim and treatment, free with no time limit.
- **Your best wash days, explained:** after three rated wash days, JARA shows which products and routines show up on your best days.
- **An honest length record:** a monthly length check measured the same way each time, with trims marked on the same line.

The journal is free. JARA Pro is one payment, not a subscription, and adds the full breakdown, length projections, care plans and every reminder.

## Who it's for

Women with curly and coily hair who already have a wash-day routine and a shelf of products, and can't tell what's working. Shrinkage hides length, so "Is it growing?" can't be judged by eye. JARA keeps the record so the answer comes from your own wash days.

## How it's built

- **App:** React and TanStack Start, built with Lovable and Claude Code, about 660 commits since October 2026.
- **Data and sign-in:** Supabase (Postgres) with row-level security, so each person can only ever read their own journal.
- **Payments:** a one-time Stripe Checkout. Pro access is written only on the server after the payment is verified, so no one can unlock it from the browser.
- **Charts:** a hand-built SVG length chart, with no chart library, that shows trims on the same line as growth.
- **Product search:** The Good Coil's catalog first, then the free Open Beauty Facts database, so search costs nothing and still works if one source is down.
- **Email:** branded React Email templates for printables and reminders.
- **iPhone:** a Capacitor shell around the same site, so one codebase serves web and iOS.
- **Tests:** around 300 automated tests cover the rules for insights, reminders and length math.

## What I learned

- **Positioning first, code second.** Every screen and page follows one positioning doc built from what people told me in the JARA quiz, such as "I can't tell which products work."
- **Show patterns, never causes.** JARA says what showed up on your best days. It never claims a product caused a result.
- **Free has to be useful on its own.** The free journal has no time limit, and Pro adds depth, not access to your own data.
- **Test designs with sample data.** New screens are judged on test pages with sample journals before they touch anyone's real records.

## Related

- [The Good Coil Library](https://library.thegoodcoil.com/?utm_source=github&utm_medium=showcase&utm_campaign=jara): look up what's in a hair product. JARA's product search uses its catalog.
- [How I built JARA](HOW-I-BUILT-IT.md): the longer story.

---

Made by [Naima](https://github.com/naimanaima1). Questions or ideas: open an issue on this repo.
