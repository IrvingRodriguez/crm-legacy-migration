# CRM Legacy Migration

This project migrates data from a legacy CRM system to a new backend built with NestJS + Prisma + PostgreSQL.

## Rules

- Never guess field mappings.
- Extract data as JSON first.
- Do not insert into the database without verification.
- Prefer small modular scripts.

## Structure

scripts/ → python scraping scripts  
legacy/ → saved HTML pages  
extracted/ → extracted JSON  
mappings/ → field mappings to Prisma

## Workflow

1. login.py authenticates
2. extract scripts scrape data
3. JSON files are produced
4. mapping converts to Prisma format
5. ingestion inserts data