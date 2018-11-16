
## Business Requirement

A user needs to assign themselves to be the owner of the _vSDK Product_ and all of its related _vSDK Country Brand_ records.

## Action Logic

The [vSDKChangeOwnerUserAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/vSDKChangeOwnerUserAction.java) class in the sample project contains code to address this requirement.

### Key Concepts

-   The current user is assigned to the `owner__c` field and the record is saved.
-   The `RecordRoleService` is then used to retrieve the record roles for each _vSDK Country Brand_ record associated to the _vSDK Product_.
-   The action checks to see if the defined current user is already in the _owner__v_ role either directly or via a group. If the user isn't in the role, a `RecordRoleUpdate` is created where the existing owner is removed and the current user is added to the role.

## Run the action

Unlike Record Triggers, a custom actions must be deployed to Vault and configured on an Object in order for it to be available in the UI. This means you CANNOT debug your an action until it has been deployed. See [Actions](https://developer.veevavault.com/sdk/#Actions) for more information.

The VPK deployed in the **Setup** section contains the object action and should not need to be deployed again.

To see the action in use, configure the [debugger](https://developer.veevavault.com/sdk/#Debug_Setup) and set breakpoints or directly run the deployed code. When ready:

-   Navigate to the  **vSDK Product** that you created.
-   Select **Run vSDK Change Role User Action** from the gear menu.
-   The  **vSDK Product** record will have its  **Owner** field updated to the current user.
-   The related  **vSDK Country Brand**  records will have their  **Owner** updated to the current user.
    -   ​You can verify this be navigating to the _vSDK Country Brand_ record and selecting  the  **Sharing Settings** tab on the right-hand side.

Sample code is shown below:

```java
@RecordActionInfo(name = "vsdk_recaction_change_owner__c", label="Run vSDK Change Owner User Action")
public class ChangeOwnerUserAction implements RecordAction {
    
    public void execute(RecordActionContext recordActionContext) {

        RequestContext requestContext = RequestContext.get();
        RecordService recordService = ServiceLocator.locate(RecordService.class);
        QueryService queryService = ServiceLocator.locate(QueryService.class);
        
        List<Record> productRecordList = recordActionContext.getRecords();
        List<Record> countryBrandRecordList = VaultCollections.newList();
        
        Set<String> productIds = VaultCollections.newSet();
        Map<String, String> newOwnerMap = VaultCollections.newMap();
        
        //Create a map of product Id (key) to new owner Id (value). 
        //This allows the trigger to match the queried vSDK Country Brand to the proper owners.
        String newOwner = requestContext.getCurrentUserId();
        
        for (Record inputRecord : productRecordList) {
            String productId = inputRecord.getValue("id", ValueType.STRING);
            inputRecord.setValue("owner__c", newOwner);
            newOwnerMap.put(productId, newOwner);
            productIds.add("'" + productId + "'");
        }
        
        if (productRecordList.size() > 0) {
            recordService.batchSaveRecords(productRecordList)
                .rollbackOnErrors().execute();
            
            //Queries for related vSDK Country Brand records that need to be updated to a new owner based on the vSDK Product Id.
            //A list of Records is then built and sent to the "changeOwnerRole()" function.
            String query = "select id from vsdk_country_brand__c where product__c contains (" + String.join (",",productIds) + ")";
            QueryResponse queryResponse = queryService.query(query);
            
            queryResponse.streamResults().forEach(queryResult -> {
                String id = queryResult.getValue("id",ValueType.STRING);
                Record country_brand = recordService.newRecordWithId("vsdk_country_brand__c", id);
                country_brand = recordService.readRecords(VaultCollections.asList(country_brand)).getRecords().get(id);
                countryBrandRecordList.add(country_brand); 
            });
            
            changeOwnerRole(countryBrandRecordList, newOwnerMap);
        }
    }
    
    //The "changeOwnerRole() function manages the RecordRoleService and modifies the owner roles for each of the vSDK Country Brand records
    //found in the query.
    private void changeOwnerRole(List<Record> recordList, Map<String,String> userIdMap) {
        
        RecordRoleService recordRoleService = ServiceLocator.locate(RecordRoleService.class);
        GroupService groupService = ServiceLocator.locate(GroupService.class);
        List<RecordRoleUpdate> recordRoleUpdateList = VaultCollections.newList();
        
        //Add a check to verify is the specified Reviewer is in the Vault Owner group. This group is defaulted on new records.
        Group vaultOwnerGroup = groupService
                   .getGroupsByNames(VaultCollections.asList("vault_owners__v"))
                   .getGroupByName("vault_owners__v");
        
        //Get the "GetRecordRolesResponse" for the records being updated.
        //Then iterate over the list of records to get the RecordRole for the "owner__v" role and see if the Reviewer is in that role.
        GetRecordRolesResponse recordRoles = recordRoleService.getRecordRoles(recordList);
        
        for (Record inputRecord : recordList) {
            
            String productId = inputRecord.getValue("product__c",ValueType.STRING);
        
            RecordRole ownerRole = recordRoles.getRecordRole(inputRecord, "owner__v");
    
            boolean isCurrentUserInGroup = groupService.isUserInGroup(userIdMap.get(productId), vaultOwnerGroup);
            
            // Check if Reviewer user is in Owner role directly or due to a group
            boolean isUserInOwnerRole = recordRoleService
               .getUserInRecordRoles(userIdMap.get(productId), VaultCollections.asList(ownerRole))
               .isUserInRecordRole(ownerRole);
            
            // Check if Vault Owner Group assigned to the record role
            boolean isGroupInOwnerRole = recordRoleService
               .getGroupInRecordRoles(vaultOwnerGroup, VaultCollections.asList(ownerRole))
               .isGroupInRecordRole(ownerRole);
            
            // Create an RecordRoleUpdate to add the Reviewer user to Owner role if they aren't already in the role and delete the existing owner.
            if (!isUserInOwnerRole || (isCurrentUserInGroup && isGroupInOwnerRole)) {
                RecordRoleUpdate recordRoleUpdate = recordRoleService.newRecordRoleUpdate("owner__v", inputRecord);
                recordRoleUpdate.removeUsers(ownerRole.getUsers());
                recordRoleUpdate.removeGroups(ownerRole.getGroups());
                recordRoleUpdate.addUsers(VaultCollections.asList(userIdMap.get(productId)));
                recordRoleUpdateList.add(recordRoleUpdate);
            }
        }
        
        // Run the batch to submit the RecordRoleUpdate changes
        if (recordRoleUpdateList.size() > 0) {
            recordRoleService.batchUpdateRecordRoles(recordRoleUpdateList)
               .rollbackOnErrors()
               .execute();
        }
    }
    
    public boolean isExecutable(RecordActionContext recordActionContext) {
        return true;
    }
}
```