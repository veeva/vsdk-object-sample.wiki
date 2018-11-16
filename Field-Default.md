
## Business Requirement

When creating a new vSDK Product record, default the following fields:

-   Internal Name - `internal_name__c` is equal to `"BIORAD:" + name__v` in lower case
-   Expected Date - `expected_date__c `- is equal to 1 week from the created date if null
-   Reviewer - `reviewer__c` - is equal to the user that created the record

## Trigger Logic

The [ProductFieldDefaults](,,/blob/release/javasdk/src/main/java/com/veeva/vault/custom/triggers/ProductFieldDefaults.java) class in the sample project contains code to address this requirement.

### Key Concepts

-   The  `internal_name__c`,  `expected_date__c `, and  `reviewer__c` fields will be defaulted on the _vSDK Product_ record.
-   Defaulting field values should occur in the BEFORE_INSERT event so that the new values can be set before the record is saved.
-   The trigger must be the second BEFORE_INSERT trigger to execute. This is done by specifying the execution order (order = TriggerOrder.NUMBER_2) in the @RecordTriggerInfo annotation.

Sample code is shown below:

```java
@RecordTriggerInfo(object = "vsdk_product__c",name="vsdk_product_field_defaults__c", events = RecordEvent.BEFORE_INSERT, order = TriggerOrder.NUMBER_2)
public class ProductFieldDefaults implements RecordTrigger {

    public void execute(RecordTriggerContext recordTriggerContext) {

        for (RecordChange inputRecord : recordTriggerContext.getRecordChanges()) {

            // Default Internal Name in a specific format
            String internalName = "BIORAD:" + inputRecord.getNew().getValue("name__v",ValueType.STRING).toLowerCase();
            inputRecord.getNew().setValue("internal_name__c", internalName);

            // Default Expected Date a week ahead if the field is null
            if (inputRecord.getNew().getValue("expected_date__c", ValueType.DATE) == null){
                inputRecord.getNew().setValue("expected_date__c", LocalDate.now().plusWeeks(1));
            }

            // Default Reviewer to the user creating the record
            String currentUserId = RequestContext.get().getCurrentUserId();
            inputRecord.getNew().setValue("reviewer__c", currentUserId);

        }
    }
} 
```