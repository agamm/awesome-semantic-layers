# Awesome Semantic Layers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A semantic layer is a shared set of business metric definitions (formulas, dimensions, and joins) that sits between a data warehouse and the tools that query it, so dashboards, notebooks, and AI agents calculate each number the same way.

## Contents

- [Open Source Semantic Layers](#open-source-semantic-layers)
- [Warehouse-Native Semantic Layers](#warehouse-native-semantic-layers)
- [Commercial Semantic Layers](#commercial-semantic-layers)
- [Standards](#standards)
- [AI Analytics Platforms](#ai-analytics-platforms)
- [Open Source AI Analytics](#open-source-ai-analytics)
- [Data Agents](#data-agents)
- [Embedded Analytics](#embedded-analytics)
- [Benchmarks](#benchmarks)
- [Articles](#articles)

## Open Source Semantic Layers

- [Cube](https://github.com/cube-js/cube) - Open-source universal semantic layer providing code-defined metrics, multi-tenant caching, access control, and MCP connectivity for BI and AI agents.
- [MetricFlow](https://github.com/dbt-labs/metricflow) - Apache-2.0 semantic engine powering the dbt Semantic Layer to compile version-controlled metric definitions into governed warehouse SQL.
- [Malloy](https://github.com/malloydata/malloy) - Open-source semantic modeling and query language for expressing relational joins, nested aggregations, and reusable business logic.
- [Boring Semantic Layer](https://github.com/boringdata/boring-semantic-layer) - Lightweight, MIT-licensed semantic layer built on Ibis for defining portable metrics and dimensions in Python and YAML.
- [NVIDIA Auto-Ontology](https://github.com/NVIDIA/auto-ontology) - Apache-2.0 Python framework that compiles database schemas and query history into a validated semantic layer exposed to agents over MCP.

## Warehouse-Native Semantic Layers

- [Snowflake Semantic Views](https://docs.snowflake.com/en/user-guide/views-semantic/overview) - Schema-level Snowflake objects capturing entities, relationships, facts, dimensions, and metrics natively in the warehouse for BI and Cortex Analyst.
- [Databricks Metric Views](https://docs.databricks.com/aws/en/uc-semantics/metric-views) - Unity Catalog semantic objects separating reusable measure definitions from query-time dimensions for dashboards, external BI tools, and Genie Agents.
- [Microsoft Fabric Semantic Views](https://learn.microsoft.com/en-us/fabric/fundamentals/semantic-views-overview) - Lakehouse-level semantic definitions authored in Apache Ossie YAML that publish to read-only Direct Lake Power BI semantic models for reports and AI agents.

## Commercial Semantic Layers

- [LookML](https://docs.cloud.google.com/looker/docs/what-is-lookml) - Version-controlled modeling language in Looker defining joins, dimensions, and certified metrics consumed by Explores and Google's Conversational Analytics API.
- [AtScale](https://www.atscale.com) - Enterprise universal semantic layer bridging cloud warehouses with Excel, Power BI (MDX/DAX), BI tools, and AI agents via an MCP server.
- [Strategy Mosaic](https://software.strategy.com/universal-semantic-layer/mosaic) - AI-assisted universal semantic layer from Strategy (formerly MicroStrategy) serving governed metrics across 200+ data sources via SQL, DAX/MDX, MCP, and Apache Ossie YAML.

## Standards

- [Apache Ossie](https://github.com/apache/ossie) - Vendor-neutral YAML and JSON specification (formerly Open Semantic Interchange) under Apache incubation for exchanging semantic models across warehouses, BI tools, and AI agents.
- [Model Context Protocol](https://modelcontextprotocol.io) - Open client-server protocol standardizing how AI agents discover and invoke governed tools, schemas, and semantic layers across data platforms.
- [Substrait](https://substrait.io) - Cross-language serialization specification for relational query plans enabling portable analytical execution across query engines.
- [ODAP Governed Read Profile](https://github.com/open-data-agent-platform/odap-gateway/tree/main/docs/governed-read) - Public draft binding an agent's approval to a specific metric definition and revision so a changed definition requires fresh approval.

## AI Analytics Platforms

- [Databricks Genie](https://www.databricks.com/product/genie) - Warehouse-native conversational analytics grounded in Unity Catalog permissions, metric views, and curated business context.
- [Google Conversational Analytics API](https://docs.cloud.google.com/gemini/data-agents/conversational-analytics-api/overview) - Google Cloud API for building natural-language data agents over Looker Explores, BigQuery, AlloyDB, Spanner, and Cloud SQL with a Python code interpreter.
- [AWS Quick Sight](https://aws.amazon.com/quick/quicksight) - Serverless AWS business intelligence service with natural-language Q&A, generative dashboard authoring, executive summaries, and data stories backed by Amazon Bedrock.
- [ThoughtSpot Spotter](https://www.thoughtspot.com/product/agents) - Search-first analytics platform with conversational agents for querying, modeling, and visualization over a governed semantic graph.
- [Hex](https://hex.tech) - Collaborative SQL and Python analytics workspace combining a context-aware Notebook Agent with Threads for stakeholder natural-language Q&A.
- [Omni](https://omni.co) - Unified internal and embedded BI platform with a shared semantic model that constrains AI-generated queries to governed metric definitions.
- [Lightdash](https://www.lightdash.com) - Open-core BI platform built directly on dbt semantic models, with commercial AI agents and Model Context Protocol support.

## Open Source AI Analytics

- [Wren AI](https://github.com/Canner/WrenAI) - Open-source AI analytics engine with a YAML semantic modeling layer (MDL), governed text-to-SQL, chart generation, and MCP integration.
- [DB-GPT](https://github.com/eosphoros-ai/DB-GPT) - MIT-licensed framework for building controlled data agents, text-to-SQL pipelines, and analytical reporting applications across multiple LLMs.
- [SuperSonic](https://github.com/tencentmusic/supersonic) - Open-source analytics platform combining conversational Chat BI with a headless semantic layer for metric-driven querying.
- [Rill](https://github.com/rilldata/rill) - Apache-2.0 BI tool pairing code-defined metrics views with a built-in MCP server for conversational exploration and interactive dashboards.
- [Apache Superset](https://github.com/apache/superset) - Apache-2.0 data exploration and visualization platform featuring a native opt-in MCP server and pluggable semantic layer extensions.

## Data Agents

- [Databricks Genie Agents](https://docs.databricks.com/aws/en/genie-agents/concepts) - Domain-scoped conversational agents with multi-step reasoning mode grounded in Unity Catalog tables, metric views, and curated instructions.
- [Databricks Managed MCP Servers](https://docs.databricks.com/aws/en/agents/mcp-tools/built-in-mcp-services) - Built-in Unity Gateway MCP endpoints (`genie_one_mcp`, scoped Genie Agent endpoints, and `dbsql`) exposing governed warehouse analytics to external AI clients.
- [Snowflake Cortex Agents](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents) - Managed multi-step agent runtime orchestrating Cortex Analyst, Cortex Search, isolated Python sandboxes, and custom tools inside Snowflake's RBAC boundary.
- [Snowflake Managed MCP Server](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp) - SQL-configured MCP server hosted inside Snowflake exposing Cortex Analyst semantic views, Cortex Search, and Cortex Agents under OAuth and object grants.
- [Microsoft Fabric Data Agents](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent) - Read-only conversational agents translating natural language into SQL, DAX, or KQL across Fabric Lakehouses, Warehouses, Eventhouses, and Power BI semantic models.
- [dbt MCP Server](https://github.com/dbt-labs/dbt-mcp) - Official Apache-2.0 MCP server giving AI agents structured access to dbt models, lineage, CLI jobs, and dbt Semantic Layer metrics.
- [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) - Open-source Google MCP server connecting AI agents to relational and analytical databases with connection pooling, IAM authentication, and custom tool definitions.
- [ktx](https://github.com/Kaelio/ktx) - Apache-2.0 executable context layer giving coding and analytics agents governed access to warehouse schemas, business definitions, and query workflows.

## Embedded Analytics

- [Embeddable](https://embeddable.com) - Code-first embedded analytics platform providing a native `<em-ai-chat>` web component backed by a governed semantic layer and row-level security.
- [Luzmo](https://www.luzmo.com) - Customer-facing embedded analytics platform for SaaS teams featuring Luzmo AI conversational querying, chart generation, and multi-tenant access controls.
- [GoodData.AI](https://www.gooddata.ai) - Headless semantic layer and multi-tenant embedded analytics platform offering an agentic AI assistant and MCP server for governed metric execution.
- [Sigma Embedded](https://www.sigmacomputing.com/product/embedded-analytics) - Cloud-warehouse embedded analytics with Ask Sigma conversational querying, inspectable formulas, and inherited row- and column-level security.
- [ThoughtSpot Embedded](https://www.thoughtspot.com/product/embedded) - Visual Embed SDK (`SpotterEmbed`) for embedding white-labeled conversational search, AI analysis, and liveboards with multi-tenant row-level security.
- [Holistics Embedded](https://www.holistics.io/embedded-analytics) - Analytics-as-code embedded BI with an Ask AI conversational assistant grounded in AML semantic models and per-tenant data permissions.
- [Metabase Embedded](https://www.metabase.com/product/embedded-analytics) - White-label embedded analytics SDK providing an embedded Metabot AI chat component scoped to approved collections and user permissions.

## Benchmarks

- [dbt LLM Semantic Layer Benchmark](https://github.com/dbt-labs/dbt-llm-sl-bench) - Modular open benchmark harness comparing LLM analytical accuracy on raw text-to-SQL versus governed semantic layer queries.
- [Spider 2.0](https://spider2-sql.github.io) - Enterprise text-to-SQL and repository-level dbt workflow benchmark spanning 632 tasks across large BigQuery and Snowflake schemas.
- [BIRD](https://bird-bench.github.io) - Cross-domain text-to-SQL benchmark evaluating query accuracy and execution efficiency over realistic, noisy databases.
- [LiveSQLBench](https://livesqlbench.ai) - Continuously updated, contamination-free PostgreSQL benchmark testing read and write queries across single-turn, agent, and sandboxed CLI settings.
- [DABstep](https://huggingface.co/spaces/adyen/DABstep) - Multi-step data agent benchmark by Adyen and Hugging Face combining structured data tables with unstructured operational documentation.

## Articles

- [Semantic Layer vs. Text-to-SQL: 2026 Benchmark Update](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026) - Empirical benchmark from dbt Labs comparing accuracy and failure modes of semantic layers against raw SQL generation.
- [Why Text-to-SQL Fails](https://omni.co/blog/why-text-to-sql-fails) - Analysis from Omni arguing that verifying analytical correctness, rather than generating syntactically valid SQL, is the core bottleneck in AI analytics.
- [Your Data Agents Need Context](https://a16z.com/your-data-agents-need-context) - Architecture analysis from Andreessen Horowitz explaining why governed semantic context, metadata, and lineage determine data agent reliability.
- [QueryGPT: Natural Language to SQL Using Generative AI](https://www.uber.com/blog/query-gpt) - Engineering case study from Uber detailing domain workspaces, table verification, and multi-agent SQL authoring in production.
- [Inside OpenAI's In-House Data Agent](https://openai.com/index/inside-our-in-house-data-agent) - Case study describing how OpenAI built an internal analytics agent over 600 PB of data by combining pipeline code context with table metadata.
- [Text-to-SQL for Enterprise Data Analytics](https://arxiv.org/abs/2507.14372) - LinkedIn engineering paper on deploying SQL Bot internally with dataset customization, custom instructions, and example query retrieval.
- [Text-to-SQL Benchmarks are Broken](https://www.vldb.org/cidrdb/papers/2026/p5-jin.pdf) - CIDR 2026 paper critiquing benchmark contamination, underspecified schemas, and evaluation flaws in text-to-SQL suites.

## Related Lists

- [Awesome Data Agents](https://github.com/HKUSTDial/awesome-data-agents) - Continuously updated reading list of research papers on autonomous data agents.
- [Awesome Text2SQL](https://github.com/eosphoros-ai/Awesome-Text2SQL) - Curated tutorials, papers, and tools for LLM-based text-to-SQL and text-to-visualization research.
- [NL2SQL Handbook](https://github.com/HKUSTDial/NL2SQL_Handbook) - Academic handbook tracking methods, benchmarks, and architectures for natural-language-to-SQL systems.
- [Awesome LLM-based Text2SQL](https://github.com/DEEP-PolyU/Awesome-LLM-based-Text2SQL) - Survey companion listing papers and datasets on LLM-based database interfaces.

## Contributing

Contributions welcome. Read the [contribution guidelines](contributing.md) first.
