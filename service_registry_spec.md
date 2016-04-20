# Service Registry Spec

All service should advertise their capabilities to a central, well-known service. The discovery of the registry service should be simple for any client components, so a simple HTTP endpoint should be used. 

Retrieving a reference to all dependent services may not be the best approach for most applications. The best design would be to perform capacity-based service requests and let the platform pick the right service to handle the request and provide a response. This approach put a great deal of burden on the capability descriptors and the capacity of the platform to find one or more services to handle the request. Also, the end-to-end testing of any piece of software might be hard, as we can't be 100% sure of which service will handle the request. 

Each request should include the following information: 

- capability-descriptor
- credentials (JWT token)
- request-handling-strategy
- response-packaging-strategy
- payload

## Capability Descriptor

All services should be accessible based on their capabilities instead of their signature. By asking for a service able to write an accounting journal record, you should 

- **target-schema**: The service must be able to handle this schema (including version). A schema is expressed using a unique URN that can be resolved through the registry:ex: organizations:1:1. Schema might also be expressed using wildcards: ex: organizations:*:* (or just 'organizations')
- **related**: Operation might be on a logically related element, like adding a member to an organization. In this case, the related field would be members
- **group**: General service group we target.ex: accounting, system, analytics, etc. Groups are hierarchical and
and be specified as a wild card syntax: accounting:billing or accounting:**:archiving
- **action-descriptor**: actions are hierarchical and can be expressed using wild-card to match multiple services. ex: load, save, create, remove, list, import. 

The capability is a question to the platform: Find any service able to 'add' a 'members' to an organization. 

### Credentials

- JWT token
- **security-level**

### Request Handling Strategy

- strategy: parallel, fastest, best (includes criterias), aggregate, reduce
- **service uuid**: make sure the request is handled by a specific service
- **parallel**: Number of services allowed to process this request
- **delay**: Number of ms before executing the request
- **execute_at**: Specific time

### Response Packaging Strategy
- intersection | union
- apply security restrictions?? 
- l10n
- formatter: xml, json, csv, pdf, html, etc.
- processing pipeline??

### Payload

The payload is the actual data that will be processed.

## Service Interceptors

While some services are providing direct capabilities, some might be executed before, after or around existing ones. Instead on relying on event broadcasting, which are often brittle because of broken exception chain, it's better to have side-effect services. 


## Head Request

In order to understand how a specific request will be executed, clients may perform HEAD requests, which will resolve all services but instead of executing the request, the execution plan will be returned. This is interesting to debug a system and understand which services will be involved in producing the response. 

## Service Registration

## Schemas

Schemas are registered and versioned to ensure that we can work with common data structures for all services. 

### Register a schema

