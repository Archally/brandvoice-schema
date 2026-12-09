# Example - FitPulse (B2C Fitness Coaching App)

A complete Brandvoice **v1.9.3** model for **FitPulse**, a fictional B2C AI-powered fitness coaching app for busy professionals who want personalized workouts adapted to their schedule, energy level, and available equipment.

It applies the **JTBD + StoryBrand** strategy profile across all four Brandvoice planes.

## Layout

```text
.brandvoice/v1.9/
  brandvoice.yaml                          root metadata and plane references
  market/
    landscape.market.yaml                  markets and market forces
    competition.market.yaml                competitor profiles, pricing, need-fit
    opportunities.market.yaml              opportunities, position maps, white spaces
  strategy/
    brand-core.strategy.yaml               brand identity, brand script, verbal guidelines
    market-product.strategy.yaml           actors, needs, offerings, positioning
    messaging.strategy.yaml                message houses, messages, journey stages
  activation/
    channels.activation.yaml               acquisition and retention channels
    campaigns.activation.yaml              programs, campaigns, content pillars and assets
  governance/
    evidence.governance.yaml               research evidence with confidence levels
    decisions.governance.yaml              recorded strategic decisions and risks
    measurement.governance.yaml            measurable outcomes and KPIs
```

## Validate and query

From the repository root (after `npm ci` and `npm run build`):

```bash
npm run validate -- examples/fitness-app/.brandvoice/v1.9 --schemas schema/v1.9
npm run model -- examples/fitness-app/.brandvoice/v1.9 --stats
npm run check -- examples/fitness-app/.brandvoice/v1.9
```

See also: [All examples](../README.md) · [Chronoflow B2B example](../time-management/) · [Modeling guide](../../docs/modeling-guide.md).
