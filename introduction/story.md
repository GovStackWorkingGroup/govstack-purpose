---
title: How a country builds a service with GovStack
status: draft
abstract: An illustrative story of how deciders, funders, implementers and practitioners build a government service with GovStack, from strategy to operation.
---

*An illustrative story of how deciders, funders, implementers and practitioners build a government service with GovStack, from strategy to operation.*

## The problem

Amina wants to open a small bakery. She registers her business with the commercial registry. Then she gives the same name, address and identity number again to the tax office, the municipality and the health inspectorate. Each agency runs its own system, and none of them talks to the others.

In the back offices, practitioners re-type her data from one system into another and check her documents again. A service that could take a day takes weeks, and Amina stops trusting the online portal.

Amina's problem is not one agency's problem. It is the result of how the country plans, funds, builds and runs its digital government. So that is where the story starts.

## The cycle

{% stepper %}
{% step %}
### Deciders set the direction

The ministry of ICT and the national digital agency decide to build business registration as a shared service, on a government architecture that every agency follows. They adopt the GovStack rules and terms, so that ministries, agencies and suppliers describe their plans in the same structure and mean the same things by "person", "business" and "address".

Value propositions: [Consistent structure](../chapters/what_we_offer.md#consistent-structure), [Consensus on concepts](../chapters/what_we_offer.md#consensus-concepts)
{% endstep %}
{% step %}
### Funders commit

A development bank and the national budget fund the programme. The funders can read the plan because it follows the same structure as every other GovStack-based plan. They make funding depend on two things: components that connect across suppliers, and implementations that are checked against the specifications before they are paid for.

Value propositions: [Consistent structure](../chapters/what_we_offer.md#consistent-structure), [Technical interoperability](../chapters/what_we_offer.md#technical-interoperability), [Verification](../chapters/what_we_offer.md#verification)
{% endstep %}
{% step %}
### All four groups learn with their peers

Before the design begins, deciders, funders, implementers and practitioners join the GovStack learning community. They learn how digital government services and infrastructure are designed, and practise it on their own case: business registration. A lecturer from the national university joins them and brings the practice into the courses for future architects. They also meet peers from a country that already runs a shared business registration service, and ask what they would do differently today. The knowledge now sits in the country's own institutions, not only with its suppliers.

Value propositions: [Applied knowledge](../chapters/what_we_offer.md#applied-knowledge), [Global peer network](../chapters/what_we_offer.md#global-peer-network)
{% endstep %}
{% step %}
### Implementers and practitioners design the service

The digital agency's implementers catalogue the services involved and start with business registration. Together with practitioners from the registry, the tax office and the municipality, they map how the service works today and design how it should work for Amina. They use the GovStack service patterns and the methodology of the Implementation Playbook.

Value proposition: [Human-centred implementation](../chapters/what_we_offer.md#human-centred-implementation)
{% endstep %}
{% step %}
### Implementers design the architecture

The implementers compose the service from Building Blocks: identity, registration, payments and messaging, connected through an information mediator. Each Building Block follows the GovStack functional requirements and APIs, so it can come from any supplier and be reused by the next service. Because the rules and formats are machine-readable, the implementers draft and check the architecture with AI tools, and the interfaces they specify can later serve AI assistants as well as people. They study the integrations in the demo environment before they write their own.

Value propositions: [Modular, reusable components](../chapters/what_we_offer.md#modular-reusable-components), [Technical interoperability](../chapters/what_we_offer.md#technical-interoperability), [AI-native design](../chapters/what_we_offer.md#ai-native-design), [AI-consumable interfaces](../chapters/what_we_offer.md#ai-consumable-interfaces), [Integration examples](../chapters/what_we_offer.md#integration-examples)
{% endstep %}
{% step %}
### Implementers and funders procure

The implementers adapt the GovStack specifications to local needs and write them into the tender. Before they publish it, they and the funders research the GovStack marketplace: which software already fulfils the specifications, and which providers have done this work before.

Value propositions: [Market visibility](../chapters/what_we_offer.md#market-visibility), [Technical interoperability](../chapters/what_we_offer.md#technical-interoperability)
{% endstep %}
{% step %}
### Providers build, and everyone verifies

The selected providers build and connect the Building Blocks. Lint and behaviour tests check each implementation against the GovStack specifications, so the implementers know it works and the funders know what they pay for.

Value proposition: [Verification](../chapters/what_we_offer.md#verification)
{% endstep %}
{% step %}
### Practitioners run the service, and the cycle begins again

Practitioners in every agency now see the same record in their own back-office systems. They tell the implementers what works and what does not, and share their experience with a GovStack Working Group. In the learning community, they are now the peers whom other countries ask for advice. The next service, a building permit, reuses the same Building Blocks and starts the cycle again.

Value propositions: [Modular, reusable components](../chapters/what_we_offer.md#modular-reusable-components), [Human-centred implementation](../chapters/what_we_offer.md#human-centred-implementation), [Global peer network](../chapters/what_we_offer.md#global-peer-network)
{% endstep %}
{% endstepper %}

## The result

Amina enters her details once, pays once and receives her licences in a day. She does not know that four groups planned, funded, built and ran the service together. She notices that it works.

Read on: [Why GovStack exists](../chapters/why_govstack_exists.md), or see [what each group gains](../chapters/who_we_serve.md).
