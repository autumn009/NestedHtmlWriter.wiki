# NhTable Class
 

table elemnt output class


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="ab61bce1-7ae0-6bfc-369b-cbc54666c3c8">NestedHtmlWriter.NhBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="0284b24c-575e-7db9-4951-3097621bdb74">NestedHtmlWriter.NhNotEmpty</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NestedHtmlWriter.NhTable<br />
**Namespace:**&nbsp;<a href="96bb45ba-3009-7b3d-d581-c2a0cc9b2c0f">NestedHtmlWriter</a><br />**Assembly:**&nbsp;NestedHtmlWriterPortable (in NestedHtmlWriterPortable.dll) Version: 1.0.6152.32515 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class NhTable : NhNotEmpty
```

**VB**<br />
``` VB
Public Class NhTable
	Inherits NhNotEmpty
```

**C++**<br />
``` C++
public ref class NhTable : public NhNotEmpty
```

**F#**<br />
``` F#
type NhTable =  
    class
        inherit NhNotEmpty
    end
```

The NhTable type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="0b136dfe-bb1a-c635-7235-a713a1c3251a">NhTable</a></td><td>
NhTable class constructor</td></tr></table>&nbsp;
<a href="#nhtable-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="84a3e4b3-428d-2f10-b447-8170b872a4f4">checkLock</a></td><td>
check if locked
 (Inherited from <a href="ab61bce1-7ae0-6bfc-369b-cbc54666c3c8">NhBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="e61ee9a7-000a-7f12-7c3f-45a0458cdd5b">confirmStartTagClose</a></td><td>
confirm tag is closed and if closed, outout '>'
 (Inherited from <a href="0284b24c-575e-7db9-4951-3097621bdb74">NhNotEmpty</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="fca2c3a5-f230-6322-a0a6-1ef8ab0105a2">CreateCaption</a></td><td>
caption elemnt object creation</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="dee37b78-df19-ab31-b975-5f16caed0e2d">CreateTr</a></td><td>
tr elemnt object creation</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="e8b56204-c341-d252-1694-63f9df0f0566">Dispose</a></td><td>
Release allocated resources
 (Inherited from <a href="0284b24c-575e-7db9-4951-3097621bdb74">NhNotEmpty</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="dcf9ea0b-97c7-a7f5-9ed5-fa13972b9147">WriteAttribute</a></td><td>
output any attributes
 (Inherited from <a href="ab61bce1-7ae0-6bfc-369b-cbc54666c3c8">NhBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="ec69b1f0-289b-79de-a5bb-98eb98ee9551">WriteClassAttr</a></td><td>
output class attribute
 (Inherited from <a href="ab61bce1-7ae0-6bfc-369b-cbc54666c3c8">NhBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="d430b84d-5f01-daed-dc3c-bb1040081ed6">WriteIDAttr</a></td><td>
output id attribute
 (Inherited from <a href="ab61bce1-7ae0-6bfc-369b-cbc54666c3c8">NhBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="bdfe8c5e-28fe-fb60-6d5c-6e5275fb0c48">WriteRawString</a></td><td>
output any text without any conmversion
 (Inherited from <a href="0284b24c-575e-7db9-4951-3097621bdb74">NhNotEmpty</a>.)</td></tr></table>&nbsp;
<a href="#nhtable-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="e6eef0cf-4054-ff7a-0ce5-5ea0a3941013">parent</a></td><td>
parent object
 (Inherited from <a href="ab61bce1-7ae0-6bfc-369b-cbc54666c3c8">NhBase</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="996e5947-9ea6-cd90-2de5-7d6dd58af6fb">writer</a></td><td>
writer for output
 (Inherited from <a href="ab61bce1-7ae0-6bfc-369b-cbc54666c3c8">NhBase</a>.)</td></tr></table>&nbsp;
<a href="#nhtable-class">Back to Top</a>

## See Also


#### Reference
<a href="96bb45ba-3009-7b3d-d581-c2a0cc9b2c0f">NestedHtmlWriter Namespace</a><br />