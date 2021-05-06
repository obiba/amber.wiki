## Summary

The Amber's server application exposes a web services API only. This application manages the data model of Amber, persisted in a database, and requires proper authentication and authorization.

The data model includes:
* users
* particpants/patients
* projects/studies
* questionnaires
* interviews
* ...

## Rational

The architecture of Amber aims at being scalable, thus the separation of the web services from the user interface applications. An API-oriented architecture can also allow to extend capabilities in the future, with the addition of microservices.

## User Stories

*Describe simply who is doing what and how to obtain the result.*

| #   | Who           | What          | How           | Result        |
| --- | ------------- | ------------- | ------------- | ------------- |
| 1   |               |               |               |               |
| 2   |               |               |               |               |
| ... |               |               |               |               |

## Scope

Backend components: database, server application, file store etc.

## Design and Implementation Plan

The implementation will use the [Node.js](https://nodejs.org/) stack (for scalability and modularity), more specifically the [Feathers](https://feathersjs.com/) one, for rapid development of realtime services API, with built-in authentication support. The [Feathers ecosystem](https://github.com/feathersjs/awesome-feathersjs) will be a source of useful extensions and inspirations.

### Domain

The domain is similar to the one of Mica:

* Participant: can be walk-in or seeded or self-registered
* Consent: ignored for now
* Study: research objectives
* Population: partition of the Participants
* Data Collection Event: data collection flow that applies to a Population
* Dataset: data captured using a Form during a Data Collection Event
* Form: data capture
* Interview: a set of interdependent and ordered Forms

![Amber data model](images/amber-data-model.png)

### Web Services

### UI Mockups

## Test/Demo Plan

*How can the feature be tested or demonstrated. It is important to describe this in fairly great details so anyone can perform the demo or test.*

## Unresolved Issues

*This should highlight any issues that should be addressed in further specifications, and not problems with the specification itself; since any
specification with problems cannot be approved.*
