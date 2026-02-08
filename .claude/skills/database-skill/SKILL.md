---
name: database-skill
description: Design databases, create tables, manage migrations, and build scalable schemas for applications.
---

# Database Design & Management

## Instructions

1. **Schema design**
   - Identify entities and relationships
   - Define primary and foreign keys
   - Normalize data where appropriate

2. **Tables & fields**
   - Choose correct data types
   - Apply constraints (NOT NULL, UNIQUE)
   - Use indexes for frequently queried fields

3. **Migrations**
   - Create versioned migration files
   - Support up and down migrations
   - Ensure backward compatibility

4. **Relationships**
   - One-to-one, one-to-many, many-to-many
   - Enforce referential integrity
   - Use junction tables when needed

## Best Practices
- Follow naming conventions consistently
- Avoid over-normalization
- Index strategically, not excessively
- Keep migrations small and reversible
- Document schema decisions

## Example Structure
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  total_amount DECIMAL(10, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
