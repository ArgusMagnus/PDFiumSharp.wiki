# PdfDocument Class
 

\[Missing <summary> documentation for "T:PDFiumSharp.PdfDocument"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;PDFiumSharp.PdfDocument<br />
**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public sealed class PdfDocument : IDisposable
```

The PdfDocument type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument__ctor">PdfDocument()</a></td><td>
Creates a new PdfDocument. <a href="M_PDFiumSharp_PdfDocument_Close">Close()</a> must be called in order to free unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument__ctor_1">PdfDocument(Byte[], String)</a></td><td>
Loads a PdfDocument from memory. <a href="M_PDFiumSharp_PdfDocument_Close">Close()</a> must be called in order to free unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument__ctor_3">PdfDocument(Stream, String)</a></td><td>
Loads a PdfDocument from a *stream*. <a href="M_PDFiumSharp_PdfDocument_Close">Close()</a> must be called in order to free unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument__ctor_4">PdfDocument(String, String)</a></td><td>
Loads a PdfDocument from the file system. <a href="M_PDFiumSharp_PdfDocument_Close">Close()</a> must be called in order to free unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument__ctor_2">PdfDocument(Stream, Int32, String)</a></td><td>
Loads a PdfDocument from '*length*' bytes read from a *stream*. <a href="M_PDFiumSharp_PdfDocument_Close">Close()</a> must be called in order to free unmanaged resources.</td></tr></table>&nbsp;
<a href="#pdfdocument-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_FileVersion">FileVersion</a></td><td>
Gets the PDF file version. File version: 14 for 1.4, 15 for 1.5, ...</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_Handle">Handle</a></td><td>
Handle which can be used with the native <a href="T_PDFiumSharp_PDFium">PDFium</a> functions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_IsDisposed">IsDisposed</a></td><td>
Gets a value indicating whether the PdfDocument was already closed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_Pages">Pages</a></td><td>
Gets the pages in the current PdfDocument.</td></tr></table>&nbsp;
<a href="#pdfdocument-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument_Close">Close</a></td><td>
Closes the PdfDocument and frees unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument_Save">Save(Stream, SaveFlags, Int32)</a></td><td>
Saves the PdfDocument to a *stream*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument_Save_1">Save(String, SaveFlags, Int32)</a></td><td>
Saves the PdfDocument to the file system.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#pdfdocument-class">Back to Top</a>

## See Also


#### Reference
<a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />