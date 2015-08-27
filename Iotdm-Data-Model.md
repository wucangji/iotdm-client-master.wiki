
***Data model*** is generated based on OneM2M XSD file, which is mainly for content carry and exchange. 
The Latest XSD version is 1.2, though the latest version on the onem2m website is 1.0
[http://www.onem2m.org/technical/xml-schemas](), they will update that later.

All data model Java classes are list below:

| | |
--- | --- 
AE.java|                    FilterCriteria.java|
AEAnnc.java|                Firmware.java|
AccessControlPolicy.java|       FirmwareAnnc.java|
AccessControlPolicyAnnc.java|       Group.java|
AccessControlRule.java|         GroupAnnc.java|
ActionStatus.java|          LocationPolicy.java|
ActiveCmdhPolicy.java|          LocationPolicyAnnc.java|
AggregatedNotification.java|        LocationRegion.java|
AggregatedRequest.java|         M2MServiceSubscriptionProfile.java|
AggregatedResponse.java|            Memory.java|
AnnounceableResource.java|      MemoryAnnc.java|
AnnounceableSubordinateResource.java|   MetaInformation.java|
AnnouncedMgmtResource.java|     MgmtCmd.java|
AnnouncedResource.java|         MgmtLinkRef.java|
AnnouncedSubordinateResource.java|  MgmtResource.java|
AnyArgType.java|                Node.java|
AreaNwkDeviceInfo.java|         NodeAnnc.java|
AreaNwkDeviceInfoAnnc.java|     Notification.java|
AreaNwkInfo.java|           ObjectFactory.java|
AreaNwkInfoAnnc.java|           OperationResult.java|
Attribute.java|             PollingChannel.java|
AttributeList.java|         PrimitiveContent.java|
BatchNotify.java|           RateLimit.java|
Battery.java|               Reboot.java|
BatteryAnnc.java|           RebootAnnc.java|
CSEBase.java|               RebootArgsType.java|
ChildResourceRef.java|          RegularResource.java|
CmdhBuffer.java|                RemoteCSE.java|
CmdhDefEcValue.java|            RemoteCSEAnnc.java|
CmdhDefaults.java|          Request.java|
CmdhEcDefParamValues.java|      RequestPrimitive.java|
CmdhLimits.java|                ResetArgsType.java|
CmdhNetworkAccessRules.java|        Resource.java|
CmdhNwAccessRule.java|          ResourceWrapper.java|
CmdhPolicy.java|                ResponsePrimitive.java|
Container.java|             ResponseTypeInfo.java|
ContainerAnnc.java|         Schedule.java|
ContentInstance.java|           ScheduleAnnc.java|
ContentInstanceAnnc.java|       ScheduleEntries.java|
Delivery.java|              ServiceSubscribedAppRule.java|
DeliveryMetaData.java|          ServiceSubscribedNode.java|
DeviceCapability.java|          SetOfAcrs.java|
DeviceCapabilityAnnc.java|      Software.java|
DeviceInfo.java|                SoftwareAnnc.java|
DeviceInfoAnnc.java|            SoftwareInstallArgsType.java|
DownloadArgsType.java|          SoftwareUninstallArgsType.java|
EventConfig.java|           SoftwareUpdateArgsType.java|
EventLog.java|              StatsCollect.java|
EventLogAnnc.java|          StatsConfig.java|
EventNotificationCriteria.java|     Subscription.java|
ExecInstance.java|          UploadArgsType.java|
ExecReqArgsListType.java|       package-info.java|
