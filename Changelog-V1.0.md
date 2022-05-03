
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- feat: add function for fetching leads by their key (#440)
- feat: cash-out premium payments (#416, #418, #425, #426, #428, #430, #431, #432)
- feat: route GET `/api/v1​/insurance​/proposals​/{proposal_id}/documents/{document_type}` - get document's file from a proposal as public (#413)
- feat: save product id in leads (#409)
- feat: add GetProductByExternalID function to products repo (#408)
- feat: add new type percentage and add formatted_string to return of Beneficiaries (#403)
- feat: add life critical illness insurance parser (#383)
- feat: add product listing route (#367)
    - route GET /admin/v1/insurance/products
    - route GET /api/v1/insurance/products
- feat: add life critical illness insurance parser (#383) (#407)
- feat: add broker proposal integrations (#372)
- feat: add kinship to beneficiaries (#369)
- feat: add product listing route (#367)
  - route GET /admin/v1/insurance/products
  - route GET /api/v1/insurance/products
- feat: add new func to extract coverage and benefits using group(#364)
- feat: add sales domain (#361)
- feat: add group to coverage in details (#359)
- feat: add disclaimer to coverage in details (#358)
- feat: add isPrimary to coverage in details (#356)
- feat: add admin routes for toggling workers availability (#354)
- feat: add create quote proxy route (#346)
- feat: improve proposals pooling batch (#317)

### Changed

- refactor: verify if a lead exists before inserting on ShowInterest use case (#443)
- refactor: vitta client create life sale and quotation (#393)
- feat: add ways of persisting fields on reporter logs (#396)
- refactor: update resource creation task (#378)
- refactor: add deprecated and changed tags from life routes (#377)
- refactor: add descriptions to single structs  (#376)
- chore: remove content range from list proposals public (#343)
- feat: add product type entries on worker reporter logs (#341)

### Deprecated

### Removed

- feat: removed unused fields related to a user from the lead entity (#445)

### Fixed

- fix: incorrect load of disclaimer in case of coverage dg (#421)
- fix: incorrect notification of a transaction error (#374)
- fix: added specialized structs to fix doc exhibition of translated structs (#373)
- fix: added backward compatibility to covertDetails in Life/Store (#362)
- fix: created func to resolve the wrong enum in details/payment/mode (#353)
- fix: fixed improper error when validating a empty proposal in broker/ConvertToLifeInsuranceDetails (#347)

### Security