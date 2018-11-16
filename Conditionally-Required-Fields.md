
## Business Requirement

When creating or updating a new  _vSDK Product_  record, if the `compound__c` is equal to "Yes", then the `compound_id__c` cannot be blank.

## Trigger Logic

The [ProductRequiredFields](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/triggers/ProductRequiredFields.java) class in the project contains code to address this requirement.

### Key Concepts 

-   The  _Compound ID_ is required if the  _Compound_ field is set to true.
-   The `setError()` method cancels the save or update operation. An error message can be specified to return to the end user.
-   Canceling an operation is only allowed in the BEFORE_INSERT event before data is persisted.

Sample code is shown below:

```java
@RecordTriggerInfo(object = "vsdk_product__c", name="vsdk_product_required_fields__c", events = {RecordEvent.BEFORE_INSERT, RecordEvent.BEFORE_UPDATE}, order = TriggerOrder.NUMBER_4)
public class ProductRequiredFields implements RecordTrigger {

    public void execute(RecordTriggerContext recordTriggerContext) {
        
        for (RecordChange inputRecord : recordTriggerContext.getRecordChanges()) {
            Boolean compound = inputRecord.getNew().getValue("compound__c", ValueType.BOOLEAN);
        
            //Verifies if the compound__c field is marked as true. If it is, require the compound_id__c field.
            if (compound != null && compound) {
                String compoundId = inputRecord.getNew().getValue("compound_id__c", ValueType.STRING);
                if (compoundId == null) {
                    inputRecord.setError("OPERATION_NOT_ALLOWED", "Compound ID is required.");
                }
            } 
            
            //To check for required fields via a user-defined class instead:
            //  - Comment out the above IF statement
            //  - Uncomment the below UserDefinedUtils.requiredDependentField line
            
            //UserDefinedUtils.requiredDependentField(inputRecord, "compound__c", ValueType.BOOLEAN, "compound_id__c", ValueType.STRING); 
        }
    }
}
```