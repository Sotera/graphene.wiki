# Graphene 4.4 Road Map

## Functional Improvements
  * 2D and 3D (globe) Geospatial display (~10%) with temporal filters
    * Strategic level view
    * Tactical level view
  * Search Improvements
    * Search by tag and related tags
  * Ranking for domain defined dimensions (correctness, usefulness, applies to case xyz, etc.)
  
## Technical Improvements
  * Pluggable server side graph generators (Determines what constitutes nodes and edges for a dataset)
  * Interactive UI Improvements
    * Add additional features to enhance narrative displays
      * Timeline of dates parsed from narratives, with text highlighting
      * Side bar of events and entities pulled from narrative
  * Stubs for streaming ingest/ETL 
    * Integration with other XDATA storage/retrieval tech: SparkSQL, etc
    * Stubs for Elastic Search, Solr, MongoDB, etc (small amount of work, not a full implementation)
  * Server side hooks for third party message queue/event bus/logging/auditing service
  * Shared live workspaces

## Enterprise Improvements
  * Persistent Queries run as jobs
  * End to End Streaming implementation

## Open Source Improvements
  * Updates applied to Walker demo and Data Application Guide
  * Guide to setting up streaming infrastructure and ingest
  * Updates to Maven Archetype for Quickstart