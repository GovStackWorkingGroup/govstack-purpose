---
title: What we offer
status: draft
abstract: What GovStack offers, the qualities all its offerings share, and the promise and value propositions of each offering.
---

*What GovStack offers, the qualities all its offerings share, and the promise and value propositions of each offering.*

GovStack's offerings help countries design their digital government services and infrastructure on their own terms. This chapter sets out the qualities all offerings share, and then the promise and the value propositions of each offering.

Each value proposition has a stable identifier in the `govstack:value:` namespace, so that contributors can reference it in GovStack publications. The value propositions are defined in [`resources/value_propositions.yml`](../resources/value_propositions.yml). This chapter presents them; where the two differ, the register applies.

## Qualities of our offerings

Every offering is built to provide three qualities:

- **Consistency in design**: Our offerings follow one framework that defines entities, relationships and formats. Countries can rely on consistency across all GovStack publications and can use the same framework in their own design work. For example, the framework sets how Building Blocks relate to functionalities and requirements. A Building Block is a reusable software component that provides one basic digital service, such as identity or payments, and can be combined with others across services.
- **Proven practices**: Our offerings collect practices that have worked in countries around the world, combine them where possible, and describe them in plain language and technical detail. Other countries can then reuse the methods, organisational models and technical solutions behind them. For example, the Information Mediator Building Block specification extends the practice of synchronous data exchange with a publish–subscribe component.
- **Tested innovation**: Our offerings help public administrations keep pace with technology. They guide them towards innovations that have been tested and add value, not those at the top of the hype curve. For example, AI chatbots that access government data through secure, specified interfaces.

## Value proposition of publications

{% hint style="success" label="Our promise" %}
With GovStack publications, countries build their own stack, digital services and infrastructure.
{% endhint %}

A stack is the set of software components, such as Building Blocks, that a country combines to deliver its digital services. "Their own" means sovereign: the country decides what to build and keeps the knowledge to run and change it. The value propositions of publications spell out this promise.

Publications are GovStack's core offering and form the open technical blueprint named in our mission. There are four types:

- **Reference Architecture**: how Building Blocks and other components fit together.
- **Specifications**: what each Building Block must do and how it connects to others.
- **Guides**: how to apply the architecture and specifications in a real project.
- **Terminology**: a shared vocabulary for everyone involved.

### What deciders, funders and implementers gain

By using GovStack publications, deciders, funders and implementers gain the following value propositions.

<a id="consistent-structure"></a>

#### Consistent structure

Identifier: `govstack:value:consistent-structure`

Deciders, funders and implementers can plan a stack together in the same structure and format, so that plans can be compared, combined and reviewed.

<a id="ai-native-design"></a>

#### AI-native design

Identifier: `govstack:value:ai-native-design`

Implementers can make the specifications of their stack AI-native by following GovStack's rules and format, so that AI tools can read, check and maintain them as well as people can.

<a id="consensus-concepts"></a>

#### Consensus on concepts

Identifier: `govstack:value:consensus-concepts`

Deciders, funders and implementers can agree on scope and core concepts before design starts, because they all use the same terms and the same architecture.

<a id="modular-reusable-components"></a>

#### Modular, reusable components

Identifier: `govstack:value:modular-reusable-components`

Implementers can build a stack from modular components that scale and can be reused across sectors, instead of building the same capability again for each service.

<a id="technical-interoperability"></a>

#### Technical interoperability

Identifier: `govstack:value:technical-interoperability`

Implementers can connect components from different suppliers, because each component implements the same functional requirements and APIs.

<a id="ai-consumable-interfaces"></a>

#### AI-consumable interfaces

Identifier: `govstack:value:ai-consumable-interfaces`

Implementers can let AI assistants and agents use government data and services through secure, specified interfaces.

<a id="verification"></a>

#### Verification

Identifier: `govstack:value:verification`

Implementers and funders can check that an implementation meets GovStack specifications, using lint and behaviour tests.

<a id="human-centred-implementation"></a>

#### Human-centred implementation

Identifier: `govstack:value:human-centred-implementation`

Implementers can design services around the people who use them and the context they work in, using service patterns, organisational and legal guidance, and a proven methodology.

### How to unlock the value proposition

Countries, meaning their deciders, funders, implementers and practitioners, build their own stack, services and infrastructure by adopting these parts of GovStack's work:

| Adopt … | using … | to achieve … |
|---|---|---|
| **Rules and format** | <span data-urn="govstack:spec">Specification Framework</span> | [Consistent structure](#consistent-structure), [AI-native design](#ai-native-design) |
| **Scope and language** | <span data-urn="govstack:ra:architecture#common-terminology">Common terminology</span>, <span data-urn="govstack:ra:architecture#interoperability-architecture">Interoperability architecture</span> | [Consensus on concepts](#consensus-concepts) |
| **Functionalities** | <span data-urn="govstack:spec:cfr">Cross-Functional Requirements</span>, <span data-urn="govstack:spec:bb:<name>#functional-requirements">Building Block functional requirements</span> | [Modular, reusable components](#modular-reusable-components), [Technical interoperability](#technical-interoperability), [AI-consumable interfaces](#ai-consumable-interfaces) |
| **Interface design** | <span data-urn="govstack:spec:cfr#api-ruleset">CFR API Ruleset</span>, <span data-urn="govstack:spec:bb:<name>#api-specification">Building Block API specifications</span> | [Technical interoperability](#technical-interoperability), [AI-consumable interfaces](#ai-consumable-interfaces) |
| **Testing mechanism** | <span data-urn="govstack:spec:bb:<name>#test-cases">Lint and behaviour test cases</span> (to be developed) | [Verification](#verification) |
| **User experience** | <span data-urn="govstack:guide:service-patterns">Service Patterns</span> | [Human-centred implementation](#human-centred-implementation) |
| **Semantic, organisational and legal recommendations** | <span data-urn="govstack:guide:ai-readiness">AI Readiness</span>, <span data-urn="govstack:guide:security">Security</span>, <span data-urn="govstack:guide:eidas-wallet">Wallet Building Block eIDAS 2.0 Implementation</span>, <span data-urn="govstack:guide:implementation-playbook">Implementation Playbook</span> | [Human-centred implementation](#human-centred-implementation) |
| **Methodology** | <span data-urn="govstack:guide:implementation-playbook">Implementation Playbook</span> | [Human-centred implementation](#human-centred-implementation) |

## Value proposition of the marketplace

{% hint style="success" label="Our promise" %}
With the GovStack marketplace, funders and implementers find software and services that fit GovStack before they procure.
{% endhint %}

The marketplace brings governments looking for software and services together with providers whose offers are aligned with GovStack specifications.

### What funders, implementers and providers gain

<a id="market-visibility"></a>

#### Market visibility

Identifier: `govstack:value:market-visibility`

Funders and implementers can find software and services that match their needs before procurement, and providers can show how far their offers fulfil GovStack specifications.

In practice, market visibility means:

- **Funders and implementers** can research the market before procurement: they search for software and services that match their needs.
- **Software providers** can assess their software products against GovStack specifications and publish their degree of fulfilment.
- **Service providers** can publish their experience in contributing to or implementing GovStack offerings, and offer services based on it.

#### Technical interoperability

Identifier: `govstack:value:technical-interoperability`

The marketplace also delivers [technical interoperability](#technical-interoperability), defined under the value proposition of publications: software listed with tested API and functional conformance connects to other GovStack components.

### How to unlock the value proposition

| Choose software tested for … | by … | to achieve … |
|---|---|---|
| Functional conformance | manual self-declaration | [Market visibility](#market-visibility) for functionally aligned software |
| API conformance | automated linting scripts | [Technical interoperability](#technical-interoperability) of stack components |
| Functional conformance | automated scenarios | [Technical interoperability](#technical-interoperability) of stack components |

## Value proposition of the demo environment ("sandbox")

{% hint style="success" label="Our promise" %}
With the GovStack demo environment, deciders and implementers see Building Blocks working together in realistic government services.
{% endhint %}

The demo environment shows Building Blocks working together in realistic government services. It helps two audiences: deciders and implementers.

### What deciders and implementers gain

#### Consensus on concepts

Identifier: `govstack:value:consensus-concepts`

The demo environment also delivers [consensus on concepts](#consensus-concepts), defined under the value proposition of publications. Deciders, including non-technical audiences, see how a government service uses Building Blocks, without reading code.

<a id="integration-examples"></a>

#### Integration examples

Identifier: `govstack:value:integration-examples`

Implementers, such as developers and architects, can see how services integrate with Building Blocks in practice, including methods, coding practices and API endpoints, before they build their own.

## Value proposition of the learning community

{% hint style="success" label="Our promise" %}
With the GovStack learning community, deciders, funders, implementers, practitioners, academia and contributors build their own and their institutions' capacity to design digital government services and infrastructure.
{% endhint %}

The learning community includes:

- **Women in GovTech Challenge (WIGTC)**
- **Architects Training**

### What deciders, funders, implementers, practitioners, academia and contributors gain

<a id="applied-knowledge"></a>

#### Applied knowledge

Identifier: `govstack:value:applied-knowledge`

Deciders, funders, implementers, practitioners, academia and contributors can learn how digital government services and infrastructure are designed, and put it into practice in their own institutions, so that the capacity stays there.

<a id="global-peer-network"></a>

#### Global peer network

Identifier: `govstack:value:global-peer-network`

Deciders, funders, implementers, practitioners, academia and contributors can exchange experience with peers around the world who face similar challenges, so that they can build on what has worked elsewhere and know whom to ask.
