---
title: What we offer
status: draft
---

GovStack's offerings help countries design their digital government services and infrastructure on their own terms. This chapter sets out the qualities all offerings share, and then the promise and the value propositions of each offering.

Each value proposition has a stable identifier in the `govstack:value:` namespace, so that other publications, the marketplace and partners can reference it. The value propositions are defined in [`resources/value_propositions.yml`](../resources/value_propositions.yml). This chapter presents them; where the two differ, the register applies.

## Qualities of our offerings

Every offering is built to provide three qualities:

- **Consistency in design**: Our offerings follow one framework that defines entities, relationships and formats. Countries can rely on consistency across all GovStack publications and can use the same framework in their own design work, for example in how Building Blocks, functionalities and requirements relate to each other.
- **Proven practices**: Our offerings collect practices that have worked in countries around the world, combine them where possible, and describe them in plain language and technical detail, so that other countries can reuse the methods, organisational models and technical solutions behind them. For example, the X-Road data exchange architecture, extended with a publish–subscribe component.
- **Tested innovation**: Our offerings help public administrations keep pace with technology by guiding them towards innovations that have been tested and add value, not those at the top of the hype curve. For example, AI chatbots that access government data through secure, specified interfaces.

## Value proposition of publications

> **Our promise:** With GovStack publications, countries build their own stack, digital services and infrastructure.

"Their own" means sovereign: the country decides what to build and keeps the knowledge to run and change it. The value propositions below are what this promise consists of.

Publications are GovStack's core offering and form the open technical blueprint named in our mission. There are four types:

- **Reference Architecture**: how Building Blocks and other components fit together.
- **Specifications**: what each Building Block must do and how it connects to others.
- **Guides**: how to apply the architecture and specifications in a real project.
- **Terminology**: a shared vocabulary for everyone involved.

By using these publications, implementers gain:

| Value proposition | Identifier |
|---|---|
| <a id="consistent-structure"></a>**Consistent structure**: Implementers can plan an architecture with every stakeholder in the same structure and format, so that plans can be compared, combined and reviewed. | `govstack:value:consistent-structure` |
| <a id="ai-native-design"></a>**AI-native design**: Implementers can use AI tools to draft, check and maintain an architecture, because GovStack's rules and formats are written for machines as well as for people. | `govstack:value:ai-native-design` |
| <a id="consensus-concepts"></a>**Consensus on concepts**: Implementers can agree with every stakeholder on scope and core concepts before design starts, because everyone uses the same terms and the same architecture. | `govstack:value:consensus-concepts` |
| <a id="modular-reusable-components"></a>**Modular, reusable components**: Implementers can build a stack from modular components that scale and can be reused across sectors, instead of building the same capability again for each service. | `govstack:value:modular-reusable-components` |
| <a id="technical-interoperability"></a>**Technical interoperability**: Implementers can connect components from different suppliers, because each component implements the same functional requirements and APIs. | `govstack:value:technical-interoperability` |
| <a id="ai-consumable-interfaces"></a>**AI-consumable interfaces**: Implementers can let AI assistants and agents use government data and services through secure, specified interfaces. | `govstack:value:ai-consumable-interfaces` |
| <a id="verification"></a>**Verification**: Implementers can check that an implementation meets GovStack specifications, using lint and behaviour tests. | `govstack:value:verification` |
| <a id="human-centred-implementation"></a>**Human-centred implementation**: Implementers can design services around the people who use them and the context they work in, using service patterns, organisational and legal guidance, and a proven methodology. | `govstack:value:human-centred-implementation` |

### How to unlock the value proposition

Countries (deciders, funders, implementers) can build their own stack, services and infrastructure:

| Adopt … | using … | to achieve … |
|---|---|---|
| **Rules and format** | **Specification Framework**<br>Human: [Specification Framework](https://specs.govstack.global/architecture/5-specification-framework)<br>AI: TODO | [Consistent structure](#consistent-structure)<br>[AI-native design](#ai-native-design) |
| **Scope and language** | **Terminology**<br>Human: [Terminology](https://specs.govstack.global/architecture/2-common-terminology)<br>AI: TODO<br><br>**Architecture**<br>Human: [Interoperability Architecture chapter](https://specs.govstack.global/architecture/4-interoperability-architecture)<br>AI: TODO | [Consensus on concepts](#consensus-concepts) |
| **Functionalities** | **Cross-Functional Requirements**<br>Human: [Cross-Functional Requirements](https://specs.govstack.global/architecture/6-cross-functional-requirements)<br><br>**Building Block functional requirements**<br>Human: the functional requirements chapter of each Building Block | [Modular, reusable components](#modular-reusable-components)<br>[Technical interoperability](#technical-interoperability)<br>[AI-consumable interfaces](#ai-consumable-interfaces) |
| **Interface design** | **API Ruleset** (to be developed)<br>**Building Block API specifications** | [Technical interoperability](#technical-interoperability)<br>[AI-consumable interfaces](#ai-consumable-interfaces) |
| **Testing mechanism** | **Lint and behaviour test cases** (to be developed) | [Verification](#verification) |
| **User experience** | **Service Patterns**<br>Human: [Service Patterns](https://specs.govstack.global/service-patterns) | [Human-centred implementation](#human-centred-implementation) |
| **Semantic, organisational and legal recommendations** | **Trust Framework Reference Architecture**<br>[Wallet Building Block eIDAS 2.0 Implementation Guide](https://specs.govstack.global/impl-eidas-wallet) | [Human-centred implementation](#human-centred-implementation) |
| **Methodology** | **Implementation Playbook**<br>Human: [How to Use the Playbook](https://specs.govstack.global/implementation-playbook) | [Human-centred implementation](#human-centred-implementation) |

## Value proposition of the marketplace

> **Our promise:** With the GovStack marketplace, funders and implementers find software and services that fit GovStack before they procure.

The marketplace brings governments looking for software and services together with providers whose offers are aligned with GovStack specifications.

By using GovStack's marketplace, funders, implementers and providers gain:

| Value proposition | Identifier |
|---|---|
| <a id="market-visibility"></a>**Market visibility**: Funders and implementers can find software and services that match their needs before procurement, and providers can show how far their offers fulfil GovStack specifications. | `govstack:value:market-visibility` |
| **Technical interoperability** (see [above](#technical-interoperability)) | `govstack:value:technical-interoperability` |

In practice, market visibility means:

- **Funders and implementers** can research the market before procurement: they search for software and services that match their needs.
- **Software providers** can assess their software products against GovStack specifications and publish their degree of fulfilment.
- **Service providers** can publish their experience in contributing to or implementing GovStack offerings, and offer services based on it.

| Choose software that tested … | with … | to achieve … |
|---|---|---|
| Functional conformance | manual self-declaration | [Market visibility](#market-visibility) for functionally aligned software |
| API conformance | automated linting scripts | [Technical interoperability](#technical-interoperability) of architecture/stack components |
| Functional conformance | automated scenarios | [Technical interoperability](#technical-interoperability) of architecture/stack components |

## Value proposition of the demo environment ("sandbox")

> **Our promise:** With the GovStack demo environment, deciders and implementers see Building Blocks working together in realistic government services.

The demo environment shows Building Blocks working together in realistic government services. It helps three audiences:

- **Deciders (non-technical audiences)** see how a government service uses Building Blocks, without reading code.
- **Implementers (developers, architects)** see how services integrate with Building Blocks in practice, including methods, coding practices and API endpoints.

TODO: The text names three audiences but lists two. Add the third audience, or change "three" to "two". Name the value propositions of the demo environment and give them identifiers.

## Value proposition of the learning programmes

> **Our promise:** TODO: Write the promise of the learning programmes, in the form "With …, … can …".

TODO: Insert the learning programmes (WIGTC, peer-to-peer learning etc.) and their value propositions.
