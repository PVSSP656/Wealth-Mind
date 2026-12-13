# WealthMind

An interactive financial-literacy learning prototype focused on investing concepts in the Indian context.

WealthMind presents a structured learning roadmap alongside simple financial calculators, a portfolio simulator, progress tracking, and an experimental AI-assistant interface.

> [!IMPORTANT]
> **Educational use only — not financial, tax, or investment advice.** The examples, assumptions, product descriptions, rates, and tax references in this prototype may be simplified or outdated. Verify current rules with official sources and make investment decisions independently or with a qualified professional.

## What is included

- **Learning roadmap:** Four stages covering financial foundations, investment products, tax and costs, and portfolio concepts.
- **Interactive lessons:** Short explanations of concepts such as compounding, inflation, mutual funds, index funds, SIPs, and diversification.
- **Calculators:** Tools for exploring compound growth, SIP contributions, inflation, and financial goals.
- **Portfolio simulator:** An educational way to explore hypothetical asset allocations.
- **Progress features:** Stage completion, badges, streaks, and experience points.
- **Search:** Find topics and tools within the learning experience.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Browser local storage for selected learning state

The project is a static front-end prototype. It does not provide brokerage, trading, account aggregation, or portfolio execution functionality.

## Run locally

Clone the repository and open `investing_platform.html` in a modern browser:

```bash
git clone https://github.com/PVSSP656/Wealth-Mind.git
cd Wealth-Mind
```

You can also serve the folder with a local static web server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

The root `index.html` redirects to `investing_platform.html`.

## Important implementation notes

- Learning progress and recent searches use browser `localStorage`; they are local to the browser and are not a cloud-synced user account.
- The AI assistant currently attempts a direct browser request to the Anthropic Messages API. A production implementation must route requests through a secure server-side service, keep credentials out of client-side code, and handle provider authentication, rate limits, privacy, and error responses.
- Financial rules and product information need regular review against current official sources before being presented as current guidance.

## Responsible next steps

1. Move AI-provider communication behind a secure backend and remove any client-side secret handling.
2. Add source citations and last-reviewed dates to tax and product lessons.
3. Test calculator formulas and edge cases independently.
4. Add accessibility and responsive-layout checks.
5. Clearly distinguish hypothetical simulator outputs from forecasts.

## Author

**P. V. S. Subramanya Prasad**
