# SmtpChronicleLibraryConfiguration.WithCredentials Method (X509Certificate[])
 

Set certificate(s) to use to authenticate the sender when sending emails. This applies only whilst using the Network method, and automatically sets all emails to be sent via a secure SSL connection. This is not persisted when writing the [SmtpChronicleLibrary](T_NChronicle_SMTP_SmtpChronicleLibrary) to XML.

**Namespace:**&nbsp;[NChronicle.SMTP.Configuration](N_NChronicle_SMTP_Configuration)<br />**Assembly:**&nbsp;NChronicle.SMTP (in NChronicle.SMTP.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void WithCredentials(
	params X509Certificate[] certificates
)
```

**VB**<br />
``` VB
Public Sub WithCredentials ( 
	ParamArray certificates As X509Certificate()
)
```

**F#**<br />
``` F#
member WithCredentials : 
        certificates : X509Certificate[] -> unit 

```

<br />

#### Parameters
&nbsp;<dl><dt>certificates</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">System.Security.Cryptography.X509Certificates.X509Certificate</a>[]<br />The certificates to authenticate with.</dd></dl>

## See Also


#### Reference
[SmtpChronicleLibraryConfiguration Class](T_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration)<br />[WithCredentials Overload](Overload_NChronicle_SMTP_Configuration_SmtpChronicleLibraryConfiguration_WithCredentials)<br />[NChronicle.SMTP.Configuration Namespace](N_NChronicle_SMTP_Configuration)<br />
