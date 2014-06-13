<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/csgraph") <br>
			@Produces("application/json")
		</th>
	</tr>
	<tr>
		<td>
			@GET <br>
			@Path("/{type}/{value}")<br>
			@Produces("application/json")
		</td>
		<td>
			@PathParam("type") String type<br>
			@PathParam("value") String[] value<br>
			@QueryParam("degree") String degree<br>
			@QueryParam("maxNodes") String maxNodes<br>
			@QueryParam("maxEdgesPerNode") String maxEdgesPerNode<br>
			@QueryParam("bipartite") boolean bipartite<br>
			@QueryParam("showLeafNodes") boolean leafNodes<br>
			@QueryParam("showNameNodes") boolean showNameNodes<br>
			@QueryParam("showIcons") boolean showIcons
		</td>
	</tr>
	
	<tr>
		<td>
			@GET<br>
			@Path("/directed/{objectType}/{value}")<br>
			@Produces("application/json")
		</td>
		<td>
			@PathParam("objectType") String objectType<br>
			@PathParam("value") String[] value<br>
			@QueryParam("Type") String valueType<br>
			@QueryParam("degree") String degree<br>
			@QueryParam("maxNodes") String maxNodes<br>
			@QueryParam("maxEdgesPerNode") String maxEdgesPerNode<br>
			@QueryParam("showIcons") boolean showIcons<br>
			@QueryParam("fromdt") @DefaultValue(value = "0") String minSecs<br>
			@QueryParam("todt") @DefaultValue(value = "0") String maxSecs<br>
			@QueryParam("minWeight") String minimumWeight
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/interactiongraph/{objectType}")<br>
			@Produces("application/json")
		</td>
		<td>
			@PathParam("objectType") String objectType<br>
			@QueryParam("ids") String[] ids<br>
			@QueryParam("Type") String valueType<br>
			@QueryParam("maxHops") String maxHops<br>
			@QueryParam("maxNodes") String maxNodes<br>
			@QueryParam("maxEdgesPerNode") String maxEdgesPerNode<br>
			@QueryParam("showIcons") boolean showIcons<br>
			@QueryParam("fromdt") @DefaultValue(value = "0") String minSecs<br>
			@QueryParam("todt") @DefaultValue(value = "0") String maxSecs<br>
			@QueryParam("minLinksPairOverall") String minLinksPairOverall<br>
			@QueryParam("minValueAnyInteraction") String minValueAnyInteraction<br>
			@QueryParam("daily") @DefaultValue(value = "false") boolean daily<br>
			@QueryParam("monthly") @DefaultValue(value = "false") boolean monthly<br>
			@QueryParam("yearly") @DefaultValue(value = "false") boolean yearly<br>
			@QueryParam("directed") @DefaultValue(value = "true") boolean directed
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/datasources")	
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getAll")<br>
			@Produces("application/json")
		</td>
		<td> 
		
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/entity")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/any")<br>
			@Produces("application/json")<br>
		</td>
		<td>
			@QueryParam("identifier") @DefaultValue(value = "") String identifier
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/EntitySearch")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/advancedSearch")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("jsonSearch") String jsonSearch
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getEntityByID/{ID}")<br>
			@Produces("application/json")
		</td>
		<td>
			@PathParam("ID") String id
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/event")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/any")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("identifiers") @DefaultValue(value = "") String identifiers<br>
			@QueryParam("offset") @DefaultValue(value = "0") int offset<br>
			@QueryParam("limit") @DefaultValue(value = "1000") int limit<br>
			@QueryParam("fromdt") @DefaultValue(value = "0") String minSecs<br>
			@QueryParam("todt") @DefaultValue(value = "0") String maxSecs<br>
			@QueryParam("comments") @DefaultValue(value = "") String comments<br>
			@QueryParam("intersection") @DefaultValue(value = "false") boolean intersection
		</td>
	</tr>
	<tr>
		<td>
			@GET
			@Path("/between")
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("from") @DefaultValue(value = "") String from<br>
			@QueryParam("to") @DefaultValue(value = "") String to<br>
			@QueryParam("offset") @DefaultValue(value = "0") int offset<br>
			@QueryParam("limit") @DefaultValue(value = "1000") int limit<br>
			@QueryParam("fromdt") @DefaultValue(value = "0") String minSecs<br>
			@QueryParam("todt") @DefaultValue(value = "0") String maxSecs<br>
			@QueryParam("comments") @DefaultValue(value = "") String comments<br>
			@QueryParam("intersection") @DefaultValue(value = "true") boolean intersection<br>
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/graph")
		</th>
	</tr>
	<tr>
		<td>
			@POST<br>
			@Consumes(MediaType.APPLICATION_JSON)<br>
			@Path("/exportGraphAsXML")<br>
			@Produces("text/plain")
		</td>
		<td>
			@QueryParam("fileName") @DefaultValue(value = "") String fileName<br>
			@QueryParam("fileExt") @DefaultValue(value = ".xml") String fileExt<br>
			@QueryParam("userName") @DefaultValue(value = "unknown") String userName<br>
			@QueryParam("timeStamp") @DefaultValue(value = "0") String timeStamp<br>
			String graphJSONdata
		</td>
	</tr>
	<tr>
		<td>
			@POST
			@Consumes(MediaType.APPLICATION_JSON)<br>
			@Path("/exportGraphAsJSON")<br>
			@Produces("text/plain")
		</td>
		<td>
			@QueryParam("fileName") @DefaultValue(value = "") String fileName<br>
			@QueryParam("fileExt") @DefaultValue(value = ".xml") String fileExt<br>
			@QueryParam("userName") @DefaultValue(value = "unknown") String userName<br>
			@QueryParam("timeStamp") @DefaultValue(value = "0") String timeStamp
			String graphJSONdata
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getExportedGraph")<br>
			@Produces("application/x-unknown")
		</td>
		<td>
			@QueryParam("filePath") @DefaultValue(value = "") String filePath
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/federated")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/entities")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("identifier") @DefaultValue(value = "") String identifier
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/node")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/all")<br>
			@Produces("application/json")
		</td>
		<td>
			
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/show")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("id") @DefaultValue(value = "1") String id
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/testjson")<br>
			@Produces("application/json")
		</td>
		<td>
			
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/testxml")<br>
			@Produces("application/xml")
		</td>
		<td>
			
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/graphml")<br>
			@Produces("application/xml")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/{type}/{value}")<br>
			@Produces("application/xml")
		</td>
		<td>
			@PathParam("type") String type<br>
			@PathParam("value") String value<br>
			@QueryParam("degree") String degree<br>
			@QueryParam("maxNodes") String maxNodes<br>
			@QueryParam("maxEdgesPerNode") String maxEdgesPerNode<br>
			@QueryParam("bipartite") boolean bipartite<br>
			@QueryParam("showLeafNodes") boolean leafNodes<br>
			@QueryParam("showNameNodes") boolean showNameNodes<br>
			@QueryParam("showIcons") boolean showIcons
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/directed/{objectType}/{value}")<br>
			@Produces("application/xml")
		</td>
		<td>
			@PathParam("objectType") String objectType<br>
			@PathParam("value") String value<br>
			@QueryParam("Type") String valueType<br>
			@QueryParam("degree") String degree<br>
			@QueryParam("maxNodes") String maxNodes<br>
			@QueryParam("maxEdgesPerNode") String maxEdgesPerNode<br>
			@QueryParam("showIcons") boolean showIcons<br>
			@QueryParam("fromdt") @DefaultValue(value = "0") String minSecs<br>
			@QueryParam("todt") @DefaultValue(value = "0") String maxSecs<br>
			@QueryParam("minWeight") String minimumWeight
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/FreeText")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getTransactions")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("accountNumber") @DefaultValue(value = "") String account<br>
			@QueryParam("start") @DefaultValue(value = "0") int start<br>
			@QueryParam("limit") @DefaultValue(value = "1000") int limit<br>
			@QueryParam("minAmount") @DefaultValue(value = "0") String minAmount<br>
			@QueryParam("maxAmount") @DefaultValue(value = "0") String maxAmount<br>
			@QueryParam("fromdt") @DefaultValue(value = "0") String minSecs<br>
			@QueryParam("todt") @DefaultValue(value = "0") String maxSecs<br>
			@QueryParam("comments") @DefaultValue(value = "") String comments<br>
			@QueryParam("sortColumn") @DefaultValue(value = "trn_dt") String sortColumn	
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getTransactions")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("accountNumber") @DefaultValue(value = "") String account<br>
			@QueryParam("start") @DefaultValue(value = "0") int start<br>
			@QueryParam("limit") @DefaultValue(value = "1000") int limit<br>
			@QueryParam("minAmount") @DefaultValue(value = "0") String minAmount<br>
			@QueryParam("maxAmount") @DefaultValue(value = "0") String maxAmount<br>
			@QueryParam("fromdt") @DefaultValue(value = "0") String minSecs<br>
			@QueryParam("todt") @DefaultValue(value = "0") String maxSecs<br>
			@QueryParam("comments") @DefaultValue(value = "") String comments<br>
			@QueryParam("sortColumn") @DefaultValue(value = "trn_dt") String sortColumn
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getMonthlyStatistics")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("accountNumber") @DefaultValue(value = "") String account
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getDailyStatistics")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("accountNumber") @DefaultValue(value = "") String account<br>
			@QueryParam("year") @DefaultValue(value = "0") int year<br>
			@QueryParam("month") @DefaultValue(value = "0") int month
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest")<br>
			Note: this set of REST endpoints will be superseded by @Path("/event")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getEvents")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("accountNumber") @DefaultValue(value = "") String account<br>
			@QueryParam("start") @DefaultValue(value = "0") int start<br>
			@QueryParam("limit") @DefaultValue(value = "1000") int limit<br>
			@QueryParam("minAmount") @DefaultValue(value = "0") String minAmount<br>
			@QueryParam("maxAmount") @DefaultValue(value = "0") String maxAmount<br>
			@QueryParam("fromdt") @DefaultValue(value = "0") String minSecs<br>
			@QueryParam("todt") @DefaultValue(value = "0") String maxSecs<br>
			@QueryParam("comments") @DefaultValue(value = "") String comments<br>
			@QueryParam("sortColumn") @DefaultValue(value = "trn_dt") String sortColumn
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getPairMonthlyStatistics")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("accountNumber") @DefaultValue(value = "") String account
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getPairDailyStatistics")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("accountNumber") @DefaultValue(value = "") String account<br>
			@QueryParam("year") @DefaultValue(value = "0") int year<br>
			@QueryParam("month") @DefaultValue(value = "0") int month
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/meta")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/appinfo")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/canonicaltruths")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/canonicaltypes")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/delimiters")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/entitytags")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/genders")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/linktags")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/nodetypes")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/propertytags")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/propertytypes")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/searchtypes")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/transaction")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/any")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("accountNumbers") @DefaultValue(value = "") String account<br>
			@QueryParam("offset") @DefaultValue(value = "0") int offset<br>
			@QueryParam("limit") @DefaultValue(value = "1000") int limit<br>
			@QueryParam("minAmount") @DefaultValue(value = "0") String minAmount<br>
			@QueryParam("maxAmount") @DefaultValue(value = "0") String maxAmount<br>
			@QueryParam("fromdt") @DefaultValue(value = "0") String minSecs<br>
			@QueryParam("todt") @DefaultValue(value = "0") String maxSecs<br>
			@QueryParam("comments") @DefaultValue(value = "") String comments<br>
			@QueryParam("sortColumn") @DefaultValue(value = "date") String sortColumn<br>
			@QueryParam("intersection") @DefaultValue(value = "false") boolean intersection
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/between")<br>
			@Produces("application/json")
		</td>
		<td>
			@QueryParam("from") @DefaultValue(value = "") String senderAccounts<br>
			@QueryParam("to") @DefaultValue(value = "") String receiverAccounts<br>
			@QueryParam("limit") @DefaultValue(value = "0") int offset<br>
			@QueryParam("limit") @DefaultValue(value = "1000") int limit<br>
			@QueryParam("minAmount") @DefaultValue(value = "0") String minAmount<br>
			@QueryParam("minAmount") @DefaultValue(value = "0") String maxAmount<br>
			@QueryParam("fromdt") @DefaultValue(value = "0") String minSecs<br>
			@QueryParam("todt") @DefaultValue(value = "0") String maxSecs<br>
			@QueryParam("comments") @DefaultValue(value = "") String comments<br>
			@QueryParam("sortColumn") @DefaultValue(value = "date") String sortColumn<br>
			@QueryParam("intersection") @DefaultValue(value = "true") boolean intersection
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="2" align="left">
			@Path("rest/UDsession")
		</th>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getSession/{id}")<br>
			@Produces("application/json")
		</td>
		<td>
			@PathParam("id") String sessionId
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getSessions")<br>
			@Produces("application/json")
		</td>
		<td>
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getSessionsByDate/{fromdt}/{todt}")<br>
			@Produces("application/json")
		</td>
		<td>
			@PathParam("fromdt") @DefaultValue(value = "0") String fromdt<br>
			@PathParam("todt") @DefaultValue(value = "0") String todt
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getSessionsByUserId/{userid}")<br>
			@Produces("application/json")
		</td>
		<td>
			@PathParam("userid") String userId
		</td>
	</tr>
	<tr>
		<td>
			@GET<br>
			@Path("/getSessionsByName/{name}")<br>
			@Produces("application/json")
		</td>
		<td>
			@PathParam("name") String sessionName
		</td>
	</tr>
	<tr>
		<td>
			@DELETE<br>
			@Path("/deleteSession/{id}")<br>
			@Produces("application/json")
		</td>
		<td>
			@PathParam("id") String sessionId
		</td>
	</tr>
	<tr>
		<td>
			@POST<br>
			@Consumes(MediaType.APPLICATION_JSON)<br>
			@Path("/save")<br>
			@Produces("application/json")
		</td>
		<td>
String sessionJSONdata
		</td>
	</tr>
</table>