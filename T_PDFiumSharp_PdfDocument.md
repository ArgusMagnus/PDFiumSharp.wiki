# PdfDocument Class
 

\[Missing <summary> documentation for "T:PDFiumSharp.PdfDocument"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_PDFiumSharp_Types_NativeWrapper_1">PDFiumSharp.Types.NativeWrapper</a>(<a href="T_PDFiumSharp_Types_FPDF_DOCUMENT">FPDF_DOCUMENT</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;PDFiumSharp.PdfDocument<br />
**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public sealed class PdfDocument : NativeWrapper<FPDF_DOCUMENT>
```

The PdfDocument type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument__ctor">PdfDocument()</a></td><td>
Creates a new PdfDocument. <a href="M_PDFiumSharp_PdfDocument_Close">Close()</a> must be called in order to free unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument__ctor_3">PdfDocument(String, String)</a></td><td>
Loads a PdfDocument from the file system. <a href="M_PDFiumSharp_PdfDocument_Close">Close()</a> must be called in order to free unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument__ctor_2">PdfDocument(Stream, Int32, String)</a></td><td>
Loads a PdfDocument from '*count*' bytes read from a *stream*. <a href="M_PDFiumSharp_PdfDocument_Close">Close()</a> must be called in order to free unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument__ctor_1">PdfDocument(Byte[], Int32, Int32, String)</a></td><td>
Loads a PdfDocument from memory. <a href="M_PDFiumSharp_PdfDocument_Close">Close()</a> must be called in order to free unmanaged resources.</td></tr></table>&nbsp;
<a href="#pdfdocument-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_Bookmarks">Bookmarks</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_Destinations">Destinations</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_DuplexType">DuplexType</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_FileVersion">FileVersion</a></td><td>
Gets the PDF file version. File version: 14 for 1.4, 15 for 1.5, ...</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_Types_NativeWrapper_1_Handle">Handle</a></td><td>
Handle which can be used with the native <a href="T_PDFiumSharp_PDFium">PDFium</a> functions.
 (Inherited from <a href="T_PDFiumSharp_Types_NativeWrapper_1">NativeWrapper(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_Types_NativeWrapper_1_IsDisposed">IsDisposed</a></td><td>
Gets a value indicating whether <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a> was already called on this instance.
 (Inherited from <a href="T_PDFiumSharp_Types_NativeWrapper_1">NativeWrapper(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_PageMode">PageMode</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_Pages">Pages</a></td><td>
Gets the pages in the current PdfDocument.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_Permissions">Permissions</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_PrintCopyCount">PrintCopyCount</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_PrintPrefersScaling">PrintPrefersScaling</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfDocument_SecurityHandlerRevision">SecurityHandlerRevision</a></td><td>
Gets the revision of the security handler.</td></tr></table>&nbsp;
<a href="#pdfdocument-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument_Close">Close</a></td><td>
Closes the PdfDocument and frees unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument_CopyViewerPreferencesFrom">CopyViewerPreferencesFrom</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument_FindBookmark">FindBookmark</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfDocument_GetMetaText">GetMetaText</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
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