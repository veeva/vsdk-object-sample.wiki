
## Business Requirement

When creating a new  _vSDK Product_ record, given the `region__c` value provided by the user, automatically create a  _vSDK Country Brand_ record for each _vSDK Country_ in the selected _vSDK Region_.

## Trigger Logic

The [ProductCreateRelatedCountryBrand](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/triggers/ProductCreateRelatedCountryBrand.java) class in the project contains code to address this requirement.

### Key Concepts

- `QueryService` - used to query all _vSDK Countries_ related to the _Region_ selected in the new _vSDK Product_ record.
    -   The query sent to the `QueryService` must be a valid VQL query. You should test the VQL using the  [Vault API](http://developer.veevavault.com/docs/vault-query-api-overview/)  first. Invalid VQL will cause an exception displayed in the debugger console.
    - The returned `QueryResponse` can be streamed (as shown below) or iterated through with `streamResults().iterator()`.
- `RecordService` - used to create new related _vSDK Country Brand_ records and assign field values to them.
    -   Related records should be created in an AFTER_INSERT event, so that the parent/referenced record is saved first. This allows its record ID to be used when setting the reference in the related/child record.
    -   In this case, the _vSDK Product_ record's ID is retrieved after it's saved and is used to set the `product__c` reference field in _vSDK Country Brand_ by using the `RecordService`.
    -   _vSDK Country Brand_ records are created based on _vSDK Countries_ in the _vSDK Region_. These are related to the _vSDK Product_.
    - IMPORTANT: For performance considerations, i.e. reduce the chance of exceeding time limits, queries and save operations should NOT be called iteratively in a loop. It is best practice to use a single query to get the necessary data and build a data structure to manipulate and then save records in a batch.

### Additional Functionality
-   The  `executeLocalContext()` function uses the `QueryService` to query all countries related to the region of the newly created product record and create a map. This map is used to create new _vSDK Country Brand_ records for each country in the selected region.
-   The  `executeRequestContext()` function uses a `RequestContext` object to retrieve a map of regions (key) to countries (value). This map is used to create new _vSDK Country Brand_ records for each country in the selected region.

To test the `executeRequestContext()` function, set `UserDefinedUtils.example_type = REQUEST_CONTEXT`.

Sample code for `executeLocalContext()` is shown below:

```java
@RecordTriggerInfo(object = "vsdk_product__c", name= "vsdk_product_create_related_country_brand__c", events = RecordEvent.AFTER_INSERT)
public class ProductCreateRelatedCountryBrand implements RecordTrigger  {

    public void execute(RecordTriggerContext recordTriggerContext) {
    	
        RecordService recordService = ServiceLocator.locate(RecordService.class);
        List<Record> recordList;
    	
    	//If testing the REQUEST_CONTEXT methods, the queried information will be grabbed from the RequestContext. 
    	//Otherwise, run the query and build the HashMap directly in the trigger.
    	if (UserDefinedUtils.example_type.equals(UserDefinedUtils.REQUEST_CONTEXT)){
    		recordList = executeRequestContext(recordTriggerContext);
    	}
    	else{
    		recordList = executeLocalContext(recordTriggerContext);
    	}

        // Save the new vSDK Country Brand records in bulk. Rollback the entire transaction when encountering errors.
    	if (recordList.size() > 0) {
	        recordService.batchSaveRecords(recordList)
                .onErrors(batchOperationErrors -> {
                	UserDefinedUtils.throwBatchErrors(recordList, batchOperationErrors);
                })
                .execute();
    	}
    }
    
    // Query for vSDK Country records in the local trigger and build a Hashmap of Regions -> Country queries. Once built, creates vSDK Country Brand records.
    private List<Record> executeLocalContext(RecordTriggerContext recordTriggerContext){
    	
        RecordService recordService = ServiceLocator.locate(RecordService.class);
        List<Record> recordList = VaultCollections.newList();
        
    	 // Retrieve Regions from all Product records
        Set<String> regions = VaultCollections.newSet();
        recordTriggerContext.getRecordChanges().stream().forEach(recordChange -> {
            String regionId = recordChange.getNew().getValue("region__c", ValueType.STRING);
            regions.add("'" + regionId + "'");
        });
        String regionsToQuery = String.join (",",regions);

        // Query Country object to select countries for regions referenced by all Product input records
        QueryService queryService = ServiceLocator.locate(QueryService.class);
        String queryCountry = "select id, name__v, region__c " +
                "from vsdk_country__c where region__c contains (" + regionsToQuery + ")";
        QueryResponse queryResponse = queryService.query(queryCountry);

        // Create a Map of Regions (key) and Countries (value) from the query result
        Map<String, List<QueryResult>> countriesInRegionMap = VaultCollections.newMap();
        queryResponse.streamResults().forEach(queryResult -> {
            String region = queryResult.getValue("region__c",ValueType.STRING);
            if (countriesInRegionMap.containsKey(region)) {
                List<QueryResult> countries = countriesInRegionMap.get(region);
                countries.add(queryResult);
                countriesInRegionMap.put(region,countries);
            } else
                countriesInRegionMap.putIfAbsent(region,VaultCollections.asList(queryResult));
        });

        // Go through each Product record, look up countries for the region assigned to the Product,
        // and create new Country Brand records for each country.
        for (RecordChange inputRecord : recordTriggerContext.getRecordChanges()) {

            String regionId = inputRecord.getNew().getValue("region__c", ValueType.STRING);
            String internalName = inputRecord.getNew().getValue("internal_name__c", ValueType.STRING);
            String productId = inputRecord.getNew().getValue("id", ValueType.STRING);

            Iterator<QueryResult> countries = countriesInRegionMap.get(regionId).iterator();

            while (countries.hasNext()){
                QueryResult country =countries.next();
                Record r = recordService.newRecord("vsdk_country_brand__c");
                r.setValue("name__v", internalName + " (" + country.getValue("name__v", ValueType.STRING) + ")");
                r.setValue("country__c", country.getValue("id", ValueType.STRING));
                r.setValue("product__c", productId);
                
                //*****Comment out below setValue to demonstrate the Test_UDC.throwBatchErrors User Defined Class method.
                r.setValue("brand_name__c", "Test Brand Name"); 
                
                recordList.add(r);
            }
        }
		return recordList;
    }
    
...

}
```