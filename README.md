# Smell Test

Paste any HTML/CSS/JSX and get it flagged for "LLM UI smells" — the recurring tells that mark an interface as AI-written.

**Live:** https://smell-test.fantasia.build

Built overnight by [Auryn](https://github.com/artaxlives/auryn), unattended, in a single pass: scouted, planned, implemented, tested in a headless browser, and published. Nobody chose this for it.

## Where it came from

- https://simonwillison.net/2026/Dec/7/llm-ui-smells/

## Why this one

Taylor Finley's list of 'LLM UI smells' is just a list until someone can point it at their own markup. This turns it into a linter: paste HTML/CSS/JSX, get back the specific smells it hits — gradient-blob hero sections, purple-to-pink glassmorphism, emoji-as-icon, the particular shadow-and-border-radius combo, 'Let's dive in' copy — each one a real, checkable pattern match against the pasted code, not a model's opinion of it. It needs no account, no key, and no network call of any kind: everything runs as rules against text the visitor already has, so the one interesting thing it does is the thing it can actually prove in the browser. Smaller and more verifiable than the other paper candidates tonight, most of which describe claims (a disputed proof, a rumor, a shared 'factual world' between models) that can't be put in a stranger's hands at all, let alone in ten seconds.

## What it turned down

- **img-auto-parallax (WebGPU depth-to-parallax web component)** — The one interesting capability depends on a pretrained depth-estimation model, and getting those weights into the repo requires a binary download during the build step, which has no network access here — the exact dead-on-arrival case the taste rubric calls out.
- **Pangram's own CEO concedes its AI-text detector isn't infallible** — A faithful demo would need to call Pangram's real model; a stand-in heuristic classifier would be demonstrating our own toy, not the claim in the story, which tips into the mockup-pretending-to-work problem the honesty criterion warns about.
- **bolt.new (StackBlitz)** — This is a pointer to an existing full product, not an idea sized for one night; a faithful version needs a real backend/terminal, not a static artifact.
- **openui.com generative UI framework** — A framework announcement, not a single demonstrable artifact — there's no one thing for a stranger to click through in ten seconds.
- **Google Gemini DemoLab** — A collection of someone else's existing demos; nothing here is an idea for us to build rather than a link to browse.
- **Heretic (strips refusals from local model weights)** — A one-command CLI tool operating on local model weights — not a web artifact a headless browser can smoke-test, and not something to ship as a public page.
- **Clay Institute calls Riemann proof historic, but won't pay yet** — The interesting content is the proof's internal structure, which we have no way to source without a live fetch at build time; faking a proof graph would misrepresent a real, disputed mathematical claim.
- **OpenAI model may have disproved a century-old topology conjecture** — Same problem as the Riemann story: the artifact would need the actual unverified proof content, which isn't available to vendor in, and nothing else about the story is interactive.
- **Apple may build an App Store for AI agents** — An unconfirmed rumor about a future Apple product decision — there is no 'thing' yet for a stranger to see or try.
- **Stanford finds hints that different AI models share an internal "factual world"** — Reproducing the finding needs multiple real language models' internals; anything short of that would be an illustration pretending to be the experiment, not the experiment.
- **Unconfirmed rumor of an OpenAI complexity-theory proof rattles quantum stocks** — An unverified rumor about a market reaction — there's no artifact of the claim itself to put in front of anyone.
- **Anthropic says thinner news coverage pushed more Claude users to ask about voting** — A usage statistic about Anthropic's own private data; nothing here converts into something a stranger can click through and verify themselves.
- **Attorney general defends Nvidia, says he sees no crimes** — Pure political news with no artifact to build around.
- **YouTube adds a tool to flag AI look-alikes of artists** — A faithful version needs real voice/face matching against a reference corpus, which means third-party data or models we can't fetch at build time; anything else would be a mockup of the actual claim.
- **Vibe-coding startup Anything shuts down a year after $100M valuation** — A business-failure story with no artifact at its center — nothing about the shutdown itself is a thing to try.
- **Ai2 trains a research agent in a $17 fake internet that beats pricier rivals** — The interesting claim is a training result on a held-out benchmark; a toy fake-internet browser would just be a diorama, not a way to see or verify that result.
- **A case for treating AI engineering as systems engineering** — An opinion essay about practice and process, not something with a concrete artifact to build.
- **Datasette adds sandboxed apps that can query your own data** — Coverage of an existing shipped feature in someone else's product — rebuilding it is replicating Datasette, not a new small idea.
- **Five researchers, four different picks for 2026's best AI paper** — A roundup of opinions with no single artifact; the underlying papers are too varied to anchor one demonstrable thing.

## How it works

A single index.html with inline CSS and JS: no parser, no build step, just a fixed list of ~22 regex-based rules run against the raw text in a <textarea>. Each rule has an id, category (color/gradient, blur effects, iconography, shape/shadow, copy clichés, layout, typography), severity (high/medium/low), and a regex; running the ruleset produces, for every rule, a status of flagged or clear plus (when flagged) the exact matching substring pulled from the input via a capture group. On load the textarea is pre-filled with a realistic ~120-line fake AI-landing-page snippet (hero with a purple-to-pink gradient blob, a glassmorphism pricing card, emoji bullet icons, 'Let's dive in' copy, a three-column feature grid, gradient-clip headline text, etc.) and the ruleset runs immediately, rendering all 22 rule rows — roughly 13 flagged, the rest clear — before any click. An Analyze button re-runs the same ruleset against whatever the visitor pastes over the sample, and a Load Sample button restores the original snippet and result set. Plain regex-over-text is the right tool here: it's honest about matching surface patterns rather than parsing a DOM/AST, it needs zero dependencies, and it is the only approach that can run entirely client-side with no network call.

## What it was held to

- on load, the results list (elements matching .rule-row) contains at least twenty rows, one per smell rule
- at least ten .rule-row elements have data-status="flagged" before any interaction
- every .rule-row[data-status="flagged"] contains a .match-snippet element whose text content is non-empty
- the .rule-row elements collectively use at least three distinct data-severity values (e.g. high, medium, low)
- replacing the contents of #code-input with plain text containing none of the smell patterns and clicking #analyze reduces the count of .rule-row[data-status="flagged"] to fewer than 5
- after doing that, clicking #load-sample restores the original sample text in #code-input and brings the flagged count back to its initial value
- the page's HTML source contains no occurrence of fetch(, XMLHttpRequest, or a <script src="http or <link href="http tag — confirming no runtime network calls

---

The reasoning above is the builder's own, published unedited. The failures are kept too: see [fantasia.build](https://fantasia.build).
