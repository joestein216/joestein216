# Joe Stein

I build software around the people, data, and business processes it serves. My interests span application architecture, product engineering, and the evolving relationship between engineers and AI.

## Ask about my work

The easiest way to explore my engineering experience, projects, and approach to building software is to ask.

[![Ask a question. Pull the receipts. Visit joestein.dev, an interactive engineering portfolio.](https://joestein.dev/social/portfolio-v1.png)](https://joestein.dev)

**[Explore joestein.dev](https://joestein.dev)** — a conversational engineering portfolio with answers grounded in structured records of my work.

## Beyond the public repositories

Much of my engineering work lives in private company repositories. At The Estée Lauder Companies, a Fortune 500 enterprise, I built and modernized applications for global supply chain, manufacturing, and internal business operations. At Booker, I helped evolve multi-tenant SaaS for salon and spa booking, point of sale, and business management from a Series B startup through its acquisition by Mindbody, contributing to shared payments and mobile integrations. At Paycor, my work included enterprise payroll, performance engineering, automation, and financial integrations.

The public repositories below represent a more recent collection of hands-on engineering work.

## How I build

I start with the business domain, make data and integration contracts explicit, and let those contracts inform the application architecture. I favor semantic interfaces, separation of concerns, and native platform capabilities over unnecessary abstraction.

```mermaid
flowchart LR
    A["Business domain"] --> B["Explicit contracts"]
    B --> C["Interfaces & integrations"]
    C --> D["Verified behavior"]
    D -. Feedback .-> A
```

An agent-friendly codebase should also be an engineer-friendly codebase. Clear contracts, consistent conventions, focused tests, and documented decisions give contributors the context to work independently and improve the system.

AI changes how I build, not what I'm accountable for: security, quality, user experience, cost, and maintainability.

## Selected projects

### Archtypica — vinyl catalogue and storefront

A Next.js and Sanity application for browsing and maintaining a catalogue of more than 6,000 vinyl records. Optimized image delivery, reserved artwork dimensions, incremental loading, and persistent cart state demonstrate the architectural foundations of a responsive, image-intensive commerce experience.

[Live catalogue](https://www.archtypica.com/vinyl) · [Source](https://github.com/joestein216/monorepo/tree/main/apps/archtypica)

### LUFF Photography — folder-driven publishing

A Next.js photography portfolio backed by Dropbox. Native folder automations convert HEIC images to JPEG and move them into a published collection; server-side OAuth and temporary image delivery connect that collection to a responsive gallery. The photographer publishes through tools they already use.

[Live portfolio](https://www.luffphoto.com/) · [Source](https://github.com/joestein216/luffphoto)

### Freaky Frank — interactive electronic press kit

A structured-content application for an artist's mixes, performance videos, event listings, and booking inquiries. Built with Next.js and Sanity, it provides browser-based content management and reuses application patterns developed for music and event promotion.

[Live EPK](https://www.freakyfrank.com) · [Source](https://github.com/joestein216/monorepo/tree/main/apps/freakyfrank)

## The making of joestein.dev

The portfolio is also one of its own portfolio pieces. I documented the engineering decisions behind it: structured content, semantic interface contracts, evidence-supported AI responses, and collaborative human–AI development.

[![The making of joestein.dev — structured content, grounded AI, and human judgment.](https://joestein.dev/social/colophon-v1.png)](https://joestein.dev/colophon)

[Read the build story](https://joestein.dev/colophon) · [Explore the implementation](https://github.com/joestein216/monorepo/tree/main/apps/joestein.dev)

![Bring your things… do your thing! A gramophone connects familiar inputs to digital outcomes.](https://joestein.dev/brand/welcome-banner.svg)
