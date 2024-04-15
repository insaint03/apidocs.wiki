# API docs

## the GOAL
Build restful API document fast and easy - replacing swagger editor functionality is the ultimate goal

## the Value position
OpenAPI Specification and it derivative Swagger editor are greate tools, but it has over-featured for simple documenting use.

As of its features shown, above tools targetting multiple purposes as such:
- [x] build api document
- [x] data schema migration
- [ ] server-side code generation
- [ ] test code generation
- [x] remote request triggering

Thus, the model structure gets multi-level layered hierarchy, which makes doc fragment reuse complicated.
i.e. Origin data schema (schemas) first defined, then it maps into input structure (parameters) but there is no conjugated links provided.
Yet those multi-layered highly-specified data structure burdened doc fragment reuse, building a single document generation ends with several copy-paste for dozens of similar request-response pairs.

## To Simplify
API docs, instead, suppose a document at 2 core-data models to comprise each API endpoints:
- [[datatype]] for parameter/model schema
- [[entity]] for request-response pair
and
- [[template]] to reuse doc components and grouping entities

## How to use
- define `datatype`/parameter structures in parameters (datatype) section.
datatypes are inheritable, which originated on primary types (e.g. boolean, number, string, array, object) and further derivatives.
Marking "migaration" names will further deliver schema migration later.
- build `templates` to categorizes entities. A template is also inheritable, and either cascading-layering possible.
- A single `entity` is a pair of a request and a corresponding response. because, the system MUST has a single response upon a single request, when neglecting any errors. If some request makes different responsed due to its input-parameter setting, it SHOULD be separatedly documentized. Since there, a single `enpoint` will be documentized as a group of multiple `entities`.
- User can overlapping multiple templates to reuse common request-response features.

## Product phases
- At primary MVP model, the system would make a downloadable `yaml` and its preview screen.
  - A user might: `upload a data file > see & edit API docs`
- then either 2-way migration features will be added:
  - OpenAPI spec transformation in/outs
  - connecting Github repositories for github-authenticated users

## (Expecting) Project phases
- Feb. 2024 design started
- Mar. 2024 project re-structured to meet vue3
- Apr. 2024 feed up primary modeling & preview feature
- May. 2024 uploading-downloading document
- Jun. 2024 2-way migration features
- mid-2024 open service public
