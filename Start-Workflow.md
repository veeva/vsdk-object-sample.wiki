## Business Requirement

After the _vSDK Country Brand_ records are created by the `ProductCreateRelatedCountryBrand` trigger, the "Evaluate Country Brand" workflow will automatically be triggered on each record. This workflow is routed to all Vault Owners to evaluate each _vSDK Country Brand_ as a valid brand or not applicable for the country.  

<img src="uploads/8ca2476c7ec5b13ce6a6747bbf6193b3/workflowstep1.png"  label="workflowstep1" width="50%">

## Trigger Logic

The [CountryBrandLifeCycleUserActions ](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/triggers/workflows/CountryBrandLifeCycleUserActions.java)class in the project contains code to address this requirement.

### Key Concepts 

-   Starts the _vSDK Country Brand Penetration_ workflow on each new record.
-   In order to start the workflow asynchronously, the `JobService` calls the "Evaluate Country Brand" object user action. The user will receive a notification email when the workflow has started.
-   First, initialize the `JobService` and `JobParameter` objects. The `JobParameter` object can only be created against the `record_user_action__v` value. 

    ```
     JobService jobService = ServiceLocator.locate(JobService.class);
     JobParameters jobParameters = jobService.newJobParameters("record_user_action__v");
    ```

-   Next, he `JobParameter` object has two required parameters that must be set: the `records` and  `user_action_name` parameters.
    -   For  `records`, add each new _vSDK Country Brand_ record to a List<Record> and use it as the input.
        
        `jobParameters.setValue("records", records);`
        
    -   For  `user_action_name`, use the name of the object user action:
        
        `jobParameters.setValue("user_action_name", "evaluate_country_brand_useraction__c");` 
        
        -   The user action name is derived from the user action label, in lower case with "_useraction__c" appended to it.
        -   Note: there are cases where the user action name (including the _useraction suffix) is truncated to 39 characters before the final namespace "__c". If you get an error telling you the user action name is not found, use the REST API on Objectlifecycle to find out the exact name. Endpoint: /api/{{version}}/configuration/Objectlifecycle
-   Run the Job.
-   Navigate to the new _vSDK Country Brand_ records and you will see a workflow user task is available on the each record.

To disable the automatic initialization of the workflow and state changes, set `UserDefinedUtils.example_type = NO_WORKFLOW`.

Sample code is shown below:

```java
@RecordTriggerInfo(object = "vsdk_country_brand__c", name="vsdk_country_brand_lc_user_actions__c", events = {RecordEvent.AFTER_INSERT, RecordEvent.AFTER_UPDATE})
public class CountryBrandLifeCycleUserActions implements RecordTrigger {

   //Get an instance of JobService for invoking user actions, such as changing state and starting workflow
    JobService jobService = ServiceLocator.locate(JobService.class);
    JobParameters jobParameters = jobService.newJobParameters("record_user_action__v");
...

    if (UserDefinedUtils.example_type.equals(UserDefinedUtils.ALL)){

            if (recordEvent.toString().equals("AFTER_INSERT")) {
    
                //After Country Brand record is created, start a workflow for user to evaluate each record
                List<Record> records = VaultCollections.newList();
    
                //Check newly created record is in the initial state (pending_state__c), which has the evaluate_country_brand_useraction__c.
                recordTriggerContext.getRecordChanges().stream().forEach(rc -> {
                    if (rc.getNew().getValue("state__v", ValueType.STRING).equals("pending_state__c")) {
                        records.add(rc.getNew());
                    }
                });
    
                //Use Job Service to start workflow for each new record by invoking evaluate_country_brand_useraction__c user action.
                jobParameters.setValue("user_action_name", "evaluate_country_brand_useraction__c");
                jobParameters.setValue("records", records);
                jobService.run(jobParameters);
    
            }

...
```