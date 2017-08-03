# SmtpChronicleLibraryConfigurationDelegate Delegate
 

A function to configure a [SmtpChronicleLibrary](T_NChronicle_SMTP_SmtpChronicleLibrary).

**Namespace:**&nbsp;[NChronicle.SMTP.Delegates](N_NChronicle_SMTP_Delegates)<br />**Assembly:**&nbsp;NChronicle.SMTP (in NChronicle.SMTP.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public delegate void SmtpChronicleLibraryConfigurationDelegate(
	SmtpChronicleLibraryConfiguration configuration
)
```

**VB**<br />
``` VB
Public Delegate Sub SmtpChronicleLibraryConfigurationDelegate ( 
	configuration As SmtpChronicleLibraryConfiguration
)
```

**F#**<br />
``` F#
type SmtpChronicleLibraryConfigurationDelegate = 
    delegate of 
        configuration : SmtpChronicleLibraryConfiguration -> unit
```

<br />

#### Parameters
&nbsp;<dl><dt>configuration</dt><dd>Type: [NChronicle.SMTP.Configuration.SmtpChronicleLibraryConfiguration](T_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration)<br />The [SmtpChronicleLibrary](T_NChronicle_SMTP_SmtpChronicleLibrary) configuration.</dd></dl>

## See Also


#### Reference
[NChronicle.SMTP.Delegates Namespace](N_NChronicle_SMTP_Delegates)<br />
