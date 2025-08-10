# Database Design Prompts

## Database Schemas
```
I'm designing a database for [describe your application]. The main entities are:
[List main entities]

Key requirements:
1. [Requirement 1, e.g., "Must support fast retrieval of user posts"]
2. [Requirement 2, e.g., "Need to track user relationships (followers/following)"]
3. [Requirement 3, e.g., "Must handle large volumes of time-series data for analytics"]

Please suggest a database schema that includes:
1. Tables and their columns (with appropriate data types)
2. Primary and foreign key relationships
3. Any necessary junction tables for many-to-many relationships
4. Suggested indexes for performance
5. Considerations for scalability

Also, please explain the rationale behind your design choices.
```

## Refining Schemas
```
Given this initial schema:
[Paste your schema here]

Please analyze it considering the following:
1. Normalization: Is the schema properly normalized? If not, suggest improvements.
2. Denormalization: Are there any cases where denormalization might improve performance?
3. Indexing strategy: Suggest additional indexes that might improve query performance.
4. Scalability: How will this schema handle growth? Any potential bottlenecks?
5. Data integrity: Are there any constraints or triggers we should consider to ensure data consistency?
For each suggestion, please explain the pros and cons.
```


## Query Optimization
```
I need to optimize the following SQL query:
[Paste your query here]

The query is currently taking too long to execute on large datasets. Please:
1. Analyze the query and identify potential performance issues.
2. Suggest optimizations, which may include:
   - Rewriting the query
   - Adding or modifying indexes
   - Suggestions for schema changes if necessary
3. Explain the reasoning behind each optimization.
4. If possible, provide an estimate of the performance improvement we might expect.
Additional context:
- Database system: [e.g., PostgreSQL, MySQL]
- Approximate table sizes: [e.g., Users table has 1 million rows]
- Any relevant hardware constraints
```

## Index Optimization
```
Given the following table structure and common queries:
[Paste table structure and sample queries]

Please suggest an optimal indexing strategy. Consider:
1. Which columns should be indexed?
2. Should we use single-column or multi-column indexes?
3. Are there any cases where a covering index would be beneficial?
4. How might these indexes affect write performance?
```


## Data Migration Planning
```
I need to migrate data from an old schema to a new one:
Old schema:
[Paste old schema]

New schema:
[Paste new schema]

Please help me create a migration plan:
1. Identify the steps needed to transform the data
2. Suggest any intermediate tables or views that might be helpful
3. Consider data integrity and how to handle potential conflicts
4. Propose a strategy to verify the migration's success
```


## Query Performance Troubleshooting
```
The following query is performing poorly:
[Paste problematic query]

Execution plan:
[Paste execution plan if available]

Please analyze this query and suggest improvements:
1. Identify any sub-optimal parts of the query or execution plan
2. Suggest alternative ways to write the query
3. Are there any missing indexes that could help?
4. Would denormalizing any part of the schema improve performance for this query?
```


## Database Performance Tuning
```
I'm looking to improve the overall performance of my database. Here's an overview:
- Database system: [e.g., PostgreSQL 13]
- Current size: [e.g., 500GB]
- Main tables and their sizes: [List main tables]
- Common query patterns: [Describe typical queries]
- Current pain points: [e.g., slow joins on large tables, poor write performance during peak hours]

Please provide a comprehensive performance tuning plan, including:
1. Configuration parameters that might need adjustment
2. Indexing strategy review
3. Query optimization techniques
4. Potential schema optimizations
5. Caching strategies
6. Any other relevant suggestions for improving performance
For each suggestion, please explain the expected impact and any potential trade-offs.
```


#### Caution:

* **Business Logic Understanding:** AI can suggest optimal structures, but you need to ensure they align with your specific business needs and future scalability requirements.
* **Data Sensitivity:** Be mindful of data privacy and security concerns that the AI might not be aware of in your specific context.
* **Testing in Real-World Conditions:** Always thoroughly test AI-suggested optimizations under conditions that mirror your production environment.
* **Continuous Learning:** Use AI as a learning tool. Don’t just implement its suggestions, but strive to understand the principles behind them.
* **Regular Review:** Database needs can change as your application evolves. Regularly review your database design and performance with AI assistance.
