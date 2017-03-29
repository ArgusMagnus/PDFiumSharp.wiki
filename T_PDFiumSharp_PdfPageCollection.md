# PdfPageCollection Class
 

\[Missing <summary> documentation for "T:PDFiumSharp.PdfPageCollection"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;PDFiumSharp.PdfPageCollection<br />
**Namespace:**&nbsp;<a href="N_PDFiumSharp">PDFiumSharp</a><br />**Assembly:**&nbsp;PDFiumSharp (in PDFiumSharp.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public sealed class PdfPageCollection : IDisposable, 
	IEnumerable<PdfPage>, IEnumerable
```

The PdfPageCollection type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfPageCollection_Count">Count</a></td><td>
Gets the number of pages in the <a href="T_PDFiumSharp_PdfDocument">PdfDocument</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_PDFiumSharp_PdfPageCollection_Item">Item</a></td><td>
Gets the <a href="T_PDFiumSharp_PdfPage">PdfPage</a> at the zero-based *index* in the <a href="T_PDFiumSharp_PdfDocument">PdfDocument</a>.</td></tr></table>&nbsp;
<a href="#pdfpagecollection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfPageCollection_Add_1">Add(Double, Double)</a></td><td>
Adds a new page to the end of the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfPageCollection_Add">Add(PdfDocument, Int32[])</a></td><td>
Imports pages of *sourceDocument* into the current <a href="T_PDFiumSharp_PdfDocument">PdfDocument</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfPageCollection_Insert">Insert(Int32, PdfDocument, Int32[])</a></td><td>
Imports pages of *sourceDocument* into the current <a href="T_PDFiumSharp_PdfDocument">PdfDocument</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfPageCollection_Insert_1">Insert(Int32, Double, Double)</a></td><td>
Inserts a new page at *index*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfPageCollection_Remove">Remove</a></td><td>
Removes the *page* from the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_PDFiumSharp_PdfPageCollection_RemoveAt">RemoveAt</a></td><td>
Removes the page at *index*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#pdfpagecollection-class">Back to Top</a>

## See Also


#### Reference
<a href="N_PDFiumSharp">PDFiumSharp Namespace</a><br />