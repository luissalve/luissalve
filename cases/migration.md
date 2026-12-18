[Luis Monsalve](https://github.com/luissalve) · [Engineering case studies](../README.md#engineering-case-studies) · [Leer en español](https://lmonsalveservices.com/es/#migration)

<img src="../assets/cases/migration.webp" width="100%" alt="Customer Matching">

# Customer Matching

A historical customer name could point to the right company under a different spelling. The migration included tens of thousands of invoices and payments, so the team needed to know which company owned each customer history.

## Resolving uncertain names

I checked names and known aliases first and used similarity search for the records left over. We reviewed uncertain matches, added aliases and created missing companies in the directory.

## How I checked it

The first pass linked **about 90%** of historical customer records to companies. After human review and directory updates, coverage **exceeded 99%** on the same starting list.

The denominator was customer records. Matching individual payments to invoices was a separate step, and these percentages do not measure its accuracy.

[See how the migration was checked on LMonsalve Services](https://lmonsalveservices.com/#migration) · [Versión en español](https://lmonsalveservices.com/es/#migration)
