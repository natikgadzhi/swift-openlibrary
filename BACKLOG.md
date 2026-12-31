# Backlog

Moved from GitHub issues, which are being turned off for this repo. Delete an entry when it ships.

Read-only public APIs come before authenticated or mutation-heavy work.

## Add DocC bundle

Was #2.

## Add ISBN lookup to books API

Was #6.

## Add legacy /api/books lookup for batch identifier resolution

Was #10.

Add typed support for the legacy generic Books API for batch ISBN/LCCN/OCLC/OLID lookups, including both  and  modes where practical.

## Add author lookup, author details, and author works APIs

Was #12.

Add support for author search, author detail fetch, and , including pagination support and schema-tolerant decoding.

## Add read API / partner availability lookup

Was #15.

Add support for  so clients can inspect borrowable/readable availability by ISBN, LCCN, OCLC, or OLID.

## Add recent changes API support

Was #16.

Add typed support for recent changes feeds and related filters, with pagination/date handling and tests.

## Add public reading log (My Books) APIs

Was #17.

Add support for public reading log endpoints: want-to-read, currently-reading, and already-read.

## Add read-only lists APIs

Was #18.

Add support for list discovery and reading endpoints: user lists, lists containing a seed, list details, list seeds, list editions, list subjects, and list search.

## Evaluate authenticated list mutations and account-scoped operations

Was #19.

Investigate what should be supported for authenticated list creation and seed mutation, and decide whether those APIs belong in this library's first stable public surface.

## Expand test fixtures and schema-tolerant decoding coverage across endpoints

Was #21.

Grow fixture coverage and decoding tests to handle wrapped text fields, optional fields, identifier variation, pagination envelopes, and future schema drift.
