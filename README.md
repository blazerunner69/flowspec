# FlowSpec

**A more thoughtful UX review, with AI as a second pair of eyes.**

FlowSpec is an early-stage open-source project exploring how AI can help designers review user flows and catch interaction gaps before handoff.

A screen can look finished while the experience around it is still incomplete. What happens when a payment is pending? When a request fails? When there is no data to show? When someone needs to recover after an unexpected action?

FlowSpec aims to make those questions easier to ask, investigate and document.

> **Project status:** Concept and initial planning. The features described below are goals, not capabilities that are already implemented.

## Why this project?

AI tools have made it easier to create interface concepts and working screens. But a collection of polished screens does not automatically describe a complete user experience.

Designers and developers still need to think through the states, transitions and less-happy paths that make a product usable in real situations. These details can be missed, especially in small teams where one person may be covering several roles.

FlowSpec will explore a practical way to review those journeys and turn observations into clear next steps.

## What I want to explore

- **User-flow review** — understand the screens and transitions that make up a journey.
- **Missing-state prompts** — look for scenarios such as loading, empty, error, pending and recovery states.
- **Interaction questions** — surface unclear transitions, duplicate actions and possible dead ends.
- **Evidence-linked findings** — connect each observation to the relevant screen or transition where possible.
- **Developer handoff** — turn reviewed findings into structured notes and acceptance criteria.
- **Figma as a starting point** — explore how the tool could fit into an existing design workflow.

These are planned areas of exploration. They are not implemented features yet.

## Initial scope

The first milestone will be deliberately small:

1. Define a simple format for describing screens, actions and transitions.
2. Create a small set of transparent, rule-based checks for common flow gaps.
3. Run those checks against example journeys.
4. Present findings with a clear explanation of what was observed and why it may matter.
5. Explore where AI adds useful context, without treating every AI suggestion as a confirmed defect.

The initial version should be useful even before any AI integration. Rules should be explainable, and uncertain observations should be presented as prompts for review rather than definitive failures.

## Principles

- **Useful over flashy:** focus on real interaction details, not screen generation.
- **Explain the finding:** show the reasoning and supporting context behind each suggestion.
- **Keep designers in control:** AI suggestions should support judgement, not replace it.
- **Be honest about uncertainty:** distinguish measurable checks from subjective UX recommendations.
- **Build in the open:** document decisions, limitations and progress as the project develops.

## Current status

This repository is the starting point for the project. The product direction, first checks and technical approach are still being worked out. There is no released plugin or established user base at this stage.

Ideas, questions and thoughtful feedback are welcome as the project takes shape.

## Contributing

It is early, so the most useful contributions right now are:

- feedback on the problem and proposed scope;
- examples of real user-flow edge cases;
- suggestions for clear, testable UX checks;
- discussion of privacy and responsible use of AI in design tools.

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for the current contribution approach.

## License

This project is intended to be released under the MIT License. See [LICENSE](LICENSE).


## Try the browser prototype

The first interactive prototype is available in `index.html`. It runs entirely in your browser and does not need an API key or send data to a server.

To try it locally, download or clone the repository and open `index.html` in a modern browser.

### What the prototype currently does

- Shows sample checkout, login and onboarding journeys.
- Runs a small set of transparent, rule-based review prompts.
- Displays findings with priority, rule ID, explanation and a suggested next step.
- Keeps all sample data in the browser.

### Current limitations

This is an early demonstration, not a Figma integration or an AI-powered analyser. The sample journeys and checks are intentionally limited. Findings are prompts for human review, not proof of a UX defect.

### Publish a live demo with GitHub Pages

In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/(root)`, then save. GitHub Pages will publish the root `index.html` as the site entry point. See the [GitHub Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).
