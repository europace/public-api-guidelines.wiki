# 1. Introduction

Europace provides access to it’s core business functionality via RESTful APIs with a JSON payload. These APIs are engineered, deployed, operated and maintained as microservices in a distributed environment. Designing high-quality, long-lasting and easy to use APIs is crucial to us because of the increasing requirements to include Europace platform functionality into 3rd party software.

Regarding this, we follow “API First” principle as one of our most important engineering goals. API Microservices are first defined outside of the code and ideally reviewed by peers before implementation begins.

API First embraces quality related standards and a high quality review procedure. With following these principles we aim to create APIs:

* easy to understand and learn
* general and abstracted from specific implementation and use cases
* robust and easy to use
* with a common look and feel
* with a consistent RESTful style and syntax

Ideally, all Europace APIs will look like the same author created them.

## Conventions Used in These Guidelines

The requirement level keywords "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" used in this document (case insensitive) are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Europace specific information

The purpose of our "RESTful API guidelines" is to define standards to successfully establish "consistent API look and feel" quality. This document is drafted and owned by the Europace API developers. Teams are responsible to fulfill these guidelines during API development and are encouraged to contribute to guideline evolution via pull requests.

These guidelines will, to some extent, remain work in progress as our work evolves, but teams can confidently follow and trust them.

In case guidelines are changing, following rules apply:

* existing APIs don’t have to be changed, but we recommend it
* clients of existing APIs have to cope with these APIs based on outdated rules
* new APIs have to respect the current guidelines

Furthermore you should keep in mind that once an API becomes public externally available, it has to be re-reviewed and changed according to current guidelines - for sake of overall consistency.
