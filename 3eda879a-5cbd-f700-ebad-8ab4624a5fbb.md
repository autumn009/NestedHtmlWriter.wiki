# NhEmpty Constructor 
 

NhEmpty class constructor

**Namespace:**&nbsp;<a href="96bb45ba-3009-7b3d-d581-c2a0cc9b2c0f">NestedHtmlWriter</a><br />**Assembly:**&nbsp;NestedHtmlWriterPortable (in NestedHtmlWriterPortable.dll) Version: 1.0.6152.32515 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public NhEmpty(
	TextWriter writer,
	string tagName,
	NhBase parent
)
```

**VB**<br />
``` VB
Public Sub New ( 
	writer As TextWriter,
	tagName As String,
	parent As NhBase
)
```

**C++**<br />
``` C++
public:
NhEmpty(
	TextWriter^ writer, 
	String^ tagName, 
	NhBase^ parent
)
```

**F#**<br />
``` F#
new : 
        writer : TextWriter * 
        tagName : string * 
        parent : NhBase -> NhEmpty
```


#### Parameters
&nbsp;<dl><dt>writer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">System.IO.TextWriter</a><br />writer for output</dd><dt>tagName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />tag name, if you use namespace prifx, use PREFIX:NAME style.</dd><dt>parent</dt><dd>Type: <a href="ab61bce1-7ae0-6bfc-369b-cbc54666c3c8">NestedHtmlWriter.NhBase</a><br />parent element object</dd></dl>

## See Also


#### Reference
<a href="00f0fba2-d6e0-23f3-6bb1-5bdb4c2ff5a3">NhEmpty Class</a><br /><a href="96bb45ba-3009-7b3d-d581-c2a0cc9b2c0f">NestedHtmlWriter Namespace</a><br />