# Graphene 4.3 Road Map

## Functional Improvements
  * Strategic Level Analytics
    * Time and Frequency domain analytics (to detect patterns)
  * External Interoperability
    * ANB/Gephi export of graph data
    * Excel/PowerPoint/DOCX export entity lists, event lists, user workspaces, analytic results, etc
    * Published REST resources
      * Ability to query for a list of available resources (beyond the standard ones, this depends on which modules were applied to the application.  For instance we may have additional REST resources for some applications)
  * Search Improvements
    * Optional Fuzzy search on selected attributes (implemented at one site)
    * Fuzzy matching (using SOLR) on selected shared attributes for the Entity Graphs used to find additional relationships/links (implemented at one site)
  * Entity resolution tools
    * Flagging for data in error or USP / other disallowed entities
  * Tagging for general hashtag type use on events or entities
  * Live Data Enhancement
    * Integrate a language translation tool
    * Unit Conversion

## Technical Improvements
  * Explore OSS memory caches in place or existing home brew system (Memcache, etc)
  * Interactive UI Improvements
    * Add additional features to enhance narrative displays
      * Timeline of dates parsed from narratives, with text highlighting
      * Side bar of events and entities pulled from narrative
  * Stubs for streaming ingest/ETL 
    * Using Akka, Storm, etc (medium amount of work, depends on what we want to become familiar with)
  * Runtime merging of federated search results
  * Improved Data Model generalization
  * User driven server side layouts (allowing Gephi style layout parameters and styling)

## Enterprise Improvements
  * Data permissions
  * Administrator control panel for users, groups, service status, etc.

## Open Source Improvements
  * Updates applied to Walker demo and Data Application Guide
  * Guide to creating a service to contribute to federated search. (based on 3rd party site like Wikipedia or Google)
  * Full Maven Archetype for Quickstart
    * Allows users to type in one command to build a fully running skeleton application with no data