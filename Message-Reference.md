# Message Reference

<p>This section documents the MessageID values that may be returned in ExtendedError responses to HTTP operations.</p>

**Base.0.10.AccessDenied**
<p>While attempting to access, connect to, or transfer to/from another resource, the service was denied access.</p>
<p>Severity: Critical</p>
<p>Resolution: Verify that the URI is correct and that the service has the appropriate credentials.</p>

**Base.0.10.AccountForSessionNoLongerExists**
<p>The account for current session is removed and the current session is also removed.</p>
<p>Severity: OK</p>
<p>Resolution: Attempt to connect using a valid account.</p>

**Base.0.10.AccountModified**
<p>The account was modified successfully.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

**Base.0.10.ActionNotSupported**
<p>The action supplied in the POST operation is not supported by the resource.</p>
<p>Severity: Critical</p>
<p>Resolution: The action was invalid or the wrong resource was the target. See the implementation documentation for assistance.</p>

**Base.0.10.ActionParameterDuplicate**
<p>The action was submitted with a duplicate parameter in the request body.</p>
<p>Severity: Warning</p>
<p>Resolution: Resubmit the action with only one instance of the parameter in the request body.</p>

**Base.0.10.ActionParameterMissing**
<p>The requested action is missing a parameter that is required to process the action.</p>
<p>Severity: Critical</p>
<p>Resolution: Resubmit the action with the required parameter in the request body.</p>

**Base.0.10.ActionParameterNotSupported**
<p>The action parameter is not supported on the target resource.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, remove the parameter and resubmit the request.</p>

**Base.0.10.ActionParameterUnknown**
<p>An action was submitted, but a supplied parameter did not match any of the known parameters.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, correct the invalid parameter and resubmit the request.</p>

**Base.0.10.ActionParameterValueFormatError**
<p>The value type is correct, but the format is not supported or the size/length is exceeded</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, correct the parameter value in the request body and resubmit the request.</p>

**Base.0.10.ActionParameterValueTypeError**
<p>The parameter contains an incorrect value type. For example, a number value for a string parameter type.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, correct the parameter value in the request body and resubmit the request.</p>

**Base.0.10.CouldNotEstablishConnection**
<p>An attempt to access the resource, image, or file at the URI was unsuccessful because a session could not be established.</p>
<p>Severity: Critical</p>
<p>Resolution: Verify that the URI contains a valid and reachable node name, protocol information, and other URI components.</p>

**Base.0.10.CreateFailedMissingReqProperties**
<p>A create operation was attempted on a resource, but a required property was missing from the request.</p>
<p>Severity: Critical</p>
<p>Resolution: If the operation did not complete, include the required property with a valid value in the request body and resubmit the request.</p>

**Base.0.10.CreateLimitReachedForResource**
<p>No more resources can be created.</p>
<p>Severity: Critical</p>
<p>Resolution: If the operation did not complete, delete resources and resubmit the request.</p>

**Base.0.10.Created**
<p>The resource has been created successfully.</p>
<p>Severity: OK</p>
<p>Resolution: None</p>

**Base.0.10.EventSubscriptionLimitExceeded**
<p>The event subscription establishment has been requested, but the operation did not complete because the number of simultaneous subscriptions exceeded the maximum number allowed by the implementation.</p>
<p>Severity: Critical</p>
<p>Resolution: Before attempting to establish the event subscription, reduce the number of subscriptions or increase the maximum number of simultaneous subscriptions allowed (if supported).</p>

**Base.0.10.InsufficientPrivilege**
<p>The account or credentials associated with the current session are not authorized to perform the requested operation.</p>
<p>Severity: Critical</p>
<p>Resolution: Retry the operation with an authorized account or credentials.</p>

**Base.0.10.InternalError**
<p>The request did not complete due to an unknown internal error, but the service is still operational.</p>
<p>Severity: Critical</p>
<p>Resolution: Resubmit the request. If the problem persists, consider resetting the service.</p>

Base.0.10.InvalidObject
<p>The object is not valid.</p>
<p>Severity: Critical</p>
<p>Resolution: If the operation did not complete, the object is malformed or the URI is incorrect. Make the appropriate corrections and resubmit the request.</p>

**Base.0.10.MalformedJSON**
<p>The request body contains malformed JSON.</p>
<p>Severity: Critical</p>
<p>Resolution: Verify that the request body is valid JSON and resubmit the request.</p>

**Base.0.10.NoValidSession**
<p>The operation did not complete because a valid session is required in order to access resources.</p>
<p>Severity: Critical</p>
<p>Resolution: Establish a session before attempting any operations.</p>

**Base.0.10.PropertyDuplicate**
A duplicate property is in the request body.
Severity: Warning
Resolution: If the operation did not complete, remove the duplicate property from the request body and resubmit the request.

**Base.0.10.PropertyMissing**
<p>The request does not include a required property.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, verify the property is in the request body and has a valid value.</p>

**Base.0.10.PropertyNotWritable**
<p>The request included a value for a read-only property.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, remove the property from the request body and resubmit the request.</p>

**Base.0.10.PropertyUnknown**
<p>An unknown property is in the request body.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, remove the unknown property from the request body and resubmit the request.</p>

Bas**e.0.10.PropertyValueFormatError**
<p>The value type is correct, but the format is not supported or the size/length is exceeded.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, correct the property value in the request body and resubmit the request.</p>

**Base.0.10.PropertyValueNotInList**
<p>The value type is correct, but the value is not supported.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, choose a value from the enumeration list and resubmit your request.</p>

**Base.0.10.PropertyValueTypeError**
<p>The property value contains an incorrect property type. For example, a number value for a string property type.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, correct the property value in the request body and resubmit the request.</p>

**Base.0.10.QueryNotSupported**
<p>The query is not supported by the implementation.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, remove the query parameter and resubmit the request.</p>

**Base.0.10.QueryNotSupportedOnResource**
<p>The query is not supported on the resource. For example, a start/count query is attempted on a resource that is not a collection.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, remove the query parameters and resubmit the request.</p>

**Base.0.10.QueryParameterOutOfRange**
<p>The query parameter value is out of range for the resource. For example, a page is requested that is outside the valid page range.</p>
<p>Severity: Warning</p>
<p>Resolution: Specify a query parameter value that is within range. For example, a page that is within the valid range of pages.</p>

**Base.0.10.QueryParameterValueFormatError**
<p>The value type is correct, but the format is not supported or the size/length was exceeded.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, correct the value for the query parameter in the request body and resubmit the request.</p>

**Base.0.10.QueryParameterValueTypeError**
<p>The query parameter contains an incorrect value type. For example, a number supplied for a query parameter that requires a string.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, correct the value for the query parameter in the request body and resubmit the request.</p>

**Base.0.10.ResourceAlreadyExists**
<p>The create resource operation did not complete because the resource already exists.</p>
<p>Severity: Critical</p>
<p>Resolution: Do not attempt the create operation because the resource already exists.</p>

**Base.0.10.ResourceAtUriInUnknownFormat**
<p>The URI is valid, but the resource or image at that URI is in a format that is not supported by the service.</p>
<p>Severity: Critical</p>
<p>Resolution: Place a resource, image, or file that is supported by the service at the URI.</p>

**Base.0.10.ResourceAtUriUnauthorized**
<p>An attempt to access the resource, image, or file at the URI is unauthorized.</p>
<p>Severity: Critical</p>
<p>Resolution: Verify that the appropriate access is provided for the service to access the URI.</p>

**Base.0.10.ResourceCannotBeDeleted**
<p>A delete operation was attempted on a resource that cannot be deleted.</p>
<p>Severity: Critical</p>
<p>Resolution: Do not attempt to delete a resource that does not support the REST API DELETE operation.</p>

**Base.0.10.ResourceInUse**
<p>The request to change the resource was rejected because the resource was in use or in transition.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, wait until the resource is free and resubmit the request.</p>

**Base.0.10.ResourceMissingAtURI**
<p>The operation expected an image or resource at the provided URI, but found none.</p>
<p>Severity: Critical</p>
<p>Resolution: Place a valid resource at the URI or correct the URI and resubmit the request.</p>

**Base.0.10.ServiceInUnknownState**
<p>The operation did not complete because the service is in an unknown state and cannot take incoming requests.</p>
<p>Severity: Critical</p>
<p>Resolution: If the operation did not complete, restart the service and resubmit the request.</p>

**Base.0.10.ServiceShuttingDown**
<p>The operation did not complete because the service is shutting down.</p>
<p>Severity: Critical</p>
<p>Resolution: If the operation did not complete, resubmit the request when the service is available.</p>

**Base.0.10.ServiceTemporarilyUnavailable**
<p>The service is temporarily unavailable.</p>
<p>Severity: Critical</p>
<p>Resolution: Wait for the indicated retry duration and retry the operation.</p>

**Base.0.10.SessionLimitExceeded**
<p>Session establishment has been requested, but the operation did not complete because the number of simultaneous sessions exceeded the maximum number allowed by the implementation.</p>
<p>Severity: Critical</p>
<p>Resolution: Before attempting to establish the session, reduce the number of sessions or increase the maximum number of simultaneous sessions allowed (if supported).</p>

**Base.0.10.SourceDoesNotSupportProtocol**
<p>While attempting to access, connect to, or transfer from another location, the other end of the connection did not support the specified protocol.</p>
<p>Severity: Critical</p>
<p>Resolution: Change protocols or URIs. </p>

**Base.0.10.Success**
<p>The operation completed successfully.</p>
<p>Severity: OK</p>
<p>Resolution: None</p>

**Base.0.10.UnrecognizedRequestBody**
<p>The service detected a request body with malformed JSON.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, correct the request body and resubmit the request.</p>

**HpCommon.0.10.ArrayPropertyOutOfBound**
<p>The items in the array exceed the maximum number supported.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the operation using the correct number of items for the array.</p>

**HpCommon.0.10.ConditionalSuccess**
<p>A property value was successfully changed but the change may be reverted upon system reset.</p>
<p>Severity: Warning</p>
<p>Resolution: Check the "SettingsResult" messages after the system has reset for errors referring to the corresponding property.</p>

**HpCommon.0.10.InternalErrorWithParam**
<p>The operation was not successful due to an internal service error (shown), but the service is still operational.</p>
<p>Severity: Critical</p>
<p>Resolution: Retry the operation. If the problem persists, consider resetting the service.</p>

**HpCommon.0.10.InvalidConfigurationSpecified**
<p>The specified configuration is not valid.</p>
<p>Severity: Warning</p>
<p>Resolution: Correct the configuration, and then retry the operation.</p>

**HpCommon.0.10.PropertyValueExceedsMaxLength**
<p>The value for the property exceeds the maximum length.</p>
<p>Severity: Warning</p>
<p>Resolution: Correct the value for the property in the request body, and then retry the operation.</p>

**HpCommon.0.10.PropertyValueIncompatible**
<p>The value for the property is the correct type, but this value is incompatible with the current value of another property.</p>
<p>Severity: Warning</p>
<p>Resolution: Correct the value for the property in the request body, and then retry the operation.</p>

**HpCommon.0.10.PropertyValueOutOfRange**
<p>The value for the property is out of range.</p>
<p>Severity: Warning</p>
<p>Resolution: Correct the value for the property in the request body, and then retry the operation.</p>

HpCommon.0.10.ResetInProgress
<p>A device or service reset is in progress.</p>
<p>Severity: Warning</p>
<p>Resolution: Wait for device or service reset to complete, and then retry the operation.</p>

HpCommon.0.10.ResetRequired
<p>One or more properties were changed, but these changes will not take effect until the device or service is reset.</p>
<p>Severity: Warning</p>
<p>Resolution: To enable the changed properties, reset the device or service.</p>

HpCommon.0.10.ResourceNotReadyRetry
<p>The resource is present but is not ready to perform operations due to an internal condition such as initialization or reset.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the operation when the resource is ready.</p>

**HpCommon.0.10.SuccessFeedback**
<p>The operation completed successfully</p>
<p>Severity: OK</p>
<p>Resolution: None</p>

**HpCommon.0.10.TaskCreated**
<p>A task was created in response to the operation.</p>
<p>Severity: OK</p>
<p>Resolution: Perform an HTTP GET request on the supplied URI for task status.</p>
<p>HpCommon.0.10.UnsupportedHwConfiguration</p>
<p>A previously requested property value change was reverted because the current hardware configuration does not support it.</p>
<p>Severity: Warning</p>
<p>Resolution: Ensure that the system's hardware configuration supports the property value.</p>

**iLO.0.10.AHSDisabled**
<p>Modifying AHS properties is not possible with AHS disabled.</p>
<p>Severity: Warning</p>
<p>Resolution: Enable AHS, and then modify the AHS properties.</p>

**iLO.0.10.Accepted**
<p>Indicates that one or more properties were correctly changed, but may not be in effect yet.</p>
<p>Severity: OK</p>
<p>Resolution: None</p>

**iLO.0.10.ActionParameterValueNotInList**
<p>Indicates that the correct value type was supplied for the action parameter, but the value is not supported. (The value is not in the enumeration list.)</p>
<p>Severity: Warning</p>
<p>Resolution: Choose a value from the enumeration list and resubmit the request if the operation failed.</p>

**iLO.0.10.AlertMailFeatureDisabled**
<p>AlertMail feature is disabled.</p>
<p>Severity: Warning</p>
<p>Resolution: Enable AlertMail feature to send test alert message.</p>

**iLO.0.10.ArrayPropertyOutOfBound**
<p>The number of items in the array exceeds the maximum number supported.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the operation using the correct number of items for the array.</p>

**iLO.0.10.CannotRemoveLicense**
<p>Cannot remove iLO Standard/iLO Standard for BladeSystem license.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

**iLO.0.10.DemoLicenseKeyPreviouslyInstalled**
<p>A demo license was previously installed.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

**iLO.0.10.DeviceResetRequired**
<p>Indicates that one or more properties were correctly changed, but will not take effect until device is reset.</p>
<p>Severity: Warning</p>
<p>Resolution: Reset the device for the settings to take effect.</p>

**iLO.0.10.DiagsTestAlreadyRunning**
<p>A diagnostics self test is already running.</p>
<p>Severity: Warning</p>
<p>Resolution: Stop the running test and try again.</p>

**iLO.0.10.ESKMServersNotConfigured**
<p>Enterprise Secure Key Manager Servers are not configured.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

**iLO.0.10.ETagTooLong**
<p>The supplied ETag is too long. The maximum supported ETag length is 63 bytes.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the operation using an ETag with a length of 63 bytes or less.</p>

iLO.0.10.EmptyDNSName
<p>DNS name is empty.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the request with a valid DNS name.</p>

**iLO.0.10.ErrorIntializingESKM**
<p>Failed to initialize ESKM.</p>
<p>Severity: Warning</p>
<p>Resolution: Check if Account Group, Local CA Certificate Name, Login Name and Password are correct and try again.</p>

<p>iLO.0.10.EventLogCleared</p>
<p>Event log cleared successfully.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLO.0.10.EventSubscriptionModified</p>
<p>The event subscription was modified successfully.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLO.0.10.EventSubscriptionRemoved</p>
<p>The event subscription was removed successfully.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLO.0.10.ExtendedInfo</p>
<p>Indicates that extended information is available.</p>
<p>Severity: OK</p>
<p>Resolution: See @Message.ExtendedInfo for more information.</p>

<p>iLO.0.10.FWFlashSuccessTPMOverrideEnabled</p>
<p>A Trusted Platform Module is installed in the system and TPMOverrideFlag is enabled. Firmware flash initiated.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLO.0.10.FWFlashSuccessTrustedModuleOverrideEnabled</p>
<p>A Trusted Module (type unspecified) is installed in the system and TPMOverrideFlag is enabled. Firmware flash initiated.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLO.0.10.FWFlashTPMOverrideFlagRequired</p>
<p>A Trusted Platform Module is installed in the system, TPMOverrideFlag is required for firmware flash to proceed.</p>
<p>Severity: Warning</p>
<p>Resolution: Please set the TPMOverrideFlag to true and try again.</p>

<p>iLO.0.10.FWFlashTrustedModuleOverrideFlagRequired</p>
<p>A Trusted Module (type unspecified) is installed in the system, TPMOverrideFlag is required for firmware flash to proceed.</p>
<p>Severity: Warning</p>
<p>Resolution: Please set the TPMOverrideFlag to true and try again.</p>

<p>iLO.0.10.FirmwareFlashAlreadyInProgress</p>
<p>A firmware upgrade operation is already in progress.</p>
<p>Severity: Warning</p>
<p>Resolution: Wait for the current firmware flash to complete, and then retry the operation.</p>

<p>iLO.0.10.GeneratingCertificate</p>
<p>Generating the X509 Certificate.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLO.0.10.ICRUNotSupported</p>
<p>ICRU feature or function is not supported on the system.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.IPv6ConfigurationError</p>
<p>The specified IPv6 configuration caused an error.</p>
<p>Severity: Warning</p>
<p>Resolution: Resolve the indicated error in the configuration data.</p>

<p>iLO.0.10.ImportCertSuccessfuliLOResetinProgress</p>
<p>Import Certificate was successful hence iLO needs to be reset. So automatic iLO reset is performed to enable the new certificate.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.ImportCertificateFailed</p>
<p>Failed importing Certificate.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the operation with proper Certificate information.</p>

<p>iLO.0.10.ImportSSOParamError</p>
<p>Not a valid parameter.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the request with valid parameters.</p>

<p>iLO.0.10.ImportSSOUriError</p>
<p>Not a valid Uri to import SSO certificate.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the request with valid URI.</p>

<p>iLO.0.10.IndicatorLedInvalidStateChange</p>
<p>The request to change the state of the Indicator LED cannot be granted because the current state is either Blinking or is Unknown.</p>
<p>Severity: Warning</p>
<p>Resolution: Please wait until the server has completed its reserved state.</p>

<p>iLO.0.10.InternalErrorWithParam</p>
<p>The operation was not successful due to an internal service error (shown), but the service is still operational.</p>
<p>Severity: Critical</p>
<p>Resolution: Retry the operation. If the problem persists, consider resetting the service.</p>

<p>iLO.0.10.InvalidConfigurationSpecified</p>
<p>The specified configuration is not valid.</p>
<p>Severity: Warning</p>
<p>Resolution: Correct the configuration, and then retry the operation.</p>

<p>iLO.0.10.InvalidConfigurationSpecifiedForFederation</p>
<p>iLO Federation Management cannot be supported in the current configuration.</p>
<p>Severity: Warning</p>
<p>Resolution: Review the iLO network settings or Onboard Administrator settings and refer to the iLO User Guide.</p>

<p>iLO.0.10.InvalidEngineID</p>
<p>EngineID should be a hexadecimal number starting with 0x (for example, 0x0102030405abcdef). The string length should be an even number, greater than or equal to 6 characters (excluding the "0x"), and less than or equal to 32 characters.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the operation using an EngineID within the specified parameters.</p>

<p>iLO.0.10.InvalidIndex</p>
<p>The Index is not valid.</p>
<p>Severity: Warning</p>
<p>Resolution: Adhere to the indexes supported in the self links.</p>

<p>iLO.0.10.InvalidLicenseKey</p>
<p>The license key is not valid.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the operation using a valid license key.</p>

<p>iLO.0.10.InvalidOperationForAutoPowerOnState</p>
<p>The operation was not successful because the current auto power on mode specifies power is to remain off.</p>
<p>Severity: Warning</p>
<p>Resolution: Verify that the system auto power on mode is set to turn power on or follow the previous power setting.</p>

<p>iLO.0.10.InvalidOperationForSystemState</p>
<p>The operation was not successful due to the current power state (for example, attempting to turn the power off when it is already off).</p>
<p>Severity: Warning</p>
<p>Resolution: Verify that the system is in the correct power state, and then retry the operation.</p>

<p>iLO.0.10.InvalidPassphraseLength</p>
<p>The passphrase must contain 8 to 49 characters.</p>
<p>Severity: Warning</p>
<p>Resolution: Correct the passphrase, and then retry the operation.</p>

<p>iLO.0.10.InvalidPasswordLength</p>
<p>The password length is not valid.</p>
<p>Severity: Critical</p>
<p>Resolution: Retry the operation using a corrected password.</p>

<p>iLO.0.10.LicenseKeyNotSupported</p>
<p>The use of a license key is not supported on this system.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.LicenseKeyRequired</p>
<p>An iLO license key is required to use this operation or feature.</p>
<p>Severity: Warning</p>
<p>Resolution: Install a license key (Advanced or Scale Out) to use this feature.</p>

<p>iLO.0.10.LoginAttemptDelayed</p>
<p>The login was not successful, so the service enforces a delay before another login is allowed.</p>
<p>Severity: Warning</p>
<p>Resolution: Wait for the delay time to expire, and then retry the login.</p>

<p>iLO.0.10.LoginAttemptDelayedSeconds</p>
<p>The login was not successful, so the service enforces a delay before another login is allowed.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.MaxProviders</p>
<p>The maximum number of providers are already registered.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.MaxVirtualMediaConnectionEstablished</p>
<p>No more Virtual Media connections are available, because the maximum number of connections are already established.</p>
<p>Severity: Warning</p>
<p>Resolution: Close an established Virtual Media connection, and then retry creating or opening another connection.</p>

<p>iLO.0.10.MembistVariablesNotSupported</p>
<p>Membist variables are not supported on the system.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.NoEventSubscriptions</p>
<p>There are no event subscriptions registerd.</p>
<p>Severity: Warning</p>
<p>Resolution: </p>

<p>iLO.0.10.NoPowerMetering</p>
<p>No support for power metering available on platform.</p>
<p>Severity: OK</p>
<p>Resolution: Enable Power Metering on platform if supported.</p>

<p>iLO.0.10.NoSNMPAlertDestinationsConfigured</p>
<p>No SNMP alert destinations are configured.</p>
<p>Severity: Warning</p>
<p>Resolution: Disable SNMP pass-thru, modify the property, and then re-enable SNMP pass-thru.</p>

<p>iLO.0.10.NoSamples</p>
<p>No power history samples are available.</p>
<p>Severity: OK</p>
<p>Resolution: To accumulate power history samples, power on the server, and then wait at least 5 minutes.</p>

<p>iLO.0.10.NoSpaceforDNSName</p>
<p>No space to store DNS name.</p>
<p>Severity: Warning</p>
<p>Resolution: Make sure SSO database has enough space to store DNS name.</p>

<p>iLO.0.10.NoVirtualMediaConnectionAvailable</p>
<p>No Virtual Media connections exist to perform the operation.</p>
<p>Severity: Warning</p>
<p>Resolution: Create or open a Virtual Media connection, and then retry the operation.</p>

<p>iLO.0.10.NotSupportedOnNIC</p>
<p>This property is not supported by the indicated network port.</p>
<p>Severity: Warning</p>
<p>Resolution: Do not specify this property on the indicated network port.</p>

<p>iLO.0.10.NotValidIPAddrOrDNS</p>
<p>The value for the property is not a valid IPv4/v6 address or DNS name.</p>
<p>Severity: Warning</p>
<p>Resolution: Correct the IPv4/v6 address or DNS name, and then retry the operation.</p>

<p>iLO.0.10.NotValidIPAddress</p>
<p>The value for the property is not a valid IP address.</p>
<p>Severity: Warning</p>
<p>Resolution: Use a valid IP address.</p>

<p>iLO.0.10.NotValidSubnetMask</p>
<p>The value for the property is not a valid subnet mask.</p>
<p>Severity: Warning</p>
<p>Resolution: Use a valid subnet mask.</p>

<p>iLO.0.10.PowerCapOACntrld</p>
<p>The enclosure Onboard Administrator is currently managing the power cap.</p>
<p>Severity: Warning</p>
<p>Resolution: Use Onboard Administrator to Manage the PowerCap</p>

<p>iLO.0.10.PowerCapROMCntrld</p>
<p>The System ROM is currently managing the power cap.</p>
<p>Severity: Warning</p>
<p>Resolution: Enable HP RESTful API management of the power cap in System ROM</p>

<p>iLO.0.10.PowerValueBadParam</p>
<p>The power cap value is not valid.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the operation using a corrected value.</p>

<p>iLO.0.10.PowerValueInvalidCalibrationData</p>
<p>The request to set the power cap failed. Invalid power cap calibration data. The Power Cap feature is currently unavailable.</p>
<p>Severity: Warning</p>
<p>Resolution: Restart the server to retrieve calibration data from initial POST.</p>

<p>iLO.0.10.PowerValueNotOptimal</p>
<p>Power caps set for less than 50% of the difference between maximum and minimum power may become unreachable due to changes in the server. Power caps set for less than 20% are not recommended.</p>
<p>Severity: Warning</p>
<p>Resolution: Please provide an optimal value in integer considering the power cap range.</p>

<p>iLO.0.10.PowerValueUnAvailable</p>
<p>Advanced power capping is not currently available due to the system configuration or state.</p>
<p>Severity: Warning</p>
<p>Resolution: Change the system configuration or wait for the system to become fully initialized, and then retry the operation.</p>

<p>iLO.0.10.PowerValueUnSupported</p>
<p>Advanced power capping is not supported on this system.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.PrimaryESKMServerAccessible</p>
<p>Only the primary ESKM server is accessible.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLO.0.10.PrimarySecondaryAddressesResolveToSameServer</p>
<p>Primary and secondary ESKM server addresses resolve to the same server.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLO.0.10.PrimarySecondaryESKMServersAccessible</p>
<p>Both primary and secondary ESKM servers are accessible.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLO.0.10.PropertyValueBadParam</p>
<p>The property value is not valid.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the operation using a corrected value.</p>

<p>iLO.0.10.PropertyValueExceedsMaxLength</p>
<p>The value for the property exceeds the maximum length.</p>
<p>Severity: Warning</p>
<p>Resolution: Correct the value for the property in the request body, and then retry the operation.</p>

<p>iLO.0.10.PropertyValueIncompatible</p>
<p>The value for the property is the correct type, but this value is incompatible with the current value of another property.</p>
<p>Severity: Warning</p>
<p>Resolution: Correct the value for the property in the request body, and then retry the operation.</p>

<p>iLO.0.10.PropertyValueOutOfRange</p>
<p>The value for the property is out of range.</p>
<p>Severity: Warning</p>
<p>Resolution: Correct the value for the property in the request body, and then retry the operation.</p>

<p>iLO.0.10.PropertyValueRequired</p>
<p>Indicates that a property was required but not specified.</p>
<p>Severity: Warning</p>
<p>Resolution: Include the required property in the request body and then retry the operation.</p>

<p>iLO.0.10.RepairNotSupported</p>
<p>IML event with this severity is not supported to be repaired. IML events with Critical or Warning severities can marked as repaired.</p>
<p>Severity: Warning</p>
<p>Resolution: Please do not try to repair IML events with severity other than Critical or Warning.</p>

<p>iLO.0.10.RequiredPropertyMissing</p>
<p>Indicates that a required property is not specified.</p>
<p>Severity: Warning</p>
<p>Resolution: Include the required property in the request body and then retry the operation.</p>
<p>iLO.0.10.ResetInProgress</p>

<p>An iLO reset is in progress.</p>
<p>Severity: Warning</p>
<p>Resolution: Wait for iLO reset to complete, and then retry the operation.</p>

<p>iLO.0.10.ResetRequired</p>
<p>One or more properties were changed, but these changes will not take effect until the iLO is reset.</p>
<p>Severity: Warning</p>
<p>Resolution: To enable the changed properties, reset the iLO.</p>

<p>iLO.0.10.ResourceBeingFlashed</p>
<p>The change to the requested resource failed because the resource is being flashed.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the operation when the firmware upgrade has completed.</p>

<p>iLO.0.10.ResourceInUseWithDetail</p>
<p>The change could not be made because the resource was in use or in a transitioning state.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the request.</p>

<p>iLO.0.10.ResourceTemporarilyUnavailable</p>
<p>The resource is temporarily unavailable because the firmware is being flashed.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the operation when the firmware upgrade has completed.</p>

<p>iLO.0.10.SMBIOSRecordNotFound</p>
<p>The SMBIOS record type is not found or is not supported on the system.</p>
<p>Severity: Warning</p>
<p>Resolution: Reset the system to update the SMBIOS records. If the problem persists then the SMBIOS record type is not supported.</p>

<p>iLO.0.10.SNMPAgentlessEnabled</p>
<p>Modifying SNMP properties is not possible while SNMP is configured in Agentless mode.</p>
<p>Severity: Warning</p>
<p>Resolution: Disable Agentless mode, modify the properties, and then re-enable Agentless mode.</p>

<p>iLO.0.10.SNMPAlertDisabled</p>
<p>The operation could not be completed because SNMP alerts are disabled.</p>
<p>Severity: Warning</p>
<p>Resolution: Enable SNMP alerts and retry the operation.</p>

<p>iLO.0.10.SNMPDisabled</p>
<p>Modifying SNMP properties is not possible with SNMP disabled.</p>
<p>Severity: Warning</p>
<p>Resolution: Enable SNMP, and then modify the SNMP properties.</p>

<p>iLO.0.10.SNMPPassthruEnabled</p>
<p>Modifying SNMP properties is not possible while SNMP is configured in pass-thru mode.</p>
<p>Severity: Warning</p>
<p>Resolution: Configure SNMP 'Agentless' mode, modify the property, and then re-configure SNMP for 'Passthru' mode.</p>

<p>iLO.0.10.SNMPTestAlertFailed</p>
<p>The SNMP Test Alert did not send successfully.</p>
<p>Severity: Warning</p>
<p>Resolution: Verify the test alert content and retry.</p>

<p>iLO.0.10.SNTPConfigurationManagedByDHCPAndIsReadOnly</p>
<p>SNTP configuration is currently managed by DHCP and is therefore read-only.</p>
<p>Severity: Warning</p>
<p>Resolution: Disable SNTP configuration options in both DHCPv4 and DHCPv6 (see /Managers/n/NICs), and then reconfigure SNTP as desired with static settings.</p>

<p>iLO.0.10.SSOCertficateEmpty</p>
<p>SSO Certificate is Empty.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.SSOCertificateReadError</p>
<p>SSO Certificate Read Error.</p>
<p>Severity: Warning</p>
<p>Resolution: Retry the request with valid SSO certificate.</p>

<p>iLO.0.10.SSONoSpaceError</p>
<p>No space to store SSO certificate.</p>
<p>Severity: Warning</p>
<p>Resolution: Make sure SSO database has enough space to store SSO certificate.</p>

<p>iLO.0.10.SSORecordNotFound</p>
<p>SSO Record Not Found.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.SecondaryESKMServerAccessible</p>
<p>Only the secondary ESKM server is accessible.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLO.0.10.SuccessFeedback</p>
<p>The operation completed successfully.</p>
<p>Severity: OK</p>
<p>Resolution: None</p>

<p>iLO.0.10.SyslogFeatureDisabled</p>
<p>Remote Syslog feature is disabled.</p>
<p>Severity: Warning</p>
<p>Resolution: Enable remote syslog feature to send test syslog message.</p>

<p>iLO.0.10.SystemResetRequired</p>
<p>The system properties were correctly changed, but will not take effect until the system is reset.</p>
<p>Severity: Warning</p>
<p>Resolution: Reset system for the settings to take effect.</p>

<p>iLO.0.10.TokenRequired</p>
<p>Proper 'X-HPRESTFULAPI-AuthToken' authorization token not provided.</p>
<p>Severity: Critical</p>
<p>Resolution: Create proper 'X-HPRESTFULAPI-AuthToken' authorization token. Send token in using the proper HTTP header.</p>

<p>iLO.0.10.UnableModifyRights</p>
<p>Unable to modify user rights.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.UnableToModifyDueToMissingComponent</p>
<p>The value for the property cannot be changed because a related hardware component is not installed.</p>
<p>Severity: Warning</p>
<p>Resolution: Install the hardware component and retry the operation.</p>

<p>iLO.0.10.UnableToModifyDuringSystemPOST</p>
<p>The value for the property cannot be changed while the computer system BIOS is in POST.</p>
<p>Severity: Warning</p>
<p>Resolution: After the computer system is either fully booted or powered off, retry the operation.</p>

<p>iLO.0.10.UnauthorizedLoginAttempt</p>
<p>The login was not successful, because the supplied credentials could not be authorized.</p>
<p>Severity: Warning</p>
<p>Resolution: Log in with authorized user name and password credentials.</p>

<p>iLO.0.10.UnsupportedOperation</p>
<p>This operation is not supported by RIS for the current system.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.UnsupportedOperationInLegacyBootMode</p>
<p>This operation is not supported when the system Boot Mode is set to Legacy BIOS.</p>
<p>Severity: Warning</p>
<p>Resolution: Change the Boot Mode to UEFI and retry the operation.</p>

<p>iLO.0.10.UnsupportedOperationInSystemBIOS</p>
<p>This operation is not supported by the current version of the system BIOS.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLO.0.10.UserAlreadyExist</p>
<p>The user or login user name already exists.</p>
<p>Severity: Warning</p>
<p>Resolution: Try a different user or login user name.</p>

<p>iLO.0.10.UserNameAlreadyExists</p>
<p>Duplicate SNMPv3 User.</p>
<p>Severity: Warning</p>
<p>Resolution: Enter a different name and try again.</p>

<p>iLOEvents.0.9.AdapterConfigurationChange</p>
<p>Severity: Ok</p>
<p>Resolution: None</p>

<p>iLOEvents.0.9.CorrectableOrUncorrectableMemoryErrors</p>
<p>Correctable or uncorrectable Memory Errors Detected. Correctable errors have been corrected, but the memory module should be replaced. Value 0 for CPU means memory is not Processor based.</p>
<p>Severity: Warning</p>
<p>Resolution: Replace the failing memory module.</p>

<p>iLOEvents.0.9.DeviceDiscoveryStatus</p>
<p>The server device discovery status has changed.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.FanDegraded</p>
<p>The fault tolerant fan condition has been set to degraded for the specified chassis and fan.</p>
<p>Severity: Critical</p>
<p>Resolution: Replace the failing fan.</p>

<p>iLOEvents.0.9.FanFailed</p>
<p>The fault tolerant fan condition has been set to failed for the specified chassis and fan.</p>
<p>Severity: Critical</p>
<p>Resolution: Replace the failed fan.</p>

<p>iLOEvents.0.9.FanInserted</p>
<p>A fault tolerant fan has been inserted into the specified chassis and fan location.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.FanRedundancyLost</p>
<p>The fault tolerant fans have lost redundancy for the specified chassis.</p>
<p>Severity: Warning</p>
<p>Resolution: Check the system fans for a failure.</p>

<p>iLOEvents.0.9.FanRedundancyRestored</p>
<p>The fault tolerant fans have returned to a redundant state for the specified chassis.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.FanRemoved</p>
<p>A fault tolerant fan has been removed from the specified chassis and fan location.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.FirmwareFlashStatusChanged</p>
<p>The firmware flash status has changed</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ILOToInsightRemoteSupportCommunicationFailure</p>
<p>iLO to Insight Remote Support or Insight Online communication failed.</p>
<p>Severity: Warning</p>
<p>Resolution: Please check the connectivity to Insight Remote Support or Insight Online Host.</p>

<p>iLOEvents.0.9.IndicatorLEDStateChanged</p>
<p>The state of the indicator LED has changed</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.MirroredMemoryEngaged</p>
<p>Advanced Memory Protection Mirrored Memory Engaged. The Advanced Memory Protection subsystem has detected a memory fault. Mirrored Memory has been activated. </p>
<p>Severity: Warning</p>
<p>Resolution: Replace the faulty memory.</p>

<p>iLOEvents.0.9.POSTErrorsOccurred</p>
<p>One or more POST errors occurred. Power On Self-Test (POST) errors occur during the server restart process. Details of the POST error messages can be found in Integrated Management Log </p>
<p>Severity: Warning</p>
<p>Resolution: Refer to the Integrated Management Log for details on the Power on self-test error.</p>

<p>iLOEvents.0.9.PowerRedundancyLost</p>
<p>The fault tolerant power supplies have lost redundancy for the specified chassis.</p>
<p>Severity: Warning</p>
<p>Resolution: Check the system power supplies for a failure.</p>

<p>iLOEvents.0.9.PowerRedundancyRestored</p>
<p>The fault tolerant power supplies have returned to a redundant state for the specified chassis.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.PowerSupplyACPowerLoss</p>
<p>Power supply AC power loss for the specified chassis and bay location.</p>
<p>Severity: Critical</p>
<p>Resolution: Check the power source for the specified power supply.</p>

<p>iLOEvents.0.9.PowerSupplyDegraded</p>
<p>The fault tolerant power supply condition has been set to degraded for the specified chassis and bay location.</p>
<p>Severity: Critical</p>
<p>Resolution: Replace the failing power supply.</p>

<p>iLOEvents.0.9.PowerSupplyFailed</p>
<p>The fault tolerant power supply condition has been set to failed for the specified chassis and bay location.</p>
<p>Severity: Critical</p>
<p>Resolution: Replace the failed power supply.</p>

<p>iLOEvents.0.9.PowerSupplyInserted</p>
<p>A fault tolerant power supply has been inserted into the specified chassis and bay location.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.PowerSupplyOK</p>
<p>The fault tolerant power supply condition has been set back to the OK state for the specified chassis and bay location.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.PowerSupplyRemoved</p>
<p>A fault tolerant power supply has been removed from the specified chassis and bay location.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ResourceAdded</p>
<p>Resource added.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ResourceRemoved</p>
<p>Resource removed.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ResourceStatusChanged</p>
<p>Resource status changed.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ResourceUpdated</p>
<p>Resource updated.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.SNMPAuthenticationFailure</p>
<p>An unauthorized user attempted to access the iLO via SNMP</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.SecurityOverrideDisengaged</p>
<p>Security override disengaged. iLO firmware has detected the security override jumper has been toggled to the disengaged position.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.SecurityOverrideEngaged</p>
<p>Security override engaged. iLO firmware has detected the security override jumper has been toggled to the engaged position.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ServerHardwareSignatureChanged</p>
<p>The server hardware signature has changed. This can be caused by addition or removal of Mezziane cards or relocation of the server.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ServerOperational</p>
<p>The server is operational again. The server has previously been shutdown due to a thermal anomaly on the server and has just become operational again.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ServerPostComplete</p>
<p>The server has reached Power On Self Test complete.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ServerPowerOnFailure</p>
<p>A request was made to power on the server, however the server could not be powered on due to a failure condition.</p>
<p>Severity: Critical</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ServerPoweredOff</p>
<p>The server has been powered off.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ServerPoweredOn</p>
<p>The server has been powered on.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ServerResetDetected</p>
<p>Server Reset Detected. iLO firmware has detected a server reset.</p>
<p>Severity: Critical</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.SystemBatteryFailed</p>
<p>The system battery condition has been set to failed for the specified chassis and index location.</p>
<p>Severity: Warning</p>
<p>Resolution: Replace the failed battery.</p>

<p>iLOEvents.0.9.SystemBatteryRemoved</p>
<p>The system battery condition has removed for the specified chassis and index location.</p>
<p>Severity: Warning</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.ThermalStatusDegradedSysContinue</p>
<p>The temperature status has been set to degraded in the specified chassis and location. The server's temperature is outside of the normal operating range.</p>
<p>Severity: Critical</p>
<p>Resolution: Check the system for hardware failures and verify the environment is properly cooled.</p>

<p>iLOEvents.0.9.ThermalStatusDegradedSysShutdown</p>
<p>The temperature status has been set to degraded in the specified chassis and location. The server's temperature is outside of the normal operating range.</p>
<p>Severity: Critical</p>
<p>Resolution: Check the system for hardware failures and verify the environment is properly cooled.</p>

<p>iLOEvents.0.9.ThermalStatusOK</p>
<p>The temperature status has been set to ok in the specified chassis and location. The server's temperature has returned to the normal operating range.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>iLOEvents.0.9.UnauthorizedLoginAttempts</p>
<p>iLO firmware has detected multiple unauthorized login attempts.</p>
<p>Severity: OK</p>
<p>Resolution: Check the iLO log for more information on the login failure.</p>

<p>iLOEvents.0.9.iLOReset</p>
<p>iLO reset pending</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>

<p>Base.0.10.AccountNotModified</p>
<p>The request was unable to modify the account.</p>
<p>Severity: Warning</p>
<p>Resolution: If the operation did not complete, check the authorization or the request body for issues and resubmit the request.</p>

<p>Base.0.10.AccountRemoved</p>
<p>The account was removed successfully.</p>
<p>Severity: OK</p>
<p>Resolution: None.</p>