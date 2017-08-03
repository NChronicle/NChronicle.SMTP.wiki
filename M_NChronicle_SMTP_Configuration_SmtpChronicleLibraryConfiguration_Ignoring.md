# SmtpChronicleLibraryConfiguration.Ignoring Method (ChronicleLevel[])
 

Ignore records of the specified *levels*.

**Namespace:**&nbsp;[NChronicle.SMTP.Configuration](N_NChronicle_SMTP_Configuration)<br />**Assembly:**&nbsp;NChronicle.SMTP (in NChronicle.SMTP.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void Ignoring(
	params ChronicleLevel[] levels
)
```

**VB**<br />
``` VB
Public Sub Ignoring ( 
	ParamArray levels As ChronicleLevel()
)
```

**F#**<br />
``` F#
member Ignoring : 
        levels : ChronicleLevel[] -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>levels</dt><dd>Type: ChronicleLevel[]<br />ChronicleLevels to ignore records of.</dd></dl>

## Remarks
This can be invoked multiple times with further *levels* to ignore, therefore invoking Ignoring(ChronicleLevel[]) once with 3 ChronicleLevels and invoking Ignoring(ChronicleLevel[]) 3 times with each of the same ChronicleLevels is semantically synonymous. As an exception, as the default collection of record levels listened to are volatile, if the levels listened to are still their default, invoking Ignoring(ChronicleLevel[]) will clear these levels and ignore records only of those *levels* specified in that and future invocations. The default listened to levels are: Critical

## See Also


#### Reference
[SmtpChronicleLibraryConfiguration Class](T_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration)<br />[Ignoring Overload](Overload_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_Ignoring)<br />[NChronicle.SMTP.Configuration Namespace](N_NChronicle_SMTP_Configuration)<br />[SmtpChronicleLibraryConfiguration.ListeningTo(ChronicleLevel[])](M_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_ListeningTo)<br />[SmtpChronicleLibraryConfiguration.ListeningToAllLevels()](M_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_ListeningToAllLevels)<br />[SmtpChronicleLibraryConfiguration.NotListening()](M_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_NotListening)<br />
