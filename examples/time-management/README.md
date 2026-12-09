# Example - Chronoflow (B2B SaaS Engineering Time Intelligence)

A complete Brandvoice **v1.9.3** model for **Chronoflow**, a fictional B2B SaaS platform that helps engineering teams see where their time goes, spot workflow bottlenecks, and protect deep work without surveillance or micromanagement.

It applies the **JTBD + Message House** strategy profile and extends the base four-plane structure with **market ecosystem players** and **governance experiments**.

## Layout

```text
.brandvoice/v1.9/
  brandvoice.yaml                          root metadata and plane references
  market/
    landscape.market.yaml                  B2B engineering productivity market and forces
    competition.market.yaml                direct and substitute competitors
    ecosystem.market.yaml                  ecosystem partners and integration allies
    opportunities.market.yaml              white-space theses and positioning maps
  strategy/
    brand-core.strategy.yaml               brand purpose, voice, and verbal guidelines
    market-product.strategy.yaml           engineering buyer/user actors, needs, offerings
    messaging.strategy.yaml                message house, proof points, journey messaging
  activation/
    channels.activation.yaml               B2B developer and leadership channels
    campaigns.activation.yaml              programs, campaigns, and content assets
  governance/
    evidence.governance.yaml               triangulated market and customer evidence
    decisions.governance.yaml              positioning decisions and risks
    measurement.governance.yaml            north-star outcomes and KPIs
    experiments.governance.yaml            validation hypotheses and test designs
```

## Validate and query

From the repository root (after `npm ci` and `npm run build`):

```bash
npm run validate -- examples/time-management/.brandvoice/v1.9 --schemas schema/v1.9
npm run model -- examples/time-management/.brandvoice/v1.9 --stats
npm run check -- examples/time-management/.brandvoice/v1.9
```

See also: [All examples](../README.md) · [FitPulse B2C example](../fitness-app/) · [Modeling guide](../../docs/modeling-guide.md).
