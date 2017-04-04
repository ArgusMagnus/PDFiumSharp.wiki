# NativeWrapper(*T*) Class
 

\[Missing <summary> documentation for "T:PDFiumSharp.Types.NativeWrapper`1"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;PDFiumSharp.Types.NativeWrapper(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_PDFiumSharp_Types">PDFiumSharp.Types</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public abstract class NativeWrapper<T> : IDisposable
where T : struct, new(), IHandle<T>

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:PDFiumSharp.Types.NativeWrapper`1"\]</dd></dl>&nbsp;
The NativeWrapper(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_PDFiumSharp_Types_NativeWrapper_1__ctor">NativeWrapper(T)</a></td><td>
Initializes a new instance of the NativeWrapper(T) class</td></tr></table>&nbsp;
<a href="#nativewrapper(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_Types_NativeWrapper_1_Handle">Handle</a></td><td>
Handle which can be used with the native <a href="T_PDFiumSharp_PDFium">PDFium</a> functions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_Types_NativeWrapper_1_IsDisposed">IsDisposed</a></td><td>
Gets a value indicating whether <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a> was already called on this instance.</td></tr></table>&nbsp;
<a href="#nativewrapper(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_PDFiumSharp_Types_NativeWrapper_1_Dispose">Dispose</a></td><td>
Implementors should clean up here. This method is guaranteed to only be called once.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#nativewrapper(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_PDFiumSharp_Types">PDFiumSharp.Types Namespace</a><br />

## Inheritance Hierarchy<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;PDFiumSharp.Types.NativeWrapper(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_PDFiumSharp_PdfAction">PDFiumSharp.PdfAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_PDFiumSharp_PdfBookmark">PDFiumSharp.PdfBookmark</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_PDFiumSharp_PdfDestination">PDFiumSharp.PdfDestination</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_PDFiumSharp_PdfDocument">PDFiumSharp.PdfDocument</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_PDFiumSharp_PDFiumBitmap">PDFiumSharp.PDFiumBitmap</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_PDFiumSharp_PdfPage">PDFiumSharp.PdfPage</a><br />