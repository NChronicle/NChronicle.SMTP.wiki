# SmtpChronicleLibraryConfiguration.WithSubjectLine Method 
 

Specify the email *subject* line with which records are sent.

**Namespace:**&nbsp;[NChronicle.SMTP.Configuration](N_NChronicle_SMTP_Configuration)<br />**Assembly:**&nbsp;NChronicle.SMTP (in NChronicle.SMTP.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void WithSubjectLine(
	string subject
)
```

**VB**<br />
``` VB
Public Sub WithSubjectLine ( 
	subject As String
)
```

**F#**<br />
``` F#
member WithSubjectLine : 
        subject : string -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>subject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The email subject line in which to render records (see Remarks).</dd></dl>

## Remarks

This fully supports the token syntax supported by [WithBody(String)](M_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_WithBody). See documentation for [WithBody(String)](M_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_WithBody) for more information on formatting syntax and options.

The default email subject line is:

```
[{LVL}] {MSG}{MSG!?{EMSG}}
```


## See Also


#### Reference
[SmtpChronicleLibraryConfiguration Class](T_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration)<br />[NChronicle.SMTP.Configuration Namespace](N_NChronicle_SMTP_Configuration)<br />[SmtpChronicleLibraryConfiguration.WithBody(String)](M_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_WithBody)<br />
