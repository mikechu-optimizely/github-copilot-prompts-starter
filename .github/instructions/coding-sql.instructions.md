---
applyTo: '**/*.sql'
---

# SQL Coding Instructions

## Language-Specific Rules
- Never use `PRINT` statements for logging in production. Use appropriate logging mechanisms or comment blocks for documentation

## BigQuery Specific Rules
- Follow BigQuery Standard SQL syntax (not Legacy SQL)
- Use fully qualified table names in the format `project.dataset.table`
- Prefer `STRUCT` and `ARRAY` types for complex data structures
- Use appropriate data types: `STRING`, `INT64`, `FLOAT64`, `BOOL`, `TIMESTAMP`, `DATE`
- Implement proper partitioning strategies for large tables (usually by date/timestamp)
- Use clustering for frequently filtered columns
- Optimize queries for BigQuery's columnar storage and distributed processing
- Use `WITH` clauses (CTEs) for complex query organization
- Implement proper `UNNEST` operations for array/struct data
- Use `SAFE` functions (`SAFE_CAST`, `SAFE_DIVIDE`) to handle potential errors
- Leverage BigQuery's built-in functions for analytics and processing
- Use parameterized queries to prevent SQL injection
- Follow BigQuery naming conventions: snake_case for tables/columns, descriptive names
- Use proper commenting with `--` for single lines and `/* */` for blocks
- Implement efficient windowing functions when needed
- Use `QUALIFY` clause for analytical function filtering
- Prefer `EXISTS` over `IN` for subquery performance

## Optimizely Schema Awareness
- Primary data sources are in `edp-share-internal-v1.<account_id>` datasets
- Main tables: `decision` (experiment assignments) and `conversion` (events/metrics)
- Standard columns across tables: `uuid`, `timestamp`, `account_id`, `visitor_id`, `session_id`
- Experiment-related fields: `campaign_id`, `experiment_id`, `variation_id`, `is_holdback`
- Complex fields use ARRAY<STRUCT> format: `attributes`, `metadata`, `properties`, `layer_states`, `experiments`
- Always filter by `account_id` for performance and data isolation
- Use `process_timestamp` for data freshness filtering
- Handle `visitor_id` and `session_id` relationships appropriately for user journey analysis
- Revenue and value fields in conversion table: `revenue` (INT64), `value` (FLOAT64), `quantity` (INT64)

## Query Structure and Performance
- Start queries with clear comments explaining purpose and business logic
- Use consistent indentation (2 spaces) and formatting
- Place `SELECT` fields on separate lines for readability
- Group related fields together in SELECT statements
- Use meaningful aliases for tables and complex expressions
- Implement proper `WHERE` clause ordering (most selective filters first)
- Use appropriate `JOIN` types and ensure proper join conditions
- Implement `LIMIT` clauses for development/testing queries
- Use `ORDER BY` only when necessary for business logic
- Leverage BigQuery's automatic optimization but understand query execution plans

## Data Quality and Validation
- Implement data quality checks using `ASSERT` statements where appropriate
- Use `COALESCE` and `IFNULL` for handling null values
- Validate data types with `SAFE_CAST` functions
- Implement proper date/timestamp handling and timezone awareness
- Use `COUNT(DISTINCT)` appropriately for cardinality checks
- Implement outlier detection and data anomaly checks
- Use proper aggregation functions with appropriate `GROUP BY` clauses
- Validate foreign key relationships between tables

## Security and Privacy
- Never hardcode sensitive information (API keys, credentials) in queries
- Use parameterized queries for dynamic values
- Implement proper data masking for PII fields when required
- Respect data retention and privacy policies
- Use appropriate dataset permissions and access controls
- Implement proper anonymization techniques when required
- Validate input parameters to prevent injection attacks
- Use BigQuery's row-level security where applicable

## Analytics and Experimentation Patterns
- Use proper statistical functions for experiment analysis
- Implement appropriate sampling techniques for large datasets
- Use proper attribution models for conversion analysis
- Implement cohort analysis patterns for user behavior
- Use appropriate aggregation levels (visitor, session, event)
- Implement proper experiment assignment logic with holdback handling
- Use statistical significance testing patterns
- Implement proper funnel analysis with sequential event logic
- Handle multi-touch attribution scenarios
- Use proper time-based analysis patterns (daily, weekly, monthly aggregations)

## Testing and Documentation
- Include sample queries and expected outputs in comments
- Document business logic and calculation methodology
- Use descriptive naming for temporary tables and CTEs
- Implement data validation queries alongside main analysis
- Create reusable query patterns as views or functions
- Document data lineage and transformation logic
- Include performance benchmarks for complex queries
- Test queries with various date ranges and account configurations

## BigQuery Optimization Techniques
- Use appropriate slot allocation for query priority
- Implement efficient partitioning and clustering strategies
- Use materialized views for frequently accessed aggregations
- Leverage BigQuery's caching mechanisms
- Optimize cross-join operations and cartesian products
- Use streaming inserts appropriately for real-time data
- Implement proper batch processing patterns
- Use BigQuery's ML capabilities where appropriate
- Leverage external table connections when needed
- Implement proper data pipeline patterns with scheduled queries

## Common Query Patterns
- Experiment assignment analysis: Join decision and conversion tables on visitor_id and timestamp ranges

## BigQuery Specific Rules
- Follow BigQuery Standard SQL syntax (not Legacy SQL)
- Use fully qualified table names in the format `project.dataset.table`
- Prefer `STRUCT` and `ARRAY` types for complex data structures
- Use appropriate data types: `STRING`, `INT64`, `FLOAT64`, `BOOL`, `TIMESTAMP`, `DATE`
- Implement proper partitioning strategies for large tables (usually by date/timestamp)
- Use clustering for frequently filtered columns
- Optimize queries for BigQuery's columnar storage and distributed processing
- Use `WITH` clauses (CTEs) for complex query organization
- Implement proper `UNNEST` operations for array/struct data
- Use `SAFE` functions (`SAFE_CAST`, `SAFE_DIVIDE`) to handle potential errors
- Leverage BigQuery's built-in functions for analytics and processing
- Use parameterized queries to prevent SQL injection
- Follow BigQuery naming conventions: snake_case for tables/columns, descriptive names
- Use proper commenting with `--` for single lines and `/* */` for blocks
- Implement efficient windowing functions when needed
- Use `QUALIFY` clause for analytical function filtering
- Prefer `EXISTS` over `IN` for subquery performance

## Optimizely Schema Awareness
- Primary data sources are in `edp-share-internal-v1.<account_id>` datasets
- Main tables: `decision` (experiment assignments) and `conversion` (events/metrics)
- Standard columns across tables: `uuid`, `timestamp`, `account_id`, `visitor_id`, `session_id`
- Experiment-related fields: `campaign_id`, `experiment_id`, `variation_id`, `is_holdback`
- Complex fields use ARRAY<STRUCT> format: `attributes`, `metadata`, `properties`, `layer_states`, `experiments`
- Always filter by `account_id` for performance and data isolation
- Use `process_timestamp` for data freshness filtering
- Handle `visitor_id` and `session_id` relationships appropriately for user journey analysis
- Revenue and value fields in conversion table: `revenue` (INT64), `value` (FLOAT64), `quantity` (INT64)

## Query Structure and Performance
- Start queries with clear comments explaining purpose and business logic
- Use consistent indentation (2 spaces) and formatting
- Place `SELECT` fields on separate lines for readability
- Group related fields together in SELECT statements
- Use meaningful aliases for tables and complex expressions
- Implement proper `WHERE` clause ordering (most selective filters first)
- Use appropriate `JOIN` types and ensure proper join conditions
- Implement `LIMIT` clauses for development/testing queries
- Use `ORDER BY` only when necessary for business logic
- Leverage BigQuery's automatic optimization but understand query execution plans

## Data Quality and Validation
- Implement data quality checks using `ASSERT` statements where appropriate
- Use `COALESCE` and `IFNULL` for handling null values
- Validate data types with `SAFE_CAST` functions
- Implement proper date/timestamp handling and timezone awareness
- Use `COUNT(DISTINCT)` appropriately for cardinality checks
- Implement outlier detection and data anomaly checks
- Use proper aggregation functions with appropriate `GROUP BY` clauses
- Validate foreign key relationships between tables

## Security and Privacy
- Never hardcode sensitive information (API keys, credentials) in queries
- Use parameterized queries for dynamic values
- Implement proper data masking for PII fields when required
- Respect data retention and privacy policies
- Use appropriate dataset permissions and access controls
- Implement proper anonymization techniques when required
- Validate input parameters to prevent injection attacks
- Use BigQuery's row-level security where applicable

## Analytics and Experimentation Patterns
- Use proper statistical functions for experiment analysis
- Implement appropriate sampling techniques for large datasets
- Use proper attribution models for conversion analysis
- Implement cohort analysis patterns for user behavior
- Use appropriate aggregation levels (visitor, session, event)
- Implement proper experiment assignment logic with holdback handling
- Use statistical significance testing patterns
- Implement proper funnel analysis with sequential event logic
- Handle multi-touch attribution scenarios
- Use proper time-based analysis patterns (daily, weekly, monthly aggregations)

## Testing and Documentation
- Include sample queries and expected outputs in comments
- Document business logic and calculation methodology
- Use descriptive naming for temporary tables and CTEs
- Implement data validation queries alongside main analysis
- Create reusable query patterns as views or functions
- Document data lineage and transformation logic
- Include performance benchmarks for complex queries
- Test queries with various date ranges and account configurations

## BigQuery Optimization Techniques
- Use appropriate slot allocation for query priority
- Implement efficient partitioning and clustering strategies
- Use materialized views for frequently accessed aggregations
- Leverage BigQuery's caching mechanisms
- Optimize cross-join operations and cartesian products
- Use streaming inserts appropriately for real-time data
- Implement proper batch processing patterns
- Use BigQuery's ML capabilities where appropriate
- Leverage external table connections when needed
- Implement proper data pipeline patterns with scheduled queries

## Common Query Patterns
- Experiment assignment analysis: Join decision and conversion tables on visitor_id and timestamp ranges
- Attribution analysis: Use window functions with proper ordering and framing
- Cohort analysis: Use date functions and conditional aggregation
- Funnel analysis: Use sequential event matching with LAG/LEAD functions
- Statistical analysis: Use appropriate confidence intervals and significance testing
- Time series analysis: Use proper date bucketing and moving averages
- User segmentation: Use complex CASE statements and conditional logic
- Data quality monitoring: Use statistical outlier detection and completeness checks
