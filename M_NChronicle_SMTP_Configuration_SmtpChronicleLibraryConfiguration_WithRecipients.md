# SmtpChronicleLibraryConfiguration.WithRecipients Method (MailAddress[])
 

Set the *recipients* to which records are emailed. The default is no recipients (no email is sent).

**Namespace:**&nbsp;[NChronicle.SMTP.Configuration](N_NChronicle_SMTP_Configuration)<br />**Assembly:**&nbsp;NChronicle.SMTP (in NChronicle.SMTP.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void WithRecipients(
	params MailAddress[] recipients
)
```

**VB**<br />
``` VB
Public Sub WithRecipients ( 
	ParamArray recipients As MailAddress()
)
```

**F#**<br />
``` F#
member WithRecipients : 
        recipients : MailAddress[] -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>recipients</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yh392kbs" target="_blank">System.Net.Mail.MailAddress</a>[]<br />The recipients to send the emails to.</dd></dl>

## See Also


#### Reference
[SmtpChronicleLibraryConfiguration Class](T_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration)<br />[WithRecipients Overload](Overload_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_WithRecipients)<br />[NChronicle.SMTP.Configuration Namespace](N_NChronicle_SMTP_Configuration)<br />
