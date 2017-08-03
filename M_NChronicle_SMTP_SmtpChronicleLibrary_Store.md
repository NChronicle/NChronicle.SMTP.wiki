# SmtpChronicleLibrary.Store Method 
 

Render the record to the file (if not filtered by ChronicleLevel or tag ignorance).

**Namespace:**&nbsp;[NChronicle.SMTP](N_NChronicle_SMTP)<br />**Assembly:**&nbsp;NChronicle.SMTP (in NChronicle.SMTP.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void Store(
	ChronicleRecord record
)
```

**VB**<br />
``` VB
Public Sub Store ( 
	record As ChronicleRecord
)
```

**F#**<br />
``` F#
abstract Store : 
        record : ChronicleRecord -> unit 
override Store : 
        record : ChronicleRecord -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>record</dt><dd>Type: ChronicleRecord<br />The ChronicleRecord to render.</dd></dl>

#### Implements
IChronicleLibrary.Store(ChronicleRecord)<br />

## See Also


#### Reference
[SmtpChronicleLibrary Class](T_NChronicle_SMTP_SmtpChronicleLibrary)<br />[NChronicle.SMTP Namespace](N_NChronicle_SMTP)<br />
