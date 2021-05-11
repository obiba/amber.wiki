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

![Amber platform](images/amber-platform.png)

The API server will be designed as promoted by Feathersjs (see [Design patterns for modern web APIs](https://blog.feathersjs.com/design-patterns-for-modern-web-apis-1f046635215)), with a services oriented multi-layer architecture.

![Amber layers](images/amber-layers.png)

### Domain

The domain is similar to the one of Maelstrom's as implemented in Mica:

* Participant: can be walk-in or seeded or self-registered
* Consent: ignored for now
* Study: research objectives
  * Population: partition of the Participants
    * Data Collection Event: data collection flow that applies to a Population
* Dataset: data captured (list of records) using a Form during a Data Collection Event
* Form: data capture
* Interview: a set of interdependent and ordered Forms
* User: with roles admin (all permissions), manager (CRUD studies), interviewer (collect data), participant (own data access)

![Amber data model](images/amber-data-model.png)

For the phase 1 of development the data model will be limited to:

* Study
  * Population: walk-in participants only, no Participant registration is required
    * Data Collection Event
* Dataset
* Form
* User: with roles admin (all permissions), manager (CRUD studies), interviewer (collect data)

![Amber data model - phase 1](images/amber-data-model-1.png)

### Technical Features

#### Authentication and Authorization

In Feathers, multiple authentication strategies can be defined:

* local
* oauth

#### Internationalization

Error messages can be internationalized, using [i18next](https://www.i18next.com/). Supported languages and i18n files need to be configurable.

#### Mailer

Some emails will need to be sent, for user management mainly (reset password etc.). Use [nodemailer](https://nodemailer.com/) with a template engine (email templates needs to be configurable).

### Web Services

The web services operations:

* CRUD operations on the data model
* data exports
* user management

#### CRUD Services

The CRUD services are inteded to be used by the Amber-Admin front end.

| Path        | Description         |
| ----------- | ------------------- |
| `/users`    | Users management    |
| `/studies`  | Studies management  |
| `/forms`    | Forms management    |
| `/datasets` | Datasets management |
| `/files`    | File store for attachments |

* Study: required field: `name`
  * creation: for phase 1, the default population will have an `undefined` participants selection rule, for walk-in participants.
  * deletion: remove associated documents (forms, permissions etc.). Datasets are not deleted (unless explicitly).
* Form: required field: `name`
  * creation: `enabled` is `false`
  * deletion: Datasets are not deleted (unless explicitly).
  * update:
    * status: draft (being developped, available for testing by advanced users), published (available for data collection), pause (), archived ()
    * versioning?
* Dataset: required field: `formId`, `studyId`, `populationId` and `dceId`

General note: the `owner` of an entity (study, form) will be user at creation time.

#### Data Collection Services

| Path                          | Description         |
| ----------------------------- | ------------------- |
| `/dataset/:datasetId/records` | Dataset records management |
| `/dataset/:datasetId/variables` | Dataset data dictionary management (driven by associated Form) |
| `/dataset/:datasetId/_export?format=:format` | Dataset export |



## Test/Demo Plan

*How can the feature be tested or demonstrated. It is important to describe this in fairly great details so anyone can perform the demo or test.*

## Unresolved Issues

*This should highlight any issues that should be addressed in further specifications, and not problems with the specification itself; since any
specification with problems cannot be approved.*
