# v1.43.2 - 2026-11-10

## API changes

### UpdateApiAccessPolicy

* **[Potentially breaking]** Added the new required request property `RequireTrustedEnvSecureMode`

### UpdateAccessKey

* Added the optional property `AccessKey/Trusted` to the response with the `200` status

### ReadAccessKeys

* Added the optional property `AccessKeys/items/Trusted` to the response with the `200` status

### ReadApiAccessPolicy, UpdateApiAccessPolicy

* Added the optional property `ApiAccessPolicy/RequireTrustedEnvSecureMode` to the response with the `200` status

### CreateSnapshot, UpdateSnapshot

* Added the optional property `Snapshot/EffectiveSnapshotMode` to the response with the `200` status
* Added the optional property `Snapshot/RequestedSnapshotMode` to the response with the `200` status

### ReadSnapshots

* Added the new optional request property `Filters/EffectiveSnapshotModes`
* Added the optional property `Snapshots/items/EffectiveSnapshotMode` to the response with the `200` status
* Added the optional property `Snapshots/items/RequestedSnapshotMode` to the response with the `200` status

### (Other changes)

* A breaking change was detected but the major version did not increase, from `1.42.0` to `1.43.2`

## Doc changes

* Added description for the new element mentioned above
* Added example for the new element mentioned above
* Modified 22 existing descriptions
* Modified 4 existing examples



# v1.42.0 - 2026-08-05

## API changes

### ReadVmsStopHistory

* Endpoint added

### UpdateVm

* Added the optional property `Vm/ShutdownBehaviorConfiguration` to the response with the `200` status

### CreateVms

* The `VmInitiatedShutdownBehavior` request property default value `stop` was removed

### CreateVms, UpdateVm

* Added the new optional request property `ShutdownBehaviorConfiguration`
* Request property `VmInitiatedShutdownBehavior` deprecated

### CreateVms, ReadVms

* Added the optional property `Vms/items/ShutdownBehaviorConfiguration` to the response with the `200` status

## Doc changes

* Added descriptions for the new elements mentioned above
* Added examples for the new elements mentioned above
* Modified 15 existing descriptions
* Modified 2 existing examples



# v1.41.0 - 2026-05-06

## API changes

### CreateLoadBalancer, CreateLoadBalancerListeners, CreateLoadBalancerPolicy, DeleteLoadBalancer, DeleteLoadBalancerListeners, DeleteLoadBalancerPolicy, UpdateLoadBalancer

* **[Potentially breaking]** The response property `LoadBalancer/PublicIp` became nullable for the status `200`
* Added the optional property `LoadBalancer/PrivateIp` to the response with the `200` status

### ReadLoadBalancers

* **[Potentially breaking]** The response property `LoadBalancers/items/PublicIp` became nullable for the status `200`
* Added the optional property `LoadBalancers/items/PrivateIp` to the response with the `200` status

### CreatePublicIp

* **[Potentially breaking]** The response property `PublicIp/NicAccountId` became nullable for the status `200`
* **[Potentially breaking]** The response property `PublicIp/NicId` became nullable for the status `200`
* **[Potentially breaking]** The response property `PublicIp/PrivateIp` became nullable for the status `200`
* **[Potentially breaking]** The response property `PublicIp/VmId` became nullable for the status `200`
* Added the optional property `PublicIp/NatServiceId` to the response with the `200` status
* Added the optional property `PublicIp/NetAccessPointIds` to the response with the `200` status

### ReadPublicIps

* **[Potentially breaking]** The response property `PublicIps/items/NicAccountId` became nullable for the status `200`
* **[Potentially breaking]** The response property `PublicIps/items/NicId` became nullable for the status `200`
* **[Potentially breaking]** The response property `PublicIps/items/PrivateIp` became nullable for the status `200`
* **[Potentially breaking]** The response property `PublicIps/items/VmId` became nullable for the status `200`
* Added the optional property `PublicIps/items/NatServiceId` to the response with the `200` status
* Added the optional property `PublicIps/items/NetAccessPointIds` to the response with the `200` status

## Doc changes

* Modified 1 existing description



# 1.40.1 - 2026-03-18

## API changes

### ReadVmsState

* **[Potentially breaking]** The `Filters/MaintenanceEventsNotAfter/items/` request property type/format changed from `string`/`date` to ` `/` `
* **[Potentially breaking]** The `Filters/MaintenanceEventsNotBefore/items/` request property type/format changed from `string`/`date` to ` `/` `
* **[Potentially breaking]** The `VmStates/items/MaintenanceEvents/items/NotAfter` response's property type/format changed from `string`/`date` to `string`/`date-time` for status `200`
* **[Potentially breaking]** The `VmStates/items/MaintenanceEvents/items/NotBefore` response's property type/format changed from `string`/`date` to `string`/`date-time` for status `200`
* Added `subschema #1, subschema #2` to the `Filters/MaintenanceEventsNotAfter/items/` request property `oneOf` list
* Added `subschema #1, subschema #2` to the `Filters/MaintenanceEventsNotBefore/items/` request property `oneOf` list

### UpdateAccessKey

* Added the new optional request property `ClearExpirationDate`
* Added the new optional request property `ClearTag`
* Added the new optional request property `Tag`
* The request property `State` became optional

### ReadImageExportTasks

* Added the new optional request property `Filters/ImageIds`

### DeleteLoadBalancer

* Added the optional property `LoadBalancer` to the response with the `200` status

### CreateLoadBalancer, CreateLoadBalancerListeners, CreateLoadBalancerPolicy, DeleteLoadBalancerListeners, DeleteLoadBalancerPolicy, UpdateLoadBalancer

* Added the optional property `LoadBalancer/State` to the response with the `200` status

### ReadLoadBalancers

* Added the new optional request property `Filters/States`
* Added the optional property `LoadBalancers/items/State` to the response with the `200` status

### ReadSnapshotExportTasks

* Added the new optional request property `Filters/SnapshotIds`

### ReadVolumeUpdateTasks

* Added the new optional request property `Filters/VolumeIds`

### (Other changes)

* Removed the schema `FiltersExportTask`
* Removed the schema `FiltersUpdateVolumeTask`

## Doc changes

* Added descriptions for the new elements mentioned above
* Added examples for the new elements mentioned above
* Modified 61 existing descriptions
* Modified 3 existing examples



# v1.39.1 - 2026-01-28

## API changes

### ReadConsumptionAccount

* Added the new optional request property `ShowResourceDetails`
* Added the optional property `ConsumptionEntries/items/ResourceId` to the response with the `200` status

## Doc changes

* Modified 1 existing description
* Modified 1 existing example



# v1.38.3 - 2026-01-21

## API changes

### CreateLoadBalancerPolicy

* **[Potentially breaking]** The `CookieName` request property's maxLength was set to `255`

### CreateSecurityGroup, CreateSecurityGroupRule, DeleteSecurityGroupRule

* Added the optional property `SecurityGroup/InboundRules/items/SecurityGroupRuleId` to the response with the `200` status
* Added the optional property `SecurityGroup/OutboundRules/items/SecurityGroupRuleId` to the response with the `200` status

### CreateSecurityGroupRule, DeleteSecurityGroupRule

* Added the new optional request property `Rules/items/SecurityGroupRuleId`

### ReadSecurityGroups

* Added the optional property `SecurityGroups/items/InboundRules/items/SecurityGroupRuleId` to the response with the `200` status
* Added the optional property `SecurityGroups/items/OutboundRules/items/SecurityGroupRuleId` to the response with the `200` status

## Doc changes

* Modified 8 existing descriptions
* Modified 1 existing example



# v1.37.1 - 2025-11-13

## API changes

### ReadEntitiesLinkedToPolicy

* **[Potentially breaking]** Removed the request property `ResponseContext`

### CreateServerCertificate, UpdateServerCertificate

* **[Potentially breaking]** The `ServerCertificate/ExpirationDate` response's property type/format changed from `string`/`date` to `string`/`date-time` for status `200`
* **[Potentially breaking]** The `ServerCertificate/UploadDate` response's property type/format changed from `string`/`date` to `string`/`date-time` for status `200`

### ReadServerCertificates

* **[Potentially breaking]** The `ServerCertificates/items/ExpirationDate` response's property type/format changed from `string`/`date` to `string`/`date-time` for status `200`
* **[Potentially breaking]** The `ServerCertificates/items/UploadDate` response's property type/format changed from `string`/`date` to `string`/`date-time` for status `200`

### ReadCO2EmissionAccount

* Endpoint added

## Doc changes

* Added descriptions for the new elements mentioned above
* Added examples for the new elements mentioned above
* Modified 4 existing descriptions
* Modified 1 existing example


# v1.36.3 - 2025-10-01

## API changes

### ReadEntitiesLinkedToPolicy

* **[Potentially breaking]** The request property `PolicyOrn` became required
* Added the new optional request property `ResponseContext`

### UpdateVm

* **[Potentially breaking]** Added the new `restore-factory-keys` enum value to the `Vm/ActionsOnNextBoot/SecureBoot` response property for the response status `200`
* Added the optional property `Vm/TpmEnabled` to the response with the `200` status

### CreateVms, ReadVms

* **[Potentially breaking]** Added the new `restore-factory-keys` enum value to the `Vms/items/ActionsOnNextBoot/SecureBoot` response property for the response status `200`
* Added the optional property `Vms/items/TpmEnabled` to the response with the `200` status

### ReadVolumeUpdateTasks

* Endpoint added

### CreateFlexibleGpu, UpdateFlexibleGpu

* Added the optional property `FlexibleGpu/Tags` to the response with the `200` status

### ReadFlexibleGpus

* Added the new optional request property `Filters/Tags`
* Added the optional property `FlexibleGpus/items/Tags` to the response with the `200` status

### CreateImage

* Added the new optional request property `TpmMandatory`

### CreateImage, UpdateImage

* Added the optional property `Image/TpmMandatory` to the response with the `200` status

### ReadImages

* Added the new optional request property `Filters/TpmMandatory`
* Added the optional property `Images/items/TpmMandatory` to the response with the `200` status

### CreateVms

* Added the new optional request property `TpmEnabled`

### ReadVms

* Added the new optional request property `Filters/TpmEnabled`

### CreateVms, UpdateVm

* Added the new `restore-factory-keys` enum value to the request property `ActionsOnNextBoot/SecureBoot`

### CreateVolume, UpdateVolume

* Added the optional property `Volume/TaskId` to the response with the `200` status

### ReadVolumes

* Added the optional property `Volumes/items/TaskId` to the response with the `200` status

## Doc changes

* Added descriptions for the new elements mentioned above
* Added examples for the new elements mentioned above
* Modified 4 existing descriptions
* Modified 9 existing examples



# v1.35.5 - 2025-08-19

## API changes

### DisableOutscaleLoginPerUsers, EnableOutscaleLoginPerUsers

* The request property `UserNames` became required

## Doc changes

* Modified 17 existing descriptions



# v1.35.4 - 2025-07-21

## API changes

### DisableOutscaleLogin, DisableOutscaleLoginForUsers, DisableOutscaleLoginPerUsers, EnableOutscaleLogin, EnableOutscaleLoginForUsers, EnableOutscaleLoginPerUsers

* Endpoint added

### CreateAccount, UpdateAccount

* Added the optional property `Account/OutscaleLoginAllowed` to the response with the `200` status

### ReadAccounts

* Added the optional property `Accounts/items/OutscaleLoginAllowed` to the response with the `200` status

### CreateUser, UpdateUser

* Added the optional property `User/OutscaleLoginAllowed` to the response with the `200` status

### ReadUserGroup, ReadUsers, UpdateUserGroup

* Added the optional property `Users/items/OutscaleLoginAllowed` to the response with the `200` status

## Doc changes

* Added descriptions for the new elements mentioned above
* Added examples for the new elements mentioned above
* Modified 275 existing descriptions
* Modified 1 existing example



# v1.35.3 - 2025-06-04

## API changes

### CreateImage

* Added the new optional request property `BootModes`

### UpdateImage

* Added the new optional request property `ProductCodes`

### CreateImage, UpdateImage

* Added the optional property `Image/BootModes` to the response with the `200` status
* Added the optional property `Image/SecureBoot` to the response with the `200` status

### ReadImages

* Added the new optional request property `Filters/SecureBoot`
* Added the optional property `Images/items/BootModes` to the response with the `200` status
* Added the optional property `Images/items/SecureBoot` to the response with the `200` status

### ReadImages, ReadVms

* Added the new optional request property `Filters/BootModes`

### ReadNics

* Added the new optional request property `NextPageToken`
* Added the new optional request property `ResultsPerPage`
* Added the optional property `NextPageToken` to the response with the `200` status

### CreateSnapshot, UpdateSnapshot

* Added the optional property `Snapshot/ClientToken` to the response with the `200` status

### CreateSnapshot, CreateVolume

* Added the new optional request property `ClientToken`

### ReadSnapshots

* Added the optional property `Snapshots/items/ClientToken` to the response with the `200` status

### ReadSnapshots, ReadVolumes

* Added the new optional request property `Filters/ClientTokens`

### UpdateVm

* Added the optional property `Vm/ActionsOnNextBoot` to the response with the `200` status
* Added the optional property `Vm/BootMode` to the response with the `200` status

### CreateVms

* Added the new optional request property `BootMode`

### CreateVms, UpdateVm

* Added the new optional request property `ActionsOnNextBoot`

### CreateVms, ReadVms

* Added the optional property `Vms/items/ActionsOnNextBoot` to the response with the `200` status
* Added the optional property `Vms/items/BootMode` to the response with the `200` status

### CreateVolume, UpdateVolume

* Added the optional property `Volume/ClientToken` to the response with the `200` status

### ReadVolumes

* Added the optional property `Volumes/items/ClientToken` to the response with the `200` status

## Doc changes

* Added descriptions for the new elements mentioned above
* Added examples for the new elements mentioned above
* Modified 3 existing descriptions
* Modified 5 existing examples



# v1.34.3 - 2025-04-11

## API changes

### DeleteUserPolicy, PutUserPolicy, ReadUserPolicies, ReadUserPolicy

* Endpoint added

### CreateAccessKey, UpdateAccessKey

* Added the optional property `AccessKey/Tag` to the response with the `200` status

### CreateAccessKey, ReadAccessKeys

* Added the new optional request property `Tag`

### ReadAccessKeys

* Added the optional property `AccessKeys/items/Tag` to the response with the `200` status

## Doc changes

* Added descriptions for the new elements mentioned above
* Added examples for the new elements mentioned above
* Modified 5 existing descriptions
* Modified 3 existing examples



# v1.34.0 - 2025-01-15

## API changes

### CreateKeypair

* Added the optional property `Keypair/KeypairId` to the response with the `200` status
* Added the optional property `Keypair/Tags` to the response with the `200` status

### DeleteKeypair

* Added the new optional request property `KeypairId`
* The request property `KeypairName` became optional

### ReadKeypairs

* Added the new optional request property `Filters/KeypairIds`
* Added the new optional request property `Filters/TagKeys`
* Added the new optional request property `Filters/TagValues`
* Added the new optional request property `Filters/Tags`
* Added the optional property `Keypairs/items/KeypairId` to the response with the `200` status
* Added the optional property `Keypairs/items/Tags` to the response with the `200` status



# v1.33.1 - 2024-09-13

## API changes

### ReadEntitiesLinkedToPolicy, ReadUnitPrice

* Endpoint added

### CreateNetPeering

* Added the new optional request property `AccepterOwnerId`

### CreateUser

* Added the new optional request property `UserEmail`

### UpdateUser

* Added the new optional request property `NewUserEmail`

### CreateUser, UpdateUser

* Added the optional property `User/UserEmail` to the response with the `200` status

### ReadUserGroup, ReadUsers, UpdateUserGroup

* Added the optional property `Users/items/UserEmail` to the response with the `200` status

### ReadUsers

* Added the new optional request property `Filters`
* Added the new optional request property `FirstItem`
* Added the new optional request property `ResultsPerPage`
* Added the optional property `HasMoreItems` to the response with the `200` status
* Added the optional property `MaxResultsLimit` to the response with the `200` status
* Added the optional property `MaxResultsTruncated` to the response with the `200` status

## Doc improvements

* Modified 34 descriptions
* Modified 6 examples



# v1.30.0 - 2024-06-17

# v1.29.3 - 2024-04-23

# v1.28.8 - 2024-03-22

# v1.28.7 - 2024-02-15

# v1.28.6 - 2024-01-22

# v1.28.5 - 2024-01-15

# v1.27 - 2023-06-6

# v1.26.0 - 2023-04-6

# v1.25.0 - 2023-02-21

# v1.24.0 - 2023-01-16

# v1.23.0 - 2022-11-8

# v1.22 - 2022-09-26

# v1.21 - 2022-08-4

# v1.20 - 2022-06-13

# v1.19 - 2022-04-29

# v1.18 - 2022-03-14

# v1.17 - 2022-01-31

# v1.16 - 2021-11-25

# v1.15 - 2021-09-23

# v1.14.4 - 2021-07-26

# v1.14 - 2021-07-13

# v1.10.3 - 2021-06-2

# v1.10 - 2021-04-14

# v1.7.4 - 2021-03-1

# v1.8 - 2021-02-8

# v1.7 - 2021-01-8

# v1.6 - 2020-12-14

# v1.4 - 2020-10-13

# v1.3 - 2020-09-1

# v1.1 - 2020-06-1

# v1.0 - 2020-03-30

# v0.17 - 2019-12-12

# v0.16 - 2019-12-12

# v0.15 - 2019-11-6

# v0.14 - 2019-11-6

# v0.13 - 2019-11-6

# v0.12 - 2019-07-26

# v0.11 - 2019-07-26

# v0.10 - 2019-05-23

# v0.9 - 2019-04-30

# v0.8.1 - 2019-03-11
