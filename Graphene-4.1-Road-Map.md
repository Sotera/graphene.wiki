# Graphene 4.1 Road Map
## Functional Improvements
  * Search Improvements
    * Improved and redesigned main search page
      * Entity and Event starting points
      * Bulk selector search (for entities or events)
  * Entity resolution tools
    * **[DONE]** Entity Extraction applied to narratives (Stanford or MITIE adapters/hooks to call into those services if available)

## Technical Improvements
  * Standard EventViewer and EntityViewer pages moved into core (prototype demoed)
  * Reusable and extendable UI components
    * Better use of JQuery, JQuery plugins (like DataTables), D3, Three.js and Cytoscape.js
    * **[DONE]** Tapestry 5 based UI components based on JQuery Datatable integration for Events and Entities
  * Interactive UI Improvements
    * Denser information display (less unused whitespace, more metrics and useful components)
    * More use of off-the-shelf open source charts/time sliders/other JS UI components to replace homebrew versions.
  * Explore nonembedded graph database options
    * TitanDB

## Enterprise Improvements
  * **[DONE]** Optional “No Security” option
  * **[DONE]** Redirection to original request after successful login or registration (complete)
  * **[DONE]** Bookmark-able URLs (Restful page full displays, not just REST resources.  Currently being used in one customer implementation)
  * Jenkins CI @ XDATA

## Open Source Improvements
  * Online demo of Scott Walker (SW) version of Graphene
    * **[DONE]** On Github.  Replaces Enron/Kiva
  * Fully contained VM Image download with data, application server and source
  * Movie of interaction with SW data, with storyline that applies to current media findings of the dataset.  The theme is to show recent and relevant findings and how someone using Graphene on the dataset could find things applicable to the Scott Walker investigation using our tool
