# Hi, I'm Ronnie

I'm a senior software engineer in Kampala, Uganda. I work on backends and applied AI, mostly in TypeScript and Python, and I've been shipping production software for more than five years.

Most of what I build lives in private repositories, so the contribution graph says more about my work than the repo list does. The write-ups are on my portfolio: [portfolio.builtbyron.com](https://portfolio.builtbyron.com).

## What I'm working on

**[Ezro](https://portfolio.builtbyron.com/projects/ezro), Applied AI Engineer.** An AI support agent for small businesses that handles chat, email, SMS, WhatsApp and phone. I built the agent runtime on the Claude and OpenAI APIs, an MCP server with OAuth and a consent screen, and a 453-case eval suite that grades each case on what changed in the underlying systems, not on what the agent said.

**[Hitaji Technologies](https://portfolio.builtbyron.com/projects/hitaji-360), Founding Engineer.** A multi-tenant business platform for schools, SACCOs and other organisations in Uganda. I built the core of the payments service: idempotent payment and refund APIs, Flutterwave and MTN Mobile Money, and a transactional outbox so a payment that succeeds is never lost on the way to the ledger.

**[Fundify](https://portfolio.builtbyron.com/projects/fundify).** Software for investment clubs, with about 108 test files on the money logic alone.

## In the open

- **[quickjs-emscripten #265](https://github.com/justjake/quickjs-emscripten/pull/265).** A fix for Asyncify runtimes that break after a guest awaits more than one host call. I found it while running model-written code in a sandbox, and the [reproduction](https://github.com/TheBoyWhoLivedd/quickjs-emscripten-asyncify-multi-await-repro) shows exactly where it starts to fail.
- **[nitro #5164](https://github.com/nitrojs/nitro/issues/5164).** A start-up regression I traced back to the change that introduced it.
- **[procurement-sms](https://github.com/TheBoyWhoLivedd/procurement-sms).** A procurement system for construction companies: weekly material plans, transfers between sites and warehouse stock.
- **[Material-Schedule](https://github.com/TheBoyWhoLivedd/Material-Schedule).** Works out construction materials from a bill of quantities and tracks what has been allocated to each project. Built for a unit at the Uganda Revenue Authority.

## Before this

- **Trilogy (Khoros):** cut CloudWatch spend by 71%, about $181K a year.
- **Turing:** pod lead on a Google DeepMind project, turning Gemini's failures on real repositories into training and evaluation tasks.
- **Uganda Revenue Authority:** two years building the portal financial institutions use to file cross-border account data.

## Reach me

[Portfolio](https://portfolio.builtbyron.com) · [LinkedIn](https://www.linkedin.com/in/ayesigwar/)
