# SmtpChronicleLibraryConfiguration.ListeningTo Method (String[])
 

Listen to records with at least one of the specified *tags*.

**Namespace:**&nbsp;[NChronicle.SMTP.Configuration](N_NChronicle_SMTP_Configuration)<br />**Assembly:**&nbsp;NChronicle.SMTP (in NChronicle.SMTP.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void ListeningTo(
	params string[] tags
)
```

**VB**<br />
``` VB
Public Sub ListeningTo ( 
	ParamArray tags As String()
)
```

**F#**<br />
``` F#
member ListeningTo : 
        tags : string[] -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>tags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Tags to listen to records with.</dd></dl>

## Remarks
This can be invoked multiple times with further *tags* to listen to, therefore invoking ListeningTo(String[]) once with 3 tags and invoking ListeningTo(String[]) 3 times with each of the same tags is semantically synonymous.

## See Also


#### Reference
[SmtpChronicleLibraryConfiguration Class](T_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration)<br />[ListeningTo Overload](Overload_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_ListeningTo)<br />[NChronicle.SMTP.Configuration Namespace](N_NChronicle_SMTP_Configuration)<br />[SmtpChronicleLibraryConfiguration.Ignoring(String[])](M_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_Ignoring_1)<br />[SmtpChronicleLibraryConfiguration.ListeningToAllTags()](M_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_ListeningToAllTags)<br />
