## Business Requirement

When creating or updating a  _vSDK Product_  record, the  Expected Date - `expected_date__c` - field cannot be a date in the past and the region must have associated _vSDK Country_ records.

## Trigger Logic

The [ProductFieldValueValidations](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/triggers/ProductFieldValueValidations.java) class in the project contains code to address this requirement.

### Key Concepts

-   Verify if the selected `region__c` has any associated countries.
-   The  `expected_date__c`  field is then validated as being the current date or later on the _vSDK Product_ record.
-   The trigger must run after the `ProductFieldDefaults` BEFORE_INSERT trigger in order to have the `expected_date__c` value populated.
    -   This is done by specifying the execution order (order = TriggerOrder.NUMBER_3) in the @RecordTriggerInfo annotation.

### Additional Functionality

-   The  `executeLocalContext()` function uses the QueryService to query all countries related to the region of the newly created product record and create a map.
    -   This local map is used to verify if the region has any associated countries.
    -   The  `expected_date__c` field is then validated as being the current date or later on the _vSDK Product_ record.
-   The  `executeRequestContext()`  function uses a RequestContext object to retrieve a map of regions (key) to countries (value).
    -   This Request Context map is used to verify if the region has any associated countries.
    -   The  `expected_date__c`  field is then validated as being the current date or later on the _vSDK Product_ record.

To test the `executeRequestContext()` function, set `UserDefinedUtils.example_type = REQUEST_CONTEXT`.

Sample code for `executeLocalContext()` is shown below:

```java
@RecordTriggerInfo(object = "vsdk_product__c", name="vsdk_product_field_value_validations__c", events = {RecordEvent.BEFORE_INSERT, RecordEvent.BEFORE_UPDATE}, order = TriggerOrder.NUMBER_3)
public class ProductFieldValueValidations implements RecordTrigger {

    private void executeLocalContext(RecordTriggerContext recordTriggerContext) {
        
...
        
        for (RecordChange inputRecord : recordTriggerContext.getRecordChanges()) {
            
...
            
            //Verifies that the vSDK Product's region has associated vSDK Country records. If not, the triggers will error out.
            if (countriesInRegionMap.get(regionId) == null) {
                inputRecord.setError("OPERATION_NOT_ALLOWED", "vSDK Region does not have any associated vSDK Countries.");
            }
            // Expected date must be today or in the future when the vSDK Product is in a pending or null state.
            else {
                if (expectedDate != null && expectedDate.isBefore(LocalDate.now()) && (state.equals("pending_state__c") || state == null))
                    inputRecord.setError("OPERATION_NOT_ALLOWED", "Expected Date cannot be in the past.");  
            }
        }
    }
```