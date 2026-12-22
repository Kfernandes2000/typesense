<h1 align="center">Typesense - self hosted search engine for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-e11d48?style=flat&labelColor=1f2328" alt="Release v1.0"></p>
​
<p align="center"><i>Typesense - typo tolerant search, faceted filtering, self hosted, app search</i></p>

<p align="center"><img src="./assets/cover.png" alt="Typesense on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup and Launch</h2>

<p align="center">
  <a href="https://kfernandes2000.github.io/typesense/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend developer who runs search for a chain of ecommerce sites, using Typesense on Windows for about three years. Most weeks the work is schema design, tuning typo tolerance for product names, and keeping faceted filters honest on large catalogs.

## Opening question

> Q: What does a normal day with Typesense actually look like for you?

Most mornings are spent in the API, not the UI. I run the Windows binary locally, hit a collection through curl or the Python client, and eyeball results. Typo tolerance is the feature I lean on daily, because shoppers misspell brand names constantly and the typo-tolerant matching on a `searchable` field catches those without me building synonym lists.

## On the workflow

> Q: How do you start a new project?

I sketch the schema as a JSON file and create the collection with an explicit `id`, `name`, and `price` field, then mark a couple of fields `facet` right away. Creating the collection after loading sample documents is tempting, but defining `facet` and `sort` attributes up front saves a re-import.

> Q: What happens in the middle of a session?

The middle is query tuning. I paste queries into the API and adjust `query_by` weights and `typo_tokens_threshold`, watching the ranked hits come back. The collection-level settings endpoint lets me flip `default_sort_field` and re-run the same query before touching any client code.

> Q: How do you deliver or hand off a finished index?

I export collections to JSONL with the `documents/export` endpoint, keep the schema file in the repo alongside it, and rebuild the index from those two on the target machine. That gives the frontend team a reproducible data snapshot rather than a live dependency on my dev machine.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Typo tolerance | keep at defaults, tune only after complaints |
| Faceting | worth designing before load |
| Synonyms | overrated until analytics say otherwise |
| Vector search | worth learning early, but not on day one |
| Schema changes | dump and rebuild beats patching |

## Closing question

> Q: What would you tell someone starting with Typesense today?

Set `typo_tokens_threshold` deliberately from day one. The default lets short queries match too loosely, and if you wait until the catalog is live you will be re-tuning a production index. Decide one value per collection, document it, and leave it alone unless real queries say otherwise.

## Notes

Typesense is an open source search engine maintained by Typesense, Inc. This page is an independent write up and is not affiliated with the vendor. Check the official documentation for current behaviour, since defaults can shift between versions.

<!-- m:31d9f99f29 -->
